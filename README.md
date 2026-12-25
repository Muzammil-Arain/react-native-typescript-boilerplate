# React Native TypeScript Boilerplate

A production-ready React Native starter template with TypeScript, Redux Toolkit, React Navigation, i18n, permissions, Reanimated, and a complete development toolchain including ESLint, Prettier, Husky, and Commitlint.

## Project Overview

This boilerplate provides a solid foundation for new React Native projects. It includes state management, navigation, internationalization, permissions handling, animations, and a full development toolchain — everything needed to start building a production-grade mobile app quickly.

## Key Features

- TypeScript for type safety
- Redux Toolkit for state management
- React Navigation (native stack)
- Internationalization (i18n) with react-i18next
- Permission handling (react-native-permissions)
- Reanimated for animations
- SVG support (react-native-svg + transformer)
- Form handling (Formik + Yup validation)
- Toast notifications
- Image cropping (react-native-image-crop-picker)
- Axios for API calls
- AsyncStorage for local storage
- Geolocation support
- Linear gradients
- Notifee for notifications

## Development Toolchain

- ESLint + Prettier for code quality
- Husky + lint-staged for pre-commit hooks
- Commitlint for conventional commits
- TypeScript configuration
- Babel module resolver

## Technology Stack

| Layer | Technology |
|---|---|
| Framework | React Native |
| Language | TypeScript |
| State Management | Redux Toolkit |
| Navigation | React Navigation |
| Styling | React Native + Linear Gradient |
| Animations | Reanimated |
| Forms | Formik + Yup |
| i18n | i18next + react-i18next |
| HTTP | Axios |
| Storage | AsyncStorage |
| Notifications | Notifee |

## Installation

```bash
git clone https://github.com/Muzammil-Arain/react-native-typescript-boilerplate.git
cd react-native-typescript-boilerplate
yarn install
```

### iOS

```bash
cd ios && pod install && cd ..
yarn ios
```

### Android

```bash
yarn android
```

## Project Structure

```
src/                Source code
  i18n/             Internationalization
babel.config.js     Babel configuration
metro.config.js     Metro bundler config
tsconfig.json       TypeScript config
eslint.config.js    ESLint config
.prettierrc.js      Prettier config
commitlint.config.js Commitlint config
.husky/             Git hooks
```

## Available Scripts

- `yarn start` — Start Metro bundler
- `yarn android` — Run on Android
- `yarn ios` — Run on iOS
- `yarn lint` — Run ESLint
- `yarn format` — Format with Prettier
- `yarn build` — Build Android release
- `yarn aab` — Build Android app bundle

## Future Improvements

- Add example screens and navigation structure
- Add dark mode support
- Add unit test setup (Jest)
- Add CI/CD pipeline (GitHub Actions)

## Contact

Built by **Muhammad Muzammil** — Full-Stack & React Native Developer

- LinkedIn: https://linkedin.com/in/muhammad-muzammil-2b9212217
- Upwork: https://www.upwork.com/freelancers/muzammildeveloper
- APPNEXA: Mobile & Software Development Studio

Need a React Native project started fast? Let's talk.