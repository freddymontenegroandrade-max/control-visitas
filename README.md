# Control de Visitas

App web para el control de accesos de una privada residencial. Funciona en el navegador de Android y iPhone y se puede instalar en la pantalla de inicio.

**Dirección de la app:** https://freddymontenegroandrade-max.github.io/control-visitas/

## Qué hace
- **Admin** (con PIN): crea las llaves de la privada, registra cada casa y hasta qué mes tiene pagado, emite la credencial de cada propietario y la lista de pagos para la caseta.
- **Propietario:** activa su credencial y genera pases QR para sus visitas. Si no está al corriente, no puede generar pases.
- **Vigilancia:** escanea el QR, valida la firma, la vigencia, el horario y si ya se usó. Muestra la alerta de **residente moroso**.
- **Registro:** guarda entradas, salidas y rechazos, y los descarga en un archivo TXT para Excel (Power Query). El query viene dentro de la app.

## Seguridad
- Firmas digitales ECDSA P-256: solo el teléfono de la administración puede emitir credenciales y listas de pagos.
- Ningún dato sale del teléfono: no hay servidor. El registro oficial es el del teléfono de la caseta.
- Este repositorio solo contiene el programa, sin claves ni datos.

## Archivos
- `index.html`: la app completa (incluye las librerías qrcode-generator 1.4.4 y jsQR 1.4.0, licencia MIT/Apache-2.0).
- `manifest.json`, `sw.js`, íconos: para instalarla y que funcione sin internet.
