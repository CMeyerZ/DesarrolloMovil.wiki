# 📚 Mi Biblioteca - Documentación del Proyecto

## Tabla de Contenidos

1. [Introducción](#introducción)
2. [Características Principales](#características-principales)
3. [Tecnologías Utilizadas](#tecnologías-utilizadas)
4. [Arquitectura del Proyecto](#arquitectura-del-proyecto)
5. [Instalación y Configuración](#instalación-y-configuración)
6. [Componentes](#componentes)
7. [Servicios](#servicios)
8. [Modelos de Datos](#modelos-de-datos)
9. [Rutas](#rutas)
10. [Funcionalidades Principales](#funcionalidades-principales)
11. [Almacenamiento de Datos](#almacenamiento-de-datos)
12. [Guía de Uso](#guía-de-uso)

---

## Introducción

**Mi Biblioteca** es una aplicación móvil desarrollada con **Ionic 7** y **Angular 17** (utilizando Standalone Components) para la gestión personal de bibliotecas. Permite a los usuarios registrarse, autenticarse, agregar libros con fotografías, listar su colección, ver detalles de cada libro y gestionar su perfil de usuario.

### Objetivo del Proyecto

Proporcionar una herramienta intuitiva y moderna para que los usuarios puedan:
- Catalogar sus libros físicos y digitales
- Realizar seguimiento de su progreso de lectura
- Capturar fotografías de portadas
- Sincronizar su biblioteca en la nube
- Obtener estadísticas de lectura

---

## Características Principales

✅ **Autenticación de Usuarios**
- Registro de nuevos usuarios
- Inicio de sesión seguro con Firebase
- Gestión de contraseñas con hash SHA-256 y salt

✅ **Gestión de Libros (CRUD completo)**
- Crear: Agregar nuevos libros con datos completos
- Leer: Listar y visualizar todos los libros
- Actualizar: Editar información de libros existentes
- Eliminar: Borrar libros de la colección

✅ **Captura de Imágenes**
- Tomar fotografías con la cámara del dispositivo
- Seleccionar imágenes desde la galería
- Almacenamiento persistente de imágenes

✅ **Almacenamiento Híbrido**
- Sincronización con Firebase Firestore
- Persistencia local con localStorage
- Almacenamiento de imágenes con Capacitor Preferences

✅ **Perfil de Usuario**
- Visualización de información personal
- Cambio de contraseña
- Estadísticas de lectura

✅ **Interfaz Moderna**
- Diseño responsive
- Componentes Ionic standalone
- Temas personalizables

---

## Tecnologías Utilizadas

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| **Ionic** | 7.x | Framework para aplicaciones móviles híbridas |
| **Angular** | 17.x | Framework frontend con arquitectura standalone |
| **TypeScript** | 5.x | Lenguaje de programación tipado |
| **Firebase** | 10.x | Backend as a Service (BaaS) |
| **Firebase Realtime Database** | - | Base de datos NoSQL en tiempo real |
| **Capacitor** | 5.x | Puente para acceder a APIs nativas del dispositivo |
| **Capacitor Camera** | - | Plugin para cámara y galería |
| **Capacitor Preferences** | - | Plugin para almacenamiento local clave-valor |
| **SCSS** | - | Preprocesador CSS para estilos |
| **Ionicons** | - | Biblioteca de iconos |

---

## Arquitectura del Proyecto

### Estructura de Directorios

```
src/
├── app/
│   ├── app.component.ts              # Componente raíz de la aplicación
│   ├── app.component.html            # Template del componente raíz
│   ├── app.component.scss            # Estilos del componente raíz
│   ├── app.routes.ts                 # Configuración de rutas
│   │
│   ├── home/                         # Página de inicio
│   │   ├── home.page.ts              # Lógica de la página home
│   │   ├── home.page.html            # Template HTML
│   │   ├── home.page.scss            # Estilos SCSS
│   │   └── home.page.spec.ts         # Tests unitarios
│   │
│   ├── pages/                        # Páginas de la aplicación
│   │   ├── agregar/                  # Módulo para agregar libros
│   │   │   ├── agregar.page.ts       # Lógica de agregar
│   │   │   ├── agregar.page.html     # Formulario de libro
│   │   │   ├── agregar.page.scss     # Estilos
│   │   │   └── agregar.page.spec.ts  # Tests
│   │   │
│   │   ├── detalle/                  # Módulo de detalle de libro
│   │   │   ├── detalle.page.ts       # Lógica de detalle/edición
│   │   │   ├── detalle.page.html     # Vista de detalle
│   │   │   ├── detalle.page.scss     # Estilos
│   │   │   └── detalle.page.spec.ts  # Tests
│   │   │
│   │   ├── listar/                   # Módulo de lista de libros
│   │   │   ├── listar.page.ts        # Lógica de listado
│   │   │   ├── listar.page.html      # Vista de lista
│   │   │   ├── listar.page.scss      # Estilos
│   │   │   └── listar.page.spec.ts   # Tests
│   │   │
│   │   ├── login/                    # Módulo de inicio de sesión
│   │   │   ├── login.page.ts         # Lógica de autenticación
│   │   │   ├── login.page.html       # Formulario de login
│   │   │   ├── login.page.scss       # Estilos
│   │   │   └── login.page.spec.ts    # Tests
│   │   │
│   │   ├── profile/                  # Módulo de perfil de usuario
│   │   │   ├── profile.page.ts       # Lógica de perfil
│   │   │   ├── profile.page.html     # Vista de perfil
│   │   │   ├── profile.page.scss     # Estilos
│   │   │   └── profile.page.spec.ts  # Tests
│   │   │
│   │   └── register/                 # Módulo de registro
│   │       ├── register.page.ts      # Lógica de registro
│   │       ├── register.page.html    # Formulario de registro
│   │       ├── register.page.scss    # Estilos
│   │       └── register.page.spec.ts # Tests
│   │
│   └── services/                     # Servicios de la aplicación
│       └── firebase.service.ts       # Servicio de Firebase
│
├── assets/                           # Recursos estáticos
│   ├── icon/                         # Iconos de la aplicación
│   └── images/                       # Imágenes
│       └── biblioteca.avif           # Imagen de fondo
│
├── environments/                     # Configuración de entornos
│   ├── environment.ts                # Configuración desarrollo
│   └── environment.prod.ts           # Configuración producción
│
├── theme/                            # Estilos globales
│   └── variables.scss                # Variables CSS/SCSS
│
├── global.scss                       # Estilos globales de la app
├── index.html                        # HTML principal
├── main.ts                           # Punto de entrada de la aplicación
├── polyfills.ts                      # Polyfills para compatibilidad
├── test.ts                           # Configuración de tests
└── zone-flags.ts                     # Configuración de Zone.js
```

### Patrón de Arquitectura

La aplicación sigue el patrón **Component-Service** de Angular:

- **Componentes**: Manejan la interfaz de usuario y la interacción
- **Servicios**: Gestionan la lógica de negocio y comunicación con Firebase
- **Modelos**: Interfaces TypeScript que definen la estructura de datos
- **Rutas**: Sistema de navegación entre páginas

---

## Instalación y Configuración

### Requisitos Previos

- **Node.js** >= 16.x
- **npm** >= 8.x
- **Ionic CLI** >= 7.x
- **Android Studio** (para desarrollo Android)
- **Xcode** (para desarrollo iOS, solo macOS)

### Pasos de Instalación

1. **Clonar el repositorio**
   ```bash
   git clone <url-del-repositorio>
   cd evaluacion1
   ```

2. **Instalar dependencias**
   ```bash
   npm install
   ```

3. **Configurar Firebase**
   
   Editar [`src/environments/environment.ts`](src/environments/environment.ts):
   ```typescript
   export const environment = {
     production: false,
     firebaseConfig: {
       apiKey: "TU_API_KEY",
       authDomain: "TU_AUTH_DOMAIN",
       databaseURL: "TU_DATABASE_URL",
       projectId: "TU_PROJECT_ID",
       storageBucket: "TU_STORAGE_BUCKET",
       messagingSenderId: "TU_MESSAGING_SENDER_ID",
       appId: "TU_APP_ID"
     }
   };
   ```

4. **Ejecutar en el navegador**
   ```bash
   ionic serve
   ```

5. **Ejecutar en Android**
   ```bash
   ionic capacitor build android
   ionic capacitor run android
   ```

6. **Ejecutar en iOS** (solo macOS)
   ```bash
   ionic capacitor build ios
   ionic capacitor run ios
   ```

---

## Componentes

### 1. App Component

**Ubicación**: [`src/app/app.component.ts`](src/app/app.component.ts)

Componente raíz de la aplicación que inicializa la estructura base de Ionic.

```typescript
@Component({
  selector: 'app-root',
  templateUrl: 'app.component.html',
  styleUrls: ['app.component.scss'],
  standalone: true,
  imports: [IonApp, IonRouterOutlet],
})
export class AppComponent {
  constructor() {}
}
```

**Responsabilidades**:
- Inicializa la aplicación
- Proporciona el contenedor para las rutas
- Define la estructura base de Ionic

---

### 2. Home Page

**Ubicación**: [`src/app/home/home.page.ts`](src/app/home/home.page.ts)

Página de bienvenida de la aplicación.

**Características**:
- Punto de entrada inicial
- Enlaces a login y registro
- Información sobre la aplicación

---

### 3. Login Page

**Ubicación**: [`src/app/pages/login/login.page.ts`](src/app/pages/login/login.page.ts)

Maneja la autenticación de usuarios existentes.

#### Propiedades

| Propiedad | Tipo | Descripción |
|-----------|------|-------------|
| `credentials` | `{ email: string, password: string }` | Credenciales del usuario |
| `emailError` | `string \| null` | Error de validación del email |
| `passwordError` | `string \| null` | Error de validación de contraseña |

#### Métodos Principales

##### `onSubmit(form: NgForm): Promise<void>`

Valida y procesa el formulario de inicio de sesión.

**Validaciones**:
- Email obligatorio y formato válido
- Contraseña obligatoria (mínimo 6 caracteres)

**Proceso**:
1. Valida el formulario
2. Verifica credenciales con Firebase
3. Guarda sesión en localStorage
4. Navega a la página de lista de libros

**Ejemplo de uso**:
```typescript
await this.onSubmit(loginForm);
// Usuario autenticado y redirigido a /listar
```

---

### 4. Register Page

**Ubicación**: [`src/app/pages/register/register.page.ts`](src/app/pages/register/register.page.ts)

Permite el registro de nuevos usuarios.

#### Propiedades

| Propiedad | Tipo | Descripción |
|-----------|------|-------------|
| `formData` | `{ name, email, password, confirm }` | Datos del formulario |
| `errors` | `{ name?, email?, password?, confirm? }` | Errores de validación |

#### Métodos Principales

##### `onSubmit(ev: Event): Promise<void>`

Valida y registra un nuevo usuario.

**Validaciones**:
- Nombre obligatorio
- Email válido y obligatorio
- Contraseña mínimo 6 caracteres
- Confirmación de contraseña coincidente

**Proceso**:
1. Valida todos los campos
2. Registra usuario en Firebase con hash de contraseña
3. Guarda sesión en localStorage
4. Navega a la página de lista

---

### 5. Agregar Page

**Ubicación**: [`src/app/pages/agregar/agregar.page.ts`](src/app/pages/agregar/agregar.page.ts)

Componente para agregar nuevos libros a la biblioteca.

#### Propiedades

| Propiedad | Tipo | Descripción |
|-----------|------|-------------|
| `book` | `Partial<Book>` | Datos del libro a agregar |
| `imagenCapturada` | `string \| undefined` | Imagen en formato DataUrl |

#### Métodos Principales

##### `tomarFoto(): Promise<void>`

Captura una fotografía usando la cámara o galería.

**Características**:
- Solicita permisos de cámara y galería
- Permite elegir entre cámara o galería
- Almacena imagen en formato DataUrl
- Calidad de imagen al 90%

**Configuración de cámara**:
```typescript
{
  quality: 90,
  allowEditing: false,
  resultType: CameraResultType.DataUrl,
  source: CameraSource.Prompt,
  promptLabelHeader: 'Selecciona una opción',
  promptLabelPhoto: 'Desde galería',
  promptLabelPicture: 'Tomar foto'
}
```

##### `addBook(): Promise<void>`

Agrega un nuevo libro a la biblioteca.

**Validaciones**:
- Título y autor obligatorios
- ISBN debe tener exactamente 13 dígitos
- Fechas de lectura según el estado

**Proceso**:
1. Valida los datos del formulario
2. Crea objeto Book con ID único (timestamp)
3. Guarda imagen en Capacitor Preferences
4. Sincroniza con Firebase mediante `FirebaseService.saveUserBook()`
5. Almacena localmente en localStorage
6. Navega a la lista de libros

##### `sanitizeEmailKey(email: string): string`

Sanitiza el email para usarlo como clave de almacenamiento.

**Implementación**:
```typescript
private sanitizeEmailKey(email: string): string {
  return String(email).trim().replace(/[.#$\[\]\/\s]/g, '_');
}
```

---

### 6. Listar Page

**Ubicación**: [`src/app/pages/listar/listar.page.ts`](src/app/pages/listar/listar.page.ts)

Muestra la lista completa de libros del usuario.

#### Propiedades

| Propiedad | Tipo | Descripción |
|-----------|------|-------------|
| `books` | `Book[]` | Array de libros del usuario |
| `searchTerm` | `string` | Término de búsqueda |

#### Métodos Principales

##### `loadBooks(): Promise<void>`

Carga los libros desde Firebase y localStorage.

**Proceso**:
1. Determina el usuario actual
2. Intenta cargar desde Firebase
3. Mezcla imágenes locales
4. Carga imágenes desde Preferences
5. Fallback a localStorage si falla Firebase

##### `loadImagesFromPreferences(): Promise<void>`

Carga las imágenes almacenadas en Capacitor Preferences.

##### `sanitizeEmailKey(email: string): string`

Sanitiza el email para crear claves de almacenamiento únicas por usuario.

#### Funcionalidades

- **Listado de libros**: Muestra todos los libros del usuario
- **Búsqueda**: Permite filtrar libros
- **Navegación**: Click en libro para ver detalles
- **Sincronización**: Carga desde Firebase y localStorage

---

### 7. Detalle Page

**Ubicación**: [`src/app/pages/detalle/detalle.page.ts`](src/app/pages/detalle/detalle.page.ts)

Muestra y permite editar los detalles de un libro específico.

#### Propiedades

| Propiedad | Tipo | Descripción |
|-----------|------|-------------|
| `book` | `Book \| null` | Libro actual |
| `booksKey` | `string` | Clave de localStorage |

#### Métodos Principales

##### `ngOnInit(): Promise<void>`

Carga el libro desde localStorage basándose en el ID de la ruta.

##### `saveChanges(): Promise<void>`

Guarda las modificaciones del libro.

**Validaciones**:
- Título y autor obligatorios
- ISBN de 13 dígitos
- Fechas según estado de lectura

**Proceso**:
1. Valida los datos
2. Actualiza en localStorage
3. Sincroniza con Firebase
4. Muestra confirmación

##### `deleteBook(): Promise<void>`

Elimina el libro de la colección.

**Proceso**:
1. Muestra alerta de confirmación
2. Elimina de localStorage
3. Elimina de Firebase
4. Elimina imagen de Preferences
5. Navega a la lista

##### `getInitials(title: string): string`

Obtiene las iniciales del título para el avatar.

---

### 8. Profile Page

**Ubicación**: [`src/app/pages/profile/profile.page.ts`](src/app/pages/profile/profile.page.ts)

Gestiona el perfil del usuario y el cambio de contraseña.

#### Propiedades

| Propiedad | Tipo | Descripción |
|-----------|------|-------------|
| `userName` | `string` | Nombre del usuario |
| `userEmail` | `string \| null` | Email del usuario |
| `editing` | `boolean` | Estado de edición de contraseña |
| `currentPassword` | `string` | Contraseña actual |
| `newPassword` | `string` | Nueva contraseña |
| `confirmPassword` | `string` | Confirmación de contraseña |

#### Métodos Principales

##### `changePassword(): Promise<void>`

Cambia la contraseña del usuario.

**Validaciones**:
- Contraseña actual obligatoria
- Nueva contraseña mínimo 6 caracteres
- Confirmación debe coincidir

**Proceso**:
1. Valida las contraseñas
2. Verifica contraseña actual con Firebase
3. Actualiza contraseña en Firebase
4. Muestra confirmación

##### `logout(): Promise<void>`

Cierra la sesión del usuario.

**Proceso**:
1. Muestra alerta de confirmación
2. Limpia localStorage
3. Navega a login

---

## Servicios

### Firebase Service

**Ubicación**: [`src/app/services/firebase.service.ts`](src/app/services/firebase.service.ts)

Servicio central que gestiona todas las operaciones con Firebase Realtime Database.

#### Configuración

```typescript
@Injectable({
  providedIn: 'root'
})
export class FirebaseService {
  private db: any;

  constructor() {
    if (!getApps().length) {
      initializeApp(environment.firebaseConfig);
    }
    this.db = getDatabase();
  }
}
```

#### Métodos de Seguridad

##### `generateSalt(bytes: number = 16): string`

Genera un salt aleatorio para hash de contraseñas.

**Retorna**: String en base64

##### `sha256Hex(text: string): Promise<string>`

Calcula el hash SHA-256 de un texto.

**Parámetros**:
- `text`: Texto a hashear

**Retorna**: Hash en formato hexadecimal

##### `hashPassword(password: string, salt: string): Promise<string>`

Genera hash de contraseña con salt.

**Parámetros**:
- `password`: Contraseña en texto plano
- `salt`: Salt aleatorio

**Retorna**: Hash SHA-256

#### Métodos de Usuarios

##### `saveUser(user: { name, email, password }): Promise<void>`

Registra un nuevo usuario en Firebase.

**Proceso**:
1. Genera salt aleatorio
2. Crea hash de contraseña
3. Guarda en `/users` con push

**Estructura en Firebase**:
```json
{
  "users": {
    "uid-generado": {
      "name": "Juan Pérez",
      "email": "juan@example.com",
      "passwordHash": "hash...",
      "passwordSalt": "salt..."
    }
  }
}
```

##### `validateUser(email: string, password: string): Promise<{name, email} | null>`

Valida credenciales de usuario.

**Retorna**: Objeto de usuario si las credenciales son correctas, `null` si no

**Compatibilidad**: Soporta usuarios antiguos con contraseñas en texto plano

##### `updatePasswordByEmail(email: string, newPassword: string): Promise<boolean>`

Actualiza la contraseña de un usuario.

**Retorna**: `true` si se actualizó correctamente, `false` si el usuario no existe

#### Métodos de Libros

##### `saveUserBook(email: string, book: Book): Promise<void>`

Guarda un libro para un usuario específico.

**Estructura en Firebase**:
```json
{
  "userBooks": {
    "email_sanitizado": {
      "ISBN": {
        "id": 1234567890,
        "title": "El Quijote",
        "author": "Cervantes",
        ...
      }
    }
  }
}
```

##### `getUserBooks(email: string): Promise<Book[]>`

Obtiene todos los libros de un usuario.

**Retorna**: Array de libros

##### `deleteUserBook(email: string, isbn: string): Promise<void>`

Elimina un libro específico de un usuario.

**Parámetros**:
- `email`: Email del usuario
- `isbn`: ISBN del libro (13 dígitos)

---

## Modelos de Datos

### Interfaz Book

**Ubicación**: Definida en múltiples componentes

```typescript
interface Book {
  id: number;                                    // ID único (timestamp)
  title: string;                                 // Título del libro
  author: string;                                // Autor principal
  description?: string;                          // Sinopsis o descripción
  rating?: number;                               // Calificación (0-5)
  image?: string | null;                         // URL de imagen (DataUrl)
  isbn?: string;                                 // ISBN-13 (13 dígitos)
  category?: string;                             // Género o categoría
  pages?: number;                                // Número de páginas
  status?: 'por leer' | 'leyendo' | 'leído';    // Estado de lectura
  startDate?: string | null;                     // Fecha inicio lectura
  endDate?: string | null;                       // Fecha finalización
  color?: string;                                // Color de gradiente
}
```

#### Campos Detallados

| Campo | Tipo | Obligatorio | Descripción | Validación |
|-------|------|-------------|-------------|------------|
| `id` | `number` | ✅ | Identificador único | Generado con `Date.now()` |
| `title` | `string` | ✅ | Título del libro | No vacío |
| `author` | `string` | ✅ | Autor del libro | No vacío |
| `description` | `string` | ❌ | Descripción o sinopsis | - |
| `rating` | `number` | ❌ | Calificación (0-5 estrellas) | 0-5 |
| `image` | `string \| null` | ❌ | Imagen en DataUrl | DataUrl válida |
| `isbn` | `string` | ✅ | Código ISBN-13 | Exactamente 13 dígitos |
| `category` | `string` | ❌ | Género literario | - |
| `pages` | `number` | ❌ | Número de páginas | >= 0 |
| `status` | `'por leer' \| 'leyendo' \| 'leído'` | ❌ | Estado de lectura | Valores predefinidos |
| `startDate` | `string \| null` | ❌ | Inicio de lectura | Formato fecha |
| `endDate` | `string \| null` | ❌ | Fin de lectura | Formato fecha |
| `color` | `string` | ❌ | Color de gradiente CSS | CSS gradient |

#### Reglas de Negocio

- Si `status` es `'por leer'`: `startDate` y `endDate` deben ser `null`
- Si `status` es `'leyendo'`: `startDate` puede tener valor, `endDate` debe ser `null`
- Si `status` es `'leído'`: ambas fechas pueden tener valor
- El `ISBN` debe ser único por usuario
- El `rating` se redondea al entero más cercano

---

## Rutas

**Ubicación**: [`src/app/app.routes.ts`](src/app/app.routes.ts)

Configuración del sistema de navegación de la aplicación.

```typescript
export const routes: Routes = [
  {
    path: 'home',
    loadComponent: () => import('./home/home.page').then((m) => m.HomePage),
  },
  {
    path: '',
    redirectTo: 'login',
    pathMatch: 'full',
  },
  {
    path: 'login',
    loadComponent: () => import('./pages/login/login.page').then(m => m.LoginPage)
  },
  {
    path: 'register',
    loadComponent: () => import('./pages/register/register.page').then(m => m.RegisterPage)
  },
  {
    path: 'listar',
    loadComponent: () => import('./pages/listar/listar.page').then(m => m.ListarPage)
  },
  {
    path: 'agregar',
    loadComponent: () => import('./pages/agregar/agregar.page').then(m => m.AgregarPage)
  },
  {
    path: 'detalle',
    loadComponent: () => import('./pages/detalle/detalle.page').then(m => m.DetallePage)
  },
  {
    path: 'detalle/:id',
    loadComponent: () => import('./pages/detalle/detalle.page').then(m => m.DetallePage)
  },
  {
    path: 'profile',
    loadComponent: () => import('./pages/profile/profile.page').then(m => m.ProfilePage)
  },
];
```

### Descripción de Rutas

| Ruta | Componente | Descripción | Requiere Autenticación |
|------|------------|-------------|------------------------|
| `/` | - | Redirecciona a `/login` | ❌ |
| `/home` | HomePage | Página de bienvenida | ❌ |
| `/login` | LoginPage | Inicio de sesión | ❌ |
| `/register` | RegisterPage | Registro de usuarios | ❌ |
| `/listar` | ListarPage | Lista de libros | ✅ |
| `/agregar` | AgregarPage | Agregar nuevo libro | ✅ |
| `/detalle` | DetallePage | Detalle sin ID | ✅ |
| `/detalle/:id` | DetallePage | Detalle de libro específico | ✅ |
| `/profile` | ProfilePage | Perfil de usuario | ✅ |

### Navegación Programática

**Ejemplos**:

```typescript
// Navegar a la lista de libros
this.router.navigateByUrl('/listar');

// Navegar al detalle de un libro
this.router.navigate(['/detalle', bookId]);

// Navegar al perfil
this.router.navigateByUrl('/profile');

// Volver a login
this.router.navigateByUrl('/login');
```

---

## Funcionalidades Principales

### 1. Autenticación de Usuarios

#### Registro

**Flujo**:
1. Usuario completa formulario en `/register`
2. Sistema valida datos (nombre, email, contraseña)
3. Firebase genera salt y hash de contraseña
4. Se guarda usuario en `/users`
5. Se crea sesión local en localStorage
6. Redirección a `/listar`

**Seguridad**:
- Contraseñas hasheadas con SHA-256
- Salt único por usuario
- Validación de formato de email
- Contraseña mínimo 6 caracteres

#### Inicio de Sesión

**Flujo**:
1. Usuario ingresa credenciales en `/login`
2. Sistema valida formato
3. Firebase verifica hash de contraseña
4. Se crea sesión en localStorage: `currentUser`
5. Redirección a `/listar`

**Datos de Sesión**:
```json
{
  "name": "Juan Pérez",
  "email": "juan@example.com"
}
```

#### Cierre de Sesión

**Flujo**:
1. Usuario hace click en "Cerrar Sesión" en `/profile`
2. Alerta de confirmación
3. Limpieza de localStorage
4. Redirección a `/login`

---

### 2. Gestión de Libros

#### Agregar Libro

**Flujo**:
1. Usuario navega a `/agregar`
2. Completa formulario con datos del libro
3. (Opcional) Captura foto de portada
4. Sistema valida:
   - Título y autor obligatorios
   - ISBN de 13 dígitos
   - Fechas según estado
5. Genera ID único (timestamp)
6. Guarda imagen en Capacitor Preferences
7. Sincroniza con Firebase: `/userBooks/{email}/{isbn}`
8. Guarda en localStorage: `books_{email}`
9. Redirección a `/listar`

**Validaciones**:
```typescript
// ISBN exactamente 13 dígitos
const isbnDigits = isbn.replace(/[^0-9]/g, '');
if (!/^\d{13}$/.test(isbnDigits)) {
  // Error
}

// Fechas según estado
if (status === 'por leer') {
  startDate = null;
  endDate = null;
} else if (status === 'leyendo') {
  endDate = null;
}
```

#### Listar Libros

**Flujo**:
1. Usuario navega a `/listar`
2. Sistema determina usuario actual
3. Intenta cargar desde Firebase
4. Mezcla imágenes locales
5. Carga imágenes desde Preferences
6. Fallback a localStorage si falla
7. Muestra lista de libros

**Prioridad de carga**:
1. Firebase (datos maestros)
2. Preferences (imágenes)
3. localStorage (caché local)

#### Ver Detalle

**Flujo**:
1. Usuario hace click en libro
2. Navegación a `/detalle/:id`
3. Sistema carga libro por ID desde localStorage
4. Carga imagen desde Preferences
5. Muestra todos los datos
6. Permite edición

#### Editar Libro

**Flujo**:
1. Usuario modifica campos en `/detalle/:id`
2. Click en "Guardar Cambios"
3. Sistema valida datos
4. Actualiza en localStorage
5. Sincroniza con Firebase
6. Muestra confirmación

#### Eliminar Libro

**Flujo**:
1. Usuario hace click en "Eliminar" en `/detalle/:id`
2. Alerta de confirmación
3. Elimina de localStorage
4. Elimina de Firebase
5. Elimina imagen de Preferences
6. Redirección a `/listar`

---

### 3. Captura de Imágenes

#### Configuración de Cámara

**Plugin**: Capacitor Camera

**Opciones**:
```typescript
{
  quality: 90,                          // Calidad 90%
  allowEditing: false,                  // Sin edición
  resultType: CameraResultType.DataUrl, // Formato DataUrl
  source: CameraSource.Prompt,          // Prompt de selección
  promptLabelHeader: 'Selecciona una opción',
  promptLabelPhoto: 'Desde galería',
  promptLabelPicture: 'Tomar foto'
}
```

#### Flujo de Captura

1. Usuario hace click en "Tomar Foto"
2. Sistema solicita permisos:
   - `camera`: Para tomar fotos
   - `photos`: Para acceder a galería
3. Usuario elige fuente (cámara o galería)
4. Captura/selecciona imagen
5. Sistema convierte a DataUrl
6. Almacena en `imagenCapturada`
7. Muestra preview en formulario

#### Almacenamiento de Imágenes

**Capacitor Preferences**:
```typescript
await Preferences.set({
  key: `book_image_${bookId}`,
  value: dataUrl
});
```

**Carga de Imágenes**:
```typescript
const imageData = await Preferences.get({
  key: `book_image_${bookId}`
});
if (imageData.value) {
  book.image = imageData.value;
}
```

---

### 4. Sincronización de Datos

#### Estrategia Híbrida

La aplicación utiliza una estrategia de almacenamiento híbrido:

**Firebase Realtime Database**:
- Datos maestros de usuarios
- Biblioteca de libros por usuario
- Sincronización en tiempo real

**localStorage**:
- Caché de libros para acceso rápido
- Datos de sesión del usuario
- Respaldo offline

**Capacitor Preferences**:
- Imágenes de portadas de libros
- Datos persistentes nativos

#### Flujo de Sincronización

**Al Agregar Libro**:
```
1. Guardar en Firebase     → /userBooks/{email}/{isbn}
2. Guardar en localStorage  → books_{email}
3. Guardar imagen          → Preferences: book_image_{id}
```

**Al Cargar Libros**:
```
1. Intentar Firebase       → getUserBooks(email)
2. Si falla, usar localStorage
3. Cargar imágenes         → Preferences para cada libro
```

**Al Editar Libro**:
```
1. Actualizar localStorage → Inmediato
2. Actualizar Firebase     → Sincronización
3. Actualizar imagen       → Si cambió
```

**Al Eliminar Libro**:
```
1. Eliminar de localStorage
2. Eliminar de Firebase
3. Eliminar imagen de Preferences
```

---

## Almacenamiento de Datos

### Firebase Realtime Database

#### Estructura de Datos

```json
{
  "users": {
    "usuario-id-1": {
      "name": "Juan Pérez",
      "email": "juan@example.com",
      "passwordHash": "hash-sha256...",
      "passwordSalt": "salt-aleatorio..."
    },
    "usuario-id-2": { ... }
  },
  "userBooks": {
    "juan_example_com": {
      "9781234567890": {
        "id": 1702567890123,
        "title": "El Quijote",
        "author": "Miguel de Cervantes",
        "description": "Novela clásica española",
        "rating": 5,
        "isbn": "9781234567890",
        "category": "Clásicos",
        "pages": 863,
        "status": "leído",
        "startDate": "2024-01-15",
        "endDate": "2024-02-20"
      },
      "9780987654321": { ... }
    },
    "maria_test_com": { ... }
  }
}
```

#### Reglas de Seguridad (Recomendadas)

```json
{
  "rules": {
    "users": {
      ".read": false,
      ".write": true
    },
    "userBooks": {
      "$userEmail": {
        ".read": "auth != null",
        ".write": "auth != null"
      }
    }
  }
}
```

### localStorage

#### Estructura de Claves

| Clave | Contenido | Tipo |
|-------|-----------|------|
| `currentUser` | Datos de sesión del usuario | `{name, email}` |
| `books_{email}` | Lista de libros del usuario | `Book[]` |
| `books` | Lista global (legacy) | `Book[]` |

**Ejemplo**:
```javascript
// Sesión actual
localStorage.getItem('currentUser')
// → {"name":"Juan","email":"juan@example.com"}

// Libros del usuario
localStorage.getItem('books_juan_example_com')
// → [{"id":123,"title":"..."}]
```

### Capacitor Preferences

#### Almacenamiento de Imágenes

```typescript
// Guardar imagen
await Preferences.set({
  key: `book_image_${bookId}`,
  value: dataUrlString
});

// Leer imagen
const result = await Preferences.get({
  key: `book_image_${bookId}`
});
const imageDataUrl = result.value;

// Eliminar imagen
await Preferences.remove({
  key: `book_image_${bookId}`
});
```

---

## Guía de Uso

### Flujo Completo del Usuario

#### 1. Primer Uso - Registro

1. Abrir aplicación → Redirección a `/login`
2. Click en "Registrarse"
3. Completar formulario:
   - Nombre completo
   - Email
   - Contraseña (mín. 6 caracteres)
   - Confirmar contraseña
4. Click en "Registrar"
5. ✅ Cuenta creada → Redirección a `/listar`

#### 2. Agregar Primer Libro

1. En `/listar`, click en botón "Agregar Libro"
2. Completar datos obligatorios:
   - ✅ Título
   - ✅ Autor
   - ✅ ISBN (13 dígitos)
3. Completar datos opcionales:
   - Descripción
   - Calificación (estrellas)
   - Categoría
   - Número de páginas
   - Estado de lectura
4. (Opcional) Click en "Tomar Foto":
   - Elegir cámara o galería
   - Capturar/seleccionar imagen
5. Click en "Agregar Libro"
6. ✅ Libro guardado → Redirección a `/listar`

#### 3. Ver y Editar Libro

1. En `/listar`, click en un libro
2. Ver todos los detalles
3. Editar cualquier campo
4. Click en "Guardar Cambios"
5. ✅ Cambios guardados

#### 4. Eliminar Libro

1. En `/detalle/:id`, click en "Eliminar Libro"
2. Confirmar en alerta
3. ✅ Libro eliminado → Redirección a `/listar`

#### 5. Cambiar Contraseña

1. Navegar a `/profile`
2. Click en "Cambiar Contraseña"
3. Completar:
   - Contraseña actual
   - Nueva contraseña
   - Confirmar nueva contraseña
4. Click en "Actualizar Contraseña"
5. ✅ Contraseña actualizada

#### 6. Cerrar Sesión

1. En `/profile`, click en "Cerrar Sesión"
2. Confirmar en alerta
3. ✅ Sesión cerrada → Redirección a `/login`

---

## Mejores Prácticas Implementadas

### Seguridad

✅ **Hash de contraseñas** con SHA-256 y salt único
✅ **Validación de entrada** en todos los formularios
✅ **Sanitización de claves** para localStorage
✅ **Manejo de errores** con try-catch
✅ **Permisos de cámara** solicitados dinámicamente

### Rendimiento

✅ **Lazy loading** de componentes con `loadComponent`
✅ **Standalone components** para reducir bundle size
✅ **Caché local** con localStorage
✅ **Imágenes optimizadas** con calidad del 90%

### Experiencia de Usuario

✅ **Feedback visual** con toasts y alertas
✅ **Validación en tiempo real** en formularios
✅ **Loading states** durante operaciones asíncronas
✅ **Navegación intuitiva** con back buttons

### Mantenibilidad

✅ **Código TypeScript** fuertemente tipado
✅ **Interfaces** para modelos de datos
✅ **Servicios reutilizables** (FirebaseService)
✅ **Separación de responsabilidades** (Component-Service)
✅ **Comentarios** en código complejo

---

## Solución de Problemas

### Error: Firebase no inicializado

**Síntoma**: Error "Database no inicializada"

**Solución**:
1. Verificar configuración en `environment.ts`
2. Verificar conexión a internet
3. Verificar proyecto Firebase activo

### Error: No se guardan las imágenes

**Síntoma**: Las imágenes no persisten entre sesiones

**Solución**:
1. Verificar permisos de cámara y storage
2. Limpiar caché de Capacitor Preferences
3. Verificar espacio disponible en dispositivo

### Error: Libros duplicados

**Síntoma**: Se muestran libros duplicados en la lista

**Solución**:
1. Verificar unicidad de ISBN
2. Limpiar localStorage: `localStorage.clear()`
3. Re-sincronizar desde Firebase

### Error: No carga la lista de libros

**Síntoma**: Pantalla vacía en `/listar`

**Solución**:
1. Verificar que el usuario esté autenticado
2. Revisar console.log para errores
3. Verificar conexión a Firebase
4. Limpiar caché y recargar

---

## Próximas Mejoras

### Funcionalidades Planificadas

- [ ] **Búsqueda avanzada** con filtros múltiples
- [ ] **Estadísticas** de lectura (gráficas)
- [ ] **Exportación** de biblioteca a PDF/CSV
- [ ] **Compartir** libros con otros usuarios
- [ ] **Escaneo de código de barras** para ISBN
- [ ] **Integración con APIs** de libros (Google Books, Open Library)
- [ ] **Modo offline** completo
- [ ] **Sincronización** automática en background
- [ ] **Notificaciones** de recordatorio de lectura
- [ ] **Temas** claro/oscuro personalizables

### Mejoras Técnicas

- [ ] **Unit tests** con Jasmine/Karma
- [ ] **E2E tests** con Cypress
- [ ] **CI/CD** con GitHub Actions
- [ ] **Optimización de imágenes** (compresión automática)
- [ ] **PWA** para uso web
- [ ] **Guards** de autenticación en rutas
- [ ] **Interceptors** para manejo de errores HTTP
- [ ] **State management** con NgRx o Signals

---

## Licencia

Este proyecto es de código abierto y está disponible bajo la licencia MIT.

---

