# Credenciales QR | v7.1-public (revisión preliminar)

**Self-hosted QR Credential Management — public preview**

A PHP web application for employee credential administration and online QR validity verification. Includes CSV import, PNG generation, selected-credential printing/PDF, temporary blocks, role-based accounts and privacy-conscious verification. **Preliminary release:** test with synthetic data; PHP/Apache integration and security review remain pending.

**[Download application ZIP](https://github.com/alejandroemiliopaez/credenciales-qr/releases/download/v7.1-public/Credenciales-QR-v7.1-public.zip)** · [Release notes](https://github.com/alejandroemiliopaez/credenciales-qr/releases/tag/v7.1-public) · [English](MANUAL.en.md) · [Español](MANUAL.es.md) · [Français](MANUEL.fr.md)

Report issues using fictional records only. Do not publish employee data, QR tokens, pictures or operational credentials.

Sistema web en PHP para administrar credenciales y verificar su vigencia mediante QR con identificadores aleatorios. Revisión de la distribución histórica v7 recuperada; **no es una copia certificada de la instalación productiva**. El código y los manuales no contienen un padrón real, fotografías, contraseñas ni tokens de credenciales reales.

## Manuales / Manuals / Manuels
- [Español — instalación, operación, API y seguridad](MANUAL.es.md)
- [English — installation, operation, API and security](MANUAL.en.md)
- [Français — installation, utilisation, API et sécurité](MANUEL.fr.md)

## Funciones
- Altas, edición, baja, reactivación, vigencia y bloqueo temporal.
- Importación de CSV de RR. HH. (formato Qúbigo); conserva identificadores QR.
- Búsqueda, selección e impresión de QR vigentes o guardado como PDF; PNG individual. El generador de QR se incluye localmente.
- Verificación pública por token aleatorio, datos mínimos por defecto; nombre/foto solo si se habilita.
- Administración de usuarios, operadores, recuperación de contraseña, auditoría local; exportación CSV sin tokens y respaldo JSON restringido al administrador.

## Descarga e instalación
Descargar el archivo **Credenciales-QR-v7.1-public.zip**, si está disponible en la raíz del repositorio. Contiene la aplicación con la estructura de carpetas y archivos ocultos necesarios. Leer un manual antes de instalar: PHP 8.2+ mantenido, Apache 2.4 con reglas activas, HTTPS y clave privada de instalación. No desplegar el repositorio Git, solo la aplicación; conservar datos y fotos del entorno anterior en un respaldo privado.

## Estado de validación
Se revisó el código recuperado, se comprobó localmente el JavaScript y la generación de una matriz QR. Las pruebas PHP/Apache, lectura del QR con un dispositivo real y compatibilidad con el entorno productivo **quedan pendientes**. Utilizar un entorno de ensayo aislado con datos ficticios. No constituye una auditoría de seguridad certificada. No se cambió el sitio de producción.

Ver [CHANGELOG](CHANGELOG.md) y [seguridad](SECURITY.md). Las atribuciones de la biblioteca QR están en THIRD-PARTY-LICENSES.txt. Publicar el repositorio no otorga por sí mismo una licencia de reutilización del código propio; la titularidad y licencia del proyecto deben ser definidas por sus responsables.
