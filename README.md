# Cortex Vision – Website

Static website for **Cortex Vision** (Agência de Marketing Digital).

**Domain:** www.cortexvisionagency.com  
**Stack:** Pure HTML + CSS (Tailwind-inspired custom design system)  
**Deployment:** Cloudflare Pages (GitHub)

## Pages
- `/` – Home
- `/sobre.html` – Sobre nós
- `/servicos.html` – Serviços
- `/portfolio.html` – Portfolio (placeholders)
- `/contacto.html` – Contacto + form

## How to deploy on Cloudflare Pages

1. Create a new GitHub repository and push this folder.
2. In Cloudflare Dashboard → Pages → Create project → Connect to Git.
3. Select the repo.
4. Build settings:
   - Framework preset: **None**
   - Build command: *(leave empty)*
   - Build output directory: `/` (or the root of the repo)
5. Add custom domain `www.cortexvisionagency.com` (already configured).

## Contact form
The form on `/contacto.html` currently points to a Formspree placeholder.  
Replace `YOUR_FORM_ID` with a real Formspree form ID, or switch to a Cloudflare Pages Function later.

## Brand
- Primary background: `#0A0F1C`
- Accent cyan: `#00B4D8`
- Logo: `/images/logo.jpg`

## Next steps (optional)
- Add real portfolio images
- Replace form with Cloudflare Pages Function
- Add simple admin later for content updates
