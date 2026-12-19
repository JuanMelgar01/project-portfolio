
# Eternum Legacy

**Una red social conmemorativa para mantener vivos los recuerdos.**

Eternum Legacy es una plataforma web diseñada para crear espacios digitales de recuerdo y homenaje a personas fallecidas. Permite construir perfiles conmemorativos, compartir fotografías y recuerdos, interactuar con otros usuarios y mantener viva la memoria de las personas importantes.

El proyecto combina funcionalidades sociales con herramientas de comunicación, gestión multimedia y servicios externos, mediante una arquitectura distribuida formada por una aplicación Angular, un backend desarrollado con Deno y microservicios independientes con Spring Boot.

🌐 **Web:** https://eternumlegacy.com

---

## 📸 Capturas de pantalla

<!-- Añadir aquí capturas reales de la aplicación -->

<p align="center">
  <img src="screenshots/inicio.png" width="48%" alt="Página principal de Eternum Legacy" />
  <img src="screenshots/perfil-conmemorativo.png" width="48%" alt="Perfil conmemorativo" />
</p>

<p align="center">
  <img src="screenshots/mapa.png" width="48%" alt="Mapa interactivo" />
  <img src="screenshots/chat.png" width="48%" alt="Chat entre usuarios" />
</p>

---

## ✨ Funcionalidades principales

### Perfiles conmemorativos
- Creación de espacios digitales dedicados al recuerdo de personas fallecidas.
- Publicación y conservación de fotografías y recuerdos.
- Interacción mediante comentarios y otras herramientas sociales.
- Espacios para compartir homenajes y mensajes.

### Comunidad y comunicación
- Chat entre usuarios con comunicación en tiempo real mediante WebSockets.
- Sistema de comentarios e interacción entre usuarios.
- Moderación de contenido mediante Google Perspective API y filtros adicionales.

### Gestión multimedia
- Almacenamiento de fotografías y archivos multimedia en Cloudflare R2.
- Microservicio independiente para la gestión de archivos.
- Procesamiento y acceso a recursos multimedia mediante enlaces temporales.

### Mapas e interacción
- Integración de mapas interactivos mediante Leaflet.
- Localización y visualización de información geográfica dentro de la plataforma.

### Notificaciones
- Sistema de notificaciones por correo electrónico mediante Mailjet.
- Servicio independiente para la gestión y planificación de notificaciones.

### Servicios adicionales
- Integración de pagos online mediante Stripe.
- Sistema de emisión de vídeo basado en MediaMTX.

---

## 🏗️ Arquitectura

La aplicación está organizada en varios componentes independientes que se comunican entre sí mediante APIs y mecanismos específicos de comunicación.

```mermaid
flowchart TB
    U[Usuario] --> FE[Frontend Angular]

    FE --> API[Backend principal Deno + Hono]
    API --> DB[(MongoDB Atlas)]
    API --> WS[WebSockets]
    API --> MOD[Google Perspective API]
    API --> PAY[Stripe]

    API --> MEDIA[Microservicio multimedia<br/>Spring Boot]
    MEDIA --> R2[Cloudflare R2]

    API --> NOTIF[Microservicio de notificaciones<br/>Spring Boot]
    NOTIF --> MAIL[Mailjet]

    API --> VIDEO[MediaMTX]
```

### Componentes principales

- **Frontend:** aplicación desarrollada con Angular, responsable de la interfaz y la interacción con los usuarios.
- **Backend principal:** API desarrollada con Deno y Hono, encargada de la lógica de negocio, autenticación, gestión de usuarios y comunicación entre componentes.
- **Base de datos:** MongoDB Atlas para la persistencia de información.
- **Microservicio multimedia:** aplicación Spring Boot para la gestión de archivos y almacenamiento en Cloudflare R2.
- **Microservicio de notificaciones:** aplicación Spring Boot para la planificación y envío de notificaciones mediante Mailjet.
- **Comunicación en tiempo real:** WebSockets para el chat y los eventos que requieren actualización inmediata.

---

## 🛠️ Tecnologías utilizadas

| Área | Tecnologías |
|---|---|
| Frontend | Angular, TypeScript, RxJS, Tailwind CSS |
| Backend | Deno, Hono |
| Microservicios | Java, Spring Boot |
| Base de datos | MongoDB Atlas |
| Comunicación | REST API, WebSockets |
| Almacenamiento | Cloudflare R2 |
| Mapas | Leaflet |
| Notificaciones | Mailjet |
| Moderación | Google Perspective API |
| Pagos | Stripe |
| Streaming | MediaMTX |
| Infraestructura | Docker |

---

## 🎯 Objetivo del proyecto

Eternum Legacy nace con la idea de trasladar el recuerdo y el homenaje a un entorno digital, ofreciendo un espacio donde familiares, amigos y conocidos puedan conservar recuerdos, compartir experiencias y mantener el vínculo con otras personas.

Desde el punto de vista técnico, el proyecto aborda el desarrollo de una plataforma full-stack con distintos servicios especializados, integraciones externas, comunicación en tiempo real y gestión de contenido multimedia.
