# RainPlan Host

The host side of RainPlan: a phone app where locals in Goa list experiences, handle bookings and see what they've earned.

## Status

An early prototype. The dashboard is one screen with sample data. There is no sign-in, server or payment yet.

It shows:

- today's and upcoming bookings
- your listings and whether they're live
- earnings, commission and the next payout
- a switch for whether you're available today

## Stack

Expo 54, React Native and TypeScript. The app is in `host-app/`.

## Run it

```bash
cd host-app
npm install
npm start        # scan the code with Expo Go
```

`npm run android`, `npm run ios` and `npm run web` open it directly.

## Plans

- [Product requirements](HOST_APP_PRD.md)
- [Design](HOST_APP_DESIGN_DOC.md)
- [Technical plan](HOST_APP_TECH_STACK.md)

The project was later renamed 78 E Loka. See [rainplan](https://github.com/atreyakamat/rainplan) and [rainplan-tourist](https://github.com/atreyakamat/rainplan-tourist).
