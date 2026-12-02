# Cinext – ETELE Cinema Megrendelőlap Kitöltő

## Telepítés és használat külső felületen
1. Csomagold ki a ZIP fájlt egy tetszőleges mappába.
2. Az `index.html` önálló, azonnal futtatható alkalmazás. Feltölthető közvetlenül **Netlify**, **Vercel**, **GitHub Pages**, **Firebase Hosting** vagy saját szerverre.
3. **Google Gemini API kulcs beállítása:**
   - Az alkalmazás jobb felső sarkában található **API kulcs** gombbal megadhatsz egy saját Google AI Studio API kulcsot, vagy beírhatod a `DEFAULT_EMBEDDED_API_KEY` változóba.
4. **Fő funkciók:**
   - E-mail levelezések, ajánlatok és több tételsoros, eltérő ÁFA-kulcsú számlák AI feldolgozása.
   - 1., 2. és 3. számú melléklet egyedi kiválasztása és élő A4 előnézete.
   - Word (`.doc/.docx`) és A4 PDF export.
## Hozzáférés-védelem és élesítés (2026-12-02-től: Cloudflare Pages)
- Élő cím: **https://megrendelo.domapp.link** (a domapp.link indítólapjáról is elérhető).
- Hosting: Cloudflare Pages, `megrendelo` projekt, GitHubhoz kötve: az alapértelmezett ág (`claude/confident-johnson-nse4v4`) minden
  commitja automatikusan élesedik; kimeneti mappa: `public`, nincs build-parancs.
- **Jelszavas kapu:** `functions/_middleware.js` (közös a domapp.link appjaival; forrás: `Doemper23/domapp`, `gate/_middleware.js`).
  Csak jelszó kell; a jelszó a Supabase `public.app_gates` táblájában van (bcrypt, app kulcs: `megrendelo`), és a
  **domapp.link admin menüjében** állítható. 10 hibás próbálkozás után 15 percre lezár. A Pages-projekt környezeti
  változói: `GATE_APP`, `GATE_LABEL`, `GATE_SECRET` (titkos).
- A korábbi Netlify-változat (`netlify/edge-functions/auth.ts`, Basic Auth) már nincs használatban; a Netlify-projekt tartalék.
