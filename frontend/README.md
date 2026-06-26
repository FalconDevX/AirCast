# AirCast Frontend

Interaktywna aplikacja webowa do wizualizacji jakości powietrza w Krakowie — mapa stacji, wykresy historyczne i prognozy modelu ML.

Część monorepo **AirCast**. Backend: [`../backend/`](../backend/), ML: [`../ml/`](../ml/).

**Live:** [aqi-ml-prediction-krakow-frontend.vercel.app](https://aqi-ml-prediction-krakow-frontend.vercel.app/)

## Stack

- Next.js (App Router), TypeScript
- Mapa stacji pomiarowych, wykresy, interpolacja geospatialna
- Vitest (testy jednostkowe)

## Uruchomienie

```bash
npm install
npm run dev
```

Otwórz [http://localhost:3000](http://localhost:3000).

## Skrypty

| Komenda | Opis |
|---------|------|
| `npm run dev` | Serwer deweloperski |
| `npm run build` | Build produkcyjny |
| `npm run test` | Testy (Vitest) |
| `npm run lint` | ESLint |
