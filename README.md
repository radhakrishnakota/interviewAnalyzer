**InterviewAnalyzer — Frontend (Angular)**

**Overview**:
- **Purpose**: Frontend for the InterviewAnalyzer app built with Angular. Provides an interface to upload and analyze interview artifacts (UI focused).
- **Tech stack**: Angular 16, TypeScript, RxJS, Angular CLI.

**Project Structure**:
- **Root**: contains Angular configuration and npm scripts.
  - [package.json](package.json)
  - [angular.json](angular.json)
- **Source**: application code under `src/`.
  - [src/index.html](src/index.html)
  - [src/main.ts](src/main.ts)
  - [src/polyfills.ts](src/polyfills.ts)
  - [src/styles.css](src/styles.css)
  - [src/app](src/app)
    - [src/app/app.module.ts](src/app/app.module.ts)
    - [src/app/app.component.ts](src/app/app.component.ts)
    - [src/app/upload/upload.component.ts](src/app/upload/upload.component.ts)
    - [src/app/upload/upload.component.html](src/app/upload/upload.component.html)

**How It Works (high-level)**:
- On start, the Angular app bootstraps `AppModule` from [src/main.ts](src/main.ts).
- `AppComponent` (`src/app/app.component.ts`) is the root component; it includes and routes to application UI elements.
- The `upload` feature is implemented by `UploadComponent`:
  - Template: [src/app/upload/upload.component.html](src/app/upload/upload.component.html) — file input / form for uploading.
  - Logic: [src/app/upload/upload.component.ts](src/app/upload/upload.component.ts) — handles file selection, validation, and sends data to any configured backend (if present).
- Build artifacts are produced to `dist/interviewanalyzer-frontend` when running the build script.

**Key Files & Purpose**:
- **package.json**: npm scripts and dependency list ([package.json](package.json)).
- **angular.json**: Angular workspace config and project builder ([angular.json](angular.json)).
- **src/app/app.module.ts**: application module, imports, declarations ([src/app/app.module.ts](src/app/app.module.ts)).
- **src/app/app.component.ts**: root component, entry point for UI ([src/app/app.component.ts](src/app/app.component.ts)).
- **src/app/upload/**: upload feature component and tests ([src/app/upload/upload.component.ts](src/app/upload/upload.component.ts), [src/app/upload/upload.component.spec.ts](src/app/upload/upload.component.spec.ts)).

**Development (run locally)**:
- Install dependencies (run once):
```bash
npm install
```
- Serve the dev server (live reload at http://localhost:4200):
```bash
npm start
```
- Run the build (production bundle):
```bash
npm run build
```
- Run unit tests:
```bash
npm test
```

**Backend Configuration**:
- The upload endpoint is derived from `apiBaseUrl` in the environment files:
  - Development: [src/environments/environment.ts](src/environments/environment.ts) → `http://localhost:4000`
  - Production: [src/environments/environment.prod.ts](src/environments/environment.prod.ts) → `/api`
- `UploadComponent` POSTs the selected file (multipart `FormData`, field `file`) to `${apiBaseUrl}/upload` and renders the JSON response, or a friendly error message on failure.
- **Only Microsoft Teams interview transcripts are accepted.** Client-side validation, before any request is made, requires:
  - a `.vtt` extension (non-empty, under 10 MB), and
  - genuine Teams transcript content — the `WEBVTT` header plus Teams' `<v Speaker Name>` voice tags and/or GUID cue identifiers.
- A plain `.vtt` (e.g. generic captions without speaker tags) or any other file type is rejected with a specific message.
- To obtain the file: open the Teams meeting recording, choose **Export transcript → VTT**, and upload the resulting `.vtt`.
- Sample files for manual testing live in [samples/](samples/): `teams-interview.vtt` (accepted), `not-a-teams-transcript.vtt` and `sample.mp4` (both rejected).

**Testing**:
- Unit tests run under Karma + Jasmine against headless Chrome:
```bash
npm test                              # interactive (watch)
npx ng test --watch=false --browsers=ChromeHeadless   # single CI run
```
- Test config: [karma.conf.js](karma.conf.js), [tsconfig.spec.json](tsconfig.spec.json).

**Notes & Troubleshooting**:
- If `npm ci` fails due to missing lockfile, use `npm install` to create `package-lock.json`.
- If Angular complains about missing `@angular-devkit/build-angular`, install a version compatible with Angular 16:
```bash
npm install --save-dev @angular-devkit/build-angular@16 --legacy-peer-deps
```

**Build Output**:
- Production bundles are written to `dist/interviewanalyzer-frontend` after `npm run build`.

**Next Steps / Suggestions**:
- Document the backend API contract (`/upload` request/response payloads, auth) once finalized.
- Add CI pipeline steps (install, build, test) to automate builds.

---
Generated on 2026-06-21.
