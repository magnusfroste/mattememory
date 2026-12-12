# Matte-Memory

Memory med matte för de minsta: vänd två brickor, para ihop tal och räkna ihop. Tränar minne och antalsuppfattning.

![Matte-Memory](public/kort.png)

**Spela:** https://mattememory.skolappar.org · **På Skolappar:** [skolappar.org/app/mattememory](https://www.skolappar.org/app/mattememory) · öppen källkod (MIT)

## Läroplanen

Matte-Memory följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 1–3 – Taluppfattning och tals användning:** Naturliga tal och deras egenskaper samt hur talen delas upp och används för att ange antal och ordning. (MA.1-3.1.1)

## Om Skolappar

Matte-Memory är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Matte-Memory körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Vad du kan göra

- **Tre spellägen**:
  - *Antal* – para ihop siffran med rätt antal frukter (aldrig fler än tio att räkna).
  - *Taltvilling* – para ihop siffran med ordet, till exempel 7 och "sju".
  - *Addition* – para ihop en addition som `3+4` med summan.
- **Tre nivåer**: Lätt (3 par, tal upp till 5), Medium (6 par, upp till 10) och Svår
  (8 par, upp till 20).
- **Stjärnor**: upp till tre per nivå beroende på hur få försök du behöver. Bästa resultatet
  sparas.
- **Temamärken** (Havet, Rymden, Regnbåge) låses upp med stjärnor och visas på startsidan.
- En räv som maskot peppar under spelet, konfetti när du vinner och ljud som går att stänga av.

## Kom igång

```bash
npm install
npm run dev        # utvecklingsserver
npm run build      # produktionsbygge till dist/
npm run build:dev  # bygge i utvecklingsläge
npm run preview    # förhandsgranska bygget
npm run lint       # eslint
```

Docker-bygget använder Node 22.

## Docker

```bash
docker build -t mattememory .
docker run --rm -p 8080:8080 mattememory
```

Servern ligger bakom nginx med `deploy/nginx.conf`.

## Integritet

- Ingen spårning, inga kakor, ingen analys, inget konto, ingen AI, inga nätverksanrop.
- Typsnittet Fredoka ligger i appen (`public/fonts/`).
- Det som sparas ligger i `localStorage`:
  - `matte-memory-progress` – stjärnor, bästa försök och upplåsta teman
  - `matte-memory-sound` – om ljudet är på eller av

  Rensa webbläsardata så är det borta.

## Struktur

```
src/
  pages/Index.tsx                 startsida: välj spelläge, se stjärnor och teman
  pages/GamePage.tsx              spelet på /spela/:mode
  lib/gameUtils.ts                kortpar, nivåer och stjärnregler
  hooks/useGameProgress.ts        progress i localStorage
  hooks/useSound.ts               ljudeffekter
  components/game/GameBoard.tsx   kortlek och vändlogik
  components/game/MemoryCard.tsx  ett kort
  components/game/Mascot.tsx      räven som peppar
  components/game/WinModal.tsx    vinstrutan med stjärnor
deploy/nginx.conf                 nginx-konfiguration för Docker
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
