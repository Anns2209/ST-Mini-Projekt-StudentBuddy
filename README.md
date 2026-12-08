<div align="center">

# StudySync

### Manj stresa pri študiju. Več pregleda nad obveznostmi.

Progresivna spletna aplikacija za načrtovanje študijskih nalog, rokov in prioritet — z lokalnim shranjevanjem, sinhronizacijo in podporo za delo brez povezave.

[![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-f7df1e?logo=javascript&logoColor=222)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Node.js](https://img.shields.io/badge/Node.js-22%2B-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![PWA](https://img.shields.io/badge/Progressive_Web_App-PWA-5a0fc8?logo=pwa&logoColor=white)](https://web.dev/explore/progressive-web-apps)
[![Playwright](https://img.shields.io/badge/Tests-Playwright-2ead33?logo=playwright&logoColor=white)](https://playwright.dev/)

</div>

---

## O projektu

**StudySync** je študijski planer, ki pomaga imeti naloge, predmete, roke in prioritete na enem mestu. Zasnovan je po načelu *offline-first*: obveznosti se shranijo v brskalniku, ob dosegljivem strežniku pa se sinhronizirajo tudi z zalednim delom aplikacije.

Projekt združuje uporabniški vmesnik, strežniški API in funkcionalnosti progresivne spletne aplikacije (PWA), kot so namestitev, predpomnjenje in uporaba brez povezave.

## Kaj omogoča

- **Organizacijo obveznosti** — dodajanje, urejanje in brisanje nalog ter pregled rokov in prioritet.
- **Hiter pregled** — osrednji prikaz naslednjih rokov in pomembnih obveznosti.
- **Delo brez povezave** — lokalno shranjevanje v IndexedDB in prikaz osnovne vsebine brez omrežja.
- **Sinhronizacijo** — po ponovni vzpostavitvi povezave se lokalne spremembe uskladijo s strežnikom.
- **PWA funkcionalnosti** — Service Worker, predpomnjenje, namestitev aplikacije in potisna obvestila.
- **Dostopnost** — semantična struktura, uporaba s tipkovnico, jasen fokus in sporočila za bralnike zaslona.

## Tehnologije

| Področje | Tehnologije |
| --- | --- |
| Uporabniški vmesnik | HTML, CSS, JavaScript |
| PWA in brskalnik | Service Worker, Cache API, IndexedDB, Background Sync, Push API |
| Strežniški del | Node.js, Express, `web-push` |
| Shranjevanje na strežniku | JSON datoteke |
| Avtomatizirani testi | Playwright; dodatni obremenitveni testi s k6 |

## Zagon lokalno

### Zahteve

- Node.js 22 ali novejši in npm
- Dva terminala za ločen zagon frontenda in backenda

### 1. Namesti odvisnosti backenda in ga zaženi

V prvem terminalu, iz korenske mape projekta:

```bash
npm ci --prefix backend
npm --prefix backend run dev
```

Strežnik posluša na `http://localhost:3000`. Zdravje API-ja preveri na `http://localhost:3000/api/health`.

### 2. Zaženi frontend

V drugem terminalu, prav tako iz korenske mape:

```bash
npm --prefix frontend run dev
```

Odpri aplikacijo na `http://localhost:5173`.

## Testiranje

Avtomatizirani funkcionalni testi uporabljajo Playwright. Iz korenske mape namesti odvisnosti in Chromium:

```bash
npm ci
npm ci --prefix backend
npx playwright install chromium
npm run test:e2e
```

Testi so v `tests/e2e/`. Rezultatsko poročilo odpreš z:

```bash
npm run test:e2e:report
```

Za lokalno izvajanje k6 testov so skripte v `tests/k6/`. Opis testnega pristopa in dodatna poročila so na voljo v [dokumentaciji](#dokumentacija).

## Kako je projekt sestavljen

```text
frontend/       Aplikacija, slogi, manifest in Service Worker
backend/        Express API in podatkovne JSON datoteke
tests/
  e2e/          Avtomatizirani Playwright testi
  k6/           Funkcionalni in obremenitveni testi API-ja
docs/           Projektna, testna in dostopnostna dokumentacija
```

### API

Backend izpostavlja naslednje glavne poti:

```text
GET    /api/health
GET    /api/tasks
POST   /api/tasks
PUT    /api/tasks/:serverId
DELETE /api/tasks/:serverId

GET    /api/push/public-key
POST   /api/push/subscribe
POST   /api/push/test
POST   /api/push/due-reminders
```

Za ta študijski projekt se strežniški podatki shranjujejo v JSON datotekah. Za produkcijsko uporabo bi bila primernejša podatkovna baza in ustrezno varovana konfiguracija.

## Dokumentacija

- [Projektna dokumentacija](docs/DOKUMNETACIJA.md)
- [Testiranje](docs/TESTIRANJE.md)
- [Dostopnost](docs/DOSTOPNOST.md)
- [Poročilo o avtomatiziranih funkcionalnih testih](docs/NALOGA4_POROCILO.md)

## Avtor

Projekt je pripravil [Anns2209](https://github.com/Anns2209) kot študijski mini-projekt.

---

<div align="center">

**StudySync — študijske obveznosti, zbrane na enem mestu.**

</div>
