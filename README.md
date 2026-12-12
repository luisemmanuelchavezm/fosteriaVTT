# FosteriaVTT

**FosteriaVTT** es una *Virtual Tabletop* (VTT), una mesa de juego virtual para jugar partidas de rol online, como **Dungeons & Dragons** o **Mörk Borg**.

Funcionalidades principales:

-  **Mapa virtual** sobre el que se mueven los tokens de los personajes en tiempo real.
-  **Niebla de guerra dinámica**, que revela el mapa a medida que los jugadores avanzan.
-  **Creador de fichas, personajes y campañas** paso a paso, sin necesidad de conocer las reglas de antemano.
-  Tiradas de dados integradas.

 **App desplegada:** <https://fosteriavtt.onrender.com>

---

## Tecnologías

| Parte    | Stack                                                                   |
| -------- | ----------------------------------------------------------------------- |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS, Konva, STOMP (WebSockets)     |
| Backend  | Java 21, Spring Boot 3.4, Spring Security + JWT, Spring Data JPA        |
| Base de datos | PostgreSQL                                                         |
| Servicios externos | Cloudinary (imágenes), SendGrid (correos)                     |

---

## Modo de uso

Hay dos formas de usar FosteriaVTT:

### Opción 1: online (recomendada)

1. Entra en <https://fosteriavtt.onrender.com>.
2. Crea una cuenta.
3. Inicia sesión y empieza a crear tus personajes y campañas.

> La app está alojada en el plan gratuito de Render, así que la primera carga puede tardar hasta un minuto mientras el servidor arranca.

### Opción 2: clonar el proyecto y ejecutarlo en local

#### 1. Requisitos previos

Instala lo siguiente:

- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/) 20 o superior (incluye `npm`)
- [Java JDK 21](https://adoptium.net/) (Maven no hace falta: el proyecto trae el wrapper `mvnw`)
- [PostgreSQL](https://www.postgresql.org/download/) 14 o superior

#### 2. Clonar el repositorio

```bash
git clone https://github.com/luisemmanuelchavezm/fosteriaVTT.git
cd fosteriaVTT
```

#### 3. Crear la base de datos

Crea una base de datos vacía en PostgreSQL (las tablas se crean solas al arrancar el backend):

```bash
psql -U postgres -c "CREATE DATABASE fosteriavtt;"
```

#### 4. Configurar el backend

Crea el archivo `backend/.env` con las variables de entorno:

```env
# Base de datos
DB_URL=jdbc:postgresql://localhost:5432/fosteriavtt
DB_USERNAME=postgres
DB_PASSWORD=tu_contraseña
DDL_AUTO=update

# Autenticación (JWT_SECRET debe ser una cadena larga y aleatoria, mínimo 32 caracteres)
JWT_SECRET=pon_aqui_una_clave_secreta_muy_larga_y_aleatoria_123456
JWT_EXPIRATION=86400000

# Usuario administrador
ADMIN_USERNAME=admin
ADMIN_PASSWORD=admin123

# CORS: URL del frontend
CORS_ALLOWED_ORIGINS=http://localhost:5173

# Cloudinary (subida de imágenes): https://cloudinary.com
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

# SendGrid (correos de recuperación de contraseña): https://sendgrid.com
SENDGRID_API_KEY=
SENDGRID_FROM_EMAIL=
SENDGRID_FROM_NAME=FosteriaVTT
```

> Cloudinary y SendGrid solo hacen falta para subir imágenes y enviar correos. El resto de la app funciona sin ellos.

#### 5. Ejecutar el backend

```bash
cd backend

# Linux / macOS
./mvnw spring-boot:run

# Windows
mvnw.cmd spring-boot:run
```

La primera vez Maven descargará todas las dependencias. Cuando termine, el backend estará disponible en <http://localhost:8080>.

#### 6. Configurar y ejecutar el frontend

En otra terminal, desde la raíz del proyecto:

```bash
cd frontend
npm install
```

Crea el archivo `frontend/.env` apuntando al backend:

```env
VITE_API_BASE_URL=http://localhost:8080
```

Arranca el servidor de desarrollo:

```bash
npm run dev
```

Abre <http://localhost:5173> en el navegador, crea un usuario y ¡a jugar!

---

## Scripts útiles

### Frontend (`frontend/`)

| Comando                 | Descripción                              |
| ----------------------- | ---------------------------------------- |
| `npm run dev`           | Servidor de desarrollo                   |
| `npm run build`         | Build de producción (carpeta `dist/`)    |
| `npm run preview`       | Sirve el build de producción en local    |
| `npm run lint`          | Ejecuta ESLint                           |
| `npm run test:run`      | Tests unitarios (Vitest)                 |
| `npm run test:coverage` | Tests con informe de cobertura           |
| `npm run test:e2e`      | Tests end-to-end (Playwright)            |

### Backend (`backend/`)

| Comando                        | Descripción                      |
| ------------------------------ | -------------------------------- |
| `./mvnw spring-boot:run`       | Arranca el servidor              |
| `./mvnw test`                  | Ejecuta los tests                |
| `./mvnw package -DskipTests`   | Genera el `.jar` en `target/`    |


---

## Estructura del proyecto

```
fosteriaVTT/
├── backend/    # API REST + WebSockets (Spring Boot)
├── frontend/   # Aplicación web (React + Vite)
└── .github/    # Workflows de CI/CD (lint, tests, despliegue en Render)
```

---

