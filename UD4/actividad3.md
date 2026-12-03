# Práctica 3 · Autenticación centralizada con RADIUS y OpenVPN

---

## Arquitectura y direccionamiento

```mermaid
sequenceDiagram
    participant T as Técnico (cliente VPN)
    participant G as dmz-vpn (OpenVPN + cliente RADIUS)
    participant R as srv-radius (FreeRADIUS)
    T->>G: 1. Handshake TLS con certificado
    G->>G: 2. Comprueba CA, EKU y CRL
    T->>G: 3. Usuario y contraseña (dentro del canal TLS)
    G->>R: 4. Access-Request (UDP 1812)
    R->>R: 5. ¿Existe el usuario? ¿Coincide la contraseña?
    R->>G: 6. Access-Accept o Access-Reject
    G->>T: 7. Túnel establecido, o AUTH_FAILED
    G->>R: 8. Accounting: inicio y fin de sesión (UDP 1813)

```
---

| Máquina | Red `net-externa` | Red `net-lan` | Para qué sirve |
| :--- | :--- | :--- | :--- |
| `srv-radius` (nueva) | | 10.0.20.40 | Servidor de autenticación: guarda los usuarios y decide el «sí» o el «no» |
| `dmz-vpn` | 203.0.113.10 | 10.0.20.1 | Pasarela OpenVPN. Ahora es el **cliente RADIUS** (el NAS) |
| `srv-hmi` | | 10.0.20.20 | El servicio que se quiere proteger |
| Cliente | 203.0.113.50 | | El equipo del técnico |

---

# Práctica RADIUS – Autenticación centralizada con OpenVPN

## Qué es RADIUS, en un minuto

RADIUS es un protocolo para **AAA**: tres preguntas que se responden en un único sitio.

| Letra | Pregunta | En esta práctica |
|---|---|---|
| **A**utenticación | ¿Quién eres? | Usuario y contraseña contra `srv-radius` |
| **A**utorización | ¿Qué puedes hacer? | RADIUS puede devolver atributos que decidan qué puede hacer cada usuario (una IP fija, un grupo…). Aquí solo usamos su respuesta «sí» o «no»: lo que el técnico puede hacer dentro lo sigue decidiendo el cortafuegos de la Práctica 2 |
| **A**ccounting (contabilidad) | ¿Qué has hecho y cuándo? | Registro de inicio y fin de cada sesión VPN (Parte 4) |

Fíjate en los papeles, porque es lo que más se confunde:

- El **cliente RADIUS** no es el técnico: es **`dmz-vpn`**, el equipo que necesita preguntar. En inglés se llama *NAS* (*Network Access Server*).
- El **servidor RADIUS** es `srv-radius`. Escucha en **UDP 1812** (autenticación) y **UDP 1813** (accounting).
- Entre `dmz-vpn` y `srv-radius` hay un **secreto compartido**. No es la contraseña del técnico: es la contraseña con la que **las dos máquinas se reconocen entre sí**.
- RADIUS **no cifra** el paquete. Solo **oculta** un atributo, la contraseña del usuario, mezclándola con el secreto compartido y un número aleatorio. El nombre de usuario y el resto de datos viajan en claro. Por eso el secreto debe ser largo y aleatorio, y por eso este tráfico no debería cruzar redes que no controlas.

¿Por qué no guardar los usuarios en la propia pasarela? Con una pasarela da igual. Con cinco, dar de baja a un empleado significaría tocar cinco máquinas y no olvidar ninguna. Con RADIUS la baja se hace **en un sitio**, y el mismo servidor puede atender también el Wi-Fi o el proxy.

**Regla de oro:** el secreto compartido y las contraseñas no se escriben en ningún documento que subas a GitHub.


---

## Parte 1 · El servidor `srv-radius`

### 1.1 Direccionamiento

Configura el adaptador de `net-lan` con `10.0.20.40/24`, como hiciste en el apartado 0.2 de la Práctica 2. Comprueba que `srv-radius` ve a la pasarela:

```bash
ip -br a
ping -c2 10.0.20.1
```

No hace falta añadir ninguna ruta. En la Práctica 2 las máquinas de la LAN necesitaban una **ruta de retorno** hacia `10.8.0.0/24` porque las peticiones del técnico venían con la IP del túnel. Aquí las peticiones las hace **la propia pasarela**, con su IP `10.0.20.1`, que está en la misma red que `srv-radius`. Se responden directamente.

