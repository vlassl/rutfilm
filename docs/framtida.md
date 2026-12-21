# Framtida att göra

Det som är planerat men inte byggt i Rutfilm. Listan skapades 2026-12-21 ur överlämningen från Claude-chatten
(CLAUDE.md:s avsnitt "Att göra vid flytten till GitHub", "Kända begränsningar" och "Idéer framåt"). Det som byggs
stryks här; det byggda står i versionshistoriken.

## Flytten till GitHub

- **Spara och dela utan Claude** (Victor 2026-12-21): `offerFile` försöker först `claude.use('downloads')`, som bara
  finns i Claude-artefakten, och faller sedan tillbaka på en vanlig `<a download>`. Ta bort Claude-delen och variabeln
  `DL`, och lägg till `navigator.share({files})` så att videon och filmfilen kan delas direkt från iPhone (med
  `<a download>` kvar där delning saknas). Beslutat (Victor 2026-12-21).
- **GitHub Pages** (Victor 2026-12-21): publicera från `main`, rotmappen. Väntar på Victor: repot är privat, och Pages
  för ett privat repo kräver GitHub Pro – annars måste repot vara publikt (då syns också platsbakgrundernas namn).
- **Flytta filmerna från artefakten** (Victor 2026-12-21): GitHub Pages är en annan origin, så filmer och karaktärer i
  artefaktens `localStorage` följer inte med. Flyttas för hand med **Spara & dela → Spara filmfil** i artefakten och
  **Öppna filmfil** på GitHub-versionen. Väntar på Victor, när Pages är uppe.
- **PWA** (Victor 2026-12-21): `manifest` inbäddat som data-URL (behåller en fil) och eventuellt en service worker för
  offline; testa "Lägg till på hemskärmen" på iPhone. Öppna frågor: en service worker måste vara en egen fil på samma
  origin (den kan inte vara en data-URL), vilket bryter regeln om en enda fil – offline med en `sw.js` bredvid, eller
  utan offline?

## Kända fel

- **Vapen i poserna Vinkar, Jublar och Funderar** (Victor 2026-12-21): vapnet hamnade vid huvudet och visas därför
  inte alls i de poserna. Återstår: en egen handposition för dem i `HANDPOS`/`WEAPON`.
- **Videoexport med animationerna** (Victor 2026-12-21): `exportVideo` spelar in i realtid på en canvas och får inte
  med SVG-animationerna (gående ben, moln, blinkande skyltar); glidning och framskrivna repliker kommer med. Öppna
  frågor: hur SMIL-animationerna ska ritas om per bildruta.
- **Fullt `localStorage`** (Victor 2026-12-21): många filmer med ritade tryck kan fylla kvoten (en varning visas i
  Mina filmer). Hänger ihop med molnsynken nedan.

## Idéer

- **Molnsynk mellan enheter** (Victor 2026-12-21): filmer och karaktärer på flera enheter. Öppna frågor: var de ska
  ligga och hur man loggar in.
- **Fler scener, föremål och poser** (Victor 2026-12-21). Öppna frågor: vilka.
- **Ljud och musik per ruta** (Victor 2026-12-21). Öppna frågor: egna inspelningar eller färdiga ljud, och om de ska
  med i videoexporten.
