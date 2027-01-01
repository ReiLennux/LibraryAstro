# 📖 LibraryAstro — Biblioteca web con Astro, Vue y Tailwind

<div align="center">

[![Astro](https://img.shields.io/badge/Astro-5-BC52EE?style=for-the-badge&logo=astro&logoColor=white)](https://astro.build)
[![Vue](https://img.shields.io/badge/Vue-3-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white)](https://vuejs.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Deno](https://img.shields.io/badge/Deno-2-000000?style=for-the-badge&logo=deno&logoColor=white)](https://deno.com)
[![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)](https://github.com/features/actions)

**Interfaz web de biblioteca que consume dos API REST externas y se despliega en Deno Deploy.**

</div>

---

## 📖 Descripción

LibraryAstro es una aplicación web con enfoque pixel-art que permite listar y consultar libros y autores, y crear nuevos registros mediante formularios. Las páginas se construyen con Astro en modo servidor y las secciones interactivas se implementan como islas de Vue. Las peticiones HTTP se hacen directamente desde los componentes Vue contra los servicios `AutorLibro` y `LibroMaterial`.

---

## ✨ Características destacadas

- **Catálogo de libros**: página principal con listado de libros y acceso directo al detalle.
- **Detalle por ID**: ruta dinámica para consultar un libro por `libreriaMateriaId`.
- **Gestión de autores**: listado, detalle por `autorLibroId` y formulario de alta.
- **Alta de libros**: formulario que carga la lista de autores y registra el libro con el autor seleccionado.
- **Islas de Vue**: contenido asíncrono con `server:defer` y formularios con `client:load`.
- **Interfaz oscura**: Tailwind CSS 4, Flowbite y recursos gráficos propios.
- **Renderizado en servidor**: `output: 'server'` con adaptador de Deno.
- **Despliegue automático**: GitHub Actions publica en Deno Deploy en cada push o Pull Request a `master`.

---

## 🏗️ Arquitectura y estructura

```text
src/
├── assets/              # Imágenes y GIF usados en las portadas y tarjetas
├── components/          # Islas Vue y navbar de Astro
│   ├── AuthorContent.vue
│   ├── AuthorDetails.vue
│   ├── AuthorForm.vue
│   ├── BookContent.vue
│   ├── BookDetails.vue
│   ├── BookForm.vue
│   └── navbar.astro
├── layouts/
│   └── Layout.astro     # HTML base, Flowbite desde CDN y navbar
├── lib/
│   └── api.ts           # Interfaz Book
├── pages/               # Rutas de Astro
│   ├── index.astro
│   ├── [libreriaMateriaId].astro
│   ├── create-book.astro
│   └── Authors/
│       ├── index.astro
│       ├── create-author.astro
│       └── AuthorDetails/[autorLibroId].astro
└── styles/
    └── global.css       # Tailwind
```

- `src/pages` define las rutas y carga los layouts.
- Los componentes Vue contienen las consultas `fetch` y la lógica de presentación.
- `Layout.astro` incluye la barra de navegación, el favicon y los recursos de Flowbite.
- La configuración de Astro está en `astro.config.mjs` con integración de Vue, plugin de Tailwind y adaptador `@deno/astro-adapter`.

---

## 🗺️ Rutas

| Ruta | Página | Descripción |
| --- | --- | --- |
| `/` | `index.astro` | Catálogo de libros con botón para añadir libro |
| `/[libreriaMateriaId]` | `[libreriaMateriaId].astro` | Detalle de un libro |
| `/create-book` | `create-book.astro` | Formulario de alta de libro |
| `/Authors` | `Authors/index.astro` | Listado de autores con botón para añadir autor |
| `/Authors/AuthorDetails/[autorLibroId]` | `Authors/AuthorDetails/[autorLibroId].astro` | Detalle de un autor |
| `/Authors/create-author` | `Authors/create-author.astro` | Formulario de alta de autor |

---

## 🔌 API y configuración

Las URL están escritas directamente en los componentes; no hay variables de entorno ni capa de servicios centralizada.

| Servicio | URL base | Componentes que la usan |
| --- | --- | --- |
| Autores (`AutorLibro`) | `https://lenn343.bsite.net/api/AutorLibro` | `AuthorContent.vue`, `AuthorDetails.vue`, `AuthorForm.vue`, `BookForm.vue` |
| Libros (`LibroMaterial`) | `https://lenn343.somee.com/api/LibroMaterial` | `BookContent.vue`, `BookDetails.vue`, `BookForm.vue` |

Operaciones usadas:

- `GET /api/LibroMaterial/`: lista de libros.
- `GET /api/LibroMaterial/{id}`: detalle de libro.
- `POST /api/LibroMaterial/`: crea un libro.
- `GET /api/AutorLibro/`: lista de autores (también se usa para poblar el selector del formulario de libros).
- `GET /api/AutorLibro/{id}`: detalle de autor.
- `POST /api/AutorLibro`: crea un autor.

Para apuntar a otra API, edita las URL en los seis componentes listados.

---

## 🛠️ Tecnologías principales

- Astro 5 con `output: 'server'`.
- Vue 3 mediante `@astrojs/vue`.
- Tailwind CSS 4 con `@tailwindcss/vite`.
- Flowbite 3 cargado desde CDN en el layout.
- TypeScript 5 y `@types/lodash`.
- `@deno/astro-adapter` y Deno 2 para el servidor.
- GitHub Actions y `denoland/deployctl`.

---

## ⚙️ Configuración y ejecución local

### 1. Requisitos previos

- Node.js 20 o superior.
- npm.
- Deno 2 solo si vas a ejecutar `npm run preview` o desplegar manualmente.

### 2. Instalar dependencias

```bash
npm install
```

### 3. Ejecutar en desarrollo

```bash
npm run dev
```

Astro inicia el servidor en el puerto indicado en la consola, por defecto `4321`.

### Scripts disponibles

| Script | Comando | Descripción |
| --- | --- | --- |
| `dev` | `astro dev` | Servidor de desarrollo con recarga |
| `build` | `astro build` | Genera el sitio y el servidor en `dist/` |
| `preview` | `deno run --allow-net --allow-read --allow-env ./dist/server/entry.mjs` | Sirve la build con Deno |
| `astro` | `astro` | Ejecuta la CLI de Astro |

---

## 🚀 Despliegue continuo

El workflow [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) se dispara en `push` y `pull_request` hacia `master`:

1. Clona el repositorio.
2. Instala Deno `v2.x` y Node.js LTS.
3. Ejecuta `npm install` y `npm run build`.
4. Sube `dist/` a Deno Deploy con `denoland/deployctl`, proyecto `lenn-libraryastr-48`, entrypoint `server/entry.mjs`.

El job necesita `permissions: id-token: write` para autenticar contra Deno Deploy.

---

## 📌 Alcance y limitaciones

- No hay pruebas automatizadas ni linter configurado.
- Las URL de las API están fijadas en el código y se repiten en varios componentes.
- Las operaciones POST no manejan errores de red de forma centralizada.
- El detalle de libro tiene un bloque de consulta de autor comentado.
- `src/lib/api.ts` solo declara la interfaz `Book`; no es una capa de acceso a datos.
- El repositorio no declara licencia.
