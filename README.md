# Jira Chill ☕📋

Una aplicación fullstack de gestión colaborativa de tareas inspirada en herramientas como Jira y Trello, diseñada para equipos pequeños que necesitan organizar trabajo mediante tableros Kanban, gestión de usuarios, control de permisos y colaboración en salas privadas.

Este proyecto fue desarrollado como una aplicación real de producción, incluyendo autenticación segura, base de datos relacional, API REST, despliegue en la nube y arquitectura cliente-servidor desacoplada.

---

# 🌐 Live Demo

### Frontend

[URL_VERCEL]

### Backend API

[URL_RENDER]

---

# 📖 Descripción

Jira Chill permite que múltiples usuarios colaboren dentro de salas privadas utilizando un sistema Kanban para organizar tareas.

Cada sala posee:

* Miembros
* Líder de sala
* Código de acceso único
* Tablero compartido
* Gestión de tareas
* Asignación de responsables
* Control de permisos

El proyecto fue construido siguiendo una arquitectura moderna basada en:

* Frontend SPA desacoplado
* Backend REST API
* Base de datos PostgreSQL
* Autenticación JWT
* Despliegue cloud

---

# ✨ Características principales

## 🔐 Autenticación y Seguridad

* Registro de usuarios
* Inicio de sesión
* Contraseñas protegidas mediante bcrypt
* JWT Authentication
* Middleware de autorización
* Endpoints protegidos
* Persistencia de sesión

---

## 👥 Gestión de Salas

* Crear sala de trabajo
* Unirse mediante código único
* Sistema de líder de sala
* Gestión de miembros

---

## 📋 Gestión de Tareas

Cada tarea contiene:

* Nombre
* Descripción
* Prioridad
* Estado
* Responsable asignado

Las prioridades disponibles son:

* Baja
* Media
* Alta
* Muy Alta

---

## 🎯 Sistema Kanban

Estados disponibles:

* Preparada
* En Ejecución
* En Revisión
* Terminada

Las tareas pueden moverse entre columnas utilizando Drag & Drop.

---

## 🔄 Drag & Drop

Implementado utilizando:

* @hello-pangea/dnd

Permite:

* Reorganizar tareas visualmente
* Actualizar estados automáticamente
* Sincronizar cambios con PostgreSQL

---

## 👑 Sistema de Permisos

### Líder de Sala

Puede:

* Crear tareas
* Eliminar tareas
* Mover tareas a "Terminada"
* Administrar el flujo de trabajo

### Miembros

Pueden:

* Visualizar tareas
* Tomar tareas
* Cambiar estados permitidos
* Colaborar dentro de la sala

---

# 🏗 Arquitectura

## Arquitectura General

```text
React + TypeScript
        │
        ▼
Express REST API
        │
        ▼
PostgreSQL
```

---

## Frontend

```text
frontend/
│
├── pages/
├── services/
├── utils/
├── assets/
└── components/
```

Responsabilidades:

* UI
* Gestión de estado
* Comunicación con API
* Validaciones básicas
* Experiencia de usuario

---

## Backend

```text
backend/
│
├── controllers/
├── services/
├── models/
├── routes/
├── middlewares/
├── config/
└── database/
```

Responsabilidades:

* Lógica de negocio
* Seguridad
* Validaciones
* Acceso a datos
* Autorización

---

# 🗄 Base de Datos

Motor:

PostgreSQL

Entidades principales:

### Usuarios

```text
Usuarios
├── id_usuario
├── nombre_usuario
├── apellido_usuario
├── email_usuario
├── password_usuario
└── id_sala
```

### Salas

```text
Salas
├── id_sala
├── nombre_sala
├── codigo_sala
└── creador_sala
```

### Tareas

```text
Tareas
├── id_tarea
├── nombre_tarea
├── descripcion_tarea
├── prioridad_tarea
├── estado_tarea
├── encargado_tarea
└── id_sala
```

---

# 🛠 Tecnologías Utilizadas

## Frontend

* React
* TypeScript
* Vite
* Axios
* SweetAlert2
* CSS3
* @hello-pangea/dnd

## Backend

* Node.js
* Express
* JWT
* bcrypt
* PostgreSQL Driver (pg)

## Base de Datos

* PostgreSQL

## Infraestructura

### Frontend

* Vercel

### Backend

* Render

### Database

* Render PostgreSQL

---

# 🚀 Despliegue

La aplicación está desplegada completamente en la nube.

Servicios utilizados:

* Vercel para frontend
* Render para backend
* Render PostgreSQL para persistencia

Configuración mediante variables de entorno.

---

# 🔒 Consideraciones de Seguridad

* Hash de contraseñas mediante bcrypt
* Tokens JWT firmados
* Middleware de autenticación
* Variables sensibles fuera del repositorio
* Validación de acceso a recursos protegidos

---

# 📸 Capturas

## Login

[Agregar Screenshot]

---

## Dashboard

[Agregar Screenshot]

---

## Gestión de tareas

[Agregar Screenshot]

---

## Modal de tarea

[Agregar Screenshot]

---

# ⚙ Instalación Local

## Clonar repositorio

```bash
git clone https://github.com/BrunoFredes/jira-chill-project.git
```

---

## Backend

```bash
cd backend

npm install

npm run dev
```

---

## Frontend

```bash
cd frontend

npm install

npm run dev
```

---

# Variables de Entorno

## Backend

```env
DB_HOST=
DB_PORT=
DB_NAME=
DB_USER=
DB_PASSWORD=
JWT_SECRET=
```

## Frontend

```env
VITE_API_URL=
```

---

# 🧠 Aprendizajes del Proyecto

Durante el desarrollo de Jira Chill se trabajó con:

* Diseño de APIs REST
* Arquitectura Fullstack
* PostgreSQL
* Relaciones entre entidades
* Autenticación JWT
* Middleware de autorización
* Deploy en producción
* Manejo de estados complejos
* Drag & Drop
* Debugging en entornos reales
* Gestión de variables de entorno
* Conexiones remotas a bases de datos

---

# 🎯 Objetivo Profesional

Este proyecto fue desarrollado para demostrar competencias en:

* Desarrollo Frontend
* Desarrollo Backend
* Bases de Datos Relacionales
* Seguridad Web
* Arquitectura Cliente-Servidor
* Deploy de aplicaciones reales
* Resolución de problemas en producción

---

# 👨‍💻 Autor

## Bruno Fredes

Desarrollador Fullstack

GitHub:
https://github.com/BrunoFredes

LinkedIn:
[Agregar LinkedIn]

Portfolio:
[Agregar Portfolio]
