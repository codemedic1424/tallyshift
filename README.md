# TallyShift

TallyShift has a SwiftUI iOS app and a Next.js web app. Use `app_dev` as the base for native work. The default branch, `main`, contains the web app.

## Run the iOS app

1. On a Mac, install Xcode 26 or later with the iOS 26 SDK and an iOS 26 or later iPhone simulator runtime. Xcode 26.2 is a sensible starting point because the project records an upgrade check from that version. The deployment target is iOS 26.0.
2. From a local clone, switch to `app_dev` and open the nested Xcode project.

   ```sh
   git switch app_dev
   open apps/ios/TallyShift/TallyShift.xcodeproj
   ```

3. Select the **TallyShift** scheme and an iPhone simulator, then choose **Product → Run** (⌘R).
4. The source routes to a prototype sign-in screen on launch. Use dummy nonempty values for the two fields if checking the dashboard. The native store holds shifts in memory for the current run.

Open the nested project directly. The root `TallyShift.xcworkspace` currently references the README only. Record your Xcode version, simulator version, and build or launch result in [#31](https://github.com/codemedic1424/tallyshift/issues/31).

## Development and learning

- Resume from the [TallyShift checkpoint](DEVELOPMENT_CHECKPOINT.md).
- Use [AGENTS.md](AGENTS.md) for the mentoring workflow and architecture guidance.
- Base native changes and pull requests on `app_dev`. Keep one TallyShift development issue active at a time.
- The [iOS playbook](Design%3ADevelopment%20Playbook.txt) records native scope and future work.

## Web app

This branch keeps a web snapshot under `apps/web/`. Use `main` for the current Next.js and Supabase web app. On `main`, the Node project is at the repository root. For the branch snapshot, run the commands from `apps/web`.

```sh
npm ci
npm run dev
```

Web features depend on environment configuration. See [#40](https://github.com/codemedic1424/tallyshift/issues/40) for the setup and schema inventory.

© 2025 Christopher Wilshusen. All rights reserved.
