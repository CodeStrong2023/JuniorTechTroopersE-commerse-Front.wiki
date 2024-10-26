### Descripción General

Este proyecto es una aplicación web desarrollada en Angular, orientada a la visualización y reserva de hospedajes. Utiliza varias tecnologías y servicios externos como Firebase Hosting para el despliegue, Firebase Storage para el manejo de imágenes y una API externa para obtener datos de localidades y provincias de Argentina.

---

### Tecnologías Usadas

- **Angular**: Framework principal para el desarrollo frontend.
- **HTML, CSS y TypeScript**: Para la estructura, estilos y lógica de la aplicación.
- **Bootstrap**: Para los estilos y el diseño responsivo.
- **AOS (Animate on Scroll)**: Para animaciones en scroll.
- **Firebase Hosting y Firebase Storage**: Para el almacenamiento de imágenes y el despliegue de la aplicación.

---

### Estructura del Proyecto

El proyecto se organiza en tres directorios principales: `core`, `feature` y `shared`. Cada uno de estos módulos tiene una responsabilidad específica dentro de la aplicación.

#### Core

El módulo `core` contiene los componentes y servicios esenciales para el funcionamiento de la aplicación, como autenticación, navegación y footer.

#### Feature

El directorio `feature` contiene las funcionalidades específicas de la aplicación, como el home, el detalle de los hospedajes y los formularios de contacto.

#### Shared

El directorio `shared` se utiliza para componentes y servicios reutilizables en toda la aplicación. Aquí puedes encontrar servicios genéricos y utilidades compartidas entre otros módulos.

---

### Módulos Principales

#### Core Module

- **Ubicación**: `app/core-module`
- **Descripción**: Contiene componentes y servicios esenciales para la aplicación.
- **Componentes**:
  - **auth**: Gestión de autenticación.
  - **button-home**: Botón de navegación al inicio.
  - **filtro**: Filtro de búsqueda de hospedajes.
  - **footer**: Pie de página de la aplicación.
  - **header**: Encabezado y navbar.
- **Archivos clave**:
  - `core.module.ts`: Configuración del módulo.
  - `core-routing.module.ts`: Define rutas y guardias específicos para el core.

#### Feature Module

- **Ubicación**: `feature/home`
- **Descripción**: Contiene la lógica de las diferentes páginas o secciones de la aplicación.
- **Componentes**:
  - **about**: Información sobre la aplicación.
  - **banner**: Banner principal de la página de inicio.
  - **contacto**: Formulario de contacto.
  - **destinos**: Muestra los destinos populares.
  - **hospedajes-tendencia**: Hospedajes en tendencia.
  - **inicio**: Página de inicio.
  - **servicios**: Servicios ofrecidos en la plataforma.
  - **tendencias**: Hospedajes destacados.
  - **trooper-stay**: Componentes relacionados con estancias de troopers.
- **Archivos clave**:
  - `home.module.ts`: Configuración del módulo.
  - `home-routing.module.ts`: Rutas específicas para la funcionalidad `home`.

#### Hospedaje Module

- **Ubicación**: `feature/hospedaje-module`
- **Descripción**: Contiene componentes relacionados con el detalle y administración de hospedajes.
- **Componentes**:
  - **carrito**: Carrito de reservas.
  - **detalle-hospedaje**: Vista de detalle de cada hospedaje.
  - **hospedaje-provincias**: Vista para seleccionar hospedajes por provincia.
  - **nuevo-hospedaje**: Formulario para agregar un nuevo hospedaje.
- **Archivos clave**:
  - `hospedaje.module.ts`: Configuración del módulo.
  - `hospedaje-routing.module.ts`: Rutas específicas para la funcionalidad `hospedaje`.

#### Usuario Module
- **Ubicación**: `feature/usuario-module`
- **Descripción**: El módulo usuario-module se encarga de la gestión de todas las funcionalidades relacionadas con los usuarios. Incluye componentes y rutas específicos para el perfil de usuario y cualquier otra funcionalidad asociada.
- **Componentes**:
  - **perfil-usuario**: Es el componente encargado de mostrar los datos del usuario (información de contacto, reservas, alojamientos cargados, foto de perfil).
  
- **Archivos clave**:
  - `usuario-routing.module.ts`: Define las rutas específicas para el módulo de usuario.
  - `usuario.module.ts`: Módulo principal de usuario, donde se importan los componentes y servicios relevantes.

---

### Rutas y Guardias

La aplicación utiliza rutas protegidas con **Guards** para asegurar que solo los usuarios autenticados puedan acceder a ciertas secciones.

- **AuthGuard**: Protección de rutas para `perfil` y `hospedajes`. Se asegura de que el usuario esté autenticado antes de permitirle el acceso.
- **Lazy Loading**: Los módulos se cargan de forma diferida para optimizar el rendimiento de la aplicación.

**Ejemplo de rutas protegidas y lazy loading:**

```typescript
const routes: Routes = [
  //Ruta por defecto para cargar el modulo de home
  {
    path: '',
    loadChildren: () => import('./feature/home/home.module').then(m => m.HomeModule)  // Carga diferida de HomeModule
  },
  //Ruta temporal para cargar el modulo de hospedaje
  {
    path: 'hospedaje',
    loadChildren: () => import('./feature/hospedaje-module/hospedaje.module').then(m => m.HospedajeModule),
    canLoad: [authGuard]  // Protege la carga del módulo
  },
  
  //Ruta temporal para cargar el perfil del usuario
  {
    path: 'perfil-usuario',
    loadChildren: () => import('./feature/usuario-module/usuario.module').then(m => m.UsuarioModule),
    canLoad: [authGuard]  // Protege la carga del módulo
  },


```
---

### Configuración de Firebase

El proyecto está configurado con Firebase para el almacenamiento de imágenes y el despliegue de la aplicación.

- **Archivo de configuración**: `src/environments/environment.ts`
- **Firebase Storage**: Utilizado para guardar las imágenes subidas por los usuarios.
- **Firebase Hosting**: Usado para el despliegue de la aplicación.

**Ejemplo de configuración de `environment.ts`:**

```typescript
export const environment = {
  production: true,
  firebaseConfig: {
    apiKey: "API_KEY",
    authDomain: "your-app.firebaseapp.com",
    projectId: "your-app-id",
    storageBucket: "your-app.appspot.com",
    messagingSenderId: "SENDER_ID",
    appId: "APP_ID"
  }
};


