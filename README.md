# Supply Scout

Supply Scout is a production-oriented, mobile-first product discovery demo built with Next.js 16, React 19, strict TypeScript, Tailwind CSS 4, and the App Router. It unifies fast text search, progressive voice recognition, camera/gallery capture, touch-friendly image cropping, and validated multipart image search in one accessible retail interface.

The visual design is original. Product photography and branding assets were generated specifically for this project and do not use retailer logos, source code, or catalog assets.

## Quick start

Prerequisites: Node.js 22 LTS or newer and npm 10+.

```bash
cp .env.example .env.local
npm install
npm run dev
```

Open `http://localhost:3000/search`.

Production verification:

```bash
npm run lint
npm run typecheck
npm test
npm run build
npm start
```

End-to-end tests (install the browser once):

```bash
npx playwright install chromium
npm run test:e2e
```

## Architecture

The page shell, header, footer, metadata, sitemap, initial query parsing, and initial product selection remain Server Components. `SearchExperience` is the focused client island for live search state. Camera and cropping code is dynamically imported only after the camera action is selected, keeping `react-easy-crop` and browser media code out of the initial client bundle.

```text
app/
├── api/
│   ├── image-search/route.ts
│   ├── search/route.ts
│   └── suggestions/route.ts
├── search/page.tsx
├── error.tsx
├── layout.tsx
├── loading.tsx
├── not-found.tsx
├── robots.ts
└── sitemap.ts
components/
├── camera/ImageSearchDialog.tsx
├── header/Header.tsx
├── image-editor/ImageEditor.tsx
├── products/{ProductCard,ProductGrid,ProductSkeleton}.tsx
├── search/SearchExperience.tsx
└── ui/Dialog.tsx
hooks/useDebounce.ts
lib/
├── image/{cropImage,validateImage}.ts
├── search/{mockProducts,searchProducts,suggestions}.ts
└── visual-search/{types,mockVisualSearchService,visualSearchService}.ts
types/{browser,product,search}.ts
tests/
├── e2e/search.spec.ts
├── SearchExperience.test.tsx
├── api.test.ts
├── image.test.ts
└── search.test.ts
```

## Search flows

### Text and autocomplete

Typing is local and immediate. Suggestions are debounced by 250 ms and requested from `GET /api/suggestions`. The combobox supports pointer input plus Arrow Up, Arrow Down, Enter, Escape, and Tab. Submitting creates an `AbortController`, cancels any older request, checks the in-memory client cache, and calls `GET /api/search?q=...`. The query remains in the search bar and is mirrored to the URL without an unnecessary page navigation.

Replace the mock catalog by updating `lib/search/searchProducts.ts`, or make `app/api/search/route.ts` call a database or external product service. Keep the route response compatible with `SearchResponse`.

### Voice

The microphone button only starts recognition after a user action. The typed abstraction supports both `window.SpeechRecognition` and `window.webkitSpeechRecognition`. Recognized speech populates the same query field and uses the same search pipeline with `searchType=voice`. Listening, processing, recognition, timeout, permission, microphone, no-speech, network, and unsupported states are announced through an `aria-live` region. No audio is recorded or retained.

Speech recognition is progressive enhancement. Firefox and some Safari/device configurations may not expose the API; the interface then leaves text and image search fully usable.

### Mobile camera and gallery

On coarse-pointer/mobile devices, **Take a photo** activates a dedicated file input with `accept="image/*"` and `capture="environment"`, letting iOS and Android offer the rear camera. **Choose an image** uses a separate input without `capture`, so Photos/Gallery remains available and capture is never forced.

### Desktop webcam

On desktop, **Take a photo** calls `navigator.mediaDevices.getUserMedia` only after the click, renders a muted `video` preview, and captures the current frame through `video → canvas → Blob → File`. Tracks are stopped after capture, cancel, close, and component unmount. Camera permission, missing camera, busy camera, incompatible constraints, and general failures receive user-friendly messages.

### Preview, crop, and upload

