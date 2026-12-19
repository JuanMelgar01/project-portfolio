
# 🎬 DAWFlix

**Una plataforma Full Stack para descubrir películas, explorar sus detalles y crear una lista personal de favoritos.**

DAWFlix es la evolución de un proyecto inicial desarrollado en Java durante el ciclo de Desarrollo de Aplicaciones Web (DAW). Esta segunda versión transforma la aplicación original en una plataforma web completa, separando frontend y backend y utilizando una API REST para gestionar la comunicación entre ambos.

El catálogo obtiene sus datos de **The Movie Database (TMDB)** y permite explorar películas populares, mejor valoradas, en cartelera y próximos estrenos.

<p align="center">
  <a href="https://dawflix-angular.onrender.com" target="_blank" rel="noopener noreferrer">
    <strong>🌐 Ver aplicación desplegada</strong>
  </a>
</p>

---

## 📸 Capturas de pantalla

> Las imágenes se incorporarán en esta sección.

| Inicio | Detalle de película |
|:---:|:---:|
| ![Inicio de DAWFlix](screenshots/inicio_dawflix.png) | ![Detalle de película](screenshots/detalle-pelicula.png) |

| Búsqueda | Favoritos |
|:---:|:---:|
| ![Búsqueda de películas](screenshots/busqueda.png) | ![Película marcada como favorita](screenshots/favoritos.png) |

---

## ✨ Funcionalidades

### 🎞️ Exploración del catálogo

- Página principal con una película destacada seleccionada dinámicamente.
- Secciones de películas populares y mejor valoradas.
- Apartados de películas actualmente en cartelera y próximos estrenos.
- Información obtenida en tiempo real desde TMDB.

### 🔎 Búsqueda de películas

- Búsqueda de películas por título.
- Actualización dinámica de resultados.
- Control de peticiones mediante `debounceTime` y `distinctUntilChanged` para evitar consultas innecesarias.

### 🎬 Ficha de película

- Póster e imagen de fondo.
- Sinopsis y título.
- Puntuación y año de estreno.
- Duración e idioma original.
- Géneros y tagline cuando están disponibles.
- Reproducción del trailer mediante integración con YouTube.

### ❤️ Lista de favoritos

- Añadir y eliminar películas de favoritos.
- Persistencia de favoritos asociados al usuario en PostgreSQL.
- Comprobación del estado de favorito de cada película.
- Actualización optimista de la interfaz (*Optimistic UI*), sincronizando posteriormente los cambios con el backend.

### 🔐 Registro y autenticación

- Registro de usuarios con validación de formularios.
- Comprobación de disponibilidad del correo electrónico.
- Validación de contraseña y confirmación de contraseña.
- Verificación de cuenta mediante correo electrónico.
- Inicio de sesión con autenticación JWT.
- Contraseñas almacenadas mediante BCrypt.
- Endpoints protegidos mediante Spring Security.

---

## 🧩 Arquitectura

La aplicación está dividida en dos proyectos independientes:

- **Frontend:** aplicación SPA desarrollada con Angular.
- **Backend:** API REST desarrollada con Spring Boot.
- **Base de datos:** PostgreSQL para almacenar usuarios, roles, tokens de verificación y favoritos.
- **Servicios externos:** TMDB para los datos cinematográficos y Brevo para el envío de correos.

```mermaid
flowchart TD
    A["Usuario"] --> B["Frontend Angular"]
    B -->|"HTTP / JSON · JWT"| C["Backend Spring Boot"]
    C --> D["Spring Security"]
    C --> E["Servicios y lógica de negocio"]
    E --> F["Spring Data JPA"]
    F --> G[("PostgreSQL")]
    E --> H["API de TMDB"]
    E --> I["Brevo · Email"]
    C --> J["API REST"]
```

### Organización del backend

El backend sigue una estructura por capas para separar responsabilidades:

- `controller`: endpoints de la API REST.
- `service`: lógica de negocio.
- `repository`: acceso a datos mediante Spring Data JPA.
- `model`: entidades persistentes.
- `dto`: objetos de transferencia de datos.
- `mapper`: conversión entre modelos y DTOs.
- `security`: configuración de Spring Security y autenticación JWT.
- `client` y `config`: integración y configuración de TMDB.

---

## 🛠️ Stack tecnológico

### Backend

- Java 21
- Spring Boot
- Spring Security
- Spring Data JPA / Hibernate
- JWT (JSON Web Tokens)
- BCrypt
- PostgreSQL
- Maven
- JUnit 5 y Mockito

### Frontend

- Angular 20
- TypeScript
- Angular Signals
- RxJS
- Reactive Forms
- HTML5
- SCSS

### Servicios e infraestructura

- The Movie Database (TMDB) API
- Brevo (SMTP y envío de correo)
- Docker
- Docker Compose
- Render
- Neon (PostgreSQL)

---

## 🧪 Testing

El backend incluye pruebas unitarias para la lógica de gestión de favoritos.

Se utiliza:

- **JUnit 5** para estructurar y ejecutar las pruebas.
- **Mockito** para simular dependencias.
- **ArgumentCaptor** para comprobar los objetos enviados al repositorio.

Entre los comportamientos comprobados se encuentran la creación de favoritos y la eliminación de favoritos existentes o inexistentes.

---

## 🚀 Despliegue

La aplicación está desplegada separando frontend y backend:

| Componente | Plataforma |
|---|---|
| Frontend Angular | Render |
| Backend Spring Boot | Render |
| Base de datos PostgreSQL | Neon |

- [Abrir DAWFlix](https://dawflix-angular.onrender.com)
- [Backend API](https://dawflix-api.onrender.com)

---

## 📁 Estructura del repositorio

```text
DAWFlix/
│
├── dawflix-angular/
│   └── src/
│       └── app/
│           ├── componentes/
│           ├── interceptors/
│           ├── modelos/
│           ├── pipes/
│           ├── servicios/
│           └── validadores/
│
└── dawflix-api/
    └── src/
        ├── main/
        │   ├── java/dawflix_api/
        │   │   ├── client/
        │   │   ├── config/
        │   │   ├── controller/
        │   │   ├── dto/
        │   │   ├── exception/
        │   │   ├── mapper/
        │   │   ├── model/
        │   │   ├── repository/
        │   │   ├── security/
        │   │   └── service/
        │   └── resources/
        └── test/
```

---

## 🎯 Objetivos del proyecto

Este proyecto me ha permitido trabajar de forma práctica en:

- Desarrollo de una aplicación Full Stack.
- Diseño y consumo de APIs REST.
- Separación de responsabilidades y arquitectura por capas.
- Autenticación y autorización con Spring Security y JWT.
- Persistencia de datos relacionales con JPA y PostgreSQL.
- Integración con servicios externos.
- Gestión de estado y programación reactiva con Angular Signals y RxJS.
- Pruebas unitarias de la lógica de negocio.
- Contenerización y despliegue de aplicaciones.

---

<p align="center">
  <strong>DAWFlix · Proyecto personal de desarrollo Full Stack</strong>
</p>
