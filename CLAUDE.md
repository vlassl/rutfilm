# Rutfilm – överlämning till Claude Code

Rutfilm är en filmapp i chibi-stil där man skapar karaktärer, placerar ut dem ruta för ruta på animerade bakgrunder och spelar upp resultatet som film. Den har byggts i Claude-chatten som en artefakt och flyttas nu till GitHub och GitHub Pages.

## Regler

- **En enda fil:** allt (HTML, CSS, JS, SVG-grafik, ikon) ligger i `index.html`. Inga byggsteg, inga ramverk, inga externa beroenden utom typsnittet Baloo 2 från Google Fonts.
- **Svenskt gränssnitt:** alla texter i UI på svenska.
- **Hemskärmsikon:** ligger inbäddad som base64 i `<link rel="apple-touch-icon">`. Lägg aldrig ikonen som separat fil.
- **Versionsvis utveckling:** små steg, en tydlig commit per ändring.
- **Egen grafik:** all grafik är egenritad SVG. Använd inte figurer, grafik eller namn från Gacha Life eller andra spel.
- `index.html` i repot är en uppsnyggad (prettier) version av den minifierade artefakten. Redigera den direkt.
- **Filmfilen bakåtkompatibel:** formatet (`app:"rutfilm"`, `v`) ska alltid kunna öppna äldre filer, också de som
  sparats i Claude-artefakten.

## Arkivet

- `C:\rutfilm`, `origin` = github.com/vlassl/rutfilm, **publikt** (Victor 2026-12-21). Pusha efter varje commit med
  `git push origin main` (och `--tags`), aldrig med force.
- Appen ligger på GitHub Pages, https://vlassl.github.io/rutfilm/ (från `main`, rotmappen): varje push till `main`
  publiceras där inom någon minut. Kontrollera att sajten svarar efter en push.
- Commits görs med GitHubs anonyma adress `299525767+vlassl@users.noreply.github.com` (satt i arkivets egen
  `git config user.email`), aldrig med Victors privata e-post – historiken är publik.
- Planerat men inte byggt står i `docs/framtida.md`; det som byggs stryks där.

## Arkitektur (i `index.html`)

| Del | Innehåll |
|---|---|
| Listor högst upp | `HAIR`, `HAIRC`, `EYEC`, `SKIN`, `OUTFIT`, `CLOTH`, `ACC`, `MARK`, `BEARD`, `MUST`, `LASH`, `PRINTS`, `EXPR`, `POSE`, `BGS`, `BTYPES` |
| `charSVG(c, uttryck, pose, föremål)` | Ritar en karaktär som SVG (viewBox 0 0 100 200, fötter vid y≈190). Cachas i `CC`. Hjälpfunktioner: `backHair`, `frontHair`, `eyes`, `mouth`, `beard`, `must`, `printSVG`, `acc*`, `arms`, `legsSVG`, `bike`, `board`, `extras` |
| `BGSVG` + `bg*()` | Bakgrunder som SVG (viewBox 0 0 400 225) med SMIL-animationer. Hjälpfunktioner: `cloud`, `tree`, `pine`, `bird`, `steam`, `blink`, `waves`, `bricks` |
| `PROPS` | Föremål: `n` namn, `w/h` storlek, `svg`, `g` greppunkt och `hs` skala om föremålet kan hållas. `HANDPOS`, `WEAPON`, `heldSVG` styr hur det hålls |
| `S` (tillstånd) | `chars`, `frames`, `cur`, `name`, `fid`, `lib` (övriga filmer), `onion`. Varje ruta: `bg`, `chars[]`, `props[]`, `bubbles[]`, `dur`, `cap` |
| Rendering | `renderInto`, `paint`, `renderTools`, `renderStrip`, `chHTML`, `prHTML`, `bubHTML` |
| Händelser | `act(namn, värde, element)` – alla knappar har `data-act`; dragning via pointer-events på `#stage` |
| Editor | `edHTML`, `edInput`, `initPad` (ritruta för tröjtryck), `normChar` (migrerar gamla karaktärer) |
| Filmbibliotek | `filmsHTML`, `openFilms`, `filmAct`, `stashCur`, `setFilm` |
| Uppspelning | `play`, `showP`, `nextP` – glidande förflyttning för poser i `MOVING`, repliker skrivs fram |
| Dela | `exportFile` / `importFile` (JSON med `app:"rutfilm", v:2`), `exportVideo` (canvas + MediaRecorder → MP4/WebM), `offerFile` |
| Lagring | `localStorage`, nyckel `rutfilm-v1`, sparas via `save()` med 250 ms fördröjning; `snap()`/`undo()` för Ångra |

## Kända begränsningar

- Videoexporten spelar in i realtid och får inte med SVG-animationerna (gående ben, moln, blinkande skyltar); glidning och framskrivna repliker kommer med.
- Allt ligger i `localStorage` – många filmer med ritade tryck kan fylla kvoten (varning visas i Mina filmer).
- Vapen visas inte i poserna Vinkar, Jublar och Funderar (hamnade vid huvudet).
- Platsbakgrunderna (Midsommarkransens skola, Krubb, Bonne Femme, Svandammsparken, Kawaii-butiken, Vinterviken, Klättercentret, Aspuddens bibliotek) är tolkade från beskrivningar, inte från foton. I Veberöd (2026-12-21) är kyrkan ritad efter fotot på Wikipedia; korsvirkeshuset, åkrarna och korna är tolkade.

Det som återstår av flytten till GitHub (Claude-delen i `offerFile`, PWA, filmerna från artefakten),
rättningarna av begränsningarna ovan och idéerna framåt står i `docs/framtida.md`.
