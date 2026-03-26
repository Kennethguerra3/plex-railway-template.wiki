# 🏗️ Arquitectura de Persistencia: Single Volume Strategy

Uno de los mayores desafíos al desplegar **Plex Media Server** en Railway es la gestión de volúmenes. Esta página detalla la solución de ingeniería implementada para garantizar que tus datos y configuraciones nunca se pierdan.

## 🔴 El Desafío de Railway
Por diseño, Railway permite adjuntar **un solo volumen persistente** por servicio. Plex, por su parte, requiere persistencia en al menos dos rutas críticas:
1.  `/config`: Donde vive la base de datos, metadatos y preferencias del servidor.
2.  `/data`: Donde se almacenan tus archivos multimedia (películas, series).

Si solo montamos un volumen en `/data`, cada vez que el contenedor se reinicie, la configuración en `/config` se borraría (capa efímera).

---

## 🟢 Nuestra Solución: Anidación Inteligente
Hemos implementado un script de inicialización (`10-persistence.sh`) que se ejecuta mediante el sistema **s6-overlay** antes de que Plex inicie.

### ¿Cómo funciona el script?
El flujo lógico del script es el siguiente:
1.  **Detección**: Verifica si existe el directorio `/data/.plex-config` dentro de tu volumen persistente.
2.  **Migración Automática**: Si es la primera ejecución y hay datos en el `/config` efímero, los copia al volumen persistente para no perder la configuración inicial.
3.  **Enlace Simbólico (Symlink)**: Elimina el directorio efímero `/config` y crea un enlace hacia el volumen: 
    `ln -s /data/.plex-config /config`.
4.  **Persistencia de File Browser**: La base de datos de File Browser (`filebrowser.db`) también se almacena en `/config`, beneficiándose de la misma persistencia.

---

## 📁 Estructura del Volumen `/data`
Al usar este template, tu volumen único en Railway tendrá la siguiente estructura jerárquica:

```text
/data/
├── .plex-config/       <-- (Oculto) Toda la BD y Metadatos de Plex
├── Movies/             <-- Tus películas subidas
├── TV Shows/           <-- Tus series subidas
└── filebrowser.db      <-- Configuración del gestor de archivos