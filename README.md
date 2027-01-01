# LibraryAstro

Interfaz web para gestionar una biblioteca con Astro, Vue y Tailwind CSS. Permite listar y consultar libros y autores, crear libros y autores y consumir una API REST externa. El sitio se renderiza en servidor con el adaptador de Deno y se despliega en Deno Deploy mediante GitHub Actions.

## Funcionalidades

- Catálogo de libros en la página principal, con detalle por `libreriaMateriaId`.
- Listado de autores y detalle por `autorLibroId`.
- Formularios para crear libros y autores.
- Consumo de dos APIs externas: `AutorLibro` y `LibroMaterial`.
- Interfaz con islas de Vue dentro de Astro, Tailwind CSS 4 y Flowbite.
- Despliegue automático en Deno Deploy al hacer push o Pull Request contra `master`.

## Tecnologías

- Astro 5 con `output: 'server'`.
- Vue 3 mediante `@astrojs/vue`.
- Tailwind CSS 4 y Flowbite.
- TypeScript 5.
- Adaptador `@deno/astro-adapter` y Deno 2 para ejecutar el servidor.
- GitHub Actions con `denoland/deployctl`.

## Requisitos

- Node.js 20 o superior y npm.
- Deno 2 solo si vas a ejecutar la compilación de servidor con `npm run preview` o desplegar manualmente.

## Instalación y desarrollo

```bash
npm install
npm run dev
```

El servidor de desarrollo de Astro inicia en el puerto indicado en la consola (por defecto `4321`).

## Scripts

- `npm run dev`: inicia Astro en modo desarrollo.
- `npm run build`: genera el sitio y el servidor en `dist/`.
- `npm run preview`: ejecuta `deno run --allow-net --allow-read --allow-env ./dist/server/entry.mjs`.
- `npm run astro`: ejecuta la CLI de Astro.

## Rutas

- `/`: catálogo de libros.
- `/[libreriaMateriaId]`: detalle de un libro.
- `/create-book`: formulario para crear un libro.
- `/Authors`: listado de autores.
- `/Authors/AuthorDetails/[autorLibroId]`: detalle de un autor.
- `/Authors/create-author`: formulario para crear un autor.

## Estructura

```text
src/
├── assets/          # Imágenes y GIF usados en la interfaz
├── components/      # Componentes Vue y navbar de Astro
│   ├── AuthorContent.vue
│   ├── AuthorDetails.vue
│   ├── AuthorForm.vue
│   ├── BookContent.vue
│   ├── BookDetails.vue
│   ├── BookForm.vue
│   └── navbar.astro
├── layouts/         # Layout base de Astro
├── lib/             # Tipos compartidos (Book)
├── pages/           # Rutas y páginas Astro
└── styles/          # Estilos globales
```

## API y configuración

Las peticiones se hacen con `fetch` desde los componentes Vue. Las URL están escritas directamente en el código:

- Autores: `https://lenn343.bsite.net/api/AutorLibro/` y `https://lenn343.bsite.net/api/AutorLibro/{id}`.
- Libros: `https://lenn343.somee.com/api/LibroMaterial/` y `https://lenn343.somee.com/api/LibroMaterial/{id}`.

No hay variables de entorno en el proyecto. Para apuntar a otra API, edita las URL en `src/components/AuthorContent.vue`, `AuthorDetails.vue`, `AuthorForm.vue`, `BookContent.vue`, `BookDetails.vue` y `BookForm.vue`.

El archivo `src/lib/api.ts` solo declara la interfaz `Book`; las llamadas HTTP están en los componentes.

## Despliegue

El workflow `.github/workflows/deploy.yml` se ejecuta en `push` y `pull_request` hacia `master`. Instala Deno 2 y Node.js, ejecuta `npm install` y `npm run build`, y publica `dist/` con `denoland/deployctl` en el proyecto `lenn-libraryastr-48`.

La configuración de Astro usa `output: 'server'` y el adaptador de Deno. El README original menciona despliegue con `deno.dev` y un servidor `somee` para la API.

## Alcance y limitaciones

- No hay pruebas automatizadas ni linter configurado.
- Las URL de las APIs están fijadas en el código y no existe capa de servicios centralizada.
- El repositorio no declara licencia.
