# Prácticas Profesionales IV

Repositorio académico de **Ruddy Julian Quispe Ramos**, estudiante de
Ingeniería de Sistemas de la Universidad Privada San Francisco de Asís
(USFA).

Aquí se encuentran proyectos y ejercicios de desarrollo web realizados
como parte de la formación práctica. Actualmente, el repositorio incluye
un catálogo de eventos desarrollado con HTML y CSS, y una aplicación
para gestionar eventos construida con Vue y conectada a una API REST en
Laravel.

## Proyectos

### Catálogo de eventos

Sitio web sencillo que presenta un catálogo de actividades y permite
consultar la información de un evento.

**Páginas principales:**

-   `index.html`: página de inicio con el catálogo y una tarjeta
    destacada para la Feria de tecnología.
-   `evento.html`: página de detalle con descripción, fecha, lugar,
    horario y un formulario de contacto de demostración.

**Tecnologías:**

-   **HTML5:** estructura semántica y contenido.
-   **CSS3:** estilos, distribución y diseño adaptable.
-   **Google Fonts:** tipografías DM Sans y Manrope.

El formulario es únicamente demostrativo: no envía información a un
servidor.

### EventosUSFA - Aplicación web

Aplicación de una sola página (SPA) desarrollada con **Vue 3 y Vite**.
Permite consultar, registrar y editar eventos mediante una API REST.

**Funcionalidades implementadas:**

-   Consulta y visualización de eventos.
-   Registro de nuevos eventos.
-   Edición de eventos existentes.
-   Validación de datos mediante la API.
-   Presentación de errores de validación HTTP `422`.
-   Estados de carga, error y lista vacía.
-   Mensajes de confirmación después de las operaciones.

**Tecnologías:**

  Tecnología     Uso
  -------------- -------------------------------------
  Vue 3          Interfaz de usuario y componentes
  Vite           Entorno de desarrollo y compilación
  JavaScript     Lógica de la aplicación
  HTML5 y CSS3   Estructura y presentación
  Fetch API      Comunicación con el servidor
  Laravel 13     Desarrollo de la API REST
  SQLite         Base de datos utilizada por la API

La API se encuentra en un repositorio independiente:

[EventosUSFA-API](https://github.com/Drapsito/EventosUSFA-API)

La API ofrece operaciones para consultar, registrar, actualizar y
eliminar eventos mediante los métodos HTTP `GET`, `POST`, `PUT`, `PATCH`
y `DELETE`.

## Estructura del repositorio

``` text
Practicas-profesionales-IV/
├── css/
│   └── estilos.css
├── index.html
├── evento.html
├── README.md
└── spa/
    ├── public/
    ├── src/
    │   ├── assets/
    │   ├── components/
    │   │   ├── EventCard.vue
    │   │   └── EventForm.vue
    │   ├── services/
    │   │   └── eventsApi.js
    │   ├── App.vue
    │   ├── main.js
    │   └── style.css
    ├── index.html
    ├── package.json
    └── vite.config.js
```

## Cómo ejecutar los proyectos

### Catálogo de eventos

No requiere instalación ni servidor:

1.  Clonar o descargar este repositorio.
2.  Abrir la carpeta del proyecto.
3.  Abrir `index.html` en un navegador.
4.  Usar los enlaces de la página para consultar el detalle del evento.

Se necesita conexión a internet para cargar las tipografías de Google
Fonts.

### EventosUSFA

Se necesita tener instalado **Node.js y npm**. También es necesario
ejecutar la API Laravel para utilizar las funciones que consultan o
modifican eventos.

1.  Entrar a la carpeta de la aplicación:

    ``` bash
    cd spa
    ```

2.  Instalar las dependencias:

    ``` bash
    npm install
    ```

3.  Crear el archivo `.env.local` dentro de `spa/` con la dirección de
    la API:

    ``` env
    VITE_API_URL=http://127.0.0.1:8000/api
    ```

4.  Iniciar el servidor de desarrollo:

    ``` bash
    npm run dev
    ```

5.  Abrir en el navegador la dirección local que indique Vite,
    normalmente `http://localhost:5173/`.

La dirección configurada en `VITE_API_URL` debe coincidir con la
dirección donde se esté ejecutando la API.

## Autoría

**Ruddy Julian Quispe Ramos**\
Estudiante de Ingeniería de Sistemas\
Universidad Privada San Francisco de Asís (USFA)

## Repositorios

-   [Prácticas Profesionales
    IV](https://github.com/Drapsito/Practicas-profesionales-IV)
-   [EventosUSFA - API
    Laravel](https://github.com/Drapsito/EventosUSFA-API)
