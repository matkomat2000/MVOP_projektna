# LLM Compare App (Node.js + HTML/CSS)

Preprosta aplikacija za **primerjavo dveh velikih jezikovnih modelov (LLM)** za predmet (RST individualna naloga).

## Struktura projekta

```text
llm-compare-app/
├─ public/
│  ├─ index.html
│  ├─ style.css
│  └─ app.js
├─ server.js
├─ package.json
├─ .env.example
└─ README.md
```

Frontend je v mapi `public/` in je napisan v **HTML + CSS + vanilla JS**.  
Backend je v `Node.js (Express)` in ponuja endpoint `/api/generate`.

---

## 1. Namestitev

1. Odpri terminal v mapi projekta:

```bash
cd llm-compare-app
```

2. Namesti odvisnosti:

```bash
npm install
```

3. Ustvari `.env` datoteko:

```bash
cp .env.example .env
```

4. V `.env` datoteki nastavi:

- `OPENAI_API_KEY` – tvoj OpenAI API ključ
- `MODEL_A_NAME` – ime prvega modela (npr. `gpt-4.1-mini`)
- `MODEL_B_NAME` – ime drugega modela (npr. `gpt-4.1`)

---

## 2. Zagon

```bash
npm start
```

Nato odpri v brskalniku:

```text
http://localhost:3000
```

---

## 3. API: /api/generate

Frontend pošlje `POST` na `/api/generate` z JSON telo:

```json
{
  "prompt": "besedilo / navodilo",
  "model": "both | modelA | modelB",
  "temperature": 0.7,
  "maxTokens": 256,
  "collectMetrics": true
}
```

Primer JSON odgovora:

```json
{
  "modelA": {
    "output": "...",
    "timeMs": 1234,
    "tokens": 300,
    "cost": 0.0012,
    "costPer1k": 0.004
  },
  "modelB": {
    "output": "...",
    "timeMs": 980,
    "tokens": 250,
    "cost": 0.0009,
    "costPer1k": 0.0036
  }
}
```

---

## 4. Strošek in meritve

V datoteki `server.js` je preprosta funkcija:

- izračuna **čas odziva** (`timeMs`)
- prebere `usage` iz OpenAI odgovora
- z uporabo tabele fiktivnih cen `PRICES_EUR_PER_1K_TOKENS` izračuna:
  - `cost` (ocenjen strošek za to poizvedbo)
  - `costPer1k` (ocenjen €/1000 tokenov)

Za poročilo si lahko:

- zbereš več poizvedb,
- zapišeš rezultate v tabelo,
- izrišeš grafe (čas, strošek, kakovost po subjektivni oceni itd.).

Če želiš bolj natančne stroške, **posodobi cene** v `PRICES_EUR_PER_1K_TOKENS` glede na dejanski cenik ponudnika modelov.

---

## 5. Opombe

- Koda je pripravljena tako, da jo lahko poljubno razširiš:
  - dodaš več modelov,
  - shraniš rezultate v datoteko ali bazo,
  - dodaš avtentikacijo, UI izboljšave itd.
- Za sam predmet je fokus na:
  - **primerjavi modelov** (hitrost, strošek, kvaliteta),
  - **opis arhitekture** (frontend + backend + LLM API),
  - **pravilno interpretacijo rezultatov**.
