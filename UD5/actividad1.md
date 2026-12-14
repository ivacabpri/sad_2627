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
   Responde: ¿qué ve el cliente? ¿Qué ves en `tcpdump`? ¿Llega el SYN a `srv-hmi`? ¿Qué hace `srv-hmi` y por qué no llega la respuesta? Pega la captura.
4. Vuelve a insertar la regla al principio de la cadena (`nft insert rule ...`) y comprueba que vuelve a funcionar.

### B.4 DROP frente a REJECT

Añade al final de `forward` una regla de prueba para el puerto 22 de `srv-hmi` y comprueba desde `cliente`. Hazlo tres veces, cambiando la acción (`drop`, `reject`, `reject with tcp reset`). Borra la regla anterior entre prueba y prueba.

```bash
curl -m 5 [http://10.0.20.20:22/](http://10.0.20.20:22/)   # tarda... ¿o no?
nmap -Pn -p 22 10.0.20.20
```

Mide el tiempo con `time`.

| Acción | `curl`: ¿cuánto tarda? ¿qué error? | `nmap`: estado del puerto |
| :--- | :--- | :--- |
| `drop` | | |
| `reject` | | |
| `reject with tcp reset` | | |

Responde: ¿cuál de las tres elegirías hacia Internet? ¿Y hacia los usuarios de la LAN? Razónalo.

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

Pega una línea del registro y explica qué es cada campo (`IN`, `OUT`, `SRC`, `DST`, `PROTO`, `DPT`). Indica qué cuenta el `counter`.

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

## Entregas

1. Tabla de reglas de la Parte A y comprobaciones (A.1–A.3).
2. Listado traducido a tabla y reglas de forward con salida de `nft -a list` (B.1–B.2).
3. Captura de `tcpdump` sin regla de estado y explicación (B.3).
4. Tabla DROP / REJECT rellena y razonamiento (B.4).
5. Línea de registro explicada y contador (B.5).
6. Fichero `practica4.nft`, comprobación con `-c`, error provocado (Parte C).
7. Los errores de `roto.nft` documentados (Parte D).
8. Respuestas a las preguntas de reflexión.

---

## Preguntas de reflexión

1. ¿Por qué las reglas que protegen a `srv-hmi` van en `forward` y no en `input`?
2. ¿Qué significa que "el primer veredicto gana"? Pon un ejemplo de tu práctica.
3. En B.3 el fallo se ve en el servidor y no en el cliente. ¿Qué herramienta usaste para verlo y por qué es importante saber dónde mirar?
4. ¿Qué diferencia hay entre `nmap` mostrando `filtered` y `closed`? ¿Qué información le das a un atacante en cada caso?
5. Si mañana añades un servicio nuevo en `srv-hmi`, ¿qué tendrías que tocar en el cortafuegos? ¿Y si lo olvidas?
6. ¿Por qué se comprueba un fichero con `nft -c` antes de cargarlo?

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
