# Beacon

A minimal Svelte single-page app for testing static deploys through **Bunny Magic Containers**.

## Scripts

```bash
npm install
npm run dev      # local preview
npm run build    # output → dist/
npm run preview  # serve the production build
```

## Bunny static deploy

| Setting        | Value            |
|----------------|------------------|
| Build command  | `npm run build`  |
| Output dir     | `dist`           |
| Node           | 20+ recommended  |

If the page loads after a push, your Magic Containers static pipeline is working.