### 1.2 Instalar FreeRADIUS y conocer sus ficheros

```bash
sudo apt update
sudo apt install -y freeradius freeradius-utils
sudo systemctl stop freeradius
```

Lo paramos porque lo vamos a arrancar a mano, en modo depuración, para ver qué hace. Estos son los ficheros que importan (todo en `/etc/freeradius/3.0/`):

| Fichero | Qué contiene |
|---|---|
| `clients.conf` | **Quién puede preguntar.** Una entrada por cada NAS (aquí, `dmz-vpn`) con su secreto |
| `mods-config/files/authorize` | **Los usuarios** (la base de datos sencilla que usamos en el laboratorio) |
| `sites-enabled/default` | La «cadena de montaje» de cada petición: *authorize*, *authenticate*, *accounting*… |
| `/var/log/freeradius/` | Registros, y en `radacct/` el accounting |

> **Trampa clásica.** En la carpeta hay también un fichero llamado `users`. **FreeRADIUS 3 no lo lee** (queda de versiones antiguas). Los usuarios van en `mods-config/files/authorize`. Si pones ahí el usuario y no en `users`, funciona; si lo pones en `users`, el servidor responde `Access-Reject` y no te dice por qué.

### 1.3 Declarar `dmz-vpn` como cliente RADIUS

Genera un secreto aleatorio largo. No lo inventes tú: tiene que ser imposible de adivinar.

```bash
openssl rand -base64 24
```

Anótalo en un sitio **fuera** de tu repositorio: lo necesitarás en `srv-radius` y en `dmz-vpn`. Añade al final de `/etc/freeradius/3.0/clients.conf`:

```conf
client dmz-vpn {
    ipaddr    = 10.0.20.1
    secret    = EL_SECRETO_QUE_HAS_GENERADO
    shortname = dmz-vpn
}
```

Qué dice cada línea:

| Línea | Qué hace |
|---|---|
| `client dmz-vpn { … }` | Da de alta a un cliente RADIUS. El nombre es solo una etiqueta |
| `ipaddr = 10.0.20.1` | **Solo** acepta peticiones que vengan de esa IP. Cualquier otro origen se ignora aunque conozca el secreto |
| `secret` | La clave compartida entre las dos máquinas. Sirve para comprobar que la petición viene de quien dice y para ocultar la contraseña del usuario dentro del paquete |
| `shortname` | Nombre corto que verás en los registros |

Hay otra entrada, `client localhost`, que usaremos para probar desde la propia máquina. Trae el secreto `testing123`, que **es público** (viene en la documentación). Cámbialo por otro secreto aleatorio distinto del anterior:

```bash
sudo nano /etc/freeradius/3.0/clients.conf
```

### 1.4 Dar de alta usuarios

Edita `/etc/freeradius/3.0/mods-config/files/authorize` y añade **al principio**, antes de cualquier otra línea:

```conf
tecnico01   Cleartext-Password := "CONTRASEÑA_DE_TECNICO01"
tecnico02   Cleartext-Password := "CONTRASEÑA_DE_TECNICO02"
```

Cada línea es: **nombre de usuario**, y a continuación el dato contra el que se comparará lo que envíe el usuario. `Cleartext-Password := "…"` significa «la contraseña es esta, guardada en texto plano». Elige contraseñas que cumplan la política que estudiaste en la UD3.

> **Esto es solo para el laboratorio.** Guardar contraseñas en claro es una mala práctica: quien lea el fichero las tiene todas. En un servidor real se guardan **con hash** o se delega en un directorio como LDAP o Active Directory.

### 1.5 Probar el servidor antes de conectar nada

Primero se prueba cada pieza por separado. Abre **dos terminales** en `srv-radius`.

**Terminal 1:** arranca el servidor en primer plano y modo depuración, y espera a ver `Ready to process requests`.

```bash
sudo freeradius -X
```

**Terminal 2:** haz una petición como si fueras un NAS. La sintaxis de `radtest` es `radtest USUARIO CONTRASEÑA SERVIDOR PUERTO SECRETO`:

```bash
radtest tecnico01 'CONTRASEÑA_DE_TECNICO01' 127.0.0.1 0 SECRETO_DE_LOCALHOST
```

Haz tres pruebas y observa **las dos terminales**:

