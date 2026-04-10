# UMAYOR-NQBT1003-Proyecto

Proyecto web para **NQBT1003** desarrollado con **Next.js**, orientado a la conversión entre distintas unidades de medida. El contenido visible sugiere una calculadora académica o de apoyo para ejercicios.

## Qué contiene

- **app/page.tsx**: lógica principal de la interfaz y de las conversiones.
- **app/layout.tsx** y **app/globals.css**: estructura y estilos base.
- **components/**: componentes auxiliares de la interfaz.
- **hooks/**: hooks reutilizables.
- **lib/utils.ts**: utilidades del proyecto.
- **public/**: recursos estáticos e imágenes de marcador.
- **package.json**: scripts y dependencias.
- **tailwind.config.ts**, `postcss.config.mjs`, `next.config.mjs`, `tsconfig.json`: configuración del entorno.

## Qué hace la aplicación

Según `app/page.tsx`, el proyecto permite convertir entre unidades de:

- masa,
- volumen,
- distancia,
- densidad,
- presión,
- tiempo,
- fuerza,
- energía.

La interfaz está construida con componentes React y estilos basados en Tailwind.

## Cómo ejecutarlo

Se recomienda usar **pnpm**, porque el repositorio incluye `pnpm-lock.yaml`.

```bash
pnpm install
pnpm dev
```

Luego abrir `http://localhost:3000` en el navegador.

Si no tienes `pnpm`, puedes instalarlo con:

```bash
npm install -g pnpm
```

## Observaciones

Ya existía un README en el repositorio, pero este fue reemplazado por una versión más alineada con el nombre actual del proyecto y con el contenido real presente en la estructura.
