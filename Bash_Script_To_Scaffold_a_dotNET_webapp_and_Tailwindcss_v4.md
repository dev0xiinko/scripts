## .NET WebApp + TailwindCSS v4 Scaffold Script

This script creates a new ASP.NET Core Razor Pages web app and wires up TailwindCSS v4 using the CSS-first API.

- Creates a `dotnet new webapp` project.
- Adds TailwindCSS v4 (`tailwindcss` + `@tailwindcss/cli`) via npm.
- Configures `wwwroot/css/app.css` with Tailwind v4 `@import`/`@source`.
- Links `wwwroot/css/output.css` in `_Layout.cshtml`.
- Builds the initial Tailwind CSS.

### Script

```bash
#!/usr/bin/env bash
set -euo pipefail

# Usage: dotnet-webapp-tailwind MyProjectName
PROJECT_NAME="${1:-simple-site}"

echo "Creating .NET Razor Pages web app: $PROJECT_NAME"
dotnet new webapp -n "$PROJECT_NAME"

cd "$PROJECT_NAME"

echo "Initializing npm and installing TailwindCSS v4..."
npm init -y >/dev/null 2>&1 || true
npm install -D tailwindcss @tailwindcss/cli

echo "Creating Tailwind entry CSS at wwwroot/css/app.css..."
mkdir -p wwwroot/css

cat > wwwroot/css/app.css <<'EOF'
@import "tailwindcss";

@source "../../Pages/**/*.cshtml";
@source "../../Views/**/*.cshtml";
@source "../**/*.html";
EOF

echo "Updating package.json scripts and devDependencies via Node..."
node <<'EOF'
const fs = require('fs');

const path = 'package.json';
const pkg = JSON.parse(fs.readFileSync(path, 'utf8'));

pkg.scripts = pkg.scripts || {};
pkg.scripts["build:css"] = "npx @tailwindcss/cli -i ./wwwroot/css/app.css -o ./wwwroot/css/output.css";
pkg.scripts["watch:css"] = "npx @tailwindcss/cli -i ./wwwroot/css/app.css -o ./wwwroot/css/output.css --watch";

pkg.devDependencies = pkg.devDependencies || {};
pkg.devDependencies["tailwindcss"] = pkg.devDependencies["tailwindcss"] || "latest";
pkg.devDependencies["@tailwindcss/cli"] = pkg.devDependencies["@tailwindcss/cli"] || "latest";

fs.writeFileSync(path, JSON.stringify(pkg, null, 2));
EOF

LAYOUT_FILE="Pages/Shared/_Layout.cshtml"
if [ -f "$LAYOUT_FILE" ]; then
  echo "Wiring Tailwind output.css into $LAYOUT_FILE..."
  if ! grep -q "css/output.css" "$LAYOUT_FILE"; then
    # Insert output.css link right after the site.css link
    sed -i 's#<link rel="stylesheet" href="~/css/site.css" asp-append-version="true" />#<link rel="stylesheet" href="~/css/site.css" asp-append-version="true" />\n    <link rel="stylesheet" href="~/css/output.css" />#' "$LAYOUT_FILE"
  fi
else
  echo "Warning: $LAYOUT_FILE not found; skipping layout wiring."
fi

echo "Building Tailwind CSS..."
npm run build:css

echo
echo "Done!"
echo "Project created in: $(pwd)"
echo "Next steps:"
echo "  1) cd \"$PROJECT_NAME\""
echo "  2) Run: npm run watch:css   # during development"
echo "  3) Run: dotnet run         # start the web app"
```

### How to install globally on Linux

1. Save the script, for example:

   ```bash
   mkdir -p ~/bin
   nano ~/bin/dotnet-webapp-tailwind
   # paste the script above, save and exit
   chmod +x ~/bin/dotnet-webapp-tailwind
   ```

2. Ensure `~/bin` is on your `PATH` (add this to `~/.bashrc` if needed):

   ```bash
   export PATH="$HOME/bin:$PATH"
   ```

3. Use it anywhere:

   ```bash
   dotnet-webapp-tailwind MyNewSite
   cd MyNewSite
   dotnet run
   ```

