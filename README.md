# tw-v1-sempere

Web promocional de un festival de música (**Aurora Fest**) hecha con **Vue 3** (Vite) y **Tailwind CSS 4**. Ejercicio TW-V1 de la tarea 1 (nivel fácil) de Desarrollo de Interfaces.

Muestra una cabecera a pantalla completa con degradado, una cuenta atrás hasta el festival, el cartel de artistas, la programación por días, las entradas y un pie con redes sociales. Es responsive (móvil, tablet y escritorio). Todos los datos (festival, artistas, programación, entradas) son de ejemplo y están en arrays al inicio de cada componente, fáciles de cambiar.

## Requisitos previos

- Node.js en versión LTS (Vite 8 necesita Node 20.19 o superior) y npm.
- Git.

## Instalación y ejecución

El proyecto está dentro de la carpeta `app/`.

1. Clonar el repositorio y entrar en la carpeta del proyecto:

   ```bash
   git clone <url-del-repositorio>
   cd tw-v1-sempere/app
   ```

2. Instalar las dependencias:

   ```bash
   npm install
   ```

3. Poner el proyecto en marcha en modo desarrollo:

   ```bash
   npm run dev
   ```

   Después hay que abrir en el navegador la dirección que indica la terminal (normalmente http://localhost:5173).

La carpeta `node_modules` no se sube al repositorio; se genera con `npm install`.

## Tecnologías

- Vue 3 con componentes de un solo archivo (SFC) y `<script setup>`
- Vite
- Tailwind CSS 4 con el plugin `@tailwindcss/vite`
- No hay CSS propio: solo clases de utilidad de Tailwind. El único CSS es `@import "tailwindcss";` en `src/style.css`.

## Estructura de componentes

```
app/src/
├── main.js              Punto de entrada; importa style.css
├── style.css            Solo @import "tailwindcss";
├── App.vue              Datos del festival y montaje de la página
└── components/
    ├── Cabecera.vue     Cabecera a pantalla completa con degradado, menú, nombre y fechas
    ├── CuentaAtras.vue  Cuenta atrás (días, horas, minutos y segundos)
    ├── Cartel.vue       Rejilla de artistas generada con v-for
    ├── Programacion.vue Programación por días con pestañas
    ├── Entradas.vue     Tarjetas de precios con la opción recomendada destacada
    └── PieDePagina.vue  Pie con redes sociales y año calculado con JavaScript
```

- **Paso de datos:** `App.vue` guarda el objeto `festival` y lo pasa por props: `Cabecera` recibe el objeto entero, `CuentaAtras` recibe la fecha (`fecha`) y `PieDePagina` el nombre (`nombre`).
- **Cuenta atrás:** `ref` con el tiempo restante, `setInterval` de 1 segundo creado en `onMounted` y eliminado en `onUnmounted`.
- **Rejillas responsive:** `grid` con `gap-*` y `sm:`, `md:`, `lg:`. El cartel pasa de 1 a 2 y a 4 columnas; las entradas de 1 a 3.
- **Degradados:** `bg-gradient-to-br`, `bg-gradient-to-b` y `bg-gradient-to-t` con `from-*`, `via-*` y `to-*`.
- **Clases dinámicas:** `:class` destaca la entrada recomendada (VIP), los cabezas de cartel y la pestaña activa.

## Ampliaciones realizadas

- **Pestañas por día** en `Programacion.vue`: el día activo se guarda en un `ref`, el contenido se obtiene con un `computed` y el cambio usa `<Transition>` con clases de Tailwind.
- **Animaciones:** `animate-bounce` en la flecha de la cabecera, `animate-pulse` en la etiqueta "Recomendada", y `transition` con `duration-*` en tarjetas y botones.

## Uso de inteligencia artificial

Parte del código se ha desarrollado con ayuda de **Claude Code** (Anthropic), revisándolo y probándolo paso a paso:

- Estructura inicial del proyecto, configuración de Tailwind y limpieza de la plantilla de Vite.
- `App.vue`: datos de ejemplo del festival y paso de props.
- `CuentaAtras.vue`: maquetación.
- `Programacion.vue`: maquetación.
- `PieDePagina.vue`: iconos SVG en línea.
- Ampliaciones: pestañas por día en `Programacion.vue` y animaciones.
- Este README.