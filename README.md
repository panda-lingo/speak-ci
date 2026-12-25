# speak-ci

The merged-run fixes keep source and fallback ownership synchronized while
shortening independent browser jobs. `suite-shells` owns the original eight
product/common shell cases and `suite-quota` owns the remaining 23 guest and
recovery cases. `language-talk-review` owns the original twelve persisted
review cases; `language-curriculum-zh` and `language-curriculum-ja` each own
the four native-control cases for one locale. `canvas` and `canvas-voice`
divide the original 37 page and six voice cases.
`creative-music`, `creative-graphics`, and `creative-admin` divide the existing
67 creative cases by spec family. Every assertion, locale, viewport, and
nine-minute job cap is retained. The exact dispatched source commit supplies
the concurrent Reader warmup, desktop compiler, practice/PDF readiness, and
production build-worker policies; source matrix parity remains required.
Base-path verification consumes the shared web image cache without exporting
it again; the gated production image build remains the cache writer.
All 47 mock-site CI owners select `PLAYWRIGHT_MOCK_TURBOPACK=1`.
The source supplies their owned Turbopack server, browser-only builtin
fallbacks, and finite-worker continuity inside the existing test/job limits.

Managed AI prompts add two browser shards mirrored from the exact Speak source
commit: `language-admin-prompts` verifies prompt/example editing and isolated
save/reset across four interface languages and phone/desktop layouts;
`language-live-controls` verifies native opening, silence and media instructions
for four learning languages. Their individual jobs retain the existing timeout
and artifact policy. Source and adapter ownership checks require both specs
exactly once.

PWA installation and offline recovery are verified by the production runtime-prefix
job against one image at `/` and `/academy`. The job installs Noto CJK fonts for
English/Chinese/Japanese layouts at 375/768/1024/1440px. The source runner retains
successful PWA screenshots per prefix in the existing runtime-prefix postflight
artifact, and the exact dispatched source SHA supplies all tests and app code.

Dashboard verification reads recorded metrics for all ten learning products,
recent activity, vocabulary reviews, and saved Momentum plans. Its dedicated
browser shard covers partial failures, retry, guest/account boundaries, and
375/768/1024/1440px layouts in every English/Chinese/Japanese and light/dark
combination. Noto CJK fonts and always-uploaded dashboard screenshots make the
exact dispatched source commit's rendered output reviewable on every result.
The existing full-stack reader journey also verifies dashboard metrics against
owned source records and follows the saved reading position.

Dashboard overview and Panda discovery have independent nine-minute browser
jobs. The `dashboard` shard owns the 35 overview cases; `suite-pet-discovery`
owns the unchanged 35 guide discovery, responsive, replay, and media-interruption
cases through `pet-onboarding-discovery.e2e.spec.ts`. Both install Noto CJK fonts
and always retain their screenshots. The discovery artifact is named
`pet-onboarding-browser-attempt-*`. Source/adapter matrix and aggregate spec
contracts preserve every scenario exactly once, including all three languages.

Speak Up adds three browser shards mirrored from the exact Speak source commit, so
each finishes well inside its nine minutes: `speak-up` plays the stage itself
(`speak-up-play.e2e.spec.ts`), `speak-up-fit` fits that stage to every phone, text
size and way of using it (`speak-up-fit.e2e.spec.ts`), and `speak-up-everywhere`
runs every other place a learner speaks (`speak-up-everywhere.e2e.spec.ts`). Their
scenarios speak through a simulated microphone, recognizer and synthesizer instead
of real devices or speech services. All three jobs install Noto CJK fonts for the
four learning languages and always upload `speak-up-browser-<shard>-attempt-*`
evidence.

Speak's product pages are being rebuilt as rooms of one house. The front page of a
room has a spec of its own, `<room>-room.e2e.spec.ts`, in the shard that already owns
the product. That shard says `room: true` in the matrix, which installs Noto CJK
fonts and always uploads `room-browser-<shard>-attempt-*` evidence. The contract
compares this key with the Speak source as well. Two shards hold what all rooms share:
`rooms` tries the house's own pieces in one room, and `rooms-doorways` opens the front
page of every rebuilt room at every size.

