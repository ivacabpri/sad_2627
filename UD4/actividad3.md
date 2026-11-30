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