Selected images are checked for non-zero size, a 10 MB limit, and JPEG/PNG/WebP/supported HEIC MIME types before preview. Browser decoding provides an additional corruption/compatibility check. HEIC selection is accepted where the browser can decode it; otherwise the UI asks for JPEG, PNG, or WebP.

The editor provides drag/pan, touch gestures, zoom slider, free/1:1/4:3/16:9 ratios, 90° rotation controls, reset, cancel, and apply. Apply draws the rotated source to an off-screen canvas, copies only the selected crop, limits the longest output edge to 1600 px, encodes JPEG at 0.85 quality, and creates a new `File`.

**Search with image** appends that `File` to `FormData` and sends it to `POST /api/image-search`. The browser sets the multipart boundary; the client never sets `Content-Type` manually. The route verifies that a file exists, repeats type/size validation, delegates to `VisualSearchService`, returns typed JSON, and never saves or logs the image.

Replace mock visual matching in `lib/visual-search/visualSearchService.ts`. Add a provider implementation beside `mockVisualSearchService.ts` for Gemini, Vertex AI, OpenAI multimodal, Google Cloud Vision/Product Search, Rekognition, Azure Vision, embeddings/vector search, or a private HTTP service. Keep secrets server-only and select the implementation with `VISUAL_SEARCH_PROVIDER`.

## Accessibility and responsive behavior

- Semantic headings, landmarks, product articles, search form, status announcements, and accessible button names.
- WCAG-style focus rings and 44 px minimum interactive targets.
- ARIA combobox/listbox/option relationships and active-descendant keyboard control.
- Focus-trapped dialogs with Escape close, overlay close, scroll lock, and focus restoration.
- Slider labels and non-gesture crop/rotation/reset actions.
- Fixed image aspect ratios and fixed status/skeleton regions to reduce layout shift.
- Safe-area-aware modal padding, `100dvh`, no horizontal page overflow, one-column cards on narrow phones, two columns on larger phones/tablets, three at mid-width, and four on desktop.
- Reduced-motion support disables pulse, shimmer, and movement-heavy transitions.

## Performance and Core Web Vitals

- Server-rendered shell and product-first HTML improve TTFB/FCP/LCP.
- System fonts avoid a font network request and font-swap layout movement.
- Camera/editor is an on-demand dynamic client chunk.
- Next Image reserves product dimensions, negotiates AVIF/WebP, serves responsive sizes, and lazy-loads below-fold products; only the first two visible images receive priority.
- Product skeletons match final card geometry and status space is reserved for stable CLS.
- Search suggestions are debounced, stale search/suggestion requests are aborted, and completed searches are cached in memory.
- Canvas work runs only after explicit Apply; output dimensions cap upload and processing cost.
- No analytics, external scripts, large UI framework, Redux, or runtime image storage.

Target budgets are LCP ≤ 2.5 s, INP ≤ 200 ms, and CLS ≤ 0.1 on representative production hardware/network conditions. Measure on a production build, not the development server:

1. Run `npm run build && npm start`.
2. Use Chrome DevTools Performance and the Lighthouse mobile profile.
3. Confirm field data with PageSpeed Insights after deployment.
4. Inspect the Performance panel's Web Vitals track for LCP, INP, CLS, FCP, and TTFB.
5. Add a tiny `useReportWebVitals` client island only when a real first-party metrics endpoint is available; this demo intentionally does not ship an analytics client.

## Security and privacy

- Camera and microphone permissions are requested only following their matching user actions.
- Uploads are treated as untrusted and validated on both client and server.
- Images are held in memory for one request, never persisted, and raw images/base64/audio are never logged.
- Public inputs are length-limited and API errors do not expose stack traces.
- Future provider keys belong in server-only environment variables or a managed secret store, never `NEXT_PUBLIC_*`.
- For a real service, add rate limiting, abuse detection, malware/content scanning, request-size enforcement at the edge, observability with data redaction, CSP/security headers, dependency monitoring, and an explicit retention/privacy policy.

## Environment variables

```env
NEXT_PUBLIC_APP_NAME=Supply Scout
NEXT_PUBLIC_SITE_URL=http://localhost:3000
VISUAL_SEARCH_PROVIDER=mock
```

