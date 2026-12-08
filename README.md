# 03-react-query-store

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

## Arquitectura

- hook → service → axios → json-server (`04-fake-api-store`).

### Estructura

| Ruta | Contenido |
|---|---|
| `src/products/` | api, hooks, services, pages, components |
| `src/plugins/` | TanStackProvider |
| `src/router/` | Rutas |

## Puesta en marcha

```bash
npm install
npm run dev
```

## Scripts

| Comando | Ejecuta |
|---|---|
| `npm run dev` | `vite` |
| `npm run build` | `tsc && vite build` |
| `npm run lint` | `eslint . --ext ts,tsx --report-unused-disable-directives --max-warnings 0` |
| `npm run preview` | `vite preview` |

## Notas

- Requiere `04-fake-api-store` en puerto 3100.
