# Demo Tailwind

A beginner-friendly Tailwind CSS v4 practice page. It demonstrates responsive utility classes and custom utilities created with `@utility`.

## Requirements
- Node.js and npm
- VS Code (recommended)

## Run locally
1. Open this folder in VS Code.
2. Open the terminal in this folder.
3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the Tailwind watcher:

   ```bash
   npm run dev
   ```

5. Keep the terminal running, then open `index.html` with the VS Code Live Server extension.

Tailwind generates `output.css` automatically. It is intentionally ignored by Git; anyone cloning the repository can regenerate it with `npm install` and `npm run dev`.

## Production CSS
Run `npm run build` to generate a minified `output.css`.
