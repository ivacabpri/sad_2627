# Práctica 4 · Cortafuegos con nftables (Regla a regla y diagnóstico)

---

## Qué vamos a hacer y por qué

Hasta ahora has usado nftables con unas reglas que ya venían escritas (Práctica 2). Hoy las escribes tú, regla a regla, y compruebas qué ocurre cuando falla algo. Es un ensayo: más adelante montarás el cortafuegos de Torrent S.L. con una tabla de reglas planificada, y entonces tendrás que saber diagnosticar.

No se levanta ninguna máquina nueva. Reutilizamos las de la Práctica 2:

| Máquina | Papel hoy | Dirección |
| :--- | :--- | :--- |
| `dmz-vpn` | Cortafuegos (pasarela entre EXT y LAN) | EXT `203.0.113.10` · LAN `10.0.20.1` |
| `srv-hmi` | Servidor protegido (destino) | `10.0.20.20` |
| `cliente` | Origen de las pruebas (`nmap`, `curl`) | `203.0.113.50` |

Interfaces de `dmz-vpn` en el laboratorio: gestión `enp0s3`, EXT `enp0s8`, LAN `enp0s9`. Compruébalo con `ip -br a` y ajusta los nombres si en tu máquina son otros.

---

## Antes de empezar

1. Haz un snapshot de `dmz-vpn`, `srv-hmi` y `cliente`.
2. En `dmz-vpn`, guarda lo que hay ahora:
   ```bash
   sudo cp /etc/nftables.conf ~/nftables.conf.p2
   sudo nft list ruleset > ~/ruleset-p2.nft
   ```
3. En `dmz-vpn` comprueba que reenvía tráfico: `sysctl net.ipv4.ip_forward` debe dar `1`.
4. En `srv-hmi` comprueba qué escucha: `ss -tlnp`. Si no hay nada en el puerto 8080, levanta un servicio de prueba:
   ```bash
   python3 -m http.server 8080 --bind 10.0.20.20
   ```
   *(déjalo en una terminal aparte)*.
5. En `cliente`, añade la ruta hacia la LAN a través de `dmz-vpn` (no es permanente):
   ```bash
   sudo ip route add 10.0.20.0/24 via 203.0.113.10
   ```
6. Prueba que, sin cortafuegos propio, el cliente llega: `curl -m 5 http://10.0.20.20:8080/` debe responder. Si no responde, resuélvelo antes de seguir.

> **Cuidado con quedarte fuera.** Una política `drop` sin regla de entrada te deja sin acceso. La interfaz de gestión (`enp0s3`) la aceptamos siempre para poder entrar desde el anfitrión.

---

## Parte A · Cortafuegos del propio equipo (cadena `input`)

Protegemos a `dmz-vpn`: ¿quién puede hablar con ella?

### A.1 Tabla de reglas (antes de escribir comandos)

Completa la tabla con lo que debe permitirse hacia `dmz-vpn`. Ya tienes las dos primeras:

| # | Origen | Protocolo / puerto | Acción | Motivo |
| :--- | :--- | :--- | :--- | :--- |
| 1 | cualquiera (conexiones ya aceptadas) | estado `established,related` | `accept` | Que vuelvan las respuestas |
| 2 | interfaz de gestión `enp0s3` | cualquiera | `accept` | Para no quedarnos sin acceso |
| 3 | `203.0.113.50` (`cliente`) | `tcp` / `22` | `accept` | Permitir administración por SSH desde el cliente |
| 4 | cualquiera | `icmp` / `echo-request` | `accept` | Permitir diagnósticos de red (ping) |
| 5 | cualquiera | `udp` / `1194` | `accept` | Mantener operativo el túnel OpenVPN de la Práctica 2 |

Debe incluir: SSH solo desde el cliente (`203.0.113.50`), ping (`echo-request`) y el puerto de OpenVPN (`1194/udp`) para no romper la Práctica 2. Todo lo demás se descarta (política `drop`).

### A.2 Escribirlas

