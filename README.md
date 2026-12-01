# Matte-Memory

Memory med matte för förskoleklass och lågstadiet. Barnet vänder kort och letar par: en siffra
och rätt antal frukter, en siffra och talordet, eller en addition och dess summa.

**Spela:** https://mattememory.skolappar.org · En del av [Skolappar](https://www.skolappar.org) – pedagogiska appar av föräldrar · öppen källkod (MIT)

![Matte-Memory](public/kort.png)

Körs fristående.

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

## Licens

MIT – se [LICENSE](LICENSE).

## Play it

**https://mattememory.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/2fd3669f-b0bc-4a62-8f0f-dc713d70f33f

> Memory med matte för de minsta: vänd två brickor, para ihop tal och räkna ihop. Tränar minne och antalsuppfattning.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
