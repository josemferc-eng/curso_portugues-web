# curso-portugues-web

Frontend web del proyecto `curso_portugues`, construido con [Astro](https://astro.build/).

## Requisitos

- [nvm](https://github.com/nvm-sh/nvm)
- Node fijado por proyecto en `.nvmrc` (`v24.12.0` al momento del bootstrap)
- [pnpm](https://pnpm.io/)

## Desarrollo

```sh
nvm use
pnpm install
pnpm dev
```

El servidor de desarrollo queda disponible en `http://localhost:4321`.

## Comandos

| Comando | Acción |
|---|---|
| `nvm use` | Usa la versión de Node definida en `.nvmrc` |
| `pnpm install` | Instala dependencias |
| `pnpm dev` | Inicia el servidor de desarrollo |
| `pnpm build` | Genera el build de producción en `dist/` |
| `pnpm preview` | Sirve el build localmente para revisión |

## Estado

Proyecto inicializado con la plantilla mínima de Astro. Pendiente conectar con el contenido del curso y definir funcionalidades de UI.