Momentum adds responsive planner and voice browser coverage. The dedicated shard
checks calendar/Gantt/list, baseline/change/actual, recurrence, resources, and habit
challenges. The existing SQLite/PostgreSQL full-stack journey also verifies real
member persistence, cross-user isolation, and automatic website activities.
The Momentum runner installs Noto CJK fonts before browser execution so Chinese
and Japanese screenshots verify readable text with the site's native fallbacks.

Tutoring adds separate marketplace and classroom browser shards, including
four device widths and two-participant audio/canvas collaboration. The API
job provisions LibreOffice and CJK fonts for real private Office-to-PDF
conversion verification. The adapter's ownership map mirrors these source
workflow additions and verifies the exact dispatched source SHA.

Desktop browser verification retains the source nine-minute job cap. Its
345-second Playwright journey deadline and bounded authored-step progress
reporter leave time for safe postflight evidence; desktop browser traces/results
upload on failure or cancellation, with existing unique names and seven-day
retention. No credentials, API bodies, or raw errors enter the progress records.

Mock-site browser shards emit the Playwright line reporter so responsive case failures and timed-out interactions are visible before the nine-minute job budget expires. Source tests bound action and navigation waits and retain failure traces.

This repository runs GitHub Actions for the private `panda-lingo/speak` repository while keeping the CI repository public.

## Workflow

The workflow dispatcher at `.github/workflows/speak-private-ci.yml` is pinned to
this organization mapping:

| Concern | Value |
| --- | --- |
| Source repository | `panda-lingo/speak` |
| CI repository | `panda-lingo/speak-ci` |
| Published API image | `ghcr.io/panda-lingo/speak` |
| Published web image | `ghcr.io/panda-lingo/speak:web-*` |
| Package publish credentials | `GITHUB_TOKEN` from `panda-lingo/speak-ci` with `packages: write` |

The dispatcher preserves the source workflow's individual test-job names. It
selects a focused reusable workflow through a declarative `target` input, then
the dispatcher quality gate requires every selected test job to succeed before
either image build can begin. The reusable workflow layout is:

| Dispatcher job group | Reusable workflow | Coverage |
| --- | --- | --- |
| API | `private-ci-api.yml` | Go, live AI text, direct mm-gateway, and OMNI audio checks |
| Standalone | `private-ci-standalone.yml` | proxy, mm-gateway, recovery, and local Compose-boundary checks |
| Web browser | `private-ci-web-browser.yml` | unit, mock-site, and runtime-prefix checks |
| Web live | `private-ci-web-live.yml` | live AI text and Live Talk journeys |
| Web full-stack | `private-ci-web-e2e.yml` | desktop and Redroid browser checks |
| Builds | `private-ci-build.yml` | API and web image build/publish jobs |

The private workflow adapts, rather than blindly copies, the source reusable
workflows. Its documented private-only overlays are the explicit
`checkout_repository` / `checkout_ref` / `SPEAK_REPO_TOKEN` boundary,
input-derived image tags, `music-e2e` environment isolation, and dispatcher self-test,
source-ref, and publication inputs. Test commands, matrix rows, timeout
exceptions, and artifact contracts otherwise remain synchronized with
`panda-lingo/speak`.

The dispatcher sparsely checks out the source browser workflow at the exact
requested Speak ref. `scripts/test-private-ci-workflow.sh` compares that live
source matrix with the private adapter and also enforces the current browser
ownership map (`scripts/expected-web-site-shards.txt`), making source-only
additions a failing parity check.

An adapter push-triggered run follows the matching branch name in Speak (for
example, `main`), not a feature branch's latest checkpoint. While a feature
branch changes the matrix, that automatic run can correctly reject the older
source branch. Verification for that checkpoint is the manual dispatch with
`source_ref` set to its exact pushed Speak SHA; retain the strict parity check.

The current mock-site matrix mirrors the source workflow's bounded, isolated
lifecycles:

