
# Luzem Fotografía

Aplicación web desarrollada para un negocio real de fotografía, que combina una web corporativa con una plataforma privada para la gestión de sesiones fotográficas y la entrega de imágenes a clientes.

El proyecto busca ofrecer una experiencia sencilla y cuidada tanto a los visitantes de la web como a los clientes que contratan una sesión, facilitando además el trabajo diario de la fotógrafa.

## 🌐 Demo

- **Web:** [Luzem Fotografía](https://luzem-fotografia.vercel.app/)

> Proyecto desarrollado y mantenido para un negocio real. El código fuente es privado.

## 📸 Capturas de pantalla

### Web pública

<!-- Sustituir las imágenes por las capturas definitivas -->
<p align="center">
  <img src="screenshots/inicio.png" width="48%" alt="Página de inicio de Luzem Fotografía" />
  <img src="screenshots/portfolio.png" width="48%" alt="Portfolio fotográfico" />
</p>

### Gestión de sesiones

<p align="center">
  <img src="screenshots/administracion.png" width="48%" alt="Panel de administración" />
  <img src="screenshots/galeria-cliente.png" width="48%" alt="Galería privada del cliente" />
</p>

## ✨ Funcionalidades principales

### Web pública
- Página de inicio con presentación del negocio y sus servicios.
- Apartados específicos para fotografía de parto, maternidad, familia y mascotas.
- Portfolio con galerías de imágenes.
- Página de presentación y contacto.
- Formulario de contacto con envío de correo electrónico y medidas básicas contra envíos automatizados.
- Diseño adaptable a dispositivos móviles.

### Panel de administración
- Acceso privado para la gestión del negocio.
- Creación y administración de sesiones fotográficas.
- Configuración de fotografías incluidas y fechas de caducidad.
- Subida de fotografías originales.
- Generación de imágenes de previsualización con marca de agua.
- Seguimiento del estado de las sesiones.

### Zona privada para clientes
- Acceso mediante enlace y contraseña.
- Visualización de las fotografías de la sesión.
- Selección de imágenes según el número contratado.
- Confirmación de la selección.
- Preparación de un archivo ZIP con las fotografías originales seleccionadas.
- Entrega de las fotografías mediante descarga protegida y comunicación por correo electrónico.

### Modo demostración
- Entorno de demostración para mostrar los flujos de administración y selección de fotografías.
- Datos y sesiones de prueba independientes de los clientes reales.
- Caducidad automática de las demostraciones y limpieza de los datos asociados.

## 🏗️ Arquitectura

La aplicación está desarrollada con Angular y utiliza funciones serverless de Vercel como backend.

- **Frontend:** aplicación Angular independiente para la web pública, administración y zona privada.
- **Backend:** API desarrollada con Node.js y TypeScript mediante funciones serverless.
- **Base de datos:** MongoDB Atlas para almacenar la información de sesiones y usuarios.
- **Almacenamiento:** Cloudflare R2 para fotografías originales y archivos de entrega.
- **Imágenes:** Cloudinary para la gestión de recursos gráficos de la web.
- **Correo electrónico:** Nodemailer para las comunicaciones con los clientes.

## 🛠️ Tecnologías utilizadas

| Área | Tecnologías |
|---|---|
| Frontend | Angular, TypeScript, HTML5, SCSS |
| Backend | Node.js, TypeScript, Vercel Functions |
| Base de datos | MongoDB Atlas |
| Almacenamiento | Cloudflare R2 |
| Imágenes | Cloudinary |
| Autenticación | JWT, cookies HttpOnly, BCrypt |
| Correo electrónico | Nodemailer |
| Animaciones | GSAP |
| Despliegue | Vercel |

## 🔐 Seguridad

Se han implementado diferentes mecanismos para proteger el acceso a la aplicación y los archivos de los clientes:

- Autenticación mediante JWT y cookies HttpOnly para la administración.
- Protección de contraseñas mediante BCrypt.
- Tokens temporales para el acceso privado de clientes.
- Limitación de intentos de acceso y bloqueos temporales.
- URLs firmadas para operaciones de almacenamiento en Cloudflare R2.
- Control de acceso a las fotografías originales y a los archivos de entrega.

## 🎯 Objetivos y aprendizaje

Este proyecto me ha permitido trabajar en el desarrollo de una solución completa para un negocio real, abordando tanto la experiencia de usuario como las necesidades de gestión internas.

Entre los principales aspectos trabajados destacan:

- Desarrollo de una aplicación Angular con diferentes áreas y flujos de usuario.
- Diseño e implementación de una API mediante funciones serverless.
- Integración de servicios externos y almacenamiento en la nube.
- Gestión segura de sesiones, autenticación y permisos.
- Procesamiento y entrega de archivos multimedia.
- Adaptación de la aplicación a las necesidades reales del negocio.

---

**Luzem Fotografía** es un proyecto propio desarrollado para dar respuesta a las necesidades de un negocio real, desde su presencia online hasta la gestión y entrega de sus sesiones fotográficas.
