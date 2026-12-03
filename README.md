# Antigravity en GitHub

## Uso para todos

1. Clona este repo.
2. Instala Antigravity CLI:
   ```bash
   curl -fsSL https://antigravity.google/cli/install.sh | bash
   echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
   source ~/.bashrc
   ```
3. Autentícate con tu cuenta de Google:
   ```bash
   agy
   ```
4. Ejecuta una tarea:
   ```bash
   agy --print "Revisa el proyecto y crea un resumen"
   ```

## GitHub Actions

El workflow `.github/workflows/antigravity.yml` permite correr Antigravity desde la pestaña Actions de GitHub, sin instalar nada en tu PC.

## MCP de MichiHub

El archivo `mcp_config.json` conecta Antigravity con el servidor MCP de MichiHub en `https://michihub-mcp.cruzangelsaid34.workers.dev/mcp`.