| Matrix row | Source specs |
| --- | --- |
| `dashboard` | `dashboard-overview.e2e.spec.ts` (recorded metrics, suggestions, plans, account isolation, localized responsive layouts) |
| `speak-up` | `speak-up-play.e2e.spec.ts` (the Speak Up stage with a simulated microphone, recognizer and synthesizer) |
| `speak-up-fit` | `speak-up-fit.e2e.spec.ts` (the same stage under reduced motion, by keyboard, on short phones and phones on their side, and with 200% text) |
| `speak-up-everywhere` | `speak-up-everywhere.e2e.spec.ts` (first visit, Today, landing, shell, Say it aloud, Reader and Practice with the same simulated voice) |
| `rooms` | `rooms.e2e.spec.ts` (the night card, the house in the header, dialogs, the passport's house and passing messages) |
| `rooms-doorways` | `rooms-doorways.e2e.spec.ts` (the front page of every rebuilt room at every size and with 200% text) |
| `suite-shells` | `standalone-sites-shells.e2e.spec.ts` |
| `suite-quota` | `standalone-sites-quota.e2e.spec.ts` |
| `suite-pet` | `standalone-sites-pet.e2e.spec.ts` |
| `suite-pet-discovery` | `pet-onboarding-discovery.e2e.spec.ts` (guide navigation, localized responsive lessons, replay, and media interruption) |
| `suite-availability` | `standalone-sites-availability.e2e.spec.ts` |
| `suite-theme` | `product-site-theme.e2e.spec.ts` (product shell light/dark theme inheritance and Reader gutters) |
| `language` | `dictionary-page.e2e.spec.ts`, `speech-grammar-results.e2e.spec.ts` |
| `language-switching` | `learning-language.e2e.spec.ts` (Chinese/Japanese selection, enrollment, persistence, guest isolation, responsive UI) |
| `language-talk-review` | `talk-review-language.e2e.spec.ts` (persisted review metrics and owned audio at four widths) |
| `talk-room` | `talk-room.e2e.spec.ts` (the way into a conversation: its doors, scenes, kept conversations and getting ready) |
| `talk-room-inside` | `talk-room-inside.e2e.spec.ts` (the conversation, its review, and every size) |
| `vocabulary-room` | `vocabulary-room.e2e.spec.ts` (words on a string, lists, and words for the level) |
| `reviews-room` | `reviews-room.e2e.spec.ts` (the stack that waits, a review, and its end) |
| `language-curriculum-zh` | `learner-zh-language.e2e.spec.ts` (Chinese native vocabulary, grammar, dictionary, and practice) |
| `language-curriculum-ja` | `learner-ja-language.e2e.spec.ts` (Japanese native vocabulary, grammar, dictionary, and practice) |
| `language-study` | `study-language.e2e.spec.ts` (native SRS review and adaptive learning controls) |
| `language-games` | `games-language.e2e.spec.ts` (six native games, real lifecycle protocol, language rankings, responsive speech controls) |
| `language-practice` | `practice-language.e2e.spec.ts` (82 native topics, adaptive practice text, date/phrase handling, responsive controls) |
| `language-pet` | `pet-language.e2e.spec.ts` (native Panda guidance, responsive controls, deferred voice startup) |
| `language-exam` | `exam-language.e2e.spec.ts` (native authored practice preview, responses, submission, progress and retry controls) |
| `exam-room` | `exam-room.e2e.spec.ts` (answers that are never lost, results, the library and every size) |
| `language-music` | `music-language.e2e.spec.ts` (native music-learning controls and responsive learning feedback) |
| `language-community` | `community-language.e2e.spec.ts` (native shared-content/feedback workflows and deferred-search isolation) |
| `language-feeds` | `feeds-language.e2e.spec.ts` (native feed inbox, article, speech, and configuration) |
| `language-agent` | `agent-language.e2e.spec.ts` (native learner/admin connectors, tasks, schedules, and stale-response guards) |
| `language-setup` | `setup-language.e2e.spec.ts` (native initial administrator and TOTP recovery) |
| `language-admin-overview` | `admin-overview-language.e2e.spec.ts` (native system health, audit and user management) |
| `language-admin-settings` | `admin-settings-language.e2e.spec.ts` (native config, plan fields, billing and promo recovery) |
| `language-admin-prompts` | `admin-prompt-language.e2e.spec.ts` (language-specific prompt/example editing and isolated save/reset) |
| `language-live-controls` | `live-control-prompts.e2e.spec.ts` (native SDK opening, silence, image and video instructions) |
| `language-graphics` | `graphic-books-language.e2e.spec.ts` (native illustrated-book creation and narration lifecycle) |
| `voice-agent` | `voice-agent-page.e2e.spec.ts` |
| `creative-music` | `music-page.e2e.spec.ts` |
| `creative-graphics` | `graphic-book-workspace.e2e.spec.ts`, `graphic-books-room.e2e.spec.ts` (how a book is made and read, and the front page of its room) |
| `creative-admin` | `admin-plan-mm-gateway.e2e.spec.ts`, `admin-live-provider.e2e.spec.ts` (provider defaults and persistence at 375, 768, and 1440 pixels) |
| `reader-selection` | `reader-selection-visual-explanation.e2e.spec.ts` |
| `memory` | `memory-room.e2e.spec.ts` (painting a day, the album, and what the learner told) |
| `memory-behind` | `memory-room-behind.e2e.spec.ts` (notes, rules, every state and every size) |
| `momentum` | `momentum-page.e2e.spec.ts`, `momentum-voice-page.e2e.spec.ts` |
| `canvas` | `canvas-page.e2e.spec.ts` (notebooks, multimedia, and responsive evidence) |
| `canvas-voice` | `canvas-voice-page.e2e.spec.ts` (voice controls and responsive evidence) |
| `memos` | `memos-room.e2e.spec.ts` (writing by speaking, pages, private pages and every size, in four languages) |
| `tutoring` | `tutoring-page.e2e.spec.ts` |
| `tutoring-classroom` | `tutoring-classroom.e2e.spec.ts`, `tutoring-classroom-upload.e2e.spec.ts` (shared lessons and compressed upload UI at four widths) |
| `tutoring-assignments` | `tutoring-assignments.e2e.spec.ts` (student publication, member acceptance, payment handoff) |
| `media-compression` | `media-upload-compression.e2e.spec.ts`, `exam-media-upload.e2e.spec.ts` (native encoders, output integrity, and Exam submission metadata) |

Successful tutoring and native media compression browser jobs retain their
screenshots and codec evidence as workflow artifacts for review.

Each row owns one fresh Next.js process and one Playwright worker. This keeps
the longest standalone lifecycle out of a shared process while preserving the
exact source-suite union.

Each reusable workflow receives the same `panda-lingo/speak` repository and ref
mapping as explicit inputs. The called jobs set `CHECKOUT_REPOSITORY` and
`CHECKOUT_REF` from those inputs and retain `SPEAK_REPO_TOKEN`; this makes the
private-source boundary visible even though the jobs live in focused files.

The workflow contains the copied `panda-lingo/speak` test, build, and publish jobs and asks them to:

- validate its own job timeout and quality-gate contract in a fast
  `test-private-ci-workflow` job
- check out `panda-lingo/speak` with `SPEAK_REPO_TOKEN`
- run the test matrix
- run both the direct provider-backed mm-gateway e2e and the complete `/music`
  browser journey when their mirrored settings are configured; the browser
  enters style and lyric direction, composes final inputs, starts asynchronous
  generation, waits for `completed`, and validates recognizable audio bytes
- pin the supervisor-capable mm-gateway revision whose status reads return
  cached snapshots; provider logs containing prompts or signed media URLs are
  excluded from uploaded artifacts
- exercise the source repository's standalone PostgreSQL, VictoriaMetrics, and
  rclone recovery smoke before images can be built or published
- exercise the local Compose network-boundary contract and upload its
  non-secret postflight evidence on every result
- run the source repository's uncached OMNI audio-practice, pinned music-analysis,
  and voice-memo e2e contract when the mirrored `OMNI_*` settings are present
- run the source repository's real Live Talk and voice-agent browser journey
  when the selected provider's settings are present; the journey configures
  the Free plan through the Admin Portal UI before both learner exchanges
- bootstrap Redroid without an APT index refresh: use the hosted runner's
  tool baseline, download the official Android Platform-Tools archive only when
  `adb` is absent, make only a bounded no-index repair attempt for a missing
  matching binder module, then validate and re-export the logged tool directory
  for the later browser step
- build the API and web images
- optionally publish the images back to `ghcr.io/panda-lingo/speak`

Automatic behavior:

- pushes to `main` and tags that start with `v` run tests and image builds against the matching source ref in `panda-lingo/speak`
- pushes to `main` and tags that start with `v` also publish images
- manual runs can choose any `source_ref` from `panda-lingo/speak` and can force publishing with the `publish_image` input

The dispatcher intentionally has no `pull_request` trigger. A branch from a
`speak-ci` pull request is not a valid source ref in `panda-lingo/speak`, and
protected live-test environments accept only trusted main-branch execution.
Workflow changes are verified by their main-branch run and by an exact-ref
manual dispatch against the intended Speak commit.

## Runtime-prefix verification contract

The fallback workflow must build the source repository's web image without
`NEXT_PUBLIC_API_URL` or `NEXT_PUBLIC_BASE_PATH` build overrides. The source
image contains validated runtime tokens; its `test-web-base-path` job runs the
source `npm run test:e2e:base-path` contract, which starts fresh containers
from one image at both `/speak` and `/academy`. This keeps fallback CI aligned
with the deploy-without-rebuild guarantee instead of testing a separately
prefix-built image.

## Job timeout contract

The workflow uses a declarative timeout budget for every job:

| Job group | `timeout-minutes` | Constraint |
| --- | ---: | --- |
| ordinary `test-*` and `build-*` jobs | 9 | Must remain strictly below 10 minutes |
| `test-api-mm-gateway-e2e` | 25 | Covers the source build and full asynchronous provider deadline |
| `test-web-ai-text-live (music)` | 40 | Covers setup, composition, generation, terminal polling, and audio validation |
| `quality-gate` | 5 | Must remain strictly below 10 minutes |

Every ordinary job must declare an integer timeout from 1 through 9; only the
two data-driven music exceptions above may exceed it. The `quality-gate` must
list every dispatcher `test-*` job in `needs`, including the direct and
standalone `mm-gateway` checks, the stateful recovery smoke, and the local
Compose-boundary contract. The live browser job depends on both the text and
direct gateway prerequisites, and its matrix remains serial so provider calls
cannot overlap. The contract script checks the dispatcher-to-reusable mapping,
timeouts, topology, and result gate so new work cannot bypass coverage.

## Required Setup

1. In this repository, add an Actions secret named `SPEAK_REPO_TOKEN`.
2. Use a token that can read the private `panda-lingo/speak` repository.
3. Mirror `IMAGE_PROVIDER`, `IMAGE_BASE_URL`, and `IMAGE_MODEL` as repository
   variables, plus `IMAGE_API_KEY` as a repository secret. Music verification
   uses the configured Vertex Lyria path: keep `MUSIC_PROVIDER=vertex` and the
   same explicit Vertex Lyria `MUSIC_MODEL` pin in both `speak` and `speak-ci`,
   with service-account JSON supplied only through `VERTEX_CREDENTIALS_JSON`.
   Vertex deliberately does not require `MUSIC_API_KEY` or `MUSIC_BASE_URL`.
   A generic non-Vertex API-key backend remains supported when explicitly
   configured with `MUSIC_PROVIDER`, `MUSIC_MODEL`, `MUSIC_BASE_URL`, and
   `MUSIC_API_KEY`.

   The retired MiniMax web-session/SSH incident path is not a CI dependency:
   workflows do not inject session credentials or egress SSH settings, start its
   sidecar, or select a separate session-auth branch. Remove the obsolete
   `MINIMAX_TOKEN`, `MINIMAX_UUID`, and `MINIMAX_EGRESS_SSH_KEY` configuration;
   no credential values belong in this repository or in job summaries.
   Workflow contracts positively require Vertex credential/model mapping and
   the generic API-key branch, reject retired sidecar/session wiring, and retain
   all six live browser scenarios, provider validation, bounded timeouts and
   strict security/postflight gates. Literal contract patterns, including the
   leading hyphen in each `- scenario:` matrix row, are data rather than search
   options. A green configuration skip is not provider
   coverage; inspect actual real image/music execution before declaring success.

   The matrix maps only the music
   row to `music-e2e`; all other live-browser rows use the secretless
   `ci-unprivileged` environment. The direct e2e derives the
   project from the service account and defaults Lyria to the global endpoint;
   deployment-only
   `VERTEX_PROJECT` and `VERTEX_LOCATION` overrides are not injected into this
   check. The direct mm-gateway e2e is an explicit successful no-op until its
   selected provider configuration is complete.
4. Mirror `OMNI_API_FORMAT`, `OMNI_BASE_URL`, and `OMNI_MODEL` as repository
   variables and `OMNI_API_KEY` as a repository secret. Repository-level
   values take precedence over inherited organization values and keep all four
   settings bound to the same provider.
5. Mirror the Live Talk provider mapping below. The current selection is
   `LIVE_TALK_API_FORMAT=vertex` and
   `LIVE_TALK_MODEL=gemini-live-2.5-flash-native-audio`.

   | Format | Required variables/secrets | Endpoint and authentication |
   | --- | --- | --- |
   | `vertex` | `LIVE_TALK_MODEL` variable and `VERTEX_CREDENTIALS_JSON` secret | Default `https://us-central1-aiplatform.googleapis.com`; optional `LIVE_TALK_BASE_URL` override. Derive project from service-account JSON and use `LIVE_TALK_VERTEX_LOCATION` when explicitly configured, otherwise `us-central1`. Authenticate through the official Google Gen AI SDK in the backend. No `LIVE_TALK_API_KEY` required. |
   | `gemini`, `openai` | `LIVE_TALK_MODEL`, `LIVE_TALK_BASE_URL` variables and `LIVE_TALK_API_KEY` secret | Explicit endpoint and plan API key. |

   The format is authoritative; unsupported formats and malformed Vertex
   credentials fail preflight. Only missing selected-provider configuration
   may skip a secretless run. The full-stack runner passes Vertex credentials
   only to the API; Playwright and Next receive a non-secret readiness marker.
   `LIVE_TALK_VERTEX_LOCATION` is an optional lowercase location identifier
   scoped to this Live Talk job. The runner injects the selected value as
   `VERTEX_LOCATION` only into the API and discards ambient location overrides.
   Empty endpoints and previous Vertex global/Gemini Developer API default
   origins resolve to the regional default. Custom endpoints and explicitly
   selected locations remain operator choices.
   It never chooses another region automatically after a provider failure.
   Music's separate global location mapping is unchanged.
   Google's [Live API model availability](https://firebase.google.com/docs/ai-logic/live-api?hl=en)
   excludes Vertex Live models from `global`; the approved Live default is
   `us-central1` with its regional API origin.
   The browser selects the provider through `/admin/plans`, verifies Vertex's
   auto-filled endpoint, and completes real chatbot and voice-agent calls.
   Both Vertex calls keep `live_provider=vertex` while using the compatible
   `gemini` adapter and ephemeral tickets. The combined browser journey has a
   five-minute test deadline inside the existing nine-minute job cap.
6. Keep the workflow job permissions at `packages: write` so the repository `GITHUB_TOKEN` can publish `ghcr.io/panda-lingo/speak`.

Without `SPEAK_REPO_TOKEN`, the workflow can start in this public repo, but every job that checks out the private source tree will fail.
If the resolved `OMNI_*` configuration is incomplete, the live OMNI job is an
explicit successful no-op. Configure all four values at repository scope before
dispatching a live run; GitHub otherwise resolves any organization defaults.
The Live Talk job follows the same explicit-no-op rule only when its entire
`LIVE_TALK_*` configuration is absent or incomplete; a non-empty unsupported
format fails as a configuration error.

## Language Exchange verification

The private browser matrix mirrors the source repository's `exchange` and
`exchange-room` shards. The first verifies availability, search, matching and
reminders at phone, tablet and desktop sizes; the second verifies two-participant
audio, shared canvas, consent and private feedback. Both preserve screenshots
and traces, and install CJK fonts for Chinese and Japanese evidence. Source
Go integration tests and web unit tests continue to run for the exact requested
`source_ref`; image publication remains gated by all required jobs.

Canvas browser coverage mirrors the selected Speak source commit: `canvas`
owns `canvas-page.e2e.spec.ts` and `canvas-voice` owns
`canvas-voice-page.e2e.spec.ts`. Both install Noto CJK fonts and always retain
`canvas-browser-${matrix.name}-attempt-*` screenshots and traces.
The private workflow contract checks both the exact source matrix and
the Canvas evidence policy before image publication.
