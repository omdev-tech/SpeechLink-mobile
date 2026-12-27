# Welcome to your Expo app 👋

This is an [Expo](https://expo.dev) project created with [`create-expo-app`](https://www.npmjs.com/package/create-expo-app).

## Get started

1. Install dependencies

   ```bash
   npm install
   ```

2. Start the app

   ```bash
    npx expo start
   ```

In the output, you'll find options to open the app in a

- [development build](https://docs.expo.dev/develop/development-builds/introduction/)
- [Android emulator](https://docs.expo.dev/workflow/android-studio-emulator/)
- [iOS simulator](https://docs.expo.dev/workflow/ios-simulator/)
- [Expo Go](https://expo.dev/go), a limited sandbox for trying out app development with Expo

You can start developing by editing the files inside the **app** directory. This project uses [file-based routing](https://docs.expo.dev/router/introduction).

## Native project (android/) is committed

`android/` is checked in on purpose: it carries the custom `AudioOutput` native module
(re-applied by `app.plugin.js` from `plugins/audio-output/`). Because the native folder exists,
EAS Build does **not** sync native fields from `app.json` (orientation, icon, splash, scheme,
`android`, `plugins`, ...). After changing any of them, run `npx expo prebuild -p android`
and commit the regenerated `android/`. This is also why expo-doctor's
`appConfigFieldsNotSyncedCheck` is disabled in `package.json`.

## Branches and store releases

Feature branches are cut from `dev` and PR'd into `dev`; `dev` → `preprod` → `master` by PR.
Jenkins (ci.omdev.tech, `Jenkinsfile`) runs `npm ci`, `npm run typecheck` and jest on every branch
and PR. A merge into `master` plans a store release: when the version is above the stores' and
not already in review, the build stops at **Approve store release** (button *Publish*, 1 h); one
click builds both platforms on EAS and submits them to Google Play (production) and App Store review.

To release a new version, in one PR:

1. Bump the version in `package.json`, `app.json` (`expo.version`) **and**
   `android/app/build.gradle` (`versionName`): the native folder is committed, so EAS takes the
   Android versionName from it. Build numbers / versionCodes are managed by EAS (remote).
2. Add `release-notes/<version>/en-US.txt` (Play: 500 characters max, App Store: 4000).

Without the notes file, or with `package.json` and `app.json` disagreeing, nothing is published
and the plan says why.

## Get a fresh project

When you're ready, run:

```bash
npm run reset-project
```

This command will move the starter code to the **app-example** directory and create a blank **app** directory where you can start developing.

## Learn more

To learn more about developing your project with Expo, look at the following resources:

- [Expo documentation](https://docs.expo.dev/): Learn fundamentals, or go into advanced topics with our [guides](https://docs.expo.dev/guides).
- [Learn Expo tutorial](https://docs.expo.dev/tutorial/introduction/): Follow a step-by-step tutorial where you'll create a project that runs on Android, iOS, and the web.

## Join the community

Join our community of developers creating universal apps.

- [Expo on GitHub](https://github.com/expo/expo): View our open source platform and contribute.
- [Discord community](https://chat.expo.dev): Chat with Expo users and ask questions.
