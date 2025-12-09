# monorepo-nextjs-npm-workspaces - PRISTINE

This monorepo contains pristine versions of React/Next.js packages without any known vulnerabilities.

## Project Type
npm workspaces monorepo with Next.js web app and shared package

## Variant: pristine

### Workspace Structure
- **Root**: npm workspaces configuration
- **packages/web**: Next.js application with vulnerable/pristine Next.js and React versions
- **packages/shared**: Shared utility library used by the web application

### Dependencies (packages/web)
```json
{
  "nextVersion": "^15.5.7",
  "reactVersion": "^18.3.1",
  "reactDomVersion": "^18.3.1"
}
```

## Testing

To check for vulnerabilities:
```bash
npm test
```

To apply fixes:
```bash
npm run fix
```

## Setup

```bash
npm install
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000) with your browser.

## Workspace Commands

- `npm run dev --workspace=web` - Run dev server for web package
- `npm run build --workspace=web` - Build web package
- `npm run <cmd> --workspace=shared` - Run command in shared package