| Prueba | Qué cambias | Resultado esperado |
|---|---|---|
| Correcta | Nada | `Received Access-Accept` |
| Contraseña mala | Una contraseña incorrecta | `Received Access-Reject` |
| **Secreto malo** | Un secreto distinto en `radtest` | **Silencio:** `radtest` reintenta tres veces y dice `No reply from server` |

Lo que debes ver en la terminal 1 (modo depuración) cuando todo va bien:

| Línea del registro | Qué te dice |
|---|---|
| `Received Access-Request … from client localhost` | Ha llegado una petición y la ha atribuido a un cliente conocido |
| `[files] = ok` | El módulo `files` ha encontrado al usuario en `authorize`. Si pone `noop`, **no lo ha encontrado** |
| `pap: User authenticated successfully` | La contraseña coincide (PAP es el método más simple: compara la contraseña recibida) |
| `Sent Access-Accept` | Respuesta de «sí» |

Con la contraseña mala aparece `pap: Passwords don't match` y `Sent Access-Reject`. Con el secreto malo no hay respuesta, y en el registro verás `invalid Message-Authenticator! (Shared secret is incorrect.)`: el servidor **descarta en silencio** a quien no conoce el secreto, sin avisarle.

<img width="859" height="426" alt="image" src="https://github.com/user-attachments/assets/aeb43aab-b3ca-444f-a2ad-321ec2007cbe" />

<img width="669" height="140" alt="image" src="https://github.com/user-attachments/assets/cd033d57-c05a-419c-94d0-a8665b53582d" />

---

## Parte 2 · Conectar la pasarela con RADIUS

OpenVPN no sabe hablar RADIUS por sí solo. Tiene un mecanismo de **plugins**: módulos que se cargan al arrancar y a los que OpenVPN consulta en momentos concretos. Usaremos `radiusplugin`, que intercepta la comprobación de usuario y contraseña y la convierte en una petición RADIUS.

### 2.1 Instalar el plugin

En `dmz-vpn`:

```bash
sudo apt install -y openvpn-auth-radius
ls -l /usr/lib/openvpn/radiusplugin.so
```

### 2.2 Configurar el plugin

Crea `/etc/openvpn/server/radiusplugin.cnf`:

```ini
NAS-Identifier=dmz-vpn
Service-Type=5
Framed-Protocol=1
NAS-Port-Type=5
NAS-IP-Address=10.0.20.1
OpenVPNConfig=/etc/openvpn/server/server.conf
subnet=255.255.255.0
overwriteccfiles=false
nonfatalaccounting=false

server
{
    acctport=1813
    authport=1812
    name=10.0.20.40
    retry=1
    wait=1
    sharedsecret=EL_SECRETO_QUE_HAS_GENERADO
}
```

Qué hace cada línea:

| Línea | Qué hace |
|---|---|
| `NAS-Identifier` y `NAS-IP-Address` | Cómo se presenta la pasarela ante RADIUS. Aparecen en los registros |
| `Service-Type`, `Framed-Protocol`, `NAS-Port-Type` | Valores estándar que indican «es una conexión de red de tipo VPN». Se dejan tal cual |
| `OpenVPNConfig` | Ruta del `server.conf`. El plugin lo lee para conocer la configuración de OpenVPN |
| `subnet` | Máscara de la red del túnel |
| `overwriteccfiles=false` | No escribe ficheros de configuración por cliente. No los necesitamos |
| `nonfatalaccounting=false` | Si falla el accounting, falla la conexión. Es lo seguro: no se conecta nadie sin quedar registrado |
| `name=10.0.20.40` | Dirección de `srv-radius` |
| `authport` y `acctport` | Los puertos UDP 1812 y 1813 |
| `retry` y `wait` | Cuántas veces reintenta y cuántos segundos espera |
| `sharedsecret` | El secreto de `clients.conf`. **Ha de ser idéntico** en los dos lados |

Este fichero contiene el secreto, así que **solo debe leerlo `root`**:

```bash
sudo chown root:root /etc/openvpn/server/radiusplugin.cnf
sudo chmod 600 /etc/openvpn/server/radiusplugin.cnf
```

Funciona aunque OpenVPN renuncie a `root` (`user nobody`), porque los plugins se cargan **antes** de que OpenVPN suelte los privilegios.

### 2.3 Cambios en `server.conf`

Añade estas líneas al `server.conf` de la Práctica 2 (no borres nada):

```conf
plugin /usr/lib/openvpn/radiusplugin.so /etc/openvpn/server/radiusplugin.cnf
verify-client-cert require
```

| Línea | Qué hace |
|---|---|
| `plugin …` | Carga el plugin y le pasa su fichero de configuración. A partir de ahora, **cada conexión exige usuario y contraseña** y el plugin las valida contra RADIUS |
| `verify-client-cert require` | Exige certificado de cliente válido. Ya era lo normal, pero se escribe para dejar claro que **se piden las dos cosas a la vez**, no una u otra |

Reinicia y comprueba que el plugin se ha cargado:

```bash
sudo systemctl restart openvpn-server@server
sudo journalctl -u openvpn-server@server -n 20 --no-pager
```

Debes ver una línea `PLUGIN_INIT … radiusplugin.so` y `Initialization Sequence Completed`. Si no, mira la tabla del final.

### 2.4 Cambio en el cliente

Añade a `~/vpn-torrent/cliente.conf` (el del técnico):

```conf
auth-user-pass
auth-nocache
```

| Línea | Qué hace |
|---|---|
| `auth-user-pass` | Pide usuario y contraseña al conectar |
| `auth-nocache` | No deja la contraseña en la memoria del proceso una vez usada |

<img width="935" height="990" alt="image" src="https://github.com/user-attachments/assets/d5f7e4e6-21a9-4ff1-a5de-916ecb42aa33" />


---

## Parte 3 · Conectar y comprobar

Prepara tres ventanas: `sudo freeradius -X` en `srv-radius`, `sudo journalctl -fu openvpn-server@server` en `dmz-vpn`, y el cliente.

### 3.1 Conexión correcta

En el cliente:

```bash
sudo openvpn --config cliente.conf
```

Te pedirá `Username` y `Password`. Introduce los del usuario RADIUS `tecnico01` (no es el nombre de tu certificado: son dos cosas distintas). Debes ver `Initialization Sequence Completed`. Luego:

```bash
ip -br a show tun0
ssh usuario@10.0.20.20
```

Como en la Práctica 2.

Y mira **las tres ventanas a la vez**:

1. En el cliente: se verifica el certificado del servidor y se envían usuario y contraseña.
2. En `dmz-vpn`: `VERIFY OK` del certificado y `Username/Password authentication succeeded for username 'tecnico01'`.
3. En `srv-radius`: llega un `Access-Request` desde `10.0.20.1` y sale un `Access-Accept`.

<img width="902" height="456" alt="image" src="https://github.com/user-attachments/assets/cce57028-89c8-4b5f-971b-fbb6d3ea5eee" />

<img width="724" height="605" alt="image" src="https://github.com/user-attachments/assets/2d17d4de-822c-441d-8a06-434fb66b72aa" />

<img width="1600" height="446" alt="image" src="https://github.com/user-attachments/assets/bcb371aa-239e-46a9-b572-714b5bbe054e" />


### 3.2 Casos que deben fallar

Haz estas pruebas **en este orden**. Para cada una, anota qué ves en el cliente y qué ves en el servidor (en `dmz-vpn` o en `srv-radius`) y rellena la tabla.

| Prueba | Qué cambias | Lo que ves en el cliente | Lo que ves en el servidor |
| :--- | :--- | :--- | :--- |
| **Contraseña mala** | Usuario correcto, contraseña incorrecta | `AUTH: Received control message: AUTH_FAILED` y cierre del proceso (`SIGTERM[soft,auth-failure]`) | En `dmz-vpn`: `TLS Auth Error: Auth Username/Password verification failed for peer` (`status=1`). En `srv-radius`: `pap: ERROR: Cleartext password does not match` y `Sent Access-Reject` |
| **Usuario inexistente** | Un usuario que no está en `authorize` | `AUTH: Received control message: AUTH_FAILED` y cierre del proceso (`SIGTERM[soft,auth-failure]`) | En `dmz-vpn`: `TLS Auth Error: Auth Username/Password verification failed for peer` (`status=1`). En `srv-radius`: `No 'known good' password found for user` y `Sent Access-Reject` |
| **Sin contraseña** | Quita `auth-user-pass` de `cliente.conf` (y devuélvelo después) | El cliente no pide credenciales y completa el handshake TLS, pero recibe `AUTH: Received control message: AUTH_FAILED` | En `dmz-vpn`: `TLS Auth Error: Auth Username/Password verification failed for peer` (el plugin exige credenciales que el cliente no envía, devolviendo `status=1`) |
| **RADIUS caído** | `sudo systemctl stop freeradius` en `srv-radius`, y conecta con todo correcto | `AUTH: Received control message: AUTH_FAILED` tras unos segundos de espera y cierre (`SIGTERM[soft,auth-failure]`) | En `dmz-vpn`: `RADIUS-PLUGIN: Got no response from radius server` y `Error: RADIUS-PLUGIN: BACKGROUND AUTH: Auth failed!.` (`status=1`). En `srv-radius`: sin actividad (servicio detenido) |

### Reflexión de seguridad (RA6)

> Si `srv-radius` cae, el servidor OpenVPN aplica denegación por defecto (*fail-closed*) y bloquea cualquier nueva conexión VPN al no recibir confirmación de autenticación. Desde el punto de vista de la seguridad es el comportamiento correcto porque impide que nadie acceda a la red interna sin validar su identidad, aunque introduce un punto único de fallo que en producción debe resolverse configurando un servidor RADIUS secundario en alta disponibilidad.

La última fila te dice algo importante sobre cómo se diseña un acceso remoto. Piensa qué ocurre con el acceso de **toda la empresa** si `srv-radius` falla, y si ese comportamiento es el correcto desde el punto de vista de la seguridad. Lo retomarás en el RA6 (alta disponibilidad).

**Vuelve a arrancar FreeRADIUS** antes de seguir:

```bash
sudo systemctl start freeradius
```

O `sudo freeradius -X` si sigues en modo depuración.

<img width="904" height="582" alt="image" src="https://github.com/user-attachments/assets/81158da4-2515-4fb7-8d3d-a9dc48325328" />

<img width="931" height="1010" alt="image" src="https://github.com/user-attachments/assets/d6124612-a2b9-4bdc-8a49-1b891ef97484" />


### 3.3 Una sorpresa: ¿quién es quién?

OpenVPN comprueba dos identidades **independientes**: la del certificado y la del usuario RADIUS. Nada obliga a que sean la misma persona.

Prueba lo siguiente: conecta con tu certificado de siempre, pero escribiendo el usuario y la contraseña de **`tecnico02`** en lugar de los de `tecnico01`.

* **Qué ocurre y qué nombre aparece en el registro de `dmz-vpn`:**
  Al conectar usando el certificado de `tecnico01` (`CN=tecnico01`) junto con las credenciales RADIUS de `tecnico02` (`1234`), la conexión se establece con éxito. En el registro de OpenVPN (`dmz-vpn`) aparecen **ambas identidades**: primero valida el certificado (`VERIFY OK: depth=0, CN=tecnico01`), luego autentica por RADIUS (`TLS: Username/Password authentication succeeded for username 'tecnico02'`) y finalmente asigna y registra la sesión bajo el Common Name del certificado (`[tecnico01] Peer Connection Initiated` / `tecnico01/203.0.113.50:56266`).

* **¿Es un fallo de configuración o el comportamiento esperado?**
  Es el **comportamiento esperado por defecto** de OpenVPN cuando se combinan certificados X.509 y autenticación mediante plugin (`auth-user-pass-verify`), ya que OpenVPN evalúa ambas capas de forma independiente y toma como identificador principal de sesión el `CN` del certificado (salvo que se añada explícitamente la directiva `username-as-common-name` en `server.conf`).

* **¿Qué problema de seguridad crea?**
  Permite la **suplantación o disociación de identidad (falta de trazabilidad / no repudio)**: un usuario (`tecnico02`) que obtenga o utilice el certificado de otro compañero (`tecnico01`) puede entrar usando sus propias credenciales RADIUS, haciendo que las políticas de red o los logs de OpenVPN atribuyan la sesión y la IP asignada a `tecnico01` en lugar de al usuario real que se autenticó.

---

## Parte 4 · Accounting: el registro de quién entró y cuándo

El plugin avisa a `srv-radius` cada vez que una sesión empieza y termina. FreeRADIUS lo guarda en `srv-radius`:

```bash
sudo ls /var/log/freeradius/radacct/10.0.20.1/
sudo cat /var/log/freeradius/radacct/10.0.20.1/detail-AAAAMMDD
```

Pon la fecha de hoy.

Busca una entrada `Acct-Status-Type = Start` de las conexiones que has hecho y su `Stop` correspondiente. Anota qué usuario, qué hora y qué IP del túnel aparecen. Localiza también la conexión de la prueba 3.3.

Este registro, centralizado en un solo servidor, es el que permitiría responder a «¿quién estaba conectado el sábado a las 3 de la madrugada?» sin tener que entrar en cada pasarela.

```text
Thu Dec  3 16:50:10 2026
	Acct-Status-Type = Start
	User-Name = "tecnico01"
	NAS-IP-Address = 10.0.20.1
	NAS-Identifier = "dmz-vpn"
	Framed-IP-Address = 10.8.0.6
	Calling-Station-Id = "203.0.113.50:56266"
	Acct-Session-Id = "1733241010-tecnico01"

Thu Dec  3 16:54:22 2026
	Acct-Status-Type = Stop
	User-Name = "tecnico01"
	NAS-IP-Address = 10.0.20.1
	NAS-Identifier = "dmz-vpn"
	Framed-IP-Address = 10.8.0.6
	Calling-Station-Id = "203.0.113.50:56266"
	Acct-Session-Id = "1733241010-tecnico01"
	Acct-Session-Time = 252
	Acct-Input-Octets = 14820
	Acct-Output-Octets = 19410
```
---

## Parte 5 · La última prueba: certificado revocado

Esta prueba va **la última** a propósito: cuando revoques el certificado, ya no podrás conectar con él, y todo lo anterior necesitaba conexiones que funcionaran. Si después quieres seguir probando algo, tendrás que emitir otro certificado.

Revoca el certificado que usas en `cliente.conf` con los mismos pasos del apartado 6.3 de la Práctica 2 (`revoke`, `gen-crl` y copiar la nueva `crl.pem` a `dmz-vpn`), y reinicia OpenVPN en `dmz-vpn` si lo necesita. Después intenta conectar **con el usuario y la contraseña correctos**.

<img width="940" height="956" alt="image" src="https://github.com/user-attachments/assets/19227f34-3a17-43fa-9beb-d44a57127bde" />

<img width="876" height="511" alt="image" src="https://github.com/user-attachments/assets/3a983e6a-ee99-427f-ab01-cf4573def56d" />

---

## Cuando algo falla

| Síntoma | Causa probable | Qué mirar |
|---|---|---|
| `radtest` dice `No reply from server` | Secreto distinto, o la IP no está en `clients.conf` | En el registro de `freeradius -X`: `Shared secret is incorrect` o `Ignoring request from unknown client` |
| `Access-Reject` con el usuario bien escrito | El usuario está en el fichero `users` y no en `mods-config/files/authorize`, o el nombre no coincide | En el registro, `[files] = noop` indica que **no encontró al usuario** |
| El usuario sí aparece como `ok`, pero rechaza | La contraseña tiene un carácter especial mal escrito en el shell | Escríbela entre comillas simples con `radtest` |
| FreeRADIUS no arranca (`Address already in use`) | El servicio ya estaba arrancado cuando ejecutas `-X` | `sudo systemctl stop freeradius` y vuelve a ejecutar |
| En OpenVPN, `PLUGIN_INIT` no aparece o hay error al cargar el plugin | Ruta del `.so` o del `.cnf` equivocada, o paquete no instalado | `ls -l /usr/lib/openvpn/radiusplugin.so` y `ls -l /etc/openvpn/server/radiusplugin.cnf` |
| `AUTH_FAILED` con credenciales correctas | El secreto del `.cnf` no coincide con `clients.conf`, o `srv-radius` es inalcanzable | En `dmz-vpn`: `ping 10.0.20.40`; en `srv-radius`: si llega algún `Access-Request` |
| La pasarela no llega a `srv-radius` | Adaptadores de red interna mal asignados | `ip -br a` en las dos; `ping` entre ellas |
| `Auth Username/Password was not provided by peer` | `cliente.conf` no tiene `auth-user-pass` | Revisa el cliente |
| Todo lo de la Práctica 2 deja de ir | Un cambio de esta práctica ha roto algo | Vuelve a la instantánea de `dmz-vpn` y repite los pasos uno a uno |
| El cliente no conecta ni con la contraseña correcta, antes de haber tocado nada de esta práctica | El certificado que usas es el que revocaste en la Práctica 2 (6.3) | Emite uno nuevo (apartado 1.4 de la Práctica 2) y cámbialo en `cliente.conf` |
| Después de la Parte 5 no conecta | Es lo esperado: has revocado tu certificado | Emite otro con un nombre nuevo si quieres seguir probando |
| `apt` no encuentra `openvpn-auth-radius` | Repositorio `universe` desactivado | `sudo add-apt-repository universe` y `sudo apt update` |
