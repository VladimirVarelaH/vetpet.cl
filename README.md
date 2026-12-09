# Veterinario a Domicilio · Landing

Sitio estático (HTML + CSS, sin build) listo para GitHub Pages.

## Publicar en GitHub Pages

```bash
git init && git add . && git commit -m "Landing veterinario a domicilio"
git branch -M main
git remote add origin git@github.com:<usuario>/<repo>.git
git push -u origin main
```

Luego en GitHub: **Settings → Pages → Source: Deploy from a branch → main / (root)**.

Dominio propio (ej. `vetpet.cl`): crea un archivo `CNAME` con el dominio y configura el DNS
(registros A a 185.199.108.153, .109, .110, .111 o CNAME `www` → `<usuario>.github.io`).

## Editar

- Textos y enlaces: `index.html` (número de WhatsApp: `56988890530`).
- Colores y estilos: variables al inicio de `styles.css`.
- Imágenes: carpeta `assets/`.
