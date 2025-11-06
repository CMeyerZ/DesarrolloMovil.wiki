# Documentación del proyecto (Aplicación Ionic + Angular)

> Documentación técnica del código fuente. Contenido en español y formato Markdown.

## Resumen

Este repositorio contiene una aplicación móvil desarrollada con Ionic y Angular (con Capacitor). La estructura incluye una aplicación Angular estándar con páginas (routes), componentes, estilos SCSS, assets y archivos de entorno.

Asunciones razonables (explicitas):
- Asumo que la aplicación usa Ionic (presencia de `ionic.config.json` y convenciones de carpetas de páginas) y Angular (archivos `angular.json`, `tsconfig.json`).
- No se encontraron servicios dedicados en la estructura mostrada; asumo que la lógica de negocio puede estar implementada dentro de las páginas (`.ts`) o en otros ficheros no listados. Si existen servicios, revisar la carpeta `src/app` completa para ubicarlos.

---

## Tecnologías y archivos clave

- Angular (estructura típica: `src/app`, `main.ts`, `app.component.ts`).
- Ionic (páginas bajo `src/app/pages`, plantillas HTML y SCSS por página).
- Capacitor (archivo `capacitor.config.ts`).
- Tests unitarios: archivos `.spec.ts` (Karma/Jasmine) están presentes.

Archivos de configuración importantes:
- `angular.json` — configuración del proyecto Angular.
- `package.json` — dependencias y scripts.
- `tsconfig.json` y `tsconfig.app.json` — configuración TypeScript.
- `karma.conf.js` y archivos `.spec.ts` — configuración y tests unitarios.
- `capacitor.config.ts` — configuración de Capacitor para despliegue móvil.

---

## Estructura de `src/` (resumen)

- `src/main.ts` — punto de arranque de Angular. Inicializa la aplicación y bootstrap del módulo raíz.
- `src/polyfills.ts`, `src/zone-flags.ts` — polyfills para compatibilidad.
- `src/index.html` — HTML principal.
- `src/global.scss` — estilos globales.
- `src/app/` — código de aplicación principal:
  - `app.component.ts` / `app.component.html` / `app.component.scss` — componente raíz de la app.
  - `app.routes.ts` — definición de rutas (navegación entre páginas).
  - `home/` — página Home (plantilla, estilos y lógica).
  - `pages/` — carpeta con páginas principales:
    - `agregar/` — agregar (formulario para crear registros).
    - `detalle/` — detalle (mostrar información de un registro).
    - `listar/` — listar (mostrar lista de registros).
    - `login/` — login (autenticación de usuario).
    - `register/` — registro de usuario.
- `src/environments/` — archivos `environment.ts` y `environment.prod.ts` para variables de entorno.
- `src/theme/variables.scss` — variables y tema de Ionic/SCSS.
- `src/assets/` — recursos estáticos (íconos, imágenes).

---

## Descripción de componentes/páginas (archivos principales)

A continuación se describe la responsabilidad y el contrato (entradas/salidas) esperadas para cada página y componente principal. Donde no hay código fuente explícito en el árbol proporcionado, se indican supuestos razonables.

### `app.component.ts` / `app.component.html`
- Propósito: componente raíz que contiene la estructura global (menú, router outlet, cabecera común).
- Entradas: configuraciones internas; no suelen tener `@Input()` públicos.
- Salidas: controla navegación y estado global (por ejemplo estado de autenticación) mediante servicios o eventos.
- Casos de uso: inicializar la aplicación, comprobar sesión, suscribir a eventos globales.
- Supuesto: maneja `ion-router-outlet` o `<router-outlet>` para mostrar páginas.

### `app.routes.ts`
- Propósito: definir rutas de la aplicación y protecciones (guards) si existen.
- Contenido esperado: rutas para `/home`, `/listar`, `/agregar`, `/detalle/:id`, `/login`, `/register`.
- Recomendación: abrir este fichero para confirmar rutas y parámetros (por ejemplo, `detalle` con `id`).

### `home/` (home.page.ts, html, scss)
- Propósito: landing o tablero principal de la app.
- Contrato: muestra información general o accesos rápidos a páginas de la app.
- Eventos: navegación hacia páginas de `listar`, `agregar`, etc.

### `pages/listar/listar.page.ts` (Listar)
- Propósito: mostrar una lista de elementos (posiblemente recuperados de almacenamiento local o backend).
- Entradas: normalmente no recibe `@Input()` desde otras páginas; carga datos al inicializar.
- Salidas: emite navegación a `detalle` al seleccionar un ítem; permite acciones como editar o borrar.
- Datos esperados (supuesto): cada item tiene al menos { id: string|number, title: string, description?: string, fecha?: string }.
- Casos borde: lista vacía, fallo al cargar datos, paginación infinita.

### `pages/agregar/agregar.page.ts` (Agregar)
- Propósito: formulario para crear (o editar) un registro.
- Contrato:
  - Entradas: si se reutiliza para editar, podría aceptar parámetros (id) o `@Input()`; si es solo crear, no requiere entrada.
  - Salida: al enviar, guarda el registro y navega a `listar` o `detalle`.
