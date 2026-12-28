# myRecipes: Product & Technical Specification

- **Status:** Draft v1.0 (Aligned)
- **Last updated:** 2026-12-27
- **Repository:** `cbourgui/myRecipes`
- **Client stack:** Kotlin Multiplatform (KMP) + Compose Multiplatform
- **Backend stack:** Self-hosted / vendor-neutral Kotlin (Ktor) + PostgreSQL + S3-compatible object storage
- **Canonical recipe format:** Cooklang (`.cook`)

---

## 1. Problem Statement & Product Goals

Cooking from scattered bookmarks, chat messages, and ad-heavy blogs breaks down in three recurring ways:

1. **Lost recipes:** Recipes tried once or shared by friends disappear across screenshots, browser tabs, messages, and paper scraps.
2. **Repeated mistakes:** Without recording what went wrong or what to adjust next time (too salty, needed 10 minutes longer, swap pan size), the same errors repeat on future cooks.
3. **Hostile web reading experience:** Accessing a recipe online while cooking means fighting popups, auto-playing video ads, cookie banners, and multi-page filler stories.

### Goals
- Capture any recipe cleanly from a URL, pasted text, manual entry, or a photo (printed or handwritten) with source attribution intact.
- Store recipes in an open, human-readable format (**Cooklang `.cook`**) so users keep long-term ownership and compatibility with external Cooklang tools.
- Make improvements unavoidable while cooking through inline **"To improve"** alerts attached directly to specific ingredients and steps, paired with automatic revision history.
- Deliver a fast, ad-free cooking view that works offline on phone, tablet, desktop, and browser.
- Run as an open multi-tenant service that remains Dockerized and vendor-neutral so it can be self-hosted or deployed on any cloud.

### Non-Goals (MVP)
- Social feed, public recipe discovery, comments between strangers, or ratings.
- Household/multi-editor collaborative editing on the same recipe library.
- Two-way sync from Google Drive back into PostgreSQL (Drive is a one-way mirror).
- Shopping lists and meal planning (deferred to v2).
- Nutrition / calorie calculation.

---

## 2. Target Platforms & Phased Rollout

| Platform | UI & Shared Core | Local Persistence | Offline Support | Target Phase |
|---|---|---|---|---|
| **Android** (phone & tablet) | Compose Multiplatform + shared KMP | SQLDelight (SQLite + FTS5) + disk media cache | Full offline-first (read, edit, annotate, cook, search) | **Phase 1 (MVP)** |
| **Desktop** (macOS, Windows, Linux) | Compose Multiplatform JVM + shared KMP | SQLDelight (SQLite + FTS5) + disk media cache | Full offline-first | **Phase 1 (MVP)** |
| **Web** (Browser / Wasm) | Compose Multiplatform Wasm + shared KMP | Online-first HTTP cache (MVP); OPFS SQLite / IndexedDB (v1.1) | Online read/write in MVP; full offline in v1.1 | **Phase 1 (MVP)** / offline in **v1.1** |
| **iOS / iPadOS** | Compose Multiplatform + shared KMP | SQLDelight (SQLite + FTS5) + disk media cache | Full offline-first | **Phase 2 (v1.1)** |

Delaying iOS to v1.1 unblocks MVP development until Apple Developer enrollment and Sign in with Apple credentials are provisioned, while keeping all business logic, parsing, scaling, and Compose UI shared from day one.

---

## 3. Functional Requirements & User Flows

### 3.1 Recipe Capture

Users can create recipes through four entry points:

