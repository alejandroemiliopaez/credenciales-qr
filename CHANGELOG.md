# Cambios — v7.1-public · 2027-01-01

Base: archivo histórico backend v7, recuperado sin datos operativos. La revisión pública no sustituye el entorno productivo.
- Configuración inicial protegida mediante QR_SETUP_KEY; HTTPS administrativo obligatorio; no hay claves por defecto.
- Bloqueo de acceso HTTP directo a datos, fotos, código auxiliar y herramientas CLI; imágenes por controlador con autorización.
- Identificadores legibles heredados desactivados por defecto; consulta pública minimizada y chequeo común de vigencia, bajas, bloqueos y fechas inválidas.
- Validación de rangos de fecha y bloqueo de escrituras concurrentes en el padrón; nombres aleatorios de nuevas fotografías.
- Exportación CSV sin tokens, con mitigación de fórmulas de hoja de cálculo; JSON reservado al administrador.
- QR local sin CDN (motor QRCode for JavaScript con avisos de terceros), PNG individual y selección de QR vigentes para imprimir/guardar PDF con el navegador.
- Manuales completos ES/EN/FR, reglas de exclusión de datos operativos y lista de verificación previa a producción.
- Pendiente: pruebas funcionales PHP y Apache, regresión de importación, escaneo de impresión, rendimiento, revisión independiente de seguridad e integración con versión vigente en producción.
