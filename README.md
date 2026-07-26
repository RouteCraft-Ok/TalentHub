# 💼 TalentHub - Plataforma de Empleos Fullstack (Ruby on Rails + React)

Una aplicación web moderna y robusta para la gestión y postulación a ofertas de trabajo y cursos de capacitación. El sistema utiliza una arquitectura desacoplada con una API REST de alto rendimiento desarrollada en **Ruby on Rails** y una interfaz interactiva de usuario construida en **React con TypeScript** y Vite.

## 🚀 Tecnologías Core

* **Backend:** Ruby 3.4+ / Rails 8.0+, Devise (Autenticación), JWT (Json Web Tokens para sesiones de API).
* **Frontend:** React 19, TypeScript, Vite, TailwindCSS / CSS personalizado, React Router DOM.
* **Base de Datos:** SQLite3 (Configurada por defecto en modo desarrollo para pruebas locales ágiles).

---

## 🛠️ Instalación y Configuración Local

Sigue estos pasos para clonar el repositorio y levantar ambos entornos en tu máquina de forma rápida:

### 1. Clonar el repositorio
```bash
git clone [https://github.com/RouteCraft-Dev/TalentHub.git](https://github.com/RouteCraft-Dev/TalentHub.git)
cd TalentHub   2. Configurar y Levantar el Backend (Ruby on Rails)
El backend está aislado localmente para no interferir con las gemas de tu sistema global.

Bash
cd BACKEND

# 1. Instalar las dependencias localmente en el proyecto
bundle config set --local path 'vendor/bundle'
bundle install

# 2. Correr las migraciones para estructurar las tablas de SQLite
bundle exec rails db:migrate

# 3. Cargar los datos de prueba (Ofertas de trabajo, cursos, etc.)
bundle exec rails db:seed

# 4. Iniciar el servidor de la API
bundle exec rails server
El backend se ejecutará en: http://localhost:3000

3. Configurar y Levantar el Frontend (React)
Abre una nueva pestaña o ventana de la terminal y muévete a la carpeta del cliente:

Bash
cd FRONTEND

# 1. Instalar los paquetes de Node
npm install

# 2. Iniciar el entorno de desarrollo con Vite
npm run dev
Abre tu navegador en la URL provista por Vite (usualmente http://localhost:5173 o similar).