`NEXT_PUBLIC_SITE_URL` is embedded at build time for canonical/social metadata. Build each environment with its public origin. `VISUAL_SEARCH_PROVIDER` is server-only.

## Google Cloud Run

The multi-stage Dockerfile sets `NEXT_OUTPUT_MODE=standalone`, builds Next.js standalone output, and runs as a non-root user on `PORT=8080`. Regular local builds remain compatible with `npm start`.

```bash
gcloud auth login
gcloud config set project YOUR_PROJECT_ID
gcloud services enable run.googleapis.com artifactregistry.googleapis.com cloudbuild.googleapis.com

gcloud artifacts repositories create supply-scout \
  --repository-format=docker \
  --location=us-central1

gcloud auth configure-docker us-central1-docker.pkg.dev

docker build \
  --build-arg NEXT_PUBLIC_SITE_URL=https://YOUR_DOMAIN \
  -t us-central1-docker.pkg.dev/YOUR_PROJECT_ID/supply-scout/web:latest .

docker push us-central1-docker.pkg.dev/YOUR_PROJECT_ID/supply-scout/web:latest

gcloud run deploy supply-scout \
  --image us-central1-docker.pkg.dev/YOUR_PROJECT_ID/supply-scout/web:latest \
  --region us-central1 \
  --allow-unauthenticated \
  --port 8080 \
  --set-env-vars VISUAL_SEARCH_PROVIDER=mock
```

Set real provider credentials with Secret Manager and Cloud Run secret bindings. Configure minimum instances only after measuring cold-start requirements.

## Firebase App Hosting

Firebase App Hosting is the recommended Firebase path for a dynamic Next.js app with Route Handlers. It builds with Cloud Build, serves on Cloud Run/CDN, and supports `apphosting.yaml`. A Blaze project is required. Firebase CLI 14.4+ can deploy local source; GitHub integration is the recommended continuous-delivery flow.

```bash
npm install -g firebase-tools
firebase login
firebase init apphosting
```

Choose an existing Blaze-plan project and create/select an App Hosting backend. The initializer adds the project-specific backend ID to `firebase.json`; keep the committed `apphosting.yaml` runtime configuration. Set the production `NEXT_PUBLIC_SITE_URL` for both BUILD and RUNTIME in the Firebase console or the environment-specific App Hosting YAML, then deploy local source:

```bash
firebase deploy --only apphosting
```

For GitHub delivery, connect the repository and live branch in **Firebase console → Hosting & Serverless → App Hosting**; each push triggers a rollout. A manual GitHub-source rollout is also available:

```bash
firebase apphosting:rollouts:create BACKEND_ID --git-branch main
```

App Hosting framework support changes over time. Verify the current Next.js support schedule before a production rollout, and pin a supported Next.js release if Firebase has not yet certified the newest stable major.

Official references: [Firebase App Hosting](https://firebase.google.com/docs/app-hosting), [deploy local source](https://firebase.google.com/docs/app-hosting/alt-deploy), [configure `apphosting.yaml`](https://firebase.google.com/docs/app-hosting/configure), and [rollouts](https://firebase.google.com/docs/app-hosting/rollouts).

## Browser support and production considerations

Text search and image file selection work in current Chrome, Edge, Firefox, Safari, iOS Safari, and Android Chrome. Live media requires HTTPS outside localhost and browser permission. SpeechRecognition availability and server-backed recognition behavior vary. Mobile `capture` is advisory and chooser behavior is OS-controlled. HEIC decoding depends on the browser/device. Webcam switching was deliberately omitted to keep the bundle and interaction model lean; gallery selection remains the universal fallback.

Before a real launch, connect production inventory/pricing/cart services; add authentication if needed; enforce API rate and body limits at the platform; test assistive technologies on VoiceOver, TalkBack, NVDA, and JAWS; run real iOS/Android camera matrix testing; establish privacy/retention terms; monitor CWV from real users; and validate the selected visual AI provider for latency, safety, cost, and data residency.
