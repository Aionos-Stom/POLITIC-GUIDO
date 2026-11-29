# GUIDO

Plataforma de gestión territorial para organizar equipos, registrar simpatizantes y dar seguimiento al trabajo de cada zona.

**Acceso:** https://aionos-stom.github.io/POLITIC-GUIDO/

## Funciones

- Inicio de sesión con usuario o correo y recuperación de contraseña mediante la integración de Supabase.
- Creación interna de usuarios por administradores y coordinadores, con tarjetas, búsqueda, paginación y formulario por pasos en ventana emergente. La cuenta queda vinculada a su creador y recibe una contraseña temporal.
- Administración de perfiles y asignación de equipos, consulta con filtros, exportaciones y auditoría.
- Dashboard con conteos por género, evolución de registros, rankings de provincias y registradores, y filtros por periodo, provincia y género. El registro, la edición, la consulta y el Excel incluyen género; la migración de la base se conserva en las fuentes locales.
- Mapa digital interactivo de la República Dominicana en la bienvenida, con las 31 provincias y el Distrito Nacional, selección y animación. El mapa interno muestra todo el país con las 32 divisiones provinciales y 158 municipios, conteos por territorio, zoom y fichas de desglose. Respeta el alcance autorizado de cada cuenta y conserva los territorios por revisar sin asignarlos al azar.
- Diseño adaptable a móviles, tabletas y pantallas grandes, navegación por teclado y tema oscuro.

El primer administrador se crea manualmente en la base de datos. Las cuentas de demostración locales no sirven para acceder a producción.

## Publicación

Esta rama contiene los archivos estáticos que necesita GitHub Pages: `index.html`, `sw.js`, `manifest.json`, `deployment.json`, `.nojekyll`, los paquetes compactados en `assets/`, la geografía pública, la fuente y los iconos. No requiere instalar dependencias ni compilar en GitHub.

El JavaScript y el CSS se entregan agrupados y compactados, sin mapas de código fuente. El navegador necesita recibir el HTML, el CSS y el JavaScript para ejecutar la web y permite inspeccionarlos.

La base de datos y las funciones de Supabase se despliegan por separado. `deployment.json` declara el modo `api`: el navegador verifica el servicio privado antes de utilizarlo. Publicar esta web no crea ni modifica la base de datos. Las claves privadas y los secretos del servidor no forman parte de estos archivos.

La captura de género requiere la migración `202611280001_voter_gender.sql`, conservada en las fuentes locales. Mientras la columna no esté disponible, la web deshabilita ese campo y permite seguir guardando los demás datos. Los registros anteriores se cuentan como «Sin especificar».

## Trabajo local

Las fuentes editables, las pruebas, el backend, los comandos de administración y la documentación técnica se conservan en Ubuntu dentro de `.local/desarrollo`, excluido de Git. Para preparar una nueva publicación desde este equipo:

```bash
/home/caos/.nvm/versions/node/v24.22.0/bin/node .local/desarrollo/scripts/preparar-publicacion.cjs
```

El comando reutiliza las herramientas locales instaladas y no actualiza dependencias. Solo se debe subir una publicación después de revisarla y autorizarla. Esta copia local debe conservarse: clonar la rama de publicación descarga los archivos de la web, no las fuentes de desarrollo.

## Créditos

Desarrollado por **JyB Technology Solutions SRL**.

Manrope se distribuye bajo SIL Open Font License; se conserva su licencia en `assets/fonts/OFL.txt`. Las atribuciones de la geografía pública están en `assets/NOTICE.txt`.
