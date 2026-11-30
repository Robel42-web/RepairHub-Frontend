================================================================================

REPAIRHUB — PLATAFORMA MULTIEMPRESA PARA TALLERES Y CENTROS DE SERVICIO

================================================================================



1. DESCRIPCIÓN GENERAL DEL PROYECTO

--------------------------------------------------------------------------------

RepairHub es una aplicación web integral diseñada para la gestión operativa de

talleres de reparación y centros de servicio técnico (cómputo, telefonía,

mecánica, electrónica y línea blanca).



El sistema opera bajo una arquitectura multinegocio (multi-tenant), permitiendo

que un mismo gerente o administrador gestione múltiples establecimientos de

forma completamente aislada desde una sola cuenta, a la vez que ofrece un portal

público para que los clientes consulten talleres, agenden citas y den

seguimiento en tiempo real a sus órdenes de reparación.





2. ARQUITECTURA Y STACK TECNOLÓGICO

--------------------------------------------------------------------------------

- Frontend:

  * React (Vite)

  * React Router DOM (enrutamiento SPA)

  * Tailwind CSS (diseño responsivo e interfaz moderna)

  * Lucide React (iconografía)

  * Axios (cliente HTTP con soporte de credenciales y cookies HttpOnly)

  * Hosting y Proxy Inverso: Vercel (vercel.json)



- Backend:

  * Laravel (PHP) — API RESTful

  * Laravel Sanctum (autenticación basada en sesiones/cookies HttpOnly)

  * Laravel Socialite (autenticación federada con Google OAuth 2.0)

  * Base de datos relacional en la nube (PostgreSQL / Supabase)

  * Hosting API: Render





3. CARACTERÍSTICAS Y MÓDULOS PRINCIPALES

--------------------------------------------------------------------------------

A. Portal Público (Acceso libre para clientes):

   - Directorio de talleres activos con filtros por categoría y disponibilidad.

   - Página pública individual por establecimiento (/t/:slug) con horarios de

     atención, descripción, ubicación, contacto y catálogo de servicios.

   - Formulario en línea para solicitud y agendamiento de citas.

   - Consulta pública de órdenes de servicio mediante código de seguimiento

     (ej. RH-2026-084) para visualizar diagnósticos, evidencias y autorizar

     presupuestos.



B. Autenticación y Control de Acceso:

   - Registro e inicio de sesión tradicional (correo y contraseña).

   - Inicio de sesión con Google OAuth 2.0 canalizado a través del proxy del

     dominio público para garantizar la persistencia de cookies de sesión.

   - Navegación directa de retorno al directorio público desde Login y Registro.



C. Panel Administrativo (Dashboard Multinegocio):

   - Selector de Establecimiento Activo: Aísla todos los conteos, citas,

     órdenes, clientes, servicios y técnicos al taller seleccionado.

   - Resumen Operativo: Métricas en tiempo real (iniciando en 0 para talleres

     nuevos) sobre citas pendientes, órdenes activas y clientes registrados.

   - Gestión de Citas: Confirmación de solicitudes y conversión directa a

     órdenes de servicio.

   - Órdenes de Servicio: Seguimiento técnico por estados, asignación de

     técnicos, cotizaciones y evidencias.

   - Administración de Establecimientos:

     * Registro de múltiples talleres bajo una misma cuenta de gerente.

     * Configuración de horarios de atención por día de la semana.

     * Gestión de catálogo de servicios (precios base y tiempos estimados).

     * Vinculación y desactivación de equipo de técnicos.

     * Baja segura de establecimiento individual: Permite dar de baja

       únicamente el taller activo mediante doble confirmación (validación del

       nombre exacto y borrado lógico/SoftDeletes) sin afectar los demás

       establecimientos del usuario.





4. ESTRUCTURA DE DIRECTORIOS (FRONTEND)

--------------------------------------------------------------------------------

Proyecto_Final_Front/

├── public/                     # Recursos estáticos públicos

├── src/

│   ├── components/             # Componentes reutilizables (AuthShowcase, etc.)

│   ├── context/                # Contextos globales (AuthContext, etc.)

│   ├── pages/

│   │   ├── auth/

│   │   │   ├── Login.jsx       # Inicio de sesión (credenciales + Google OAuth)

│   │   │   └── Registro.jsx    # Registro de nuevos gerentes/usuarios