- Validaciones esperadas: campos obligatorios, longitudes y tipos.
- Casos borde: envío con campos vacíos, duplicados, fallo en persistencia.

### `pages/detalle/detalle.page.ts` (Detalle)
- Propósito: mostrar detalle de un elemento seleccionado.
- Contrato:
  - Entrada: parámetro de ruta `id` (o un objeto pasado por navigation extras).
  - Salida: posibilidad de editar o eliminar el elemento.
- Casos borde: id inválido, elemento no encontrado.

### `pages/login/login.page.ts` (Login)
- Propósito: autenticación del usuario.
- Contrato:
  - Entradas: formulario con `email` y `password` (o similar).
  - Salida: token o redirección a `home`/`listar` al autenticarse correctamente.
- Casos borde: credenciales inválidas, problemas de red, validación de campos.

### `pages/register/register.page.ts` (Register)
- Propósito: crear una nueva cuenta de usuario.
- Contrato: formulario con campos necesarios (email, password, confirmPassword, nombre, etc.).
- Casos borde: email ya registrado, validación de contraseña.

---

## Tests

- Los archivos `.spec.ts` están presentes para las páginas y `app.component.spec.ts`. Es probable que usen Karma + Jasmine (configurado por `karma.conf.js`).
- Recomendación: ejecutar los tests de unidad y añadir casos para rutas y servicios.

---

## Entornos y configuración

- `src/environments/environment.ts` — variables para desarrollo (API endpoints, flags).
- `src/environments/environment.prod.ts` — variables para producción.

Nota: confirmar que no se comitean secrets en estos ficheros.

---

## Contratos, inputs/outputs y modelos (sugerencia)

Para clarificar la documentación del código y facilitar mantenimiento, definir modelos TypeScript y contratos mínimos sugeridos:

- Modelo genérico de elemento (Item):

```ts
interface Item {
  id: string | number;
  title: string;
  description?: string;
  createdAt?: string; // ISO date
}
```

- Usuario (para login/register):

```ts
interface User {
  id?: string | number;
  email: string;
  displayName?: string;
}
```

Incluir estos modelos en `src/app/models/` mejora la claridad.

---

## Casos borde y consideraciones

- Lista vacía: mostrar un estado "Sin elementos" (UI amigable).
- Campos inválidos en formularios: bloquear envío y mostrar errores.
- Manejo de errores asíncronos: siempre capturar y notificar errores de red/almacenamiento.
- Seguridad: no almacenar tokens sin cifrado y usar `Storage` seguro según plataforma.
- Navegación: validar parámetros de ruta (p. ej. `detalle/:id`) y lidiar con ids inválidos.

---

## Sugerencias de mejoras (pequeñas, de bajo riesgo)

1. Crear servicios Angular (`src/app/services/`) para abstraer operaciones de datos (CRUD) y autenticación. Esto separa lógica de UI.
2. Añadir modelos (`src/app/models/`) y tipado estricto (TypeScript) para todas las entidades.
3. Centralizar manejo de errores en un `ErrorService` o interceptor HTTP.
4. Añadir pruebas unitarias para servicios y rutas con mocks.
5. Añadir guards para proteger rutas que requieren autenticación.

---

## Mapa rápido de archivos (listado)

(Se indican los archivos que ya listaste en la estructura proporcionada):

- `angular.json`
- `capacitor.config.ts`
- `ionic.config.json`
- `karma.conf.js`
- `package.json`
- `tsconfig.app.json`, `tsconfig.json`, `tsconfig.spec.json`
- `src/`
  - `global.scss`, `index.html`, `main.ts`, `polyfills.ts`, `test.ts`, `zone-flags.ts`
  - `app/`
    - `app.component.html`, `app.component.scss`, `app.component.spec.ts`, `app.component.ts`, `app.routes.ts`
    - `home/` (`home.page.*`)
    - `pages/`
      - `agregar/` (`agregar.page.*`)
      - `detalle/` (`detalle.page.*`)
      - `listar/` (`listar.page.*`)
      - `login/` (`login.page.*`)
      - `register/` (`register.page.*`)
  - `assets/` (iconos)
  - `environments/` (`environment.ts`, `environment.prod.ts`)
  - `theme/` (`variables.scss`)

---

## Apéndice: Supuestos explícitos para el lector

- No he abierto el contenido interno de cada `.ts` para documentar función por función; la documentación se basa en la estructura de archivos proporcionada y en convenciones de Ionic/Angular.
- Si deseas documentación más detallada (por ejemplo, comentar cada método de `listar.page.ts` o mostrar las firmas exactas), puedo abrir los archivos `.ts` y generar documentación por método y por componente (con ejemplos de JSDoc). Indica si quieres que lo haga.

---

## Próximos pasos recomendados

- Si quieres, genero documentación más detallada por componente (JSDoc + resumen de cada función y parámetros) abriendo los archivos `.ts` relevantes.
- También puedo generar un `README.md` más breve con la visión general de la app o convertir esta documentación en comentarios JSDoc dentro de los archivos.

---

*Fin de la documentación generada automáticamente.*