1. **URL Import (Ad-Free):**
   - Paste a URL in-app or share directly from a mobile browser via the **OS Share Sheet** ("Share to myRecipes").
   - Before scraping, the backend checks the user's library for a normalized canonical URL match. If a duplicate exists, the app prompts: **Open existing** or **Import as new**.
   - **Deterministic first:** The backend fetches the page and parses Schema.org `JSON-LD` (`@type: Recipe`) or HTML microdata into canonical `.cook` text. Deterministic URL imports are unlimited.
   - **AI fallback:** If structured metadata is missing, malformed, or incomplete, the backend extracts readable article text and invokes the configured AI provider to produce `.cook` text (counts against the user's monthly AI quota unless BYOK is configured).
   - **Blocked-site fallback:** If a target site returns HTTP 403/429, hits a paywall/anti-bot wall, or points to a social media post/video (Instagram, TikTok, YouTube), the app does not attempt to bypass bot checks. Instead, it displays a guided fallback allowing the user to paste the recipe text or attach screenshots/photos.
2. **Pasted Text / Manual Entry:**
   - Paste unstructured text from a message, email, or note and parse it into `.cook` via the AI provider, or create a blank recipe directly in the visual or raw editor.
3. **Photo Capture / Upload (Printed or Handwritten):**
   - Take one or more photos (or upload images) of a cookbook page or handwritten card.
   - The client resizes and compresses the image for upload while keeping enough resolution for OCR (max 2048 px on the long edge, JPEG/WebP).
   - The multimodal AI provider extracts the recipe into `.cook`.
   - The original photo is retained as an attached `ORIGINAL_SOURCE` reference image so the user can always double-check unclear handwriting or numbers.
4. **Import Review Step:**
   - Every automated import opens a review screen showing parsed metadata, ingredients, steps, timers, cookware, and source attribution (plus the original photo side-by-side for OCR imports). Nothing is committed to the library until the user taps **Save**.

### 3.2 Cooklang-Native Representation & Hybrid Editor

Every recipe version is stored as canonical Cooklang (`.cook`) text with YAML frontmatter. Example:

```cooklang
---
title: Tarte Tatin
servings: 6
prep time: 30 minutes
cook time: 45 minutes
locale: fr
source: Mamie Claire
collections:
  - Desserts
  - Family Classics
tags:
  - apples
  - autumn
  - baking
---

= Caramel & Apples

Peel and quarter @apples{1.2%kg}(Golden or Reinette, cored).

Melt @unsalted butter{80%g} and @granulated sugar{150%g} in a #cast-iron skillet{} over medium heat for ~caramel{8-10%minutes} until amber.

Arrange the apples tightly over the caramel and cook for ~apples{15%minutes}. Sprinkle with @?cinnamon{1%pinch}.

= Assembly

Cover with @puff pastry{1%sheet}(chilled), tucking the edges down inside the skillet.

Bake in a preheated #oven{} at 190°C for ~bake{25%minutes} until golden. Rest for ~rest{10%minutes} before inverting onto a serving plate.
```

#### Hybrid Visual Editor (Default)
Because most users do not want to type `@`, `#`, and `~` tokens manually, the default editor presents a structured UI backed by the Cooklang AST:
- **Metadata form:** Title, servings, prep/cook times, locale, source attribution, collections, tags, cover photo.
- **Editable Ingredients panel:** Displays all ingredients aggregated from the recipe. Editing a quantity, unit, prep note, or optional flag in the Ingredients panel updates the corresponding `@ingredient{...}` token inline in its step.
  - If an ingredient appears in multiple steps (for example, butter split between dough and glaze), the panel shows each step occurrence so the user can edit one or both without ambiguity.
  - **Unplaced / prep ingredients:** If a user adds an ingredient in the Ingredients panel before mentioning it in any step (or an imported recipe lists ingredients never referenced individually in steps), the serializer places it in a dedicated `= Ingredients` prep section (or attaches it when referenced later), keeping the file valid standard Cooklang without requiring non-standard extensions.
- **Structured Steps & Sections:** Drag to reorder steps or sections; insert inline ingredient chips, cookware chips, and timers via quick-pick toolbar buttons or `@`/`#`/`~` shortcuts; attach optional step photos.

#### Raw `.cook` Editor Toggle
Users can switch any recipe into a raw `.cook` text editor with syntax highlighting, live validation diagnostics from `shared-cooklang`, and a live rendered preview. Switching back to the visual editor re-parses the `.cook` text into the structured UI (blocking switch only if there is a blocking syntax error, with line/column error highlights).

### 3.3 Inline Annotations ("To improve" & "Tip / Note")

Annotations exist strictly inline on individual **steps** or **ingredient occurrences** (there is no separate recipe-level comment thread).

- **Two annotation kinds:**
  - **`TO_IMPROVE`:** Highlighted with an alert banner/chip in both Read View and Cooking Mode so mistakes are surfaced right before you repeat them (e.g., *"Cut sugar to 120 g — 150 g burned too fast"*). Supports:
    - **Mark resolved:** Collapses the alert into a resolved log entry (hidden during cooking, viewable in annotation history).
    - **Apply to recipe:** Opens the targeted step or ingredient in edit mode with the annotation visible at the top; saving the edit offers a one-tap checkbox to mark the annotation resolved and pre-fills the version change note.
  - **`TIP`:** Displays as a quiet inline badge/callout next to the step or ingredient across cooks (e.g., *"Use salted Normandy butter if available"*).
- **Storage & privacy:** Annotations are stored in PostgreSQL (and synced to the local offline DB), not embedded inside the canonical `.cook` text. This keeps `.cook` files clean and ensures personal notes remain private unless explicitly included on share or Drive export.
- **Lifecycle across edits:**
  - Editing a step or ingredient keeps its attached annotations intact.
  - Deleting a step or ingredient permanently deletes its attached annotations (with an undo toast during the editing session before save).

### 3.4 Automatic Revision History & Append-Only Restore

- Every save that modifies `.cook` content creates a new immutable snapshot (`version_number` 1, 2, 3...) recording timestamp, optional user change note, and originating device ID.
- **Diff view:** Users can compare any two versions in two modes:
  - **Structured diff:** Highlights added/removed/changed ingredients, quantities, timers, metadata, and step text.
  - **Raw `.cook` diff:** Standard line-by-line unified diff.
- **Append-only restore:** Restoring an older version (e.g., restoring v2 when HEAD is v5) creates a **new version v6** containing v2's `.cook` text and `restored_from_version = 2`. History is never rewritten or erased.
- **Annotations on restore:** Existing active annotations from HEAD are reconciled against v6's AST. Annotations whose anchored ingredient or step still matches in v6 are preserved; annotations targeting items absent from v6 are deleted (shown in a confirmation summary before executing the restore).

### 3.5 Cooking Mode

Designed for hands-busy kitchen use on phones, tablets, and laptops:
- **Keep screen awake:** Acquires platform wake lock while Cooking Mode is active (Android `FLAG_KEEP_SCREEN_ON`, iOS `isIdleTimerDisabled`, Desktop/JVM wake guard where supported, Browser Screen Wake Lock API).
- **Checkable ingredients and steps:** Tap to check off measured ingredients and completed steps. State is scoped to the active cooking session, survives screen rotation and short app backgrounding, and resets with a single **Reset checklist** button.
- **Responsive two-pane layout:** On tablets and desktops (width >= 840 dp), ingredients stay pinned in a scrollable left pane alongside steps on the right. On phones, a sticky collapsible Ingredients drawer sits above steps.
- **Native tap-to-start timers:** Every Cooklang `~name{duration%unit}` token renders as an interactive timer pill. Tapping starts a named countdown timer; multiple timers can run concurrently in a bottom dock with local OS notifications and audible chimes when finished.
- **Step-by-step focus mode:** One-tap switch to a large-type single-step view with oversized Prev/Next targets, inline ingredient amounts for that step, tap-to-start timers, and prominent `TO_IMPROVE` alerts for that step.

### 3.6 Multi-Language, Scaling & Unit Conversion

- **Original language preserved:** Recipes are stored in their original language (`locale` metadata in YAML frontmatter, e.g., `fr`, `en`).
- **On-demand translation:** Any recipe can be translated into the user's preferred language on demand via the AI provider. Translations preserve Cooklang syntax (`@`, `#`, `~`), keep original quantities untouched, and are cached in PostgreSQL per `(recipe_version_id, target_locale)` so viewing a translated recipe again incurs zero AI cost.
- **Servings scaling:**
  - Adjust servings via stepper (`0.5x`, `1x`, `2x`, or arbitrary serving count).
  - Scales numeric quantities, fractions, and ranges (`2-3` -> `4-6`) across both the Ingredients panel and inline step text.
  - Displays a subtle advisory icon next to leaveners, yeast, salt, and strong spices when scaling beyond `2x` or below `0.5x`.
- **Unit & temperature conversion:**
  - Toggle display between **Original**, **Metric**, and **Imperial (US)**.
  - Direct conversions: mass (`g`, `kg`, `oz`, `lb`), volume (`ml`, `cl`, `l`, `tsp`, `tbsp`, `fl oz`, `cup`), and temperature (`°C` <-> `°F`, including oven temperatures detected inside step prose such as `350°F` -> `175°C` and `180°C` -> `355°F`).
  - **Ingredient-aware volume-to-weight conversion:** A curated, localized (EN/FR) density lookup table maps common ingredients (all-purpose flour, bread flour, granulated/brown/powdered sugar, butter, water, milk, cream, olive oil, honey, rice, rolled oats, cocoa powder, etc.) between cups/tbsp and grams. Density-converted values display a `~` prefix and tooltip (e.g., `~120 g`) to distinguish them from exact conversions.
  - **Smart culinary rounding:** Rounded for practical kitchen use by default (e.g., nearest 5 g above 50 g, nearest 1 g below 50 g, clean imperial fractions `¼`, `⅓`, `½`, `⅔`, `¾`, oven temperatures to nearest 5°C/5°F), with an option to view exact values.

### 3.7 Organization, Source Attribution & Full-Text Search

- **Collections & Tags:** A recipe can belong to **multiple custom Collections** (e.g., "Weeknight", "Desserts", "Holiday") and carry **unlimited Tags** (`#quick`, `#vegetarian`, `#make-ahead`).
- **Source attribution:** Explicit structured fields:
  - `source_type`: `PERSON` | `URL` | `COOKBOOK` | `ORIGINAL`
  - `source_name`: Person's name, website name, or cookbook title
  - `source_url`: Original recipe URL (clickable, never required to cook)
  - `source_detail`: Optional context (e.g., `"p. 142"`, `"Christmas 2025 dinner"`)
- **Full-text search & filters:** Instant search across title, ingredients, steps, inline annotations, cookware, tags, collections, and source attribution. Filter by collection, tag, source type, has open `TO_IMPROVE` annotations, or favorites. Works offline via SQLite FTS5 and online via PostgreSQL `tsvector` + `pg_trgm`.

### 3.8 Sharing, Export, 30-Day Trash & GDPR Portability

- **Public read-only share links:**
  - Generate an unlisted, revocable URL (`/s/<cryptographically-random-token>`) per recipe.
  - Renders a fast, ad-free web view of the recipe with servings scaling and unit conversion, live-updating whenever the owner updates the recipe.
  - Annotations and edit history stay private by default; an explicit per-link toggle lets the owner include annotations (rendered as clean chef notes).
  - Revoking a link invalidates the URL immediately (returns HTTP 404).
- **File exports:** Export any single recipe as `.cook` (optional toggle to include annotations as `[- ... -]` comments), plain text, or printable PDF.
- **30-day Trash bin:**
  - Deleting a recipe soft-deletes it (`deleted_at = NOW()`) and moves it to **Trash**.
  - Recipes in Trash can be restored within 30 days.
  - After 30 days (or on manual **Empty Trash** / **Delete forever**), a background job permanently purges database rows, deletes associated S3 media objects, and moves mirrored Google Drive files to Drive Trash unless the user enabled `keep_drive_copies_on_delete`.
- **GDPR Data Portability & Account Deletion:**
  - **One-click ZIP export:** Generates an asynchronous ZIP archive containing every `.cook` file, all cover/step/source images, and a `metadata-and-annotations.json` manifest, delivered via a short-lived signed download URL.
  - **Self-service account deletion:** Requires re-authentication confirmation; revokes all sessions and Drive OAuth tokens, permanently deletes all user DB records (cascading), queues S3 prefix purge, and removes public share links immediately.

---

## 4. System Architecture

### 4.1 High-Level Overview

```mermaid
flowchart TB
    subgraph Clients["KMP + Compose Multiplatform Clients"]
        AND["Android App (SQLDelight + FTS5)"]
        DESK["Desktop JVM App (SQLDelight + FTS5)"]
        WEB["Web / Wasm App (Online MVP, OPFS v1.1)"]
        IOS["iOS / iPadOS App (v1.1, SQLDelight)"]
    end

    subgraph Backend["Self-Hosted Dockerized Backend (Kotlin / Ktor)"]
        API["Ktor REST API (Auth, Sync, Recipes, Share)"]
        CAPTURE["Capture & AI Service (JSON-LD + Pluggable AI)"]
        WORKER["Background Worker (PG SKIP LOCKED Queue)"]
    end

    subgraph Storage["Data & Object Storage"]
        PG[("PostgreSQL 16+ (Primary Source of Truth)")]
        S3[("S3-Compatible Storage (MinIO / R2 / S3)")]
    end

    subgraph External["External Services"]
        AI["AI Providers (Gemini / OpenAI / Claude / Ollama)"]
        GDRIVE["Google Drive API (drive.file One-Way Mirror)"]
        OAUTH["OAuth & Email (Google, Apple, SMTP)"]
    end

    AND & DESK & WEB & IOS <-->|HTTPS / JSON / Delta Sync| API
    AND & DESK & WEB & IOS <-->|Presigned Upload / Download| S3
    API --> PG
    API --> CAPTURE
    CAPTURE --> AI
    WORKER <--> PG
    WORKER --> S3
    WORKER -->|One-way .cook + images| GDRIVE
    API --> OAUTH
```

### 4.2 Repository & Module Structure

```text
myRecipes/
├── docs/
│   └── SPEC.md
├── shared-cooklang/          # Pure KMP Cooklang lexer, parser, AST, serializer, scaler, unit converter
├── shared-domain/            # KMP domain models, annotation reconciliation, diff engine, validation
├── shared-data/              # KMP Ktor client, SQLDelight schemas, offline outbox & delta sync engine
├── shared-ui/                # Compose Multiplatform screens, cooking mode, visual & raw editors
├── androidApp/               # Android wrapper, Share Sheet intent handler, notifications, wake lock
├── desktopApp/               # JVM desktop entry point, file dialogs, window state
├── webApp/                   # Compose Web (Wasm) entry point + public /s/{token} lightweight viewer
├── iosApp/                   # SwiftUI host + Apple Sign-In bridge (Phase 2 / v1.1)
├── server/                   # Ktor backend, Exposed/jOOQ + Flyway, AI providers, Drive mirror worker
└── deploy/
    ├── docker-compose.yml    # Ktor server + PostgreSQL + MinIO (optional) + Caddy/Nginx TLS
    └── .env.example
```

### 4.3 Backend Technology Choices
- **Framework:** Kotlin + Ktor (Netty engine), sharing `shared-cooklang` and `shared-domain` directly with clients so parsing, validation, and anchor reconciliation execute identically on client and server.
- **Database:** PostgreSQL 16+ with Flyway SQL migrations and `pg_trgm` / `tsvector` full-text search.
- **Background jobs:** PostgreSQL-backed job queue (`SELECT ... FOR UPDATE SKIP LOCKED`) handles Google Drive mirroring, 30-day Trash purging, and GDPR ZIP exports. This avoids introducing Redis/RabbitMQ as a mandatory dependency in self-hosted Docker deployments.
- **Object storage:** Any S3-compatible bucket (MinIO in local/self-hosted Docker, Cloudflare R2 or AWS S3 in hosted deployments) accessed via short-lived presigned URLs.

---

## 5. Cooklang Engine & Annotation Anchor Strategy

### 5.1 Pure-Kotlin Multiplatform Cooklang Parser (`shared-cooklang`)

Instead of bridging `cooklang-rs` across JNI, cinterop, and Wasm, `shared-cooklang` implements a zero-dependency pure-Kotlin Multiplatform parser covering the official Cooklang specification:
- YAML frontmatter (`--- ... ---`) and legacy `>> key: value` metadata compatibility on import.
- Sections (`= Section Name`), steps (blank-line delimited paragraphs), forced line breaks (`\`).
- Ingredients (`@name`, `@multi word{}`, `@name{qty}`, `@name{qty%unit}`, `@name{qty%unit}(prep note)`), ranges (`2-3%cloves`), optional items (`@?item{qty%unit}`), and sub-recipe references (`@./path/recipe{qty%unit}`).
- Cookware (`#pot`, `#baking sheet{}`), optional cookware (`#?splatter guard{}`).
- Timers (`~{25%minutes}`, `~eggs{3%minutes}`).
- Notes (`> ...` with inline emphasis/links) and comments (`-- line`, `[- block -]`).

**Conformance:** CI runs the official `cooklang/spec` canonical test suite against `shared-cooklang` on JVM, Native, and Wasm targets.

### 5.2 Hybrid Visual Editor Serialization Rules

To ensure edits in the visual UI produce clean, diff-friendly `.cook` text:
- Every parsed AST node carries its source span (`startOffset`, `endOffset`).
- Editing an existing ingredient's quantity, unit, or prep note in the Ingredients panel mutates the matching inline `@ingredient{...}` token in its step without reformatting unrelated steps.
- Adding a new ingredient in the Ingredients panel without placing it into a step appends it to a leading `= Ingredients` section (rendered as unplaced ingredients in the visual UI, and valid standard Cooklang for external readers). Once dragged/inserted into a step, the serializer moves the token inline and removes the empty `= Ingredients` section.
- Reordering steps or sections serializes cleanly with normalized single blank lines between steps.

### 5.3 Inline Annotation Anchoring & Reconciliation

Because canonical `.cook` stays clean of app-specific IDs, inline annotations store a structured anchor pointing to their target AST node:

```json
{
  "targetType": "INGREDIENT_OCCURRENCE",
  "sectionIndex": 0,
  "stepIndex": 1,
  "occurrenceIndex": 0,
  "ingredientKey": "granulated sugar",
  "textFingerprint": "granulated sugar|150|g",
  "stepContextSnippet": "Melt unsalted butter and granulated sugar in a cast-iron skillet"
}
```

For step annotations (`targetType = "STEP"`), `occurrenceIndex` and `ingredientKey` are `null`, and `textFingerprint` stores the normalized step prose hash + first 80 characters.

#### Reconciliation Algorithm on Save / Restore
1. **Visual editor edits (deterministic):** During a visual editing session, each AST step and ingredient occurrence holds an ephemeral in-memory `nodeId` bound to its annotations. When the user saves, the client recomputes each annotation's exact `anchor_json` from the new AST coordinates. Deleting a step or ingredient occurrence in the visual editor explicitly marks its annotations for deletion.
2. **Raw `.cook` edits & version restores (heuristic alignment):**
   - Parse `oldCooklang` and `newCooklang` into step/ingredient ASTs.
   - Align sections and steps using Myers/LCS diff weighted by normalized token similarity (Jaccard + bigram similarity >= 0.45).
   - Within matched steps, align ingredient occurrences by normalized `ingredientKey` + relative occurrence order (falling back to single-occurrence rename match if exactly one ingredient at that span was edited in place).
   - Matched annotations update their `anchor_json` to the new coordinates.
   - Unmatched annotations (target step or ingredient removed) are permanently deleted. In the raw editor and on version restore, if any annotations will be deleted, the UI shows a brief preview count before confirming save/restore.

---

## 6. Data Model & PostgreSQL Schema

All user-owned tables include `user_id` (`UUID NOT NULL`) to guarantee strict multi-tenant isolation.

### 6.1 Entity Relationship Overview

```mermaid
erDiagram
    USERS ||--o{ AUTH_IDENTITIES : has
    USERS ||--|| USER_SETTINGS : has
    USERS ||--o| DRIVE_CONNECTIONS : connects
    USERS ||--o{ RECIPES : owns
    USERS ||--o{ COLLECTIONS : owns
    USERS ||--o{ TAGS : owns
    USERS ||--o{ AI_USAGE_LEDGER : tracks

    RECIPES ||--o{ RECIPE_VERSIONS : snapshots
    RECIPES ||--o{ RECIPE_ANNOTATIONS : attaches
    RECIPES ||--o{ RECIPE_MEDIA : stores
    RECIPES ||--o{ SHARE_LINKS : publishes
    RECIPES ||--o| DRIVE_SYNC_ITEMS : mirrors
    RECIPES }o--o{ COLLECTIONS : grouped_in
    RECIPES }o--o{ TAGS : labeled_with
    RECIPE_VERSIONS ||--o{ RECIPE_TRANSLATIONS : caches
```

### 6.2 Core Tables

| Table | Key Columns & Types | Purpose & Indexes |
|---|---|---|
| `users` | `id UUID PK`, `email CITEXT UNIQUE`, `display_name TEXT`, `created_at TIMESTAMPTZ`, `deleted_at TIMESTAMPTZ` | Multi-tenant root account. |
| `auth_identities` | `id UUID PK`, `user_id UUID FK`, `provider TEXT` (`GOOGLE`\|`APPLE`\|`EMAIL`), `provider_subject TEXT`, `UNIQUE(provider, provider_subject)` | Links OAuth providers and email login to a single user account. |
| `refresh_tokens` | `id UUID PK`, `user_id UUID FK`, `device_id UUID`, `token_hash BYTEA UNIQUE`, `expires_at TIMESTAMPTZ`, `revoked_at TIMESTAMPTZ` | Rotating opaque refresh tokens per device. |
| `magic_link_tokens` | `id UUID PK`, `email CITEXT`, `token_hash BYTEA UNIQUE`, `expires_at TIMESTAMPTZ`, `consumed_at TIMESTAMPTZ` | Single-use 15-minute passwordless email sign-in tokens. |
| `user_settings` | `user_id UUID PK FK`, `preferred_locale TEXT`, `preferred_unit_system TEXT`, `exact_rounding BOOLEAN`, `byok_provider TEXT`, `byok_api_key_enc BYTEA`, `updated_at TIMESTAMPTZ` | User preferences and AES-256-GCM encrypted BYOK key. |
| `recipes` | `id UUID PK`, `user_id UUID FK`, `title TEXT`, `locale TEXT`, `servings NUMERIC`, `prep_time_min INT`, `cook_time_min INT`, `source_type TEXT`, `source_name TEXT`, `source_url TEXT`, `canonical_source_url TEXT`, `source_detail TEXT`, `is_favorite BOOLEAN`, `current_version_number INT`, `has_unresolved_conflict BOOLEAN`, `conflict_version_a INT`, `conflict_version_b INT`, `search_vector TSVECTOR`, `created_at TIMESTAMPTZ`, `updated_at TIMESTAMPTZ`, `deleted_at TIMESTAMPTZ` | Primary recipe metadata cache for fast listing/search. Indexes: `(user_id, deleted_at, updated_at DESC)`, `(user_id, canonical_source_url)`, GIN(`search_vector`). |
| `recipe_versions` | `id UUID PK`, `recipe_id UUID FK`, `user_id UUID FK`, `version_number INT`, `cooklang_text TEXT`, `content_hash CHAR(64)`, `change_note TEXT`, `restored_from_version INT`, `parent_version_number INT`, `created_by_device_id UUID`, `created_at TIMESTAMPTZ`, `UNIQUE(recipe_id, version_number)` | Immutable snapshot history per recipe. |
| `recipe_annotations` | `id UUID PK`, `recipe_id UUID FK`, `user_id UUID FK`, `target_type TEXT` (`STEP`\|`INGREDIENT_OCCURRENCE`), `kind TEXT` (`TO_IMPROVE`\|`TIP`), `status TEXT` (`OPEN`\|`RESOLVED`), `body TEXT`, `anchor_json JSONB`, `created_at TIMESTAMPTZ`, `updated_at TIMESTAMPTZ`, `resolved_at TIMESTAMPTZ` | Inline annotations anchored to current version AST. Index: `(recipe_id, status, kind)`. |
| `collections` | `id UUID PK`, `user_id UUID FK`, `name TEXT`, `sort_order INT`, `created_at TIMESTAMPTZ`, `UNIQUE(user_id, LOWER(name))` | Custom user collections (many-to-many with recipes). |
| `recipe_collections` | `recipe_id UUID FK`, `collection_id UUID FK`, `PRIMARY KEY(recipe_id, collection_id)` | Join table for multiple collections per recipe. |
| `tags` | `id UUID PK`, `user_id UUID FK`, `name TEXT`, `UNIQUE(user_id, LOWER(name))` | Flexible user tags. |
| `recipe_tags` | `recipe_id UUID FK`, `tag_id UUID FK`, `PRIMARY KEY(recipe_id, tag_id)` | Join table for tags. |
| `recipe_media` | `id UUID PK`, `recipe_id UUID FK`, `user_id UUID FK`, `role TEXT` (`COVER`\|`STEP`\|`ORIGINAL_SOURCE`), `step_index INT`, `s3_key TEXT`, `mime_type TEXT`, `width INT`, `height INT`, `size_bytes BIGINT`, `created_at TIMESTAMPTZ` | Cover photos, step photos, and attached original scanned/snapped source images. |
| `recipe_translations` | `id UUID PK`, `recipe_version_id UUID FK`, `target_locale TEXT`, `translated_cooklang_text TEXT`, `provider TEXT`, `created_at TIMESTAMPTZ`, `UNIQUE(recipe_version_id, target_locale)` | Cached on-demand translations. |
| `share_links` | `id UUID PK`, `recipe_id UUID FK`, `user_id UUID FK`, `token TEXT UNIQUE`, `include_annotations BOOLEAN DEFAULT FALSE`, `expires_at TIMESTAMPTZ`, `revoked_at TIMESTAMPTZ`, `created_at TIMESTAMPTZ` | Unlisted public read-only links (live-updating). |
| `drive_connections` | `user_id UUID PK FK`, `google_email TEXT`, `access_token_enc BYTEA`, `refresh_token_enc BYTEA`, `token_expires_at TIMESTAMPTZ`, `root_folder_id TEXT`, `recipes_folder_id TEXT`, `include_annotations BOOLEAN DEFAULT FALSE`, `keep_on_delete BOOLEAN DEFAULT FALSE`, `status TEXT` (`ACTIVE`\|`NEEDS_REAUTH`\|`DISCONNECTED`), `last_synced_at TIMESTAMPTZ` | Per-user Google Drive OAuth (`drive.file`) state. |
| `drive_sync_items` | `recipe_id UUID PK FK`, `user_id UUID FK`, `drive_file_id TEXT`, `drive_slug TEXT`, `last_synced_hash CHAR(64)`, `media_manifest_json JSONB`, `synced_at TIMESTAMPTZ`, `UNIQUE(user_id, drive_slug)` | Tracks Drive file IDs and unique slugs in flat `recipes/` folder. |
| `ai_usage_ledger` | `id BIGSERIAL PK`, `user_id UUID FK`, `period_month CHAR(7)`, `operation TEXT` (`URL_FALLBACK`\|`TEXT_PARSE`\|`PHOTO_OCR`\|`TRANSLATE`), `provider TEXT`, `tokens_in INT`, `tokens_out INT`, `used_byok BOOLEAN`, `created_at TIMESTAMPTZ` | Per-user monthly quota accounting and observability. Index: `(user_id, period_month, used_byok)`. |
| `sync_change_log` | `seq BIGSERIAL PK`, `user_id UUID FK`, `entity_type TEXT`, `entity_id UUID`, `op TEXT` (`UPSERT`\|`DELETE`), `changed_at TIMESTAMPTZ` | Monotonic cursor feed for offline delta sync. Index: `(user_id, seq)`. |
| `background_jobs` | `id BIGSERIAL PK`, `job_type TEXT`, `payload_json JSONB`, `run_after TIMESTAMPTZ`, `attempts INT DEFAULT 0`, `max_attempts INT DEFAULT 5`, `locked_until TIMESTAMPTZ`, `last_error TEXT` | PostgreSQL `SKIP LOCKED` job queue (Drive mirror, Trash purge, ZIP export). |

---

## 7. Offline-First Sync & Conflict Resolution

### 7.1 Local Persistence & Outbox
- **Android, Desktop, iOS:** SQLDelight stores recipes, latest `.cook` version (plus recently viewed versions), annotations, collections, tags, media metadata, and an FTS5 virtual table for instant offline search. Downloaded images are cached on local disk with LRU eviction (configurable cap, default 500 MB).
- **Web/Wasm:** MVP uses direct API reads/writes with in-memory session caching. v1.1 adds IndexedDB / OPFS SQLite persistence using the same `shared-data` sync engine.
- **Outbox queue:** Every offline mutation (create recipe, save edit, add/resolve/delete annotation, update collections/tags, soft-delete) writes locally immediately (optimistic UI) and appends an operation with a UUID `client_mutation_id` to `pending_mutations`.

### 7.2 Delta Sync Protocol
1. **Push (`POST /v1/sync/push`):** Sends ordered `pending_mutations` with each recipe edit's `base_version_number`. The server processes mutations idempotently by `client_mutation_id`, writes `sync_change_log` entries, and returns acknowledged IDs plus any conflict flags.
2. **Pull (`GET /v1/sync/pull?cursor=<last_seq>&limit=200`):** Returns all changed entities (`recipes`, `recipe_versions`, `recipe_annotations`, `collections`, `tags`, `recipe_media`) since `last_seq` along with the new cursor.
3. **Media sync:** Pending local photos upload asynchronously to presigned S3 PUT URLs; once uploaded, the client finalizes the media record and swaps local file references to server media IDs.

### 7.3 Conflict Resolution (Preserve Both Edits)

When two devices edit the same recipe while offline, no work is ever silently overwritten:

```mermaid
sequenceDiagram
    participant D1 as Device A (Offline)
    participant D2 as Device B (Online)
    participant API as Ktor Sync Server

    Note over D1,API: Both start at Recipe v3
    D2->>API: Push edit (base=3) -> saved as v4
    D1->>API: Reconnect & push edit (base=3)
    API->>API: Detect base(3) < head(4)
    API->>API: Save Device A edit as v5 (parent=3)
    API->>API: Set has_unresolved_conflict=true (v4 vs v5)
    API-->>D1: Ack v5 + Pull v4 + Conflict Banner payload
    API-->>D2: Next pull receives v5 + Conflict Banner payload
    Note over D1,D2: User taps banner -> Diff v4 vs v5 -> Keep v5, Restore v4 (as v6), or Edit merged v6
```

- **Annotation conflicts:** Annotations are keyed by UUID (`id`) and carry independent rows. Concurrent annotations added on two devices merge cleanly without conflict; editing the same annotation body on two devices uses last-write-wins by `updated_at`.
- **Resolving the banner:** Dismissing the banner ("Keep current v5"), restoring v4 (creating v6), or saving a manual merge clears `has_unresolved_conflict`.

---

## 8. AI Capture, Translation & Multi-Tenant Quota Architecture

### 8.1 Pluggable Provider Interface

The Ktor backend defines a provider-agnostic interface configured via environment variables (`AI_PROVIDER=gemini|openai|anthropic|ollama`):

```kotlin
interface AiProvider {
    val id: String
    suspend fun extractCooklangFromHtmlText(sourceUrl: String, cleanedText: String): AiRecipeDraft
    suspend fun extractCooklangFromRawText(rawText: String): AiRecipeDraft
    suspend fun extractCooklangFromImages(images: List<ImagePayload>, hintLocale: String?): AiRecipeDraft
    suspend fun translateCooklang(cooklangText: String, targetLocale: String): String
}
```

- **Structured prompting & validation:** Prompts instruct the provider to emit canonical Cooklang (YAML frontmatter + inline `@ingredients`, `#cookware`, `~timers`) while keeping original language and units. Every AI response is validated by `shared-cooklang`; if syntax errors occur, the server runs one automatic repair pass before returning the draft to the user.
- **Supported adapters:** `GeminiProvider` (native multimodal vision + text), `OpenAiProvider`, `AnthropicProvider`, and `OllamaProvider` (for fully local/private self-hosted setups).

### 8.2 URL Fetching & Extraction Pipeline
1. Validate URL scheme (`http`/`https` only) and run SSRF guard (resolve DNS, reject loopback, RFC1918 private networks, link-local, and cloud metadata IPs; re-check on every HTTP redirect).
2. Fetch HTML with strict timeout (10 s), max body size (5 MB), and honest User-Agent.
3. If HTTP 403/429/paywall or empty body: return structured error `SITE_BLOCKED_USE_FALLBACK` so the client guides the user to paste text or snap a screenshot.
4. Parse `<script type="application/ld+json">` (`Recipe` schema, handling `@graph` arrays and nested `HowToSection`/`HowToStep`) and microdata. Convert deterministically into `.cook` and validate with `shared-cooklang`.
5. If no valid `Recipe` schema exists, strip boilerplate HTML (nav/ads/footer) and invoke `AiProvider.extractCooklangFromHtmlText` (subject to AI quota).

### 8.3 Multi-Tenant AI Quotas & BYOK
- **Unlimited:** Deterministic JSON-LD URL imports (subject only to anti-abuse burst rate limits, e.g., 30 requests/minute).
- **Free tier server-managed quotas (configurable via env):**
  - Default: **20 AI captures/month** (photo OCR, messy URL fallback, or raw text AI parse) and **30 on-demand translations/month**.
  - Cached translations (`recipe_translations`) never consume quota.
- **BYOK (Bring Your Own Key):** Users can store their own Gemini, OpenAI, or Anthropic API key in Settings. Keys are encrypted at rest with AES-256-GCM (envelope encryption), never logged, and never returned in plaintext. When BYOK is active, requests route through the user's key and bypass server monthly quotas.
- **Future Pro Tier (v2):** Higher monthly server-managed quotas for users who do not want to manage API keys.

---

## 9. Google Drive One-Way Mirror (`drive.file` Scope)

Google Drive integration is **opt-in per user** and runs strictly as a one-way mirror from PostgreSQL to Drive.

### 9.1 OAuth Scope & Security
- Requests only `https://www.googleapis.com/auth/drive.file` (non-restricted Google OAuth scope). The app can only view and manage folders/files it creates, never the user's private Drive files.
- Access and refresh tokens are encrypted at rest in `drive_connections`. If a token is revoked or expires permanently, `status` flips to `NEEDS_REAUTH` and the client surfaces a non-intrusive reconnect prompt in Settings.

### 9.2 Flat Folder Layout & Cooklang Conventions

```text
myRecipes/
└── recipes/
    ├── tarte-tatin.cook
    ├── tarte-tatin.jpg            # Cover photo (Cooklang convention)
    ├── tarte-tatin.1.jpg          # Step 1 photo (Cooklang convention)
    ├── tarte-tatin-source-1.jpg   # Original snapped/uploaded photo (optional)
    └── spaghetti-carbonara.cook
```

- **Flat `recipes/` directory:** Recipes can belong to multiple Collections inside the app; Collections and Tags are written into YAML frontmatter (`collections: [...]`, `tags: [...]`) so changing collections never triggers file moves or duplicate `.cook` files.
- **Deterministic slugs:** Derived from the recipe title (`tarte-tatin`), appending `-2`, `-3` on collision within the user's `drive_sync_items`. Renaming a recipe updates the Drive filename in place via `drive_file_id`.
- **Annotations setting:** Clean `.cook` without annotations by default. If the user enables **Include annotations in Drive mirror**, active `TO_IMPROVE` and `TIP` annotations are injected on export as Cooklang block comments (`[- TO IMPROVE: reduce sugar to 120 g -]`) adjacent to their anchored item without modifying the canonical `.cook` stored in PostgreSQL.
- **Sync & deletion behavior:**
  - Every recipe save, media update, or annotation change (when Drive annotations are enabled) enqueues a debounced `DRIVE_MIRROR_RECIPE` background job with exponential backoff.
  - Soft-deleting a recipe into app Trash leaves Google Drive untouched.
  - Permanently purging a recipe moves its Drive files to Google Drive Trash unless `keep_on_delete = true`.

---

## 10. REST API Specification

Base path: `/v1` (JSON payloads, UTF-8, `Authorization: Bearer <jwt>`).

| Domain | Method & Path | Summary |
|---|---|---|
| **Auth** | `POST /v1/auth/google` | Verify Google ID token / PKCE code; issue JWT + rotating refresh token |
| | `POST /v1/auth/apple` | Verify Apple Sign-In identity token (Phase 2 / ready in backend) |
| | `POST /v1/auth/magic-link/request` | Send single-use 15-minute sign-in link via SMTP |
| | `POST /v1/auth/magic-link/verify` | Exchange magic link token for JWT + refresh token |
| | `POST /v1/auth/refresh` | Rotate refresh token and issue new JWT |
| | `POST /v1/auth/logout` | Revoke current device refresh token |
| **Recipes** | `GET /v1/recipes` | List/filter/search active recipes (paginated; supports `q`, `collectionId`, `tag`, `hasOpenImprovements`, `trashed=true`) |
| | `POST /v1/recipes` | Create recipe (v1 `.cook`, metadata, collections, tags, optional media IDs) |
| | `GET /v1/recipes/{id}` | Fetch recipe detail, current `.cook`, annotations, and media URLs |
| | `PUT /v1/recipes/{id}` | Save new version (`cooklangText`, `changeNote`, `baseVersionNumber`, reconciled annotations) |
| | `DELETE /v1/recipes/{id}` | Soft-delete to 30-day Trash (`?permanent=true` for immediate purge from Trash) |
| | `POST /v1/recipes/{id}/restore-trash` | Restore soft-deleted recipe from Trash |
| **History** | `GET /v1/recipes/{id}/versions` | List version snapshots with change notes and timestamps |
| | `GET /v1/recipes/{id}/versions/{v}` | Fetch `.cook` snapshot for version `v` |
| | `POST /v1/recipes/{id}/versions/{v}/restore` | Append-only restore of version `v` as new HEAD version (returns dropped annotation count preview if `?dryRun=true`) |
| | `POST /v1/recipes/{id}/resolve-conflict` | Mark conflict banner resolved after review |
| **Annotations** | `POST /v1/recipes/{id}/annotations` | Create inline `TO_IMPROVE` or `TIP` annotation anchored to step/ingredient |
| | `PATCH /v1/recipes/{id}/annotations/{annId}` | Update body, kind, or status (`OPEN` / `RESOLVED`) |
| | `DELETE /v1/recipes/{id}/annotations/{annId}` | Permanently delete annotation |
| **Capture & AI** | `POST /v1/import/url` | Duplicate check + deterministic JSON-LD or AI fallback -> returns draft `.cook` |
| | `POST /v1/import/text` | Parse unstructured text via AI -> returns draft `.cook` |
| | `POST /v1/import/image` | Upload photo(s), persist `ORIGINAL_SOURCE` media, run multimodal OCR -> returns draft `.cook` + `sourceMediaIds` |
| | `POST /v1/recipes/{id}/translate` | On-demand translation into `targetLocale` (serves cache if present) |
| | `GET /v1/ai/quota` | Return user's current month AI usage, remaining quota, and BYOK status |
| | `PUT /v1/ai/byok` / `DELETE /v1/ai/byok` | Save (encrypted) or remove user's BYOK API key |
| **Collections & Tags** | `GET` / `POST /v1/collections` | List or create custom collections |
| | `PATCH` / `DELETE /v1/collections/{id}` | Rename, reorder, or delete a collection (does not delete recipes) |
| | `GET /v1/tags` | List user tags with recipe counts |
| **Media** | `POST /v1/media/presign` | Generate short-lived S3 PUT presigned URL (validates MIME type & max size) |
| | `POST /v1/recipes/{id}/media` | Finalize uploaded S3 object and attach as `COVER`, `STEP`, or `ORIGINAL_SOURCE` |
| | `GET` / `DELETE /v1/media/{id}` | Serve short-lived S3 GET signed URL (owner or active share token) or delete media |
| **Sync** | `POST /v1/sync/push` | Idempotent batch push of offline mutations with conflict preservation |
| | `GET /v1/sync/pull` | Cursor-based delta feed (`?cursor=<seq>&limit=200`) |
| **Sharing & Export** | `POST /v1/recipes/{id}/share-links` | Create unlisted share link (`includeAnnotations`, optional `expiresAt`) |
| | `DELETE /v1/share-links/{linkId}` | Revoke share link immediately |
| | `GET /s/{token}` | Public ad-free HTML recipe viewer (no auth required) |
| | `GET /v1/public/share/{token}` | Public JSON recipe payload for the viewer |
| | `GET /v1/recipes/{id}/export` | Download single recipe (`?format=cook|txt|pdf&includeAnnotations=false`) |
| **Google Drive** | `POST /v1/integrations/drive/connect` | Start per-user OAuth (`drive.file` scope) |
| | `GET /v1/integrations/drive/callback` | Store encrypted tokens, create `myRecipes/recipes/` folder, enqueue initial mirror |
| | `GET /v1/integrations/drive/status` | Mirror status, last sync time, settings (`includeAnnotations`, `keepOnDelete`) |
| | `PATCH /v1/integrations/drive/settings` | Update mirror preferences |
| | `POST /v1/integrations/drive/resync` | Enqueue full mirror reconciliation |
| | `DELETE /v1/integrations/drive/disconnect` | Revoke OAuth tokens and stop mirroring (leaves existing Drive files intact) |
| **Account / GDPR** | `POST /v1/account/export` | Enqueue full account ZIP export (`.cook` + images + annotations JSON) |
| | `GET /v1/account/export/{jobId}` | Poll export status and obtain signed download URL |
| | `DELETE /v1/account` | Permanent cascading account deletion (DB, S3, token revocation) |

---

## 11. Security, Privacy & Self-Hosting Operations

### Security Controls
- **Authentication:** Short-lived JWT access tokens (15 minutes) + rotating opaque refresh tokens (30 days, stored as SHA-256 hashes, reuse-detection revokes the token family). PKCE required for OAuth flows on mobile, desktop, and web.
- **Secrets encryption:** User Google Drive refresh tokens and BYOK API keys are encrypted at rest with AES-256-GCM using a server-provided 256-bit master key (`APP_ENCRYPTION_KEY`) with per-record random nonces and key version tags for future rotation.
- **SSRF defense on URL import:** Custom Ktor/OkHttp DNS resolver validates resolved IPv4/IPv6 addresses before opening any socket, rejecting loopback (`127.0.0.0/8`, `::1`), RFC1918 (`10/8`, `172.16/12`, `192.168/16`), link-local (`169.254/16`, `fe80::/10`), and multicast ranges, re-validating every redirect hop (max 5 redirects).
- **File upload validation:** Enforce MIME magic-byte inspection (`image/jpeg`, `image/png`, `image/webp`, `image/heic`), max 15 MB per upload, and strip EXIF GPS metadata server-side on cover and step photos.
- **Public share hygiene:** Share tokens use at least 128 bits of CSPRNG entropy (`base64url`), set `X-Robots-Tag: noindex, nofollow`, and never expose owner email, user ID, edit history, or private annotations unless explicitly enabled.

### Self-Hosting Configuration (`deploy/docker-compose.yml`)
A single `docker compose up -d` starts:
1. `server`: Ktor API + embedded background worker (or scalable into separate worker replicas).
2. `postgres`: PostgreSQL 16 with persistent volume.
3. `minio` (optional profile): S3-compatible object storage when not pointing to external S3/R2.
4. `caddy` (optional profile): Automatic HTTPS reverse proxy.

Required environment variables: `DATABASE_URL`, `S3_ENDPOINT`, `S3_BUCKET`, `S3_ACCESS_KEY`, `S3_SECRET_KEY`, `JWT_SECRET`, `APP_ENCRYPTION_KEY`, `SMTP_URL`, `GOOGLE_OAUTH_CLIENT_ID`, `GOOGLE_OAUTH_CLIENT_SECRET`, `AI_PROVIDER`, `AI_API_KEY` (or `OLLAMA_BASE_URL`), `AI_FREE_MONTHLY_CAPTURES`, `AI_FREE_MONTHLY_TRANSLATIONS`.

---

## 12. Phased Roadmap & Exit Criteria

### Phase 1: MVP
**Scope:**
- `shared-cooklang` pure-KMP parser, serializer, servings scaler, unit/temperature converter, and localized density table (EN/FR) passing the canonical Cooklang test suite.
- Self-hosted Dockerized Ktor backend + PostgreSQL + S3-compatible storage with Google Sign-In and Email/Magic Link auth.
- Android (phone & tablet) and Desktop (JVM) apps with full offline-first SQLDelight + FTS5 sync and conflict preservation; Web (Compose Wasm) online read/write app.
- Hybrid visual editor (synced Ingredients panel + unplaced ingredients support) and raw `.cook` editor toggle.
- Inline `TO_IMPROVE` and `TIP` annotations with anchor reconciliation, **Mark resolved**, and **Apply to recipe**.
- Automatic version snapshots, structured + raw `.cook` diff view, and append-only restore.
- Capture pipeline: deterministic JSON-LD URL import, AI fallback (with monthly quota enforcement and BYOK API), pasted text, photo OCR (keeping original source photo), Android Share Sheet, duplicate URL warning, and blocked-site fallback.
- Cooking Mode: wake lock, checkable items, responsive two-pane tablet/desktop view, Cooklang tap-to-start timers, step focus mode.
- Per-user Google Drive one-way mirror (`drive.file`, flat `recipes/` folder, Cooklang image conventions, optional annotations toggle).
- Unlisted revocable live share links (`/s/{token}`), `.cook`/text/PDF export, 30-day Trash bin, one-click GDPR ZIP export, and self-service account deletion.

**MVP Exit Criteria:**
- Zero data loss across offline edit conflicts in automated multi-device sync tests.
- 100% pass rate on the official `cooklang/spec` canonical parser test suite.
- End-to-end import of 25 diverse real-world recipes (French & English blogs, pasted chat text, handwritten/printed photos) parses into valid `.cook` without manual syntax fixes.
- Full cold-start self-hosted bring-up works via `docker compose up` in under 2 minutes.

### Phase 2: v1.1
- **iOS / iPadOS app** with offline-first SQLDelight sync, iOS Share Extension, local timer notifications, and **Sign in with Apple** (App Store compliance).
- **Web/Wasm offline persistence** (OPFS SQLite / IndexedDB) reaching offline parity with Android/Desktop/iOS.
- **On-demand translation UX polish** (side-by-side original vs. translated toggle, expanded density table).
- **BYOK settings UI & AI quota usage dashboard** inside the app.

### Phase 3: v2
- **Cooklang-compatible shopping lists:** Combine scaled ingredients from multiple recipes, group by supermarket aisle (`aisle.conf` convention), and check off offline in the store.
- **Meal planning (`.menu` format):** Weekly planner mirrored as Cooklang `.menu` files to Google Drive.
- **Optional Pro subscription tier:** Higher server-managed AI quotas for hosted multi-tenant users.
- **Optional Cooklang bulk import:** Upload a ZIP or folder of existing `.cook` files (e.g., migrating from CookCLI or Obsidian).

---

## 13. Testing Strategy & Early Technical Spikes

### Automated Verification
- **Parser conformance:** Execute `cooklang/spec` canonical tests across JVM, Native, and Wasm targets on every PR.
- **Annotation reconciliation tests:** Property-based tests mutating steps, reordering sections, renaming ingredients, and deleting items to verify zero orphaned annotations and high survival accuracy.
- **Sync & conflict integration tests:** Simulated dual-device offline edits, duplicate mutation retries, soft-delete + edit races, and cursor pagination.
- **Security tests:** Automated SSRF test matrix (private IPs, IPv6 mapped IPv4, redirect to loopback), cross-tenant access denial (`userA` requesting `userB` IDs), and revoked share-link 404 checks.

### Week-1 Technical Spikes (Before Full Implementation)
1. **KMP Cooklang parser prototype:** Validate grammar edge cases (fractions, ranges, Unicode/French accents in ingredient names, YAML frontmatter) against `cooklang/spec`.
2. **Compose Web (Wasm) ergonomics check:** Verify text editing, IME/accents (French keyboard), clipboard paste, and bundle size for the visual and raw editors.
3. **Google Drive `drive.file` verification review:** Confirm OAuth consent screen requirements and refresh-token behavior for a multi-tenant public app.
