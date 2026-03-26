# 🛡️ Seguridad y Hardening (Blindaje)

Este template ha sido diseñado bajo el principio de **Seguridad por Defecto**. No solo buscamos funcionalidad, sino proteger la integridad de tus datos y la privacidad de tu servidor en un entorno de nube como Railway.

## 1. Gestión de Secretos y Credenciales
El sistema implementa una jerarquía de prioridades para evitar la exposición de contraseñas en texto plano:

* **Docker Secrets (Recomendado)**: Puedes usar la variable `FB_ADMIN_PASSWORD_FILE` para apuntar a un archivo de secreto, siendo el método más seguro.
* **Variables de Entorno**: Como alternativa, se puede usar `FB_ADMIN_PASSWORD` para definir la clave desde el panel de Railway.
* **Fallback Seguro**: Si no se define ninguna, el sistema revierte a una clave por defecto e informa del riesgo en los logs.

## 2. Blindaje de File Browser
El gestor de archivos ha sido configurado con políticas restrictivas para prevenir accesos no autorizados:

* **Política de Contraseñas**: Se fuerza una longitud mínima de 6 caracteres para evitar claves triviales.
* **Desactivación de Registros**: El registro de nuevos usuarios (`signup`) está estrictamente deshabilitado para evitar que extraños creen cuentas en tu servidor.
* **Autenticación JSON**: Se utiliza un método de autenticación basado en JSON para asegurar la comunicación local del binario.

## 3. Principio de Mínimo Privilegio (PoLP)
A diferencia de otros contenedores que corren como `root`, este template aísla los procesos:

* **Usuario no-root**: Tanto Plex como File Browser se ejecutan bajo el usuario `plex`, limitando el daño potencial en caso de una vulnerabilidad de día cero.
* **Control de Propiedad**: Scripts automáticos verifican y corrigen los permisos de los volúmenes (`/config` y `/data`) en cada arranque para asegurar que solo el usuario autorizado tenga acceso.
* **Aislamiento de s6-overlay**: Utilizamos `s6-setuidgid` para realizar el cambio de privilegios de forma segura al iniciar los servicios.

## 4. Seguridad de Red
* **TCP Proxy de Railway**: Recomendamos el uso de TCP Proxies para el puerto `9090` del File Browser, lo que añade una capa de abstracción sobre la dirección IP real del contenedor.
* **Pre-procesamiento de Cabeceras**: El servidor está preparado para identificar redes permitidas mediante la variable `ALLOWED_NETWORKS`.

---

## 🛠️ Auditoría de Seguridad
Puedes verificar estas implementaciones revisando los siguientes archivos del repositorio:
* [`root/etc/services.d/filebrowser/run`](../../blob/master/root/etc/services.d/filebrowser/run)
* [`root/etc/services.d/plex/run`](../../blob/master/root/etc/services.d/plex/run)