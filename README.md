
# Vaanix — Voice-First Daily-Entry Prototype for Anganwadi Workers


Vaanix is a voice-first daily-work companion concept for frontline and community workers. This working demo focuses on one Indian Anganwadi daily-entry workflow: it turns a short summary into reviewable fields, which the worker checks and corrects before saving. It has a quick local demo and an optional, user-configured Supabase backend.

**The working form, parser, sample roster, and database are India/Anganwadi-specific. Other countries, sectors, and local workflows are roadmap work, not current features.** This is not an official Poshan Tracker integration. Use fictional demo records only. It does not submit government data, offer health advice, or claim measured impact.

## Try it quickly

You need Docker Desktop with Compose.

```sh
docker compose up --build
```

Open [http://127.0.0.1:8080](http://127.0.0.1:8080). Select a language, choose **Use sample sentence**, review and complete the fields, then save. Stop the app with `Ctrl+C`; run `docker compose down` to remove its container.

**Sample mode is ready to use without an account or API key.** The Whisper ONNX model runs entirely in your browser. Sample entries use fictional data and are saved only in this browser. Vaanix does not provide a hosted Supabase project or shared cloud service. In sample mode, the browser console may show a 404 for `config.js`; this is expected. To enable cloud mode, create your own Supabase project and follow the optional setup below. Never use a service-role/secret key in browser code.

For a quick local preview without Docker, use Python 3's built-in server:


```sh
python -m http.server 8080 --bind 127.0.0.1
```

Open [http://127.0.0.1:8080](http://127.0.0.1:8080). The local-only mock flow and backend unit tests need no runtime packages in this repository. To run tests:

```sh
node --test
```

## Languages and devices

The current interface is available in Hindi, Indian English, Bengali, Tamil, and Telugu. These are India-focused interface languages; they do not imply speech parsing for each language. Vaanix is intended to grow through country and worker profiles across Asia, but the present app is only the India demo. It is a responsive web app for current desktop and mobile browsers, so it can be opened on Windows, macOS, iPhone, and Android without a platform-specific install.

The microphone uses the device default input through getUserMedia and records locally until the worker taps Stop or reaches the two-minute limit. Browser noise suppression, echo cancellation, and gain control are requested when available. A multilingual Whisper Tiny ONNX model then transcribes the recording on-device inside a web worker in overlapping chunks; Auto mode lets the model detect the spoken language, while a chosen language acts as a hint. Audio is not sent to a server. The first use downloads about 45 MB of model weights from Hugging Face and caches them; older phones may transcribe more slowly. The model runtime is Transformers.js 4.3.2, loaded from jsDelivr only when transcription begins. It uses WebGPU where available and falls back to WebAssembly. The parser supports a growing set of conversational English and Hindi/Hinglish wording; Bengali, Tamil, and Telugu speech can be transcribed, but their text-to-field parsing is not validated. Review every field, and type the summary if the model is unavailable. Native-speaker testing remains necessary.

The open-source runtime and model are [Transformers.js](https://github.com/huggingface/transformers.js) 4.3.2 and [Whisper Tiny ONNX](https://huggingface.co/onnx-community/whisper-tiny), based on the Apache-2.0 [OpenAI Whisper Tiny model](https://huggingface.co/openai/whisper-tiny). One multilingual model serves every language choice; changing languages does not download another model.
## Run with your own Supabase project (optional)
Sample mode needs no account: entries are saved in your own browser only. This repository does not include a hosted backend. To save entries in the cloud, use your own free Supabase project.

1. Create a project at [supabase.com](https://supabase.com). In the project's API settings, copy the **Project URL** and the **publishable key**.
2. Install the [Supabase CLI](https://supabase.com/docs/guides/cli).
3. In the project folder, run:

   ```sh
   supabase login
   supabase link --project-ref <YOUR_PROJECT_REF>
   supabase db push --dry-run
   supabase db push
   ```

   The dry run lists the migrations that will be applied. The second command applies the files in `supabase/migrations/` in order. If you prefer not to use the CLI, paste each migration file into the Supabase SQL Editor, in filename order.
4. Copy the example config and add your own values.

   Windows PowerShell:

   ```powershell
   Copy-Item src/config.example.js src/config.js
   ```

   macOS / Linux:

   ```sh
   cp src/config.example.js src/config.js
   ```

   Open `src/config.js` and set your Project URL and publishable key. This file is git-ignored; never commit it.
5. Restart the app and reload the page.

**Security:** never put a service-role or secret key in browser code. Keep Row Level Security enabled on every table. The migrations turn it on, and `supabase/tests/daily_entries_rls.test.sql` tests it.


### Data and privacy boundary

- The default demo stores at most ten fictional entries in this browser's local storage.
- Cloud mode writes reviewed fictional entries to the signed-in account. It is separate from government systems.
- Raw voice is transcribed on-device and is not uploaded. Only the reviewed fields are sent to Supabase after explicit save. The runtime and model weights download from their pinned public hosts on first use.
- No real child, beneficiary, worker, Aadhaar, or health information should be entered. The sample roster and measurements are fabricated.
- Before real use, the project needs a privacy review, worker/centre authorization design, retention and deletion rules, security testing, and native-speaker usability testing.

## What the prototype demonstrates

- Natural speech or typed summary → editable fields → missing-field check → read-back → explicit save.
- Child height and weight are not collected; high attendance counts are flagged for review.
- Five-language interface and a typed path when speech is not supported.
- Optional user-owned cloud storage with database-enforced access controls.
- Compressed static delivery, app-shell caching, and a low-privilege Nginx container.

Intended effect: reduce typing effort and make daily work records easier to review. This has not been measured. Any pilot, in India or elsewhere in Asia, should compare entry time, correction rate, completion rate, accessibility, and worker feedback against a baseline before claiming benefits.

## Repository map

- `index.html`, `styles.css`, `src/` — web interface, parser, speech, storage, translations, optional backend.
- `supabase/migrations/` — versioned database schema and row-level security policies.
- `tests/` — parser, backend request, language, and migration-policy checks, plus a generated synthetic corpus in `tests/fixtures/feature-corpus.json`.
- `Dockerfile`, `nginx.conf`, `compose.yaml` — local web serving and container security settings.
- `PROJECT_GUIDE.md` — user-friendly frontend, backend, feature, and limitation guide.
- `LICENSE` — MIT license.

## Security notes

The browser is a public client. The publishable Supabase key is not a password; database policies are the access boundary. Never expose a service-role/secret key in `src/config.js`, the browser, GitHub, or a build artifact. For a hosted project, set authentication rules and allowed origins for your actual deployment, use HTTPS, and review the policies before entering any real data.


To regenerate the fictional parser and language corpus before running the tests, use:

```sh
node tests/generate-corpus.mjs
node --test
```
