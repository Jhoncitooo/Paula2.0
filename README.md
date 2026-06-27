# Espacio para Pau ❤️

Este es un proyecto web muy especial creado para Pau. Consiste en una página interactiva, elegante e íntima dividida en un backend de API en Node.js y un frontend responsivo y estético en Vanilla HTML, CSS y JS, conectado a una base de datos en la nube (Neon Postgres).

---

## 🌟 Características

1. **Pantalla de Bienvenida:** Un overlay a pantalla completa que muestra un mensaje dedicado, con una transición fluida al presionar el botón "Entrar al espacio".
2. **Fondo de Corazones Flotantes:** Animación interactiva y sutil de corazones en segundo plano renderizados dinámicamente con HTML5 Canvas.
3. **Sección "Momentos" (Galería):** Grid responsivo para las fotos de momentos especiales con un visualizador en pantalla completa (Lightbox) y navegación lateral.
4. **Sección "Pensamientos" (Diario):** Un feed de pensamientos leídos en tiempo real desde la base de datos, con la posibilidad de escribir y guardar nuevas notas al instante.
5. **Sección "Nuestro Calendario" (Agenda de Salidas):** Un calendario dinámico interactivo mensual que muestra marcas de corazones en los días con planes y permite agendar nuevas citas directo en Neon Postgres.

---

## 🛠️ Tecnologías Utilizadas

- **Frontend:** HTML5, CSS3 (Midnight Glassmorphism, animaciones personalizadas), JavaScript (Vanilla ES6).
- **Backend:** Node.js (v20+), Express.js (servidor API y servicio de archivos estáticos), CORS.
- **Base de Datos:** Neon Postgres (PostgreSQL Serverless) con biblioteca `pg` de node.
- **Entorno Local:** Node.js portable autónomo en `scratch/node-env` (para ejecutar sin requerir instalación global en Windows).

---

## 📁 Estructura del Proyecto

```text
pau-space/
├── backend/
│   ├── .env                 # Variables de entorno (DATABASE_URL de Neon y puerto)
│   ├── package.json         # Dependencias (express, pg, cors, dotenv)
│   └── server.js            # Servidor API y configuración de la Base de Datos
└── frontend/
    ├── index.html           # Estructura del sitio web
    ├── styles.css           # Estilos de diseño, efectos glow y tipografía
    ├── app.js               # Lógica del cliente, render del calendario y AJAX
    └── assets/              # Carpeta con las 5 fotografías de la relación
```

---

## 🚀 Guía de Inicio Rápido (En tu equipo)

Dado que no se requiere una instalación global de Node.js en tu PC con Windows, hemos configurado un Node portátil listo para usarse. 

Sigue estos pasos para arrancar el proyecto:

### 1. Abre PowerShell
Abre una terminal de **PowerShell** en tu computadora.

### 2. Navega al directorio del proyecto
Dirígete a la carpeta `backend` del proyecto ejecutando:
```powershell
cd C:\Users\junio\.gemini\antigravity\scratch\pau-space\backend
```

### 3. Inicia el servidor
Ejecuta el servidor utilizando el Node portátil:
```powershell
..\..\node-env\node.exe server.js
```

Verás los siguientes mensajes en consola que confirman el éxito:
```text
Servidor corriendo en el puerto 3001
Visita: http://localhost:3001
Iniciando base de datos en Neon Postgres...
Tablas inicializadas correctamente (thoughts, outings).
```

### 4. Abre la web
Abre tu navegador de preferencia y ve a:
👉 **[http://localhost:3001](http://localhost:3001)**

---

## 🗄️ Esquema de Base de Datos (Neon Postgres)

El backend autoinicializa estas tablas en tu base de datos Neon:

### Tabla `thoughts`
```sql
CREATE TABLE IF NOT EXISTS thoughts (
    id SERIAL PRIMARY KEY,
    content TEXT NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

### Tabla `outings`
```sql
CREATE TABLE IF NOT EXISTS outings (
    id SERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    description TEXT,
    date DATE NOT NULL,
    time VARCHAR(50),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```
