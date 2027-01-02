# Securityrapport – pentest 19-12-2026 03:38 (Europe/Brussels)
**Type run:** volledig (nachtelijke run)
**Repository:** `yannickgijbelsdev/Redirect_Kerst_StudioWonderland` (publiek) – gescand op commit `af2f19beaaf59453bc1d8267ed7282148d5f628e`
**Branch met fixes:** `security/pentest-2026-12-19-0338`

**Bijgewerkt:** 23-12-2026 03:38 (volledige run) – `main` ongewijzigd sinds de vorige run (commit `af2f19b`). Opnieuw gescand met gitleaks (0 treffers) en pip-audit (zelfde 22 adviezen in 4 pakketten). Nieuw: bevinding 7 (Info, build-tooling). Geen nieuwe code-fixes. De samenvattingstabel hieronder telt de bevindingen van vóór deze update.

**Bijgewerkt:** 24-12-2026 03:38 (volledige run) – `main` ongewijzigd sinds de vorige run (commit `af2f19b`). Opnieuw gescand met gitleaks (werkboom en volledige historie, geen nieuwe geheimen), pip-audit (zelfde adviezen als vorige run) en een audit van de frontend via een tijdelijke lockfile. Nieuw: bevinding 8 (Laag, axios), opgelost in deze branch. De samenvattingstabel hieronder telt de bevindingen van vóór deze update.

**Bijgewerkt:** 29-12-2026 03:38 (volledige run) – `main` ongewijzigd sinds de vorige run (commit `af2f19b`). Opnieuw gescand met gitleaks (werkboom en volledige historie van alle branches: geen nieuwe geheimen, alleen de bekende treffers) en pip-audit (geen nieuwe adviezen ten opzichte van de vorige run). Nieuw: **bevinding 9 (Info, aanbeveling)**. Geen nieuwe code-fixes, dus geen nieuwe build nodig. De samenvattingstabel hieronder telt de bevindingen van vóór deze update.

**Bijgewerkt:** 30-12-2026 03:38 (volledige run) – `main` ongewijzigd sinds de vorige run (commit `af2f19b`), en geen nieuwe commits op welke branch ook. Gitleaks is daarom niet opnieuw gedraaid: de volledige historie is in de vorige run gescand en sindsdien niet veranderd. Opnieuw gescand met pip-audit (kon de requirements niet volledig oplossen door het privé-pakket `emergentintegrations`) en de frontend-audit: `npm audit` op een tijdelijk gegenereerde lockfile (de repo heeft er geen en zonder de privé-pakketten `@emergentbase/*`, die niet bereikbaar zijn) toont vijf nieuwe adviezen van vandaag voor `html-minifier-terser` 6.1.0. Nieuw: **bevinding 10 (Info, aanbeveling)**. Geen nieuwe code-fixes, dus geen nieuwe build nodig. De samenvattingstabel hieronder telt de bevindingen van vóór deze update.

**Bijgewerkt:** 31-12-2026 03:38 (volledige run) – `main` ongewijzigd sinds de vorige run (commit `af2f19b`), en geen nieuwe commits op welke branch ook. Gitleaks is daarom niet opnieuw gedraaid: de volledige historie is eerder gescand en sindsdien niet veranderd. Semgrep kon zijn regelset niet downloaden (netwerk afgeschermd); de code is sinds de vorige review niet gewijzigd. pip-audit: zelfde 22 adviezen in 4 pakketten als eerder gemeld. De frontend-audit (`npm audit` op een tijdelijk gegenereerde lockfile, de repo heeft er geen) toont drie extra adviezen voor `html-minifier-terser` 6.1.0 die in de vorige run nog niet vermeld waren. Nieuw: **bevinding 11 (Info, aanbeveling)**. De nieuwe `ws`-adviezen van 30 en 31-12-2026 raken deze repo niet: zonder lockfile haalt een verse install `ws` 7.5.16 en 8.23.4 binnen, waarin ze opgelost zijn. Geen nieuwe code-fixes, dus geen nieuwe build nodig. De samenvattingstabel hieronder telt de bevindingen van vóór deze update.