│   │   ├── dashboard/

│   │   │   ├── Resumen.jsx         # Métricas y resumen del taller activo

│   │   │   ├── Establecimiento.jsx # Configuración, horarios, servicios,

│   │   │   │                       # técnicos y baja individual del taller

│   │   │   ├── Citas.jsx           # Gestión y conversión de citas

│   │   │   ├── Ordenes.jsx         # Control de órdenes de reparación

│   │   │   └── Clientes.jsx        # Directorio de clientes y equipos

│   │   └── public/             # Directorio público, perfil de taller y rastreo

│   ├── services/

│   │   └── api.js              # Instancia de Axios (withCredentials: true)

│   ├── App.jsx                 # Definición de rutas y estado multinegocio

│   └── main.jsx                # Punto de entrada de la aplicación

├── index.html

├── package.json

├── vite.config.js              # Configuración de Vite y proxy local

└── vercel.json                 # Reglas de rewrite y headers para producción





5. REQUISITOS PREVIOS E INSTALACIÓN LOCAL

--------------------------------------------------------------------------------

Requisitos:

- Node.js >= 18.x

- npm >= 9.x

- Backend de RepairHub corriendo localmente o accesible vía URL



Pasos para ejecutar en local:

1. Clonar el repositorio:

   git clone https://github.com/Robel42-web/Frontend_FINAL_BOSS.git

   cd Frontend_FINAL_BOSS



2. Instalar dependencias:

   npm install



3. Iniciar el servidor de desarrollo:

   npm run dev



4. Compilar para producción:

   npm run build





6. CONFIGURACIÓN DE PROXY Y DESPLIEGUE EN PRODUCCIÓN (VERCEL + RENDER)

--------------------------------------------------------------------------------

Dado que la autenticación utiliza cookies de sesión HttpOnly (Sanctum) y flujo

OAuth 2.0 con Google, el archivo `vercel.json` actúa como proxy inverso para que

las peticiones `/api/*`, `/sanctum/*` y `/auth/google*` compartan el mismo

dominio público del frontend y evitar conflictos de cookies entre dominios:



- Reescrituras (rewrites):

  * /auth/google/callback -> https://repairhub-api-1zjp.onrender.com/auth/google/callback

  * /auth/google          -> https://repairhub-api-1zjp.onrender.com/auth/google

  * /api/:path*           -> https://repairhub-api-1zjp.onrender.com/api/:path*

  * /sanctum/:path*       -> https://repairhub-api-1zjp.onrender.com/sanctum/:path*

  * /(.*)                 -> /index.html



- Encabezados (headers):

  * Desactiva el caché en rutas de API, Sanctum y OAuth (`no-store` /

    `x-vercel-enable-rewrite-caching: 0`) para asegurar que cada estado de

    sesión y token CSRF sea fresco.





7. ENDPOINTS PRINCIPALES CONSUMIDOS POR EL FRONTEND

--------------------------------------------------------------------------------

Autenticación:

- GET    /sanctum/csrf-cookie                       Inicializa protección CSRF

- POST   /api/login                                 Inicio de sesión tradicional

- POST   /api/registro                              Registro de usuario

- POST   /api/logout                                Cierre de sesión

- GET    /api/me                                    Datos del usuario autenticado

- GET    /auth/google                               Redirección a Google OAuth



Establecimientos (Aislados por establecimiento_id):

- GET    /api/establecimientos                      Lista talleres del usuario

- POST   /api/establecimientos                      Crea un nuevo taller

- GET    /api/establecimientos/{id}                 Detalle del taller activo

- PUT    /api/establecimientos/{id}                 Actualiza datos y horarios

- DELETE /api/establecimientos/{id}                 Da de baja solo ese taller

- GET    /api/establecimientos/{id}/servicios       Lista servicios del taller

- POST   /api/establecimientos/{id}/servicios       Agrega servicio al catálogo

- GET    /api/establecimientos/{id}/tecnicos        Lista técnicos vinculados

- POST   /api/establecimientos/{id}/tecnicos        Vincula técnico por correo





8. FLUJO DE TRABAJO CON GIT

--------------------------------------------------------------------------------

Para subir cambios a producción (despliegue automático en Vercel al hacer push

a la rama main):



  git status

  git add .

  git commit -m "descripcion clara del cambio"

  git push origin main



================================================================================
