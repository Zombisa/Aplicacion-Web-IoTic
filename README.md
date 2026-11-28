# Aplicativo Web Semillero IoTic

Plataforma web desarrollada por el grupo **Nebula** para el **Semillero de Investigación IoTic** de la Universidad del Cauca (2025-2).

Centraliza la gestión del semillero: usuarios y roles, inventario de equipos y sus préstamos, la productividad académica de los integrantes (libros, artículos, software, cursos, eventos, tutorías y más), noticias, registro fotográfico y la información institucional.

## Funcionalidades

**Usuarios y roles**
- Inicio de sesión con **Firebase Authentication**, recuperación y cambio de contraseña, y cierre de sesión por inactividad.
- Roles de **administrador** y **mentor**, validados en el backend a partir del token de Firebase.
- Gestión de usuarios por parte del administrador y edición del perfil propio.

**Inventario y préstamos**
- CRUD de los equipos del semillero, con imágenes almacenadas en **Cloudflare R2**.
- Registro de préstamos y devoluciones, con conteo automático de unidades disponibles.
- Historial de préstamos con filtros.

**Productividad e información**
- Publicación de la productividad académica: libros, capítulos de libro, revistas, software, cursos, eventos, material didáctico, tutorías, participación como jurado y en comités, entre otros.
- Página de publicaciones por mentor.
- Noticias, registro fotográfico y la sección "Quiénes somos" (misión, visión, historia, objetivos y valores), editable por el administrador.
- Página de contacto.

## Arquitectura

```
Frontend (Angular)  --HTTP/REST + token de Firebase-->  Backend (Django REST Framework)
       |                                                   |            |
 Firebase Auth                                        PostgreSQL   Cloudflare R2
```

Todo el sistema se levanta con **Docker Compose** en tres contenedores: base de datos, backend y frontend.

### Backend (`Backend/`)

| App | Ruta base | Contenido |
|---|---|---|
| `usuarios_roles` | `/api/usuarios/` | Usuarios, roles, sincronización con Firebase y decoradores de permisos |
| `inventario` | `/api/inventario/` | Equipos, préstamos, devoluciones e historial |
| `informacion` | `/api/informacion/` | Productividad académica, noticias, registro fotográfico e información institucional |

Incluye pruebas unitarias con **pytest** para las tres apps (ver `Backend/TESTING_README.md`) y colecciones de **Postman** con todos los endpoints.

### Frontend (`Frontend/Web-IoTic-Front/`)

Aplicación en **Angular 20** con Bootstrap, organizada en páginas, componentes y plantillas reutilizables. Usa *guards* para proteger las rutas según el rol y un interceptor que agrega el token de Firebase a cada petición.

## Tecnologías

**Backend:** Python · Django 5.2 · Django REST Framework · PostgreSQL · Firebase Admin SDK · Cloudflare R2 · pytest

**Frontend:** Angular 20 · TypeScript · Bootstrap 5 · Firebase (AngularFire)

**Infraestructura:** Docker · Docker Compose · Nginx

## Cómo ejecutarlo

**Requisitos:** Docker y Docker Compose. Además, necesitas un proyecto de Firebase y un bucket de Cloudflare R2.

**1. Clonar el repositorio**

```bash
git clone https://github.com/Zombisa/Aplicacion-Web-IoTic.git
cd Aplicacion-Web-IoTic
```

**2. Crear un archivo `.env`** en la raíz del proyecto:

```
DB_NAME=iotic
DB_USER=tu_usuario
DB_PASSWORD=tu_contraseña
DEBUG=True

R2_ACCOUNT_ID=
R2_ACCESS_KEY_ID=
R2_SECRET_ACCESS_KEY=
R2_BUCKET_NAME=
R2_BUCKET_PATH=
R2_BUCKET_FILES_NAME=
R2_BUCKET_FILES_PATH=
```

**3. Agregar la clave de Firebase.** Descarga la clave de la cuenta de servicio desde la consola de Firebase y guárdala como `Backend/firebase/firebase-key.json`. Este archivo nunca debe subirse al repositorio (ya está en `.gitignore`).

**4. Levantar los servicios**

```bash
docker compose up --build -d
```

También puedes usar el script `run.sh` en Linux, que hace lo mismo y muestra los registros.

| Servicio | URL |
|---|---|
| Frontend | `http://localhost:8080` |
| Backend (API) | `http://localhost:8001` |
| PostgreSQL | `localhost:5432` |

### Ejecutar las pruebas del backend

```bash
cd Backend
pip install -r requirements-test.txt
pytest
```

## Equipo Nebula

- **Isabela Sánchez Saavedra**: [@Zombisa](https://github.com/Zombisa)
- **Esteban Santiago Escandón**: [@santiago1scan](https://github.com/santiago1scan)
- **Mary Luz Montenegro**: [@Mary31-05](https://github.com/Mary31-05)
- María Paula (sonhuila)
- **David Chacón**: [@DavidRMA](https://github.com/DavidRMA)

## Licencia

Este proyecto está bajo la licencia MIT. Consulta el archivo [LICENSE](LICENSE).