Para no quedarte fuera, la política `drop` se pone al final: primero la cadena con `policy accept`, luego las reglas, y por último se cambia la política.

```bash
sudo nft flush ruleset
sudo nft add table inet practica
sudo nft add chain inet practica input '{ type filter hook input priority 0 ; policy accept ; }'
```

Añade las reglas de tu tabla con `sudo nft add rule inet practica input ....` Ejemplo de la regla 1:

```bash
sudo nft add rule inet practica input ct state established,related accept
```

Escribe el resto tú. Cuando estén todas, pasa la política a `drop`:

```bash
sudo nft add chain inet practica input '{ policy drop ; }'
sudo nft -a list ruleset
```

**Pregunta de comprobación:** ¿qué habría pasado si hubieras puesto `policy drop` antes de la regla 2?

Habría perdido inmediatamente la conexión SSH de gestión con dmz-vpn, quedándo bloqueado fuera de la máquina. Al cambiar la política a drop sin haber permitido el tráfico por la interfaz de administración enp0s3, el cortafuegos descartaría al instante los paquetes de control. Para recuperarla habría que entrar directamente por la consola.

### A.3 Comprobar desde cliente

```bash
ping -c 2 203.0.113.10
nmap -Pn -p 22,80,1194 203.0.113.10
ssh <usuario>@203.0.113.10
```

Rellena:

| Prueba | Resultado esperado | Resultado obtenido |
| :--- | :--- | :--- |
| ping | Responde correctamente sin pérdida de paquetes | `2 packets transmitted, 2 received, 0% packet loss` |
| ssh (22) | Puerto abierto (`open`), permite iniciar sesión | `22/tcp open ssh` (permite conectar al servidor) |
| puerto 80 | Puerto filtrado (`filtered`), sin respuesta | `80/tcp filtered http` |

Pega la salida de `nmap` y explica con tus palabras qué significa `filtered`.

<img width="535" height="378" alt="image" src="https://github.com/user-attachments/assets/26bc6bd8-b9d1-4ab3-b4b0-eca31b6604dc" />

nmap no puede determinar si el puerto está abierto o cerrado porque un cortafuegos bloquea los paquetes e impide que llegue respuesta

---

## Parte B · Cortafuegos de paso (cadena `forward`)

Ahora protegemos a `srv-hmi`: el tráfico del cliente pasa por `dmz-vpn`, no va dirigido a ella.

### B.1 Listado de reglas

Se te entrega este listado. Escribe la tabla de reglas equivalente antes de ejecutar nada:

1. Se aceptan las respuestas de conexiones ya aceptadas.
2. `cliente` puede abrir conexiones a `srv-hmi` solo al puerto `8080/tcp`.
3. `cliente` puede hacer ping a `srv-hmi`.
4. Todo lo demás entre EXT y LAN se descarta.

| # | Origen | Destino | Protocolo / puerto | Acción | Motivo |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | cualquiera | cualquiera | estado `established,related` | `accept` | Permitir que vuelvan las respuestas de conexiones ya aceptadas |
| 2 | `203.0.113.50` (`cliente`) | `10.0.20.20` (`srv-hmi`) | `tcp` / `8080` | `accept` | Permitir acceso web al servidor HMI desde el cliente |
| 3 | `203.0.113.50` (`cliente`) | `10.0.20.20` (`srv-hmi`) | `icmp` / `echo-request` | `accept` | Permitir comprobación de conectividad (ping) |
| 4 | cualquiera (EXT / LAN) | cualquiera | cualquiera | `drop` (política) | Descartar todo el tráfico no autorizado entre redes |

### B.2 Escribirlas

```bash
sudo nft add chain inet practica forward '{ type filter hook forward priority 0 ; policy accept ; }'
```

Añade tus reglas (de nuevo la política va al final: `sudo nft add chain inet practica forward '{ policy drop ; }'`). Después, desde `cliente`:

```bash
curl -m 5 [http://10.0.20.20:8080/](http://10.0.20.20:8080/)
ping -c 2 10.0.20.20
nmap -Pn -p 22,8080 10.0.20.20
```

Todo debe comportarse según el listado. Pega la salida de `nft -a list chain inet practica forward`.
<img width="911" height="173" alt="image" src="https://github.com/user-attachments/assets/5fb72e84-105f-4094-8f9e-fbeb649ca249" />

### B.3 Qué pasa si falta la regla de estado

1. En `srv-hmi`, deja `tcpdump` escuchando:
   ```bash
   sudo tcpdump -ni any tcp port 8080
   ```
2. En `dmz-vpn`, borra solo la regla 1 (las respuestas). Para ello necesitas su handle:
   ```bash
   sudo nft -a list chain inet practica forward
   sudo nft delete rule inet practica forward handle <número>
   ```
3. En `cliente`: `curl -m 5 http://10.0.20.20:8080/`

   Responde:

   ¿qué ve el cliente?
   
   <img width="558" height="43" alt="image" src="https://github.com/user-attachments/assets/f350c2ac-fff8-4474-a504-6a1996ab259b" />

 ¿Qué ves en `tcpdump`? el paquete inicial

¿Llega el SYN a `srv-hmi`? si

¿Qué hace `srv-hmi` y por qué no llega la respuesta?

srv-hmi procesa la petición y responde correctamente enviando paquetes SYN-ACK

5. Vuelve a insertar la regla al principio de la cadena (`nft insert rule ...`) y comprueba que vuelve a funcionar.

### B.4 DROP frente a REJECT

Añade al final de `forward` una regla de prueba para el puerto 22 de `srv-hmi` y comprueba desde `cliente`. Hazlo tres veces, cambiando la acción (`drop`, `reject`, `reject with tcp reset`). Borra la regla anterior entre prueba y prueba.

```bash
curl -m 5 [http://10.0.20.20:22/](http://10.0.20.20:22/)   # tarda... ¿o no?
nmap -Pn -p 22 10.0.20.20
```

Mide el tiempo con `time`.

| Acción | `curl`: ¿cuánto tarda? ¿qué error? | `nmap`: estado del puerto |
| :--- | :--- | :--- |
| `drop` | Tarda ~5 segundos (`curl: (28) Connection timed out after 5001 milliseconds`) | `filtered` |
| `reject` | Es inmediato (~0.01s) (`curl: (7) Failed to connect to 10.0.20.20 port 22: No route to host` / `Couldn't connect to server`) | `filtered` |
| `reject with tcp reset` | Es inmediato (~0.01s) (`curl: (7) Failed to connect to 10.0.20.20 port 22: Connection refused`) | `closed` |

Responde: ¿cuál de las tres elegirías hacia Internet? ¿Y hacia los usuarios de la LAN? Razónalo.

Hacia Internet (EXT): Elegiría drop. Al descartar los paquetes en silencio, no revelas información sobre la existencia del cortafuegos ni de los equipos internos.

Hacia los usuarios de la LAN: Elegiría reject. En una red interna de confianza, devolver un rechazo inmediato evita que las aplicaciones de los usuarios se queden congeladas esperando y facilita mucho al equipo técnico diagnosticar si un servicio está bloqueado o caído.

### B.5 Contadores y registro

Añade al final de `forward` (antes de que la política descarte) una regla que cuente y registre lo descartado, con límite:

```bash
sudo nft add rule inet practica forward limit rate 5/minute log prefix '"FW-DROP-FWD: "' counter
```

Haz un `nmap -Pn -p 20-30 10.0.20.20` desde `cliente` y revisa:

```bash
sudo journalctl -k | grep FW-DROP
sudo nft list chain inet practica forward
```
<img width="959" height="525" alt="image" src="https://github.com/user-attachments/assets/6597d73b-2dd7-42fd-81eb-bae3f851393d" />

Pega una línea del registro y explica qué es cada campo (`IN`, `OUT`, `SRC`, `DST`, `PROTO`, `DPT`). Indica qué cuenta el `counter`.

IN (enp0s8): Interfaz de red por la que entró el paquete al cortafuegos (red externa EXT).

OUT (enp0s9): Interfaz de red por la que iba a salir el paquete tras enrutarse (red interna LAN).

SRC (203.0.113.50): Dirección IP de origen que envió el paquete (cliente).

DST (10.0.20.20): Dirección IP de destino a la que iba dirigido (srv-hmi).

PROTO (TCP): Protocolo de transporte utilizado.

DPT (23): Puerto de destino (Destination Port) al que intentaba conectarse.

counter: cuenta el numero de paquetes que coincide con la regla.

> Si no aparece nada en el registro, comprueba que el contador sube. Algunos entornos virtualizados no muestran el log del kernel como esperas.

---

## Parte C · Fichero y persistencia

Todo lo hecho en terminal se pierde al reiniciar. Pásalo a un fichero.

1. Genera un fichero con tus reglas finales en `dmz-vpn`, `~/practica4.nft`, con esta estructura (completa lo que falta con tu tabla A + B):
   ```nft
   #!/usr/sbin/nft -f
   flush ruleset

   table inet practica {
     chain input {
       type filter hook input priority 0; policy drop;
       # tus reglas de la parte A
     }
     chain forward {
       type filter hook forward priority 0; policy drop;
       # tus reglas de la parte B
     }
   }
   ```
2. Comprueba la sintaxis sin aplicar: `sudo nft -c -f ~/practica4.nft`
3. Introduce un error a propósito (una palabra mal escrita), vuelve a comprobar y pega el mensaje. Corrígelo.
4. Cárgalo: `sudo nft -f ~/practica4.nft` y repite una prueba de la parte A y otra de la B.
5. Responde: ¿qué ventaja tiene cargar el fichero entero frente a ir añadiendo reglas una a una?

Cargar el fichero completo es una operación atómica: nftables reemplaza todo el conjunto de reglas en una única transacción. Esto evita estados intermedios inconsistentes y elimina el riesgo de quedarte bloqueado fuera de la máquina por SSH si cambias una política a drop antes de haber añadido las reglas que permiten tu acceso.

---

## Parte D · Caza de errores

Un compañero ha escrito este fichero para que `cliente` pueda entrar por SSH a `dmz-vpn` (`22/tcp`), hacer ping y abrir la web de `srv-hmi` (`8080/tcp`). No funciona. Guárdalo como `~/roto.nft` y cárgalo (ajusta los nombres de interfaz):

```nft
#!/usr/sbin/nft -f
flush ruleset

define EXT     = "enp0s8"
define LAN     = "enp0s9"
define CLIENTE = 203.0.113.50
define HMI     = 10.0.20.20

table inet practica {
  chain input {
    type filter hook input priority 0; policy drop;
    ct state established,related accept
    iifname $LAN tcp dport 22 counter accept
    iifname $EXT icmp type echo-request counter accept
  }

  chain forward {
    type filter hook forward priority 0; policy drop;
    ip saddr 203.0.113.0/24 counter drop
    ip saddr $CLIENTE ip daddr $HMI tcp dport 8080 counter accept
  }
}
```

1. Carga el fichero y anota los síntomas desde `cliente`: ping, ssh/nmap al 22 y web al 8080.
2. Usa `sudo nft list ruleset` (con los contadores) y `tcpdump` en `srv-hmi` para localizar cada error. Hay más de uno, y alguno solo se ve después de arreglar el anterior.
3. Corrige uno por uno, probando tras cada cambio.
4. En tu documento, para cada error: síntoma, cómo lo descubriste (qué comando), causa y arreglo.

Al terminar, restaura el estado de la Práctica 2: `sudo nft -f ~/ruleset-p2.nft` y comprueba que la VPN vuelve a funcionar.


---

## Preguntas de reflexión

1. ¿Por qué las reglas que protegen a `srv-hmi` van en `forward` y no en `input`?

