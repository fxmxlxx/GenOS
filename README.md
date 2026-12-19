# GenOS

**Un sistema operativo de escritorio que corre dentro del navegador.**

> ⚠️ **Proyecto en desarrollo (beta).** Algunas funciones pueden fallar, cambiar o dejar de funcionar sin aviso.

GenOS está concebido como un entorno de escritorio web autocontenido, distribuido en un único archivo HTML. El objetivo es ofrecer una experiencia de escritorio accesible desde el navegador, sin instalación, servidor propio ni dependencias de ejecución.

## Estado del proyecto

Este repositorio contiene actualmente la estructura de documentación y publicación de GenOS. El archivo fuente ejecutable (`index.html`) y los paquetes descargables se añadirán posteriormente. Por tanto, esta primera publicación todavía no es una compilación funcional del sistema operativo.

## Funciones previstas

- Secuencia de arranque y escritorio con ventanas arrastrables, barra lateral y menú Inicio.
- Sistema de archivos virtual guardado en el navegador.
- Terminal estilo Unix: `ls`, `cd`, `cat`, `mkdir`, `rm`, `cp`, `mv`, `echo`, `install`, `about` y más. Escribe `help`.
- Aplicaciones: Archivos, Notas, Calculadora, Monitor, Ajustes, Cámara y Paint.
- Juegos: Snake, 2048, Buscaminas y Memoria.
- **GenStore**, instalador de aplicaciones, también disponible mediante `install` en la terminal.
- Búsqueda global (`Ctrl + Espacio`), ajustes rápidos y notificaciones.
- Personalización de fondos, tema claro/oscuro, color de acento, tamaño de letra e iconos.

## Estructura del repositorio

```text
GenOS/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   └── PULL_REQUEST_TEMPLATE.md
├── docs/
├── downloads/
├── .gitignore
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Cómo usarlo

Cuando se incorpore el archivo principal:

1. Descarga o clona este repositorio.
2. Abre `index.html` en un navegador moderno.
3. No se requiere instalación ni servidor local para el uso básico.

### Publicar con GitHub Pages

1. Abre **Settings → Pages**.
2. En **Build and deployment**, selecciona **Deploy from a branch**.
3. Selecciona la rama `main` y la carpeta `/ (root)`.
4. Guarda. Cuando exista un `index.html` válido en la raíz, GitHub publicará el sitio en:

   `https://fxmxlxx.github.io/GenOS/`

## Descargas

Los instaladores, paquetes o versiones descargables se publicarán en **GitHub Releases**. La carpeta `downloads/` queda reservada para archivos de distribución que se decida versionar directamente.

## Foro y comunidad

Activa **GitHub Discussions** desde **Settings → General → Features** y crea estas categorías:

- **Ideas** — formato *Open-ended*.
- **Q&A** — preguntas y respuestas.

Usa **Issues** para errores y tareas concretas; usa **Discussions** para ideas y preguntas.

## Datos y privacidad

Según el diseño previsto, los archivos, ajustes y fondos se almacenan localmente en `localStorage` del navegador. Borrar los datos del sitio o usar navegación privada puede eliminarlos. La aplicación no debería enviar contenido personal a servidores.

La aplicación Cámara requiere permiso del navegador. Las fotos deben permanecer en el dispositivo. Esta documentación deberá actualizarse si la implementación cambia.

## Advertencias

- **Beta:** puede contener errores, pérdida de datos y cambios entre versiones.
- **Almacenamiento local:** los datos del navegador no equivalen a una copia de seguridad.
- **Cámara:** requiere permiso explícito del navegador.
- **Google Fonts:** si se cargan tipografías externas, se necesitará conexión. Se podrá retirar esa referencia para usar fuentes del sistema.
- **Sin garantía:** el software se ofrece «tal cual», sin garantía de ningún tipo.
- **Marcas:** GenOS es independiente y no está afiliado, patrocinado ni respaldado por Apple, Microsoft u otras empresas.
- **Fondos:** utiliza únicamente imágenes que tengas derecho a usar.

## Créditos

Creado por **[@_fxmxlxx](https://instagram.com/_fxmxlxx/)** en Instagram.

## Licencia

Distribuido bajo la licencia MIT. Consulta [`LICENSE`](LICENSE). Si utilizas o modificas GenOS, conserva el aviso de copyright y los créditos.
