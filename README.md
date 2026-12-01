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
## Hozzáférés-védelem (Netlify)
Az oldalt a `netlify/edge-functions/auth.ts` edge function HTTP Basic Auth-tal védi.
A felhasználónév és a jelszó a Netlify környezeti változóiból jön: `SITE_USER` (alapérték: `cinext`) és `SITE_PASSWORD`.
Ha a `SITE_PASSWORD` nincs beállítva, az oldal 503-at ad (fail closed). Változó módosítása után új deploy kell.

## Élesítés
- URL: https://megrendelo.domapp.link (Netlify projekt: `cinext-megrendelo`)
- DNS: Cloudflare, nem proxyzott CNAME → `cinext-megrendelo.netlify.app`