Porque el hook input solo evalúa los paquetes cuya dirección IP de destino pertenece al propio cortafuegos (dmz-vpn). El tráfico dirigido a srv-hmi (10.0.20.20) simplemente atraviesa dmz-vpn de una interfaz a otra mediante enrutamiento, por lo que el kernel lo procesa exclusivamente en la cadena forward.

2. ¿Qué significa que "el primer veredicto gana"? Pon un ejemplo de tu práctica.

Significa que nftables lee las reglas de una cadena de arriba abajo de forma secuencial y, en cuanto un paquete coincide con una regla que tiene una acción terminal (accept, drop, reject), ejecuta esa acción inmediatamente y deja de evaluar el resto de reglas. 
Ejemplo: en la parte D como el paquete del cliente coincide con la primera regla, se descarta al instante y nunca llega a evaluarse la segunda.

3. En B.3 el fallo se ve en el servidor y no en el cliente. ¿Qué herramienta usaste para verlo y por qué es importante saber dónde mirar?

Se utilizó tcpdump en srv-hmi. 
Mirar directamente en el servidor destino permite confirmar si los paquetes SYN están atravesando el cortafuegos y acotar el problema al camino de retorno.

4. ¿Qué diferencia hay entre `nmap` mostrando `filtered` y `closed`? ¿Qué información le das a un atacante en cada caso?

filtered: El cortafuegos descartó los paquetes de sondeo en silencio (drop) sin devolver respuesta. Al atacante no le das ninguna pista: no sabe si la IP está activa, si el equipo está encendido o si hay un servicio detrás.

closed: El paquete atravesó el cortafuegos y el equipo destino respondió activamente indicando que no hay ningún servicio escuchando en ese puerto. Al atacante le confirmas que la máquina existe, está encendida y es accesible a través de la red.

5. Si mañana añades un servicio nuevo en `srv-hmi`, ¿qué tendrías que tocar en el cortafuegos? ¿Y si lo olvidas?

Tendría que añadir una regla accept en la cadena forward de dmz-vpn especificando las direcciones IP de origen autorizadas, la IP de destino 10.0.20.20, el protocolo (tcp o udp) y el nuevo puerto de destino. 
Si se olvida hacerlo, la política por defecto (policy drop) de la cadena forward bloqueará silenciosamente cualquier intento de conexión hacia ese servicio, dejándolo inaccesible desde el exterior.

6. ¿Por qué se comprueba un fichero con `nft -c` antes de cargarlo?

Porque la opción -c (check) valida la sintaxis y la coherencia de todo el archivo sin llegar a aplicarlo en el kernel. Si un fichero comienza con flush ruleset y contiene un error tipográfico a mitad del código, al cargarlo directamente nftables borraría las reglas activas y abortaría la ejecución antes de aplicar las reglas de acceso o las políticas, pudiendo dejar la red caída o al administrador bloqueado fuera de la máquina por SSH.

---

## Si algo falla

| Síntoma | Causa probable | Qué comprobar |
| :--- | :--- | :--- |
| Pierdes el SSH a `dmz-vpn` al cambiar la política | Política `drop` sin regla de entrada | Consola de VirtualBox; `nft flush ruleset` o restaurar snapshot |
| `cliente` no llega a `10.0.20.20` aunque la regla es correcta | Ruta o `ip_forward` | `ip route` en `cliente`; `sysctl net.ipv4.ip_forward` en `dmz-vpn` |
| `curl` da timeout pero la regla `accept` existe | Falta `established,related` o una regla anterior lo descarta | `ft -a list ruleset`, contadores y `tcpdump` en `srv-hmi` |
| Error `syntax error` al cargar | Palabra mal escrita, falta `;` o `}` | `nft -c -f fichero` |
| `nft: command not found` o no hay servicio | Paquete no instalado | `sudo apt install nftables` |
| No aparece nada en `journalctl -k` | Log del kernel no disponible en la VM | Comprueba los contadores de la regla |