**Bijgewerkt:** 02-01-2027 03:38 (volledige run) – `main` ongewijzigd sinds de vorige run (commit `af2f19b`). Opnieuw gescand met gitleaks (werkboom en volledige historie: geen nieuwe geheimen, alleen de bekende treffers), semgrep (community-regels uit GitHub, alleen ERROR-niveau: geen nieuwe beveiligingsproblemen), pip-audit (zelfde adviezen als eerder) en `npm audit` op een tijdelijk gegenereerde lockfile. Nieuw: **bevinding 12 (Laag), opgelost**: de `resolutions` pinden nog kwetsbare versies van `fast-uri` en `qs`. Na de fix: `yarn install` en `yarn build` OK (Compiled successfully). De samenvattingstabel hieronder telt de bevindingen van vóór deze update.

## Samenvatting
| Ernst | Aantal | Opgelost in deze branch |
|---|---|---|
| Kritiek | 0 | 0 |
| Hoog | 0 | 0 |
| Middel | 0 | 0 |
| Laag | 4 | 2 |
| Info | 2 | 0 |

Geen gelekte secrets: gitleaks (volledige historie) vond niets, en een eigen zoektocht naar wachtwoorden, MongoDB-URL's met inloggegevens, JWT-secrets, standaard admin-accounts en ooit gecommitte `.env`-bestanden ook niet. De enige sleutel in de code is een PostHog-projectsleutel (`phc_Dbs…sceP`) van Emergent; zo'n sleutel is publiek per ontwerp en geen geheim.

## Bevindingen

### 1. [Info] Geen open redirect – gecontroleerd
- **Bestand:** `frontend/src/App.js` regel 4–9, `frontend/public/index.html` regel 7 en 26
- **Wat is het risico?** Geen. Het doel van de doorverwijzing is vast in de code gezet (`https://studiowonderland.eu/hethuisvandekerstman`), zowel in de JavaScript-redirect als in de `<meta http-equiv="refresh">` en de `<noscript>`-link. Er wordt niets uit de URL, querystring of hash gelezen, en de backend heeft geen redirect-endpoint. Een aanvaller kan het doel dus niet kiezen.
- **Fix:** geen nodig.

### 2. [Laag] Scripts van derden op de productiepagina kunnen de redirect beïnvloeden en bezoekers volgen – AANBEVELING
- **Bestand:** `frontend/public/index.html` regel 24 (`https://assets.emergent.sh/scripts/emergent-main.js`) en regel 40–110 (PostHog met `session_recording`, `api_host: https://ap.emergent.sh`)
- **Wat is het risico?** Elke bezoeker laadt eerst een script van Emergent en de PostHog-tracker van Emergent (met sessie-opname), zonder cookiebanner. Wie het Emergent-script beheert of overneemt, kan het doel van de redirect veranderen of code uitvoeren op dit domein. Daarnaast worden bezoekersgegevens naar een derde partij gestuurd zonder toestemming (AVG).
- **Hoe zou een aanvaller dit gebruiken (concept):** bij een gecompromitteerd extern script stuurt de pagina bezoekers naar een phishingsite in plaats van naar Studio Wonderland.
- **Fix (aanbevolen):** beide scripts weghalen uit `public/index.html` voor de productiebuild, of de redirect als echte 301 op de webserver/DNS-host zetten (dan is er geen HTML-pagina meer nodig). Niet automatisch gedaan omdat de Emergent-preview deze scripts mogelijk nodig heeft.

### 3. [Laag] Open template-endpoint `/api/status` schrijft zonder login naar MongoDB – AANBEVELING
- **Bestand:** `backend/server.py` regel 45–67
- **Wat is het risico?** Het standaard Emergent-template laat iedereen via `POST /api/status` documenten in MongoDB schrijven en via `GET /api/status` tot 1000 documenten lezen. De redirectpagina gebruikt de backend helemaal niet.
- **Hoe zou een aanvaller dit gebruiken (concept):** massaal POST-verzoeken om de database te vullen.
- **Fix (aanbevolen):** de backend niet deployen of de endpoints verwijderen. Niet automatisch gedaan omdat het een functionele wijziging aan de API is.

### 4. [Laag] CORS stond credentials toe met standaard origin `*` – OPGELOST
- **Bestand:** `backend/server.py` regel 72–79
- **Wat is het risico?** Zonder `CORS_ORIGINS` weerkaatst Starlette elke origin samen met `Access-Control-Allow-Credentials: true`. Er is geen login, dus de impact is klein.
- **Hoe zou een aanvaller dit gebruiken (concept):** als er later een endpoint met cookies bijkomt, kan een kwaadaardige site die antwoorden uitlezen.
- **Fix:** `allow_credentials=False`.

### 5. [Laag] Kwetsbare frontend-bibliotheken (axios, react-router, follow-redirects en build-tooling) – OPGELOST
- **Bestand:** `frontend/package.json` regel 35 (`axios`), 53 (`react-router-dom`), 95 (`postcss`) en de `resolutions` (regel 98–141)
- **Wat is het risico?** axios 1.18.0 heeft 12 adviezen (prototype pollution, header-injectie, ReDoS; opgelost in 1.20.0). react-router 7.15 heeft o.a. een open redirect via een backslash in `<Link>`/`useNavigate` en een XSS in een meta-refresh (opgelost in ≤ 7.18.5). Deze app gebruikt de router en axios niet echt, maar ze zitten wel in `package.json`. De resoluties voor shell-quote, js-yaml, postcss, fast-uri en qs (build-tooling) waren ook kwetsbare versies.
- **Hoe zou een aanvaller dit gebruiken (concept):** in deze app is er geen echt aanvalspad, omdat de code deze functies niet aanroept. Het risico ontstaat pas als er later code bijkomt die ze gebruikt.
- **Fix:** axios → 1.20.0, react-router(-dom) → 7.18.7, follow-redirects → 1.16.3, en de build-resoluties gelijkgetrokken met de nieuwere versies van het template (shell-quote 1.11.0, js-yaml 4.3.2/3.15.2, postcss 8.5.28, fast-uri 3.1.8, qs 6.16.0, svgo 2.8.4). Alles minor/patch en ouder dan twee weken. De build slaagt.

### 6. [Info] Overige meldingen in build-tooling en Python-pakketten – AANBEVELING
- **Bestand:** `frontend/package.json` (`react-scripts` 5.0.1, `zod` 3.24.4), `backend/requirements.txt` (`pymongo==4.6.3`, `fastapi==0.110.1` → starlette 0.37.2, `python-jose`, `ecdsa`)
- **Wat is het risico?** npm audit: na de fix nog 56 meldingen (voor de fix 161), bijna allemaal in `react-scripts`/webpack-devserver, die alleen tijdens het bouwen draaien. pip-audit: 22 adviezen in 4 pakketten (pymongo 4.6.3 heeft 5 adviezen, opgelost in 4.18.3; starlette 14). `emergentintegrations` staat niet op PyPI en kon niet gecontroleerd worden.
- **Fix (aanbevolen):** voor een pure redirectpagina is de hele React/FastAPI-stack overbodig. Een statische `index.html` of een 301 op de server is veiliger en heeft geen dependencies. Als de stack blijft: pymongo → 4.18.3 (en motor mee), fastapi upgraden.

### 7. [Info] Nieuwe domutils-adviezen in de build-tooling (react-scripts) – AANBEVELING (run 23-12-2026)
- **Bestand:** `frontend/package.json` (`react-scripts 5.0.1`); er staat geen lockfile in de repo, dus afgeleid uit de afhankelijkheden van `react-scripts 5.0.1`. Dat is dezelfde keten als in GRK, Noxdock en KDH_Clara_NEW, waar `yarn audit` het bevestigt. De bestaande `resolutions` (o.a. `**/postcss-svgo/svgo: 2.8.4`) brengen `domutils` niet boven 2.x.
- **Wat is het risico?** Op 22-12-2026, na de vorige run, verschenen vijf nieuwe adviezen voor `domutils` tot en met 4.0.2: GHSA-42h4-gpjh-8xhf en GHSA-67qx-9g9r-35qr (hoog) en GHSA-pvqx-4ghw-x6gp, GHSA-5pwf-qwq7-cwxj en GHSA-f3vc-4w2g-4762 (middel). Het gaat telkens om veel CPU-gebruik of een stack overflow bij het verwerken van extreem diep geneste of brede HTML/XML. `domutils` komt hier alleen binnen via de build-keten van `react-scripts` (`svgo` → `css-select` en `html-webpack-plugin` → `pretty-error` → `renderkid` → `css-select`). Die code draait alleen tijdens `yarn build`/`yarn start` op de eigen SVG-, CSS- en HTML-bestanden van het project en zit niet in de bundle die bezoekers krijgen.
- **Hoe zou een aanvaller dit gebruiken (concept):** alleen door een kwaadaardig, extreem genest SVG- of HTML-bestand in het project of in een dependency te krijgen, zodat de build vastloopt of crasht. Geen risico voor bezoekers of voor de draaiende app.
- **Fix (aanbeveling):** de fix zit pas in `domutils` 4.1.0, een major-sprong ten opzichte van de 1.x/2.x die `css-select` hier verwacht. Een geforceerde `resolutions`-regel kan de build breken, dus niet toegepast. Neem dit mee in de geplande overstap van CRA/`react-scripts` naar Vite (zie bevinding 6).

### 8. [Laag] Nieuw axios-advies GHSA-6746-99mh-37fc (axios 1.20.0) – OPGELOST (run 24-12-2026)
- **Bestand:** `frontend/package.json` (`"axios": "1.20.0"`).
- **Wat is het risico?** Op 22-12-2026 verscheen een nieuw advies (ernst hoog volgens GitHub) voor axios 1.7.6 tot en met 1.20.0. Bij het opruimen van een `AbortSignal` in de fetch-adapter zoekt axios een methode `unsubscribe` op die via de prototype-keten van `Object` kan komen. Als een andere kwetsbaarheid `Object.prototype.unsubscribe` al vervuild heeft, kan dat een onopgevangen fout geven (in Node.js een crash van het proces). In deze frontend is de concrete blootstelling klein: axios draait in de browser (standaard via XHR, niet via fetch) en de code geeft nergens een `signal` of `adapter` mee (gecontroleerd met grep in `frontend/src`).
- **Hoe zou een aanvaller dit gebruiken (concept):** alleen in combinatie met een apart prototype-pollution-lek in de pagina, en dan nog enkel om een scriptfout te veroorzaken. Geen toegang tot gegevens.
- **Fix:** `axios` vastgezet op `1.22.0` (dezelfde versie die al in andere Koodh-repos draait; patch/minor-update, geen gedragswijziging). Na de fix meldt de audit geen axios-adviezen meer.

### 9. [Info] Nieuw advies voor webpack-dev-middleware in de dev-server (react-scripts) – AANBEVELING (run 29-12-2026)
- **Bestand:** `frontend/package.json` (`react-scripts 5.0.1` → `webpack-dev-server 4` → `webpack-dev-middleware 5.3.4`); vastgesteld met de versie die `react-scripts 5.0.1` vastlegt (een volledige `npm audit` lukte niet: de privé-pakketbron van Emergent is vanuit de testomgeving niet bereikbaar).
- **Wat is het risico?** GHSA-g84c-rxfj-3j2c (hoog volgens de advisory): path traversal in webpack-dev-middleware vóór 7.4.6 als `publicPath` niet op een `/` eindigt. Dit pakket draait alleen tijdens `yarn start` (de lokale dev-server) en zit niet in de productiebuild die bezoekers krijgen. CRA zet `publicPath` standaard op `/`, dus de kwetsbare situatie doet zich hier normaal niet voor.
- **Hoe zou een aanvaller dit gebruiken (concept):** iemand die de dev-server van een ontwikkelaar kan bereiken (bv. op hetzelfde netwerk) vraagt met een gemanipuleerd pad bestanden buiten de buildmap op. Niet van toepassing op productie.
- **Fix (aanbeveling):** de fix zit pas in de 7.x-reeks, die niet samengaat met `webpack-dev-server 4` uit `react-scripts`. Een geforceerde `resolutions`-regel breekt de dev-server, dus niet toegepast. Meenemen in de overstap van CRA naar Vite; tot dan de dev-server niet op een publiek of gedeeld netwerk draaien.

### 10. [Info] Vijf nieuwe adviezen voor html-minifier-terser in de build-keten (react-scripts), nog zonder fix – AANBEVELING (run 30-12-2026)
- **Bestand:** `frontend/package.json` (`react-scripts 5.0.1` → `html-webpack-plugin 5` → `html-minifier-terser 6.1.0`); vastgesteld met `npm audit` op een tijdelijk gegenereerde lockfile (de repo heeft er geen). Wordt alleen tijdens `yarn build` toegepast op `frontend/public/index.html`.
- **Wat is het risico?** Op 30-12-2026 gepubliceerd voor alle versies t/m 8.0.0, nog zonder gepatchte versie: GHSA-8hjf-fpv2-qp3w / CVE-2026-162110 (hoog volgens de advisory: trage reguliere expressies, een klein gemaakt HTML-document blokkeert de minifier seconden tot minuten) en vier adviezen (middel) waarbij onschuldig ogende invoer na het minifyen HTML wordt die scripts uitvoert: GHSA-rhj3-8v7v-9x9v (`noscript`/`noframes`/`noembed`), GHSA-8qm5-hj8f-2jcg (misvormde markup), GHSA-64vc-xmc6-68xc (`minifyURLs` maakt van een same-origin-URL een `javascript:`-link) en GHSA-w94h-pxwq-2r67 (`processScripts`). CRA minifiet enkel het eigen `public/index.html` (met o.a. `minifyCSS`, `minifyJS` en `minifyURLs` aan). Dat is vaste, zelfgeschreven HTML uit de repo, zonder invoer van bezoekers of derden. De minifier draait niet in productie en zit niet in de bundel.
- **Hoe zou een aanvaller dit gebruiken (concept):** alleen wie `public/index.html` zelf kan aanpassen (en dus al schrijfrechten op de repo heeft) kan HTML aanleveren die na het minifyen anders uitvalt dan bedoeld, of de build laten vastlopen. Voor bezoekers van de site is er vandaag geen aanvalspad.
- **Fix (aanbeveling):** er bestaat nog geen versie met een fix, dus een `resolutions`-regel helpt niet; niets aangepast. Meenemen in de overstap van CRA naar Vite (Vite gebruikt html-minifier-terser standaard niet), of zodra er een gepatchte release is die versie via `resolutions` vastzetten. Tot dan in `public/index.html` geen ge-escapete `</script>`- of `</noscript>`-varianten en geen `javascript:`-achtige URL's toevoegen.

### 11. [Info] Drie extra adviezen voor html-minifier-terser, aanvulling op bevinding 10 – AANBEVELING (run 31-12-2026)
- **Bestand:** `frontend/package.json` (`react-scripts 5.0.1` → `html-webpack-plugin 5` → `html-minifier-terser 6.1.0`)
- **Wat is het risico?** Naast de vijf adviezen uit bevinding 10 staan er nu nog drie open voor alle versies t/m 8.0.0, alle drie zonder gepatchte versie: GHSA-fqqw-8w82-9whr (hoog volgens de advisory: template-injectie via ge-escapete template-delimiters), GHSA-xj2w-hgmw-33h3 (middel: XSS via CSS- en JavaScript-escapes in attributen) en GHSA-xwg2-h89f-j6f4 (middel: de standaard `ignoreCustomFragments` kunnen tekst binnen scripts verkeerd behandelen). Ze zijn kort na de vijf eerste gepubliceerd en stonden nog niet in het rapport van de vorige run. Net als bij bevinding 10 minifiet de build alleen het eigen `public/index.html`, zonder invoer van bezoekers of derden. De minifier draait niet in productie.
- **Hoe zou een aanvaller dit gebruiken (concept):** alleen wie `public/index.html` zelf kan aanpassen (en dus al schrijfrechten op de repo heeft). Voor bezoekers is er geen aanvalspad.
- **Fix (aanbeveling):** zelfde als bevinding 10: niets aan te passen zolang er geen gepatchte release is; meenemen in de overstap van CRA naar Vite.

### 12. [Laag] `resolutions` pinden kwetsbare versies van `fast-uri` en `qs` vast – OPGELOST (run 02-01-2027)
- **Bestand:** `frontend/package.json` regel 101 (`"fast-uri": "3.1.8"`) en regel 103 (`"qs": "6.16.0"`) in het `resolutions`-blok.
- **Wat is het risico?** Het `resolutions`-blok dwingt voor de hele dependency-boom precies deze versies af, ook als een subpakket een veiligere versie zou toelaten. Voor `fast-uri` 3.1.8 bestaan vier adviezen (GHSA-w74x-v6f9-j3xg en GHSA-wjr9-j795-jxcr middel, GHSA-xhq7-xmqj-769h en GHSA-333x-w4r6-6crp laag: URI-schema- en host-verwarring bij het parsen), opgelost in 3.1.9. Voor `qs` 6.16.0 is er GHSA-6pq8-jhm2-2vcw (middel: een onopgevangen fout in `qs.stringify` met `arrayFormat: 'comma'`), opgelost in 6.16.1. Beide pakketten komen alleen binnen via de build-tooling van `react-scripts` (`webpack` → `schema-utils` → `ajv` → `fast-uri`, en `webpack-dev-server` → `express` → `qs`) en zitten niet in de bundle die bezoekers krijgen. Dezelfde pins zijn op 27-12-2026 al opgelost in YNNCK_Release; deze repo had ze nog.
- **Hoe zou een aanvaller dit gebruiken (concept):** alleen tijdens het bouwen of in de lokale devserver, bv. via een gemanipuleerde URL in een schema of een verzoek aan de devserver. Geen risico voor bezoekers van de site.
- **Fix:** de pins opgehoogd naar `fast-uri` 3.1.9 en `qs` 6.16.1 (patch-updates). Getest in een tijdelijke kopie zonder de privé-pakketten van Emergent (die bron is vanuit de testomgeving niet bereikbaar): `yarn install` OK, geïnstalleerde versies 3.1.9 en 6.16.1, `yarn build` OK.

## Build- en testresultaten (na de fix)
- **Run 24-12-2026 (axios-fix):** frontend geïnstalleerd in een kopie (zonder de `@emergentbase`-devpakketten, die van een niet-bereikbaar domein komen), `CI=true craco build`: **Compiled successfully**. Geïnstalleerde axios-versie: 1.22.0. `yarn audit`: geen axios-meldingen meer.
- `python -m py_compile backend/server.py`: OK. Importcontrole met FastAPI TestClient (zonder database): `/api/` → 200, CORS-preflight stuurt geen `Access-Control-Allow-Credentials` meer.
- Er zijn geen unit-tests in de repo.
- Frontend: geïnstalleerd in een kopie (zonder de twee `@emergentbase`-devpakketten, die van een niet-bereikbaar domein komen en alleen in de devserver gebruikt worden), `CI=true craco build`: **Compiled successfully**. Geïnstalleerde versies gecontroleerd: axios 1.20.0, react-router 7.18.7, follow-redirects 1.16.3.
- npm audit (productie-dependencies, tijdelijk lockbestand): 161 → 56 meldingen (kritiek 5 → 1, hoog 24 → 9).
- semgrep (lokale regels): 3 meldingen, allemaal vals alarm.

## Wat nog bij jou ligt
- Geen secrets om te roteren.
- Overweeg de redirect als 301 op de server te zetten en de React-app en backend weg te halen (bevindingen 2, 3 en 6).
- Als de pagina blijft: de Emergent- en PostHog-scripts uit de productie-`index.html` halen (bevinding 2).
- Aanbeveling: nieuwe `domutils`-adviezen (bevinding 7) meenemen in een overstap naar Vite.
- Aanbeveling (run 29-12-2026): het nieuwe webpack-dev-middleware-advies (GHSA-g84c-rxfj-3j2c) meenemen in de overstap van CRA/`react-scripts` naar Vite.
- Aanbeveling (run 30-12-2026): de nieuwe html-minifier-terser-adviezen (bevinding 10, nog zonder fix) meenemen in de overstap van CRA/`react-scripts` naar Vite.
- Aanbeveling (run 31-12-2026): de drie extra html-minifier-terser-adviezen (bevinding 11, nog zonder fix) meenemen in de overstap van CRA/`react-scripts` naar Vite.

---
⚠️ Niet mergen of deployen zonder akkoord van Yannick.
