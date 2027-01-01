# Seguridad / Security / Sécurité

No incluir data/, fotos, archivos CSV o JSON reales, respaldo de hosting, usuarios, claves de recuperación, tokens QR activos ni logs en Git. Solo los archivos .htaccess de protección de las carpetas de datos y fotos se distribuyen. Los tokens QR son enlaces de portador y deben tratarse como sensibles. No compartirlos en informes de errores.

La instalación debe quedar aislada hasta que se verifique HTTPS, protección HTTP de los datos, fotos y herramientas, sesiones, autorización de cada rol y controles del servidor. Configurar limitación de solicitudes y logs con redacción del parámetro id (incluidos registros de proxy y CDN), permisos mínimos y copias cifradas. No aceptar datos reales hasta superar los controles de los manuales. No publicar documentos de identidad; la opción de nombre/foto requiere autorización y análisis de privacidad. No habilitar identificadores heredados salvo migración supervisada.

Si descubrís una vulnerabilidad, comunicarla al responsable del repositorio por un canal privado, con versión y pasos usando datos sintéticos. No abrir un issue público que incluya datos personales, secretos o detalles operativos de una instalación.
