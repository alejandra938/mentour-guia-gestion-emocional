# Mi Guía de Gestión Emocional — Mentour

Pieza digital descargable, post-taller de la **Caminata de Poder**, para participantes del taller de inteligencia emocional. Permite marcar afirmaciones, diligenciar el plan de desarrollo (modelo 70-20-10), y descargar una copia diligenciada en `.html`.

## Estructura del proyecto

```
mentour-guia-deploy/
├── index.html       ← la guía completa (HTML + CSS + JS, todo en un archivo)
├── vercel.json       ← configuración de despliegue para Vercel
├── .gitignore
└── README.md
```

No requiere build step, dependencias ni framework — es HTML estático puro. Vercel lo sirve directamente.

## Cómo funciona

- Las participantes abren el link público.
- Marcan afirmaciones (✓ / ★) y diligencian el plan de desarrollo en el navegador.
- Al hacer clic en **"Descargar mi guía"**, el navegador genera y descarga un `.html` con todas sus respuestas guardadas — sin pasar por ningún servidor. No hay base de datos ni se almacenan datos personales en ningún backend.

---

## Instrucciones de despliegue

### 1. Crear el repositorio en GitHub

1. Entra a [github.com](https://github.com) e inicia sesión.
2. Clic en **New repository** (esquina superior derecha → ícono `+` → *New repository*).
3. Nombre sugerido: `mentour-guia-gestion-emocional`.
4. Visibilidad: **Public** (Vercel lo despliega gratis) o **Private** si tu plan de Vercel lo permite.
5. No marques "Add a README" (ya tienes uno). Clic en **Create repository**.

### 2. Subir los archivos

**Opción A — Interfaz web de GitHub (más simple, sin terminal):**

1. En tu nuevo repositorio vacío, clic en **uploading an existing file**.
2. Arrastra los 4 archivos de esta carpeta (`index.html`, `vercel.json`, `.gitignore`, `README.md`).
3. Escribe un mensaje de commit, por ejemplo: `Primera versión de la guía`.
4. Clic en **Commit changes**.

**Opción B — Terminal (si tienes git instalado):**

```bash
cd mentour-guia-deploy
git init
git add .
git commit -m "Primera versión de la guía"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/mentour-guia-gestion-emocional.git
git push -u origin main
```

Reemplaza `TU-USUARIO` por tu usuario de GitHub.

### 3. Conectar con Vercel

1. Entra a [vercel.com](https://vercel.com) e inicia sesión (puedes usar tu cuenta de GitHub directamente).
2. Clic en **Add New... → Project**.
3. Busca y selecciona el repositorio `mentour-guia-gestion-emocional`. Si no aparece, clic en **Adjust GitHub App Permissions** y autoriza acceso al repo.
4. Vercel detectará automáticamente que es un sitio estático (Framework Preset: **Other**). No necesitas tocar nada en *Build & Output Settings*.
5. Clic en **Deploy**.
6. En menos de un minuto tendrás una URL pública tipo:
   `https://mentour-guia-gestion-emocional.vercel.app`

### 4. (Opcional) Dominio personalizado

Si quieres algo como `guia.mentour.co`:

1. En el proyecto de Vercel, ve a **Settings → Domains**.
2. Añade el dominio o subdominio deseado.
3. Vercel te dará un registro DNS (tipo `CNAME` o `A`) para agregar en tu proveedor de dominio (donde tengas registrado mentour.co).
4. La propagación puede tardar desde minutos hasta 24 horas.

### 5. Actualizaciones futuras

Cada vez que quieras actualizar el contenido de la guía:

- **Opción web:** edita `index.html` directamente desde GitHub (ícono de lápiz ✏️ sobre el archivo) y haz commit.
- **Opción terminal:** edita el archivo localmente, luego:
  ```bash
  git add .
  git commit -m "Actualización de contenido"
  git push
  ```

Vercel redesplegará automáticamente en cada `push` a la rama `main` — no necesitas hacer nada más en Vercel.

---

## Notas técnicas

- El archivo usa la tipografía **Outfit** de Google Fonts (carga vía CDN); si no hay internet, el navegador usa una tipografía de respaldo del sistema sin afectar el diseño ni los colores.
- La función de descarga funciona enteramente en el navegador del usuario (no requiere servidor ni backend).
- Compatible con los navegadores modernos: Chrome, Safari, Edge, Firefox.
