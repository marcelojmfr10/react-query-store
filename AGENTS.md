# AGENTS.md — 03-react-query-store

Tienda con consultas, prefetch y mutaciones optimistas.

## Stack

- React 18.2.0
- Vite 4.4.5
- TypeScript 5.0.2
- Tailwind CSS 3.3.3
- TanStack Query 5.90.2
- React Router 6.14.2
- Axios 1.12.2
- React Hook Form 7.64.0

## Comandos

Gestor de paquetes: `npm`.

| Comando | Ejecuta |
|---|---|
| `npm run dev` | `vite` |
| `npm run build` | `tsc && vite build` |
| `npm run lint` | `eslint . --ext ts,tsx --report-unused-disable-directives --max-warnings 0` |
| `npm run preview` | `vite preview` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/products/` | api, hooks, services, pages, components |
| `src/plugins/` | TanStackProvider |
| `src/router/` | Rutas |

## Arquitectura

- hook → service → axios → json-server (`04-fake-api-store`).

## Convenciones

- UI con NextUI.

## Precauciones

- Requiere `04-fake-api-store` en puerto 3100.

Más detalle en [README.md](./README.md).
