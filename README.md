# AI Landing Page

Landing page estática para presentar **[Nombre del producto]**, una herramienta de IA que [qué hace en una frase: p. ej. "resume documentos largos en segundos"].

🔗 **Demo en vivo:** https://TU-USUARIO.github.io/ai-landing-page/

![Captura de la landing](./assets/screenshot.png)

---

## ✨ Características

- **Diseño responsive**: se adapta a móvil, tablet y escritorio.
- **Sin dependencias**: HTML, CSS y JavaScript puros, sin frameworks ni build.
- **Rápida**: carga en menos de 1 s y obtiene una buena puntuación en Lighthouse.
- **Modo claro / oscuro** según la preferencia del sistema.
- **Formulario de contacto** (vía [Formspree](https://formspree.io) o similar).

## 🗂️ Estructura del proyecto

```
ai-landing-page/
├── index.html          # Página principal
├── css/
│   └── style.css       # Estilos
├── js/
│   └── main.js         # Interacciones (menú, scroll, formulario)
├── assets/
│   ├── logo.svg
│   ├── favicon.ico
│   └── screenshot.png
├── .nojekyll           # Evita que GitHub Pages procese el sitio con Jekyll
└── README.md
```

## 🚀 Ver en local

No hace falta instalar nada. Clona el repo y abre `index.html`, o levanta un servidor local para que las rutas se comporten igual que en producción:

```bash
git clone https://github.com/TU-USUARIO/ai-landing-page.git
cd ai-landing-page

# Opción A: Python
python -m http.server 8000

# Opción B: Node
npx serve .
```

Después abre http://localhost:8000.

## 🌐 Despliegue en GitHub Pages

1. Ve a **Settings → Pages**.
2. En *Source* elige **Deploy from a branch** → rama `main` → carpeta `/ (root)`.
3. Guarda. En uno o dos minutos la web estará en `https://TU-USUARIO.github.io/ai-landing-page/`.

Cada `git push` a `main` vuelve a publicar la web automáticamente.

> **Nota:** usa rutas relativas (`./css/style.css`) y no absolutas (`/css/style.css`), porque el sitio cuelga de `/ai-landing-page/` y no de la raíz del dominio.

## 🎨 Personalización

| Qué cambiar          | Dónde                                    |
|----------------------|------------------------------------------|
| Textos y secciones   | `index.html`                             |
| Colores y tipografía | Variables CSS al inicio de `css/style.css` |
| Logo y favicon       | `assets/`                                |
| Destino del formulario | Atributo `action` del `<form>` en `index.html` |

## 🛠️ Tecnologías

- HTML5
- CSS3 (Flexbox, Grid, variables CSS)
- JavaScript (ES6+)
- GitHub Pages

## 🗺️ Roadmap

- [x] Estructura base y hero
- [ ] Sección de precios
- [ ] Testimonios
- [ ] Analítica respetuosa con la privacidad (p. ej. Plausible)
- [ ] Dominio propio

## 📄 Licencia

Distribuido bajo licencia MIT. Consulta [`LICENSE`](./LICENSE) para más información.

## 📬 Contacto

**Tu nombre**: [@tu-usuario](https://github.com/TU-USUARIO) · tu@email.com
