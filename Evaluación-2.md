# Documentación del código

Resumen breve
- Aplicación Ionic/Angular para gestión básica de libros (añadir, listar, ver/editar detalle, eliminar).
- Persistencia local mediante `localStorage`. Uso de Capacitor Camera para capturar imágenes.
- Estructura pensada para navegación por páginas (lazy-loaded).

Estructura principal (carpeta `src`)
- global.scss — estilos globales.
- index.html — plantilla raíz.
- main.ts — bootstrap de Angular.
- polyfills.ts, test.ts, zone-flags.ts — utilidades de build/tests.
- app/ — código de la aplicación (componentes, rutas, páginas).
- assets/ — imágenes y recursos.
- environments/ — configuración de entornos.
- theme/ — variables de estilo.

app/ — resúmen de archivos clave
- app.component.ts
  - Contenedor raíz de la aplicación.
  - Registra iconos Ionicons usados por la UI.
  - Escucha eventos de navegación para cerrar el menú lateral automáticamente.
  - Métodos principales:
    - `logout()` — cierra menú, limpia `localStorage` y navega a `/login`.
    - `closeMenu()` — intenta cerrar el `ion-menu` de varias formas (API de MenuController y acceso DOM).
- app.component.html / .scss
  - Plantilla y estilos del shell (menu lateral, header, router-outlet).
- app.routes.ts
  - Definición de rutas (lazy-loaded) hacia las páginas: `/login`, `/register`, `/listar`, `/agregar`, `/detalle`, `/home`.

Páginas (src/app/pages y src/app/home)
- Home (home.page.*)
  - Página de bienvenida / tablero; acceso rápido a funcionalidades.
- Listar (listar.page.*)
  - Mantiene el array de libros (`Book[]`).
  - Carga/guarda desde `localStorage`.
  - Funciones de búsqueda, ver detalle y eliminar.
  - Define la interfaz `Book` (id, title, author, description, rating, color, isbn, image, category, pages, status, startDate, endDate).
- Agregar (agregar.page.*)
  - Formulario para crear nuevo libro.
  - Validaciones: título y autor obligatorios; ISBN normalizado a 13 dígitos.
  - `addBook()` — construye el objeto `Book`, guarda en `localStorage` y redirige a `/listar`.
  - `tomarFoto()` — integración con Capacitor Camera (resultType: DataUrl) para guardar imagen.
- Detalle (detalle.page.*)
  - Muestra y permite editar un libro seleccionado.
  - `saveChanges()` — valida y actualiza `localStorage`.
  - `deleteBook()` / `confirmDelete()` — eliminar con confirmación.
  - Funcionalidad para cambiar foto mediante Camera.
- Login (login.page.*)
  - Formulario de inicio de sesión con validaciones básicas; navegación a la lista al autenticarse.
- Register (register.page.*)
  - Formulario de registro (nombre, email, contraseña) con validaciones mínimas.
- Profile (profile.page.*)
  - Mostrar/editar datos del usuario y cambiar contraseña localmente.

Modelo de datos
- Interfaz `Book` (definida en listar.page.ts)
  - Campos principales: `id`, `title`, `author`, `description`, `rating`, `color`, `isbn?`, `image?`, `category?`, `pages?`, `status?`, `startDate?`, `endDate?`.

Persistencia y servicios
- Persistencia simple con `localStorage` bajo la clave `'books'`.
- No hay backend: toda la lógica está en el cliente.
- Uso de Capacitor Camera en páginas que gestionan imágenes (Agregar, Detalle).

Assets y estilos
- `src/assets/images/biblioteca.avif` — imagen usada en algunas pantallas.
- `src/theme/variables.scss` y `src/global.scss` — variables y estilos globales.

Tests
- Archivos `.spec.ts` presentes para componentes y páginas principales (app, home, pages/*).

Notas de diseño y convenciones
- Iconos Ionicons añadidos mediante `addIcons(...)` en componentes que los requieren para asegurar disponibilidad.
- Validaciones de ISBN: se normaliza y valida que contenga exactamente 13 dígitos.
- Manejo defensivo de errores: muchos `try/catch` alrededor de operaciones DOM, `localStorage` y Camera.

Dónde documentar en la wiki
- Página principal: resumen del proyecto y estructura (este README).
- Páginas por separado: documentar `Listar`, `Agregar`, `Detalle`, `Login`, `Register`, `Profile` con ejemplos de payloads `Book` y descripción de métodos públicos.
- Documentar `app.component.ts` en detalle: flujo de logout, cierre de menú y registro de iconos.

Si desea, puedo generar archivos MD separados por página (por ejemplo `docs/listar.md`, `docs/agregar.md`, etc.) con la documentación ampliada y fragmentos relevantes del código.