# InfoTek

Plataforma de comercio electrónico especializada en tecnología, inspirada en referentes como Amazon y PcComponentes. Proyecto personal y académico de **Dani Cabello** ([dxnyy55](https://github.com/dxnyy55)).

Catálogo dinámico de productos tecnológicos — CPU, GPU, RAM, placas base, almacenamiento, PC, electrodomésticos y consolas — con filtros, buscador, favoritos y comparador, además de gráficos interactivos con el historial de precios de cada artículo.

## Qué hace

- **Catálogo dinámico:** productos ordenados por categoría, con precio, precio anterior, stock, marca, imágenes, descripción, especificaciones y valoración.
- **Filtros y buscador:** por precio, categoría y marca.
- **Favoritos:** guardar y quitar productos favoritos por usuario.
- **Comparador de productos:** comparar artículos lado a lado.
- **Historial de precios:** gráficos interactivos (Chart.js / ApexCharts) con la evolución del precio de cada producto.
- **Cuentas de usuario:** registro e inicio de sesión con contraseñas cifradas con bcrypt.
- **Recuperación de contraseña:** código de 6 dígitos enviado por correo, válido 10 minutos, y cambio de contraseña cifrada.
- **Despliegue en producción:** backend preparado para Render, con puerto dinámico (`PORT`) y conexión a MongoDB Atlas.

## Stack

- **Frontend:** HTML, CSS y JavaScript modular, componentes propios. Páginas en `frontend/paginas`, estilos en `frontend/estilos`, librerías en `frontend/libs` e imágenes en `frontend/recursos`.
- **Backend:** Node.js con Express 5, en `backend/server.js`.
- **Base de datos:** MongoDB con Mongoose. Modelos en `backend/models`: `Producto` (colección `Products`), `User` y `Favorito`.
- **Auth y correo:** `bcryptjs` para cifrar contraseñas y `nodemailer` para el correo de recuperación.
- **Otros:** `cors`, `dotenv`. Despliegue en Render.

## API

Base: `/api`

| Método | Ruta | Descripción |
| --- | --- | --- |
| GET | `/api/productos` | Todos los productos, ordenados por categoría |
| GET | `/api/productos/:id` | Un producto por ID |
| POST | `/api/auth/registro` | Registro de usuario |
| POST | `/api/auth/login` | Inicio de sesión |
| POST | `/api/auth/enviar-codigo` | Envía el código de recuperación por correo |
| POST | `/api/auth/verificar-codigo` | Verifica el código de 6 dígitos |
| POST | `/api/auth/recover-password` | Cambia la contraseña |
| GET | `/api/favoritos/:usuarioId` | Favoritos de un usuario |
| POST | `/api/favoritos` | Añade un favorito |
| DELETE | `/api/favoritos` | Elimina un favorito |

El servidor también sirve las imágenes en `/recursos` y hace un ping periódico a MongoDB para mantener activa la conexión en el plan gratuito.

## Estructura

```text
InfoTek/
├── frontend/
│   ├── paginas/      # Páginas de la tienda
│   ├── estilos/      # CSS
│   ├── libs/         # Librerías de gráficos
│   └── recursos/     # Imágenes de productos
├── backend/
│   ├── server.js     # Express, MongoDB y rutas API
│   ├── routes/       # productos.routes.js, authRoutes.js, favoritos.routes.js
│   └── models/       # producto.model.js, User.js, Favorito.js
├── database/
│   └── migrations/   # Migraciones de datos
├── package.json      # Dependencias del backend (infotek-backend)
└── README.md
```

## Cómo arrancarlo en local

1. Clona el repositorio y entra en él:

```bash
git clone https://github.com/dxnyy55/InfoTek.git
cd InfoTek
```

2. Instala las dependencias:

```bash
npm install
```

3. Crea un archivo `backend/.env` con tus valores (nunca subas este archivo a Git):

```env
MONGO_URI=tu_uri_de_mongodb
PORT=3000
```

4. Arranca el backend:

```bash
node backend/server.js
```

5. Abre el frontend con un servidor estático local apuntando a `frontend/` (por ejemplo, con la extensión Live Server de VS Code o con `npx serve frontend`).

> **Seguridad:** las credenciales van siempre en variables de entorno (`.env`), nunca escritas directamente en el código ni subidas al repositorio.

## Estado

Proyecto finalizado en noviembre de 2026 y desplegado en Render. Se usa como proyecto principal en el portfolio de Dani Cabello, desarrollador web junior full-stack.
