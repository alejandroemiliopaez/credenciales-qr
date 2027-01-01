# Credenciales QR — manual de instalación y uso
**Versión 7.1-public — revisión preliminar — 1 de enero de 2027**

## 1. Propósito y arquitectura
Aplicación para gestionar credenciales institucionales y verificar su vigencia en línea. El administrador gestiona usuarios y el padrón; el operador gestiona credenciales e importaciones. El público consulta un QR sin autenticación, con información mínima. No es un sistema de acceso físico ni reemplaza una comprobación de identidad.

| Ruta | Función |
|---|---|
| index.php | Redirección al administrador |
| admin/ | Gestión, importación, exportación, cuentas |
| agente.html | Página de verificación |
| api/agente.php | Consulta de vigencia |
| api/photo.php | Foto autorizada |
| data/ | JSON, cuentas, auditoría y bloqueos privados |
| uploads/fotos/ | Imágenes privadas |
| lib/, tools/ | Lógica y herramientas CLI privadas |

## 2. Instalación nueva
1. Descargar y descomprimir el ZIP de la aplicación. Elegir un subdirectorio propio, p. ej. /agentes/ de un servidor de pruebas. No copiar .git ni archivos de datos reales.
2. Usar Apache 2.4 con HTTPS, PHP 8.2 o superior en una rama mantenida, extensiones JSON, sessions, fileinfo y permisos de escritura solo sobre data/ y uploads/fotos/. Comprobar que el servidor aplica .htaccess (incluidos archivos ocultos). No usar permisos 777. Nginx requiere reglas equivalentes explícitas; no reconoce .htaccess.
3. Configurar QR_SETUP_KEY como variable privada del entorno PHP: generar localmente con `openssl rand -hex 32`. No guardar el valor en Git, HTML ni logs. No habilitar la instalación desde Internet sin control del acceso inicial.
4. Abrir https://example.invalid/agentes/admin/setup.php (reemplazar el dominio ficticio). Ingresar la clave de instalación y crear un administrador sin contraseña predeterminada. Usar una contraseña larga y única. Quitar QR_SETUP_KEY tras crear la cuenta.
5. Ingresar en admin/login.php; generar un código de recuperación en Usuarios y mi cuenta, y guardarlo en un gestor de contraseñas. Crear un operador si hace falta.

## 3. Parámetros del entorno
| Variable | Predeterminado | Uso |
|---|---|---|
| QR_SETUP_KEY | Ausente | Clave de instalación, mínimo 32 caracteres; solo primera instalación |
| QR_ALLOW_LEGACY | Desactivado | 1 permite slugs heredados marcados activos. Riesgo de enumeración; solo migración limitada |
| QR_PUBLIC_IDENTITY | Desactivado | 1 permite mostrar nombre, apellido y foto al portador de un QR válido |
El área, legajo y DNI no se muestran en la consulta pública. La zona horaria heredada es America/Argentina/Mendoza. Ajustarla en lib/common.php y las etiquetas/interfaz de horarios si otra organización lo necesita. Verificar el reloj del servidor.

## 4. Operar credenciales
- Alta: indicar ID numérico de 1–8 dígitos, nombre, apellido, tipo, área, legajo y fechas opcionales. Guardar. Se crea un token aleatorio de 128 bits representado en 32 caracteres hexadecimales.
- Editar: modificar datos o subir foto JPG, PNG o WebP de hasta 5 MB; eliminar si corresponde. El ID y token se conservan. Las fotos no deben servirse por URL directa.
- Buscar por ID, nombre, apellido, tipo o área. Estado VIGENTE, NO_VALIDO o BLOQUEADO según baja, fechas y bloqueo.
- Baja/reactivación: la baja invalida el QR; reactivar conserva el token y retira la fecha de baja. Las fechas y el bloqueo pueden seguir invalidándolo.
- Bloqueo temporal: elegir fecha y hora futuras; al vencer vuelve a verificar si el resto de las condiciones se cumple.
- QR individual: pulsar QR y descargar PNG. Para varios, marcar credenciales vigentes, o Seleccionar visibles, luego Imprimir QR seleccionados / PDF; elegir papel o Guardar como PDF en el navegador. Probar el QR impreso con otro dispositivo. Mantener los documentos en almacenamiento restringido.
- Regenerar: invalida el identificador anterior. Solo realizarlo por pérdida, compromiso o renovación autorizada. No hacerlo para actualizar el software.

## 5. Importación y exportación
Importar Qubigo: cargar un CSV con fila de encabezados Código, Nro. Legajo, Apellido y Nombre; separadores coma, punto y coma o tabulador. Ejemplo ficticio:
```csv
Código;Nro. Legajo;Apellido y Nombre;Rol;Estado
101;101;Ejemplo, Persona;Operador;Activo
```
Revisar vista previa, identificadores únicos y separación de nombres, confirmar importación. El código interno identifica una fila; los existentes conservan tokens. Las bajas y estados pueden modificar la vigencia; respaldar antes. Límite 5000 filas por petición, vista previa hasta 400. DNI solo para asociar fotos anteriores: no publicarlo. Exportar CSV para gestión sin token; respaldo JSON completo solo para administrador, contiene información sensible. Guardarlo cifrado sin subirlo a Git.

## 6. API pública
GET `api/agente.php?id=TOKEN_DE_PRUEBA` con un token válido generado en la instalación de prueba. 200: vigente; 400: formato inválido; 403: bloqueo temporal; 404: no vigente/desconocido; 503: error temporal; 405: método no permitido. El JSON tiene ok, estado, agente (tipo y campos de identidad según configuración), verificado_en. La foto se solicita vía api/photo.php con el token válido si QR_PUBLIC_IDENTITY=1; la gestión interna puede consultar por agent_id solo con sesión autorizada. No registrar tokens ni exponer IDs internos o rutas de archivos. No interpretar 503 como una credencial válida.

## 7. Cuentas, respaldo y recuperación
Administradores gestionan roles, cuentas, bloqueo y recuperación; operadores gestionan padrón. Cinco intentos fallidos en una cuenta activan bloqueo de ingreso de 15 minutos; complementar con rate limiting del servidor. Código de recuperación de un solo uso. Con acceso SSH autorizado, `php tools/reset_admin.php` genera código para un administrador existente. No borrar cuentas ni el padrón para recuperar acceso. Copiar periódicamente aplicación, data/ y uploads/fotos/ a almacenamiento privado y cifrado, con prueba de restauración. Auditar accesos y cambios en data/audit.log; restringir y rotar logs. El JSON exportado no es un respaldo completo.

## 8. Migración de una instalación existente
No reemplazar producción sin ensayo. Copiar aplicación y datos privados a un entorno aislado, respaldar y comparar versión. Conservar agentes.json, admin.json, usuarios.json, fotos, IDs y tokens. Combinar archivos de código y .htaccess sin borrar carpetas. No regenerar tokens; probar URLs anteriores. Los slugs heredados quedan inactivos por defecto; planificar migración autorizada antes de deshabilitarlos en un sistema existente. Evaluar compatibilidad de las fechas de baja con los datos antiguos. Restaurar código y datos desde el respaldo si falla.

## 9. Verificación previa a producción
- Ejecutar `find . -name '*.php' -print0 | xargs -0 -n1 php -l`; comprobar configuración Apache con apachectl configtest.
- Con navegador HTTP sin sesión, verificar que data/agentes.json, data/usuarios.json, uploads/fotos/archivo-de-prueba.png, lib/common.php y tools/reset_admin.php respondan 403/404, no 200. Probar también backups, logs y directorios. Verificar cookies Secure, HttpOnly, SameSite y HTTPS.
- Primera instalación sin clave: bloqueada; con clave correcta: crea una cuenta; segundo setup: rechazado. Login, CSRF, roles, recuperación y límites del servidor.
- Con datos ficticios: alta, edición, búsqueda, importación conservando tokens, baja, reactivación, bloqueo y vencimiento, fecha inválida, fotocontrol, exportación CSV/JSON, PNG y PDF. Escanear todos los QR de prueba y verificar que el anterior falla después de regenerar.
- Confirmar que el modo público solo expone tipo/estado; habilitar identidad únicamente con autorización. Validar reversión del cambio.
- El código se revisó estáticamente y se probó la matriz QR con Node. Falta ejecutar PHP/Apache, escaneo físico y pruebas integrales antes de producción. No sustituye auditoría independiente. La interfaz sigue en español; los manuales se ofrecen en tres idiomas.
