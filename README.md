# TeachLog · Portafolio de maestría

Trabajo de Yeferson Alexander Quinayás Joaquí en la Maestría en Ingeniería Telemática de la Universidad del Cauca: arquitectura y desarrollo de un sistema de adquisición de datos para estudiar el esfuerzo docente.

Página estática en español para enlazar desde la hoja de vida. Incluye el proyecto, desarrollo backend/móvil/web, arquitectura, investigación, pasantía y estado del trabajo. La evaluación empírica está pendiente según la documentación consultada.

## Vista local

Desde la raíz de este proyecto:

```sh
python3 -m http.server 8000 --bind 127.0.0.1 --directory pageExposicion
```

Abrir `http://127.0.0.1:8000`. Detener con `Ctrl+C`. También se puede abrir `index.html` directamente. No requiere instalación, compilación, JavaScript ni servicios externos.

Si esta carpeta ya es la raíz de un repositorio independiente, ejecutar el comando sin `--directory pageExposicion`.

## Publicar en un repositorio independiente

1. Crear un repositorio público en GitHub destinado al portafolio.
2. Copiar los cinco archivos de esta carpeta, incluido `.nojekyll`, a la raíz de ese repositorio y subirlos a `main`.
3. En **Settings → Pages → Build and deployment**, seleccionar **Deploy from a branch**, rama `main`, carpeta `/(root)` y guardar.
4. Abrir la URL de publicación que muestra GitHub, comprobar la página y utilizar esa URL en la hoja de vida.

GitHub Pages permite publicar desde la raíz o desde `/docs` de una rama. `pageExposicion/` se entrega preparada para copiar a un repositorio dedicado; no se selecciona directamente como carpeta de publicación por rama. Véase la [documentación oficial de GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

La entrega es local; no se ha creado un repositorio remoto ni publicado el sitio. Publicar únicamente esta carpeta, no el repositorio contenedor, que incluye material de investigación y archivos de participantes.

## Archivos y edición

- `index.html`: contenido, esquema de arquitectura y enlaces públicos de contacto.
- `styles.css`: estilos para escritorio, móvil, teclado e impresión.
- `.nojekyll`: permite servir el sitio estático sin procesamiento Jekyll.
- `desiciones.md`: decisiones, fuentes y validaciones de esta entrega.
- `README.md`: presentación y procedimiento de publicación.

Editar el contenido y la fecha de actualización en `index.html`. El bloque `#estado` separa desarrollo documentado, recolección en curso y evaluación pendiente. Los enlaces de GitHub apuntan al perfil del autor; no se presenta una URL de repositorio o sitio todavía inexistente. Mantener rutas relativas para que los recursos funcionen bajo el subdirectorio de GitHub Pages.

El contenido profesional se basa en documentación local. No se incluyen bases de datos, entrevistas, firmas, credenciales, documentos privados ni métricas de eficacia no demostradas.
