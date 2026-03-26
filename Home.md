# 📚 Wiki: Plex Media Server - Railway Template

Bienvenido a la documentación técnica oficial del template de **Plex + File Browser** optimizado para Railway. Esta Wiki está diseñada para proporcionar detalles profundos sobre la arquitectura, seguridad y mantenimiento del despliegue.

## 🗺️ Mapa de la Wiki
Para una navegación rápida, consulta las siguientes secciones:

1.  **[Guía de Despliegue](Deployment-Guide)**: Variables de entorno, red pública y configuración de puertos.
2.  **[Arquitectura de Persistencia](Architecture-Persistence)**: Detalles sobre la estrategia de *Single Volume Persistence* y enlaces simbólicos.
3.  **[Seguridad y Hardening](Security-Hardening)**: Cómo hemos blindado el File Browser y la gestión de secretos.
4.  **[Sincronización de Upstream](Upstream-Sync)**: Manual para mantener tu fork actualizado con el repositorio base de Plex.

---

## 🛠️ Filosofía del Proyecto
Este template no es solo un "one-click deploy". Se ha construido bajo tres pilares de ingeniería:

* **Persistencia Robusta**: Superamos la limitación de volumen único de Railway mediante scripts de inicialización (`cont-init.d`) que gestionan la migración de datos efímeros.
* **Hardening de Aplicaciones**: File Browser está configurado con políticas de contraseñas estrictas y ejecución bajo privilegios reducidos (`s6-setuidgid`).
* **UX Consistente**: Inyección dinámica de CSS para que la interfaz de gestión de archivos coincida con la identidad visual de Plex.

---

## 🚀 Enlaces Rápidos
* **Dashboard de Railway**: [https://railway.app/](https://railway.app/)
* **Token de Plex**: [https://plex.tv/claim](https://plex.tv/claim)
* **Reportar Incidencias**: [Abrir un Issue](../../issues)