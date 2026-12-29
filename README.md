# Plan nutricional: versión web instalable

Esta carpeta contiene la app completa como web instalable (PWA). Se sube a cualquier hosting estático, y en el iPhone o en Android se instala desde el navegador. Funciona sin conexión.

## Publicarla gratis en GitHub Pages

1. En GitHub, crea un repositorio nuevo. Por ejemplo, `plan-nutricional`. En el plan gratuito tiene que ser público.
2. Entra en **Add file → Upload files** y arrastra **el contenido** de esta carpeta, no la carpeta entera. Tiene que quedar `index.html` en la raíz. Confirma con **Commit changes**.
3. Ve a **Settings → Pages**. En **Source** elige **Deploy from a branch**, la rama `main` y la carpeta `/ (root)`. Pulsa **Save**.
4. En uno o dos minutos la app estará en `https://TU-USUARIO.github.io/plan-nutricional/`.

También sirve cualquier otro hosting estático, como Netlify, Cloudflare Pages o tu propio servidor. Solo hace falta HTTPS para que se pueda instalar.

## Instalarla en el móvil

- **iPhone:** abre la URL en **Safari** → botón Compartir → **Añadir a pantalla de inicio**.
- **Android:** abre la URL en **Chrome** → menú ⋮ → **Instalar aplicación**.

## Datos

- Cada móvil guarda sus propios datos: perfil, comidas, pesajes y coach. Dos personas pueden usar la misma URL, cada una en su teléfono, sin mezclar datos.
- Antes de cambiar de móvil o de navegador, haz una copia en **Objetivo → Copia de seguridad → Exportar mis datos**. En el móvil nuevo, usa **Importar copia**.
- La URL es pública, pero tus datos no salen del teléfono.

## Diferencias con la versión dentro de Claude

| | Versión web | Versión en Claude |
|---|---|---|
| Menú, semana, compra, PDF, sustituciones | Sí | Sí |
| Coach automático con pesajes | Sí | Sí |
| Funciona sin conexión | Sí | No |
| Sincronización entre dispositivos | Con copia manual | Automática |
| Chat con el coach (IA) | No | Sí |
| Compra conjunta entre dos personas | No | Sí |

## Actualizar

Sustituye los archivos del repositorio por los de una versión nueva. La app se actualiza sola la próxima vez que se abra con conexión.
