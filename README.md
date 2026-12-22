# Saklolo 161: Citizen App

The mobile app for **Saklolo 161**, an emergency reporting and dispatch system for Marikina City. A citizen picks an emergency type, sends a report with location and evidence, and follows the response. No account is needed.

| Report an emergency | Track the response |
|---|---|
| ![Home screen with emergency tiles](docs/screenshots/home.png) | ![Dispatch tracker with map and timeline](docs/screenshots/tracker.png) |

## The system

| Repository | Role |
|---|---|
| [saklolo161-backend](https://github.com/DenverAxelMarbida/saklolo161-backend) | REST API, authentication, SMS and external data |
| [saklolo161-web](https://github.com/DenverAxelMarbida/saklolo161-web) | Dispatcher dashboard |
| **saklolo161-mobile** (this one) | Citizen reporting app |

## Features

- One-tap medical, fire, flood and crime reporting
- Photo and video evidence with upload retry
- Dispatch tracker with route, status timeline and arrival estimate
- Report history, quick distress call numbers, weather and river level
- Offline notice, privacy policy and terms of use

## Tech stack

React Native with Expo, Mapbox (`@rnmapbox/maps`), Axios, AsyncStorage, Jest with React Native Testing Library.

## Run locally

Mapbox uses native code, so you need a development build. Expo Go will not work.

```bash
npm ci
npm run android   # or: npm run ios
```

Create a `.env` file from `.env.example`:

| Variable | Purpose |
|---|---|
| `EXPO_PUBLIC_API_BASE_URL` | Backend URL. On a physical device use your computer's LAN address |
| `EXPO_PUBLIC_MAPBOX_TOKEN` | Mapbox public token |

## Checks

```bash
npm run lint
npm test       # 258 tests in 14 suites
```

## Team and my role

I was Lead Full-Stack Developer and Project Manager. Contributors: [@DenverAxelMarbida](https://github.com/DenverAxelMarbida), [@GOROMAJIMA09](https://github.com/GOROMAJIMA09).
