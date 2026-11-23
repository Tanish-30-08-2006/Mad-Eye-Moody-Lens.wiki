Welcome to the Mad-Eye-Moody-Lens wiki!
# Mad-Eye Moody Lens

Mad-Eye Moody Lens is a DA-IICT Software Engineering project for examining images, audio recordings, and videos that may have been generated or manipulated. The web analyser uses pretrained models to flag material for closer review. You can also compare images, check file hashes, and inspect provenance records. Each tool answers a different question about the file.

## Choose a tool

| Question | Where to start | What you can see |
| --- | --- | --- |
| Does this image, recording, or video show signs of generation or manipulation? | Web analyser | A verdict, individual model scores, and the details available for the media. Results can include face heatmaps or flagged intervals. |
| Are these images exact copies or visually similar versions? | Duplicate Image Detector | Exact byte matches and perceptual similarity across a batch of images, with an option to export a PDF report. |
| Do these files match byte for byte, or do they match an earlier record? | SHA-256 Generator & Comparator | File hashes, comparisons, and JSON manifest export and verification. These checks run in the browser. |
| What has this image disclosed about its origin or edits? | Chrome side panel, under Provenance | C2PA Content Credentials when present, along with unsigned metadata hints. |

Start with the analyser when you need a screening result. Use the duplicate detector when a copy may have been resized or re-encoded. Use SHA-256 when exact file identity matters. Review the original source alongside the result, especially before sharing a claim about the media.

## Where the code lives

| Component | What it does | Documentation |
| --- | --- | --- |
| Web app | A React and TypeScript interface for media analysis, duplicate detection, and file integrity checks. | [Web source](https://github.com/Tanish-30-08-2006/Mad-Eye-Moody-Lens/tree/main/functional-ui-models-backend/frontend) |
| Shared backend | The FastAPI service, Celery workers, detector registry, upload validation, and result storage. | [Website and backend setup](https://github.com/Tanish-30-08-2006/Mad-Eye-Moody-Lens/blob/main/functional-ui-models-backend/README.md) |
| Chrome extension | Webpage scans and side-panel review for images, audio, and video, with selectable detection providers. | [Chrome extension setup](https://github.com/Tanish-30-08-2006/Mad-Eye-Moody-Lens/blob/main/Browser_Extension/README.md) |
| Telegram bot | Sends photos, recordings, and videos to the shared API and returns short results in chat. | [Telegram bot setup](https://github.com/Tanish-30-08-2006/Mad-Eye-Moody-Lens/blob/main/telegram-bot/README.md) |
| Reddit API adapter | Adds Reddit-oriented media and batch routes to the shared API when the adapter is installed. | [Reddit backend handoff](https://github.com/Tanish-30-08-2006/Mad-Eye-Moody-Lens/blob/main/reddit_extension/backend/docs/BRAIN-INTEGRATION.md) |

## How media analysis runs

The web analyser, Telegram bot, and Chrome extension can use the same Moody Lens API. FastAPI validates uploads and sends work to Celery over Redis. The local Docker stack uses PostgreSQL for result metadata and a storage volume for queued uploads and heatmaps. The Reddit adapter can use the same workers.

```mermaid
flowchart LR
    Web[Web analyser] --> API[FastAPI]
    Chrome[Chrome extension] --> API
    Telegram[Telegram bot] --> API
    API --> Redis[Redis queue]
    Redis --> Fast[Image and audio worker]
    Redis --> Video[Video worker]
```

Image and audio results come back in the initial response. Video analysis starts a job, and clients poll `/api/v1/jobs/{job_id}` for progress and the result. The default models check for generated images, manipulated faces, and synthetic speech. Video analysis samples frames and can check a usable soundtrack. [API routes](https://github.com/Tanish-30-08-2006/Mad-Eye-Moody-Lens/blob/main/functional-ui-models-backend/backend/app/api/routes.py) · [Model and service settings](https://github.com/Tanish-30-08-2006/Mad-Eye-Moody-Lens/blob/main/functional-ui-models-backend/backend/app/core/config.py)

A detector score is one signal. A hash describes file bytes. A Content Credential describes claims attached to a file and how they were signed. Unsigned metadata can be edited, and a missing credential leaves the origin unverified. The destination for a detection request depends on the selected provider. The website's hash tools and the Chrome provenance check process file bytes locally. [SHA-256 implementation](https://github.com/Tanish-30-08-2006/Mad-Eye-Moody-Lens/tree/main/functional-ui-models-backend/frontend/src/features/forensic-utilities/sha256) · [Provenance guide](https://github.com/Tanish-30-08-2006/Mad-Eye-Moody-Lens/blob/main/Browser_Extension/docs/provenance/README.md)

## Run the project locally

Start with Docker Compose and stub detectors if you want to exercise the interface and API without downloading model weights. From the repository root, create the local environment file.

```bash
cd functional-ui-models-backend
test -f .env || cp .env.example .env
```

In `.env`, set `MML_DETECTOR_BACKEND=stub`. Set a local PostgreSQL password in `POSTGRES_PASSWORD` and use the same password in `MML_DATABASE_URL`. Set `MML_CLIENT_HASH_SECRET` to a long random value. Then start the services.

```bash
docker compose -f docker-compose.prod.yml up -d --build
```

After the workers start, check `curl -fsS http://127.0.0.1:8080/api/v1/ready` and open [the local web app](http://127.0.0.1:8080). Stub mode is for checking the flow with predictable scores. The backend guide also covers downloading the configured models and running Python, Redis, and Vite without Docker. [Local development and model setup](https://github.com/Tanish-30-08-2006/Mad-Eye-Moody-Lens/blob/main/functional-ui-models-backend/README.md)

- **Chrome.** Open `chrome://extensions`, enable Developer mode, and load the `Browser_Extension/` directory as an unpacked extension. Choose the Moody Lens server provider to connect to your local stack, or configure the provider you use. [Extension guide](https://github.com/Tanish-30-08-2006/Mad-Eye-Moody-Lens/blob/main/Browser_Extension/README.md)
- **Telegram.** Configure a bot token and point the bot at your backend. Docker Compose can run it through the optional `telegram` profile. Send `/status` to check the API connection before trying a media file. [Bot configuration](https://github.com/Tanish-30-08-2006/Mad-Eye-Moody-Lens/blob/main/telegram-bot/README.md)

## Verify a change

Run the checks for the component you changed after installing its development dependencies. Use stub mode for application and API checks, and evaluate detector accuracy separately on representative media.

| Component | Command |
| --- | --- |
| Shared backend | Run `pytest -q` from `functional-ui-models-backend/backend`. |
| Web app | Run `npm ci`, `npm test`, and `npm run build` from `functional-ui-models-backend/frontend`. |
| Chrome extension | Run `npm --prefix Browser_Extension/backend test` from the repository root. For UI changes, reload the unpacked extension and try the affected control in Chrome. |
| Telegram bot | Run `python -m pytest tests/test_units.py -v` from `telegram-bot`. |
| Reddit API adapter | Run `python -m pytest -ra` from `reddit_extension/backend` after following the adapter setup. |

Include the media type, selected provider, expected behaviour, and actual result when reporting a problem. Those details help reproduce the issue across clients. [GitHub Issues](https://github.com/Tanish-30-08-2006/Mad-Eye-Moody-Lens/issues) · [CI workflow](https://github.com/Tanish-30-08-2006/Mad-Eye-Moody-Lens/blob/main/.github/workflows/ci.yml)
