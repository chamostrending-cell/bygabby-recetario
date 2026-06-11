# Landing Page Brief — ByGabby Bakery Journal

## Brand
- **Nombre:** ByGabby Bakery Journal
- **Nicho:** Panadería casera / masa madre, en español. Marca editorial-social (no software).
- **Producto (esta página):** *Recetas de panadería en casa* — recetario gratis para hornear pan de verdad desde casa: masa madre, pan de campo y recetas con descarte.
- **Precio:** Gratis (lead magnet — se entrega por correo).
- **Resultado clave:** Hornear tu primer pan de masa madre en casa sin miedo, paso a paso, a tu ritmo.
- **Tráfico:** Cálido — su comunidad de Instagram. Mantener orden por defecto (Instructor + Prueba temprano).

## Audience avatar
Principiantes que quieren hornear en casa: tienen un horno normal, poco tiempo y mucho miedo a "arruinarlo". Ya guardan recetas que nunca hacen. Algunos tienen masa madre (o descarte) y no saben qué hacer con ella. Quieren acompañamiento cálido, no una clase técnica.

## Objections
1. "No tengo tiempo / la masa madre es mucho trabajo."
2. "Es muy difícil, se me va a arruinar."
3. "No tengo horno profesional ni ingredientes raros."

## Voice Profile
<VOICE>
Español, primera persona ("me equivoqué", "lo logré"), segunda persona cálida al lector ("¿tienes descarte?"). Íntima, paciente, honesta, educativa, cálida. Comparte, no vende. Sentence case en el cuerpo; títulos Playfair humanos. Emoji con cariño y moderación (🌾 🍞 ♡). Palabras ancla: paciencia · amor · proceso · fermento · masa madre · descarte · artesanal · hecho en casa · diario · aprender · documentar · pan de campo · pequeños pasos · grandes horneados. Em-dash cerrado (palabra—palabra). Nunca clínico ni corporativo.
</VOICE>

## Design system
ByGabby Bakery Journal (extraído del design bundle).
- Paleta 7 tonos: Crema #FAF6EF → Lino #F1E7D7 → Arena #E4D3B8 → Trigo #C9A84C → Arcilla #C28E66 → Café #8A6A49 → Chocolate #3D1F0D.
- Tipografía: Dancing Script (marca/flourish), Playfair Display (títulos, itálica cálida), Lato (cuerpo).
- Cards crema con hairline arena, radios suaves (22px), sombras cálidas chocolate, dingbats ✦ ❧ ♡ ❀.
- Assets: assets/banner-bakery-journal.jpg, assets/logo-monogram-g.jpg, assets/brand-cap-mockup.jpg.

## Offer Stack (Phase 1)
- **Promesa central:** Hornear tu primer pan de masa madre en casa — con paciencia y amor, no con presión.
- **Entregable:** Recetario digital gratis *Recetas de panadería en casa* (PDF/correo).
- **Stack:**
  1. Guía para despertar y cuidar tu masa madre (conoce a Carmencita) — [valor de referencia].
  2. 3 recetas base: pan de campo, pan de molde suave, y un dulce con descarte (tortitas).
  3. Calendario de fermentación "a tu ritmo" para horno casero.
  4. Mantras y notas de diario para no rendirte en el día 3.
- **Precio + justificación:** Gratis. Es lo que a Gabby le hubiera gustado tener cuando empezó.
- **Reversión de riesgo:** Sin compromiso. Te llega al correo; si no es para ti, te das de baja en un clic.
- **Bonus:** Acceso al diario de ByGabby — actualizaciones del fermento y recetas nuevas.
- **CTA único:** "Recibir el recetario gratis" (un solo campo: email).

## Status
- Mode: Full page (11 secciones LTO, adaptado a lead magnet gratuito). ✅ Construida.
- Archivos: `index.html`, `styles.css`, `assets/` (3 imágenes del bundle), `.claude/launch.json`.
- Email capture: TODO marcado (no-op). Cambiar `<form>` action o el handler JS por el endpoint real (Kit/Mailchimp/Formspree).
- Testimonios: marcados como placeholder `[Nombre]` — reemplazar por mensajes reales.
- Deploy: Pendiente. Bloqueador: no hay Node.js/Python instalado en la máquina (Vercel CLI y server local lo necesitan). git y winget sí están.
  - Opciones cuando quieras desplegar: (a) `winget install OpenJS.NodeJS` → `npx vercel --prod`; (b) arrastrar la carpeta a vercel.com/new; (c) repo en GitHub → import en Vercel.
- Live URL: [pendiente — dejado local]
- Preview local: abrir `index.html` directamente en el navegador (file://) — funciona sin servidor.
