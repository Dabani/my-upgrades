# LASABRO Navigation & Menu Management — Technical Developer Specification

| | |
|---|---|
| **Document version** | 2.0 (supersedes 1.0 of 13 December 2026) |
| **Baseline** | LASABRO **v1.0.0**, `main` at commit `187d7a2` (15 December 2026) |
| **Target release** | LASABRO **1.1.0** (additive, minor) |
| **Audience** | Backend developers, frontend developers, QA, and AI coding agents |
| **Status** | Normative. Where this document and your judgement differ, this document wins. Where this document and the repository differ, stop and file a *Spec Deviation Report* (section 0.4). |

---

## 0. How to use this document

### 0.1 Normative language
The words **MUST**, **MUST NOT**, **SHOULD**, **MAY** are used as in RFC 2119. Everything not marked as an example or a note is normative.

### 0.2 Identifiers
Every rule has a stable ID so that a pull request, a review comment, or a test can point at it.

| Prefix | Meaning | Example |
|---|---|---|
| `D-nn` | Architecture **D**ecision (section 3) | D-08 |
| `R-nn` | Functional **R**equirement (sections 4 to 14) | R-12 |
| `X-nn` | Cross-cutting rule (security, i18n, audit; section 8) | X-04 |
| `N-nn` | Delivery bundle (section 14) | N-07 |
| `T-nn` | Required test (section 15) | T-21 |

### 0.3 The determinism rule
The goal of this document is that two developers, or two AI agents, working from it independently produce **the same observable product**: the same tables and columns, the same endpoints and payloads, the same resolution results, the same screens and keyboard behaviour, the same translation keys, the same audit codes.

Therefore:

1. Where the document gives an exact name, shape, number or algorithm, use it verbatim.
2. Where the document is silent, copy the convention of the nearest existing code (the file is named in the section) and record the choice under **Assumptions** in your Bundle Report (section 14.3). Do not invent a new convention.
3. Never add a feature, endpoint, column, setting or dependency that this document does not list. Put the idea in the Bundle Report under **Suggestions**.

### 0.4 Spec Deviation Report
If you find that the repository contradicts this document (a file moved, a signature differs, a rule cannot be satisfied), **stop work on that item**, finish what is unaffected, and add a section **Spec Deviation** to the Bundle Report with: the rule ID, what you found (path and line), what you propose. Do not silently "fix" either side.

### 0.5 Glossary

| Term | Meaning |
|---|---|
| **Item** / **node** | One row of `menu_items`, as shown or hidden in the navigation. |
| **Group** | An item with **no** `route` and **no** `external_url`. It only holds children. |
| **Link** | An item with a `route` (in-app) or an `external_url`. It never has children. |
| **Module** | A level-1 item. Shown in the rail. |
| **Section** | A level-2 *group*. Shown as a heading in the panel. |
| **Declared item** | A row created by a plugin (`plugin_id` set, `is_custom = false`). Owned by code. |
| **Custom item** | A row created by an organization administrator (`is_custom = true`). Owned by data. |
| **System navigation** | The navigation exactly as the installed plugins declare it, before any organization changes. It is *virtual*: it has no row in `navigation_profiles`. |
| **Profile** | A named, organization-owned set of overrides on top of the system navigation (or on top of another profile). |
| **Override** | A row of `navigation_profile_items` changing how one item looks or is placed *in one profile*. |
| **Rail** | The narrow vertical strip of module icons (left edge). |
| **Panel** | The column next to the rail listing the selected module's destinations. |
| **Resolved navigation** | The final, permission-filtered tree a given user receives from `GET /api/v1/navigation`. |
| **Edition shell** | `editions/enterprise/web/src` (and its generated copy in `kit/starter/web/src`). |

---

## 1. Purpose, scope and non-goals

### 1.1 Purpose
LASABRO 1.0.0 ships a permission-filtered **accordion sidebar** fed by `GET /api/v1/menu`. With 16 modules and roughly 80 destinations, it forces long scrolling and gives organization administrators no control. This specification delivers:

1. A **two-level adaptive shell** (rail + contextual panel, drawer on mobile) selectable through the existing `appearance.layout` setting.
2. **Navigation profiles** that let an organization hide, rename, re-icon, reorder and regroup items per role, without touching plugin code.
3. **Custom links** (internal routes and external URLs) added by administrators.
4. **Personal navigation**: favorites, recent pages, panel state.
5. A **command palette** (Ctrl/Cmd+K) and **breadcrumbs**.
6. A **declarative registration contract** (`resources/navigation.php`) so plugins stop writing menu rows in seeders.
7. A **Navigation Studio** admin screen inside Core's web package.

### 1.2 In scope
Backend (Lasabro.Core), shared web kit (`@lasabro/kit`, `@lasabro/ui`), the edition shell and the starter that is generated from it, Studio screens, tests, translations (en/fr/rw/sw), documentation, and migration to the new contract of the 21 plugins that ship `resources/menu.php` and of Core's own seeded rows.

### 1.3 Non-goals (this release)
These are decided, not open. Do not build them.

- Per-user profile assignment (profiles attach to **roles** only).
- Navigation analytics or usage statistics.
- A platform-wide ("super administrator") management layer: LASABRO has no such concept (D-11).
- Nested depth beyond three levels (D-05).
- Drag-and-drop in the end-user shell (only Studio uses it).
- Server-side translation of labels (D-12).
- Removing the legacy `sidebar` layout or `GET /api/v1/menu` (D-04, D-15). Both stay for the whole 1.x line.
- Vue, Angular or Flutter renderers. The API is renderer-neutral; no other renderer is built now.

---

## 2. What changed since version 1.0 of this specification

Version 1.0 was written against an uploaded snapshot taken **before** the first release. The repository was then scanned at `v1.0.0`. The table lists every place where the earlier assumption was wrong, incomplete, or superseded, and what this version does about it. **Developers who read version 1.0 must read this table.**

| # | Earlier assumption (v1.0) | Verified fact in `v1.0.0` | Consequence in this version |
|---|---|---|---|
| 1 | Work targets an uploaded snapshot. | Public monorepo `dabani/lasabro`, tag `v1.0.0`, 22 plugins, framework `lasabro/framework`. CI exists (`.github/workflows/ci.yml`). | Baseline is the tag/commit. Work lands as release **1.1.0**. |
| 2 | `SidebarMenu` is duplicated and the duplicate should be deleted. | `kit/starter/web/src/**` is **generated** from `editions/enterprise/web/src/**` by `kit/tools/build-starter.mjs`; CI runs `build-starter.mjs --check`. The two copies are byte-identical by design. | Edit only the Enterprise shell and the generator's `SHELL` list, then run the generator and commit its output (D-03, N-07). |
| 3 | Shared shell components go into `kit/web-react`. | `@lasabro/kit-react` depends only on React and Mantine: it has **no** router, TanStack Query, i18next or API client. `@lasabro/ui` (kit/ui) has all of them and already holds `api`, `AuthContext`, `iconFor`. | Pure types/logic → `@lasabro/kit` (`kit/web-core`). Components and hooks → `@lasabro/ui` (`kit/ui/src/navigation/`). Layout files → edition shell (D-03). |
| 4 | Roll out behind a new feature flag. | The shell already chooses its layout through `layouts[theme.tokens.layout]` (`src/layouts/index.ts`); `appearance.layout` is an organization setting served by `/kit/manifest`; unknown ids fall back to `sidebar`. | Add layout id **`rail`**. No new flag (D-04). |
| 5 | A `navigation.manage_global` permission for "platform administrators". | No platform-administrator concept exists. Menu rows with `organization_id IS NULL` are global and are written only by seeders/handlers. | Permission removed. System navigation is code-owned (D-11). |
| 6 | Navigation Studio is a new optional plugin `plugins/navigation-studio`. | Every plugin is a split-published Composer package plus npm package with its own release, starter catalogue and registration steps. The admin screens for users, roles, lookups, audit already live in `@lasabro/core-react`, and Core owns the data and API. | Studio lives **inside Core** (`plugins/core`, `@lasabro/core-react`). No new plugin (D-02). |
| 7 | Plugins contribute through `resources/menu.php`; seeders create the rows. | `menu.php` is a list of **codes** a plugin owns (handler `MenuVisibilityHandler`, toggles `is_active` on (de)activation). Rows are written by seeders using `Declared::menu([...])` tuples or `MenuItem::updateOrCreate` (e.g. `HrSeeder`). Seeders listed in `resources/seeders.php` run only on **first** activation. | New declaration type `navigation` that creates/updates rows *and* owns them (D-10). Legacy `menu.php` keeps working. |
| 8 | Overrides could be stored on `menu_items`. | `Declared::menu()` runs `updateOrCreate` on every call and **overwrites** `parent_id`, `label_key`, `icon`, `route`, `permission_id`, `sort_order` and forces `is_active = true`. | Overrides MUST live only in profile tables (D-08). |
| 9 | Maximum depth 3 by default, hard maximum 5. | `MenuController` hard-codes 3; the shipped data uses exactly 3 levels (16 modules, 50 second-level, 15 third-level rows). | Depth is **fixed at 3** (D-05). |
| 10 | Items may be both links and parents. | In the shipped data **no** routed item has children and **no** group is empty. | An item is a **group xor link** (D-05). |
| 11 | Sorting by `sort_order`. | Sibling `sort_order` values collide in shipped data (e.g. `approvals` and `archive` are both 12; `clients` and `meetings` both 45; the five `procurement.*` children share one value). Legacy ties fall back to row order. | Defined tie-break: `sort_order`, then `created_at`, then `id` (D-13). Bundle N-12 gives the procurement children distinct values. |
| 12 | Multi-role users: rule "to be documented". | Roles have an integer `level` (admin 100, team_leader 40); `OrganizationContext` exposes `level()` and `roleIds()`. | Highest-level role with an assigned profile wins; tie → role `code` ascending (D-07). |
| 13 | Add table `organization_navigation_settings`. | Core has a typed `settings` table and `SettingsService::get/set($organizationId, $key, ...)`. No JSON columns anywhere. | Use setting key `navigation.default_profile_id`; no new table (D-06). |
| 14 | Verify migrations on MySQL in CI. | CI runs the API suite on **SQLite in memory** only. MySQL is the production driver, with `ShortNameMySqlConnection`/`ShortNameBlueprint` for the 64-character index-name limit. Existing migrations are guarded with `Schema::hasTable`. | Migrations MUST run on both drivers; MySQL verification is a manual **release gate** (section 15.4). Migrations are guarded (X-07). |
| 15 | New audit events need no further work. | `node kit/tools/audit-actions.mjs --check` (CI) fails when an audit **entity** has no activity label. Labels are generated by `kit/tools/activity-labels.py` into `plugins/core/web/react/src/i18n/activity.ts` in four languages. | Every new audit entity gets labels in en/fr/rw/sw (X-05). |
| 16 | Translations "as needed". | Four languages (en, fr, rw, sw). Menu labels are the keys `menu.<code>` in each plugin's web i18n slice or `editions/enterprise/web/src/i18n/features/app.ts`. A test pattern (`required.test.ts`) and `known-gaps.json` enforce completeness. | All new keys exist in all four languages (X-06). |
| 17 | Slot `sidebar.top` is available. | It is declared but `AppLayout` never renders it. `header.tools` and `shell.floating` are rendered. | The `rail` layout renders `sidebar.top` (above the rail) and `sidebar.bottom` (at the bottom of the docked panel) (R-55). |
| 18 | Drop the legacy renderer at the end. | v1.0.0 is published; SemVer applies. | Legacy layout and `/menu` stay through 1.x; removal is a 2.0 topic (D-15). |
| 19 | Parity "with the old menu" is vague. | The repo has fingerprint tooling (`lasabro:fingerprint`, `baseline/*.json`, `FingerprintDiff`) with a `menu` section. | Plugin-migration parity = an empty fingerprint diff on the `menu` section (R-93). |
| 20 | Plugin code may import other plugins' UI. | `kit/tools/check-web.py` forbids web packages from importing the edition (`@/…`) or another plugin's package; only `@lasabro/ui`, `@lasabro/kit`, `@lasabro/kit-react` and libraries are allowed. The **edition** may import any plugin. | Navigation code in `kit/ui` and `core-react` MUST respect `check-web.py` (X-10). |

---

## 3. Architecture decisions

Each decision is final for this release.

**D-01 Extend, do not replace.** `menu_items` remains the registry of *declared* navigation. `GET /api/v1/menu` remains and keeps its response shape. New capability is added beside it.

**D-02 Everything lives in Core.** Data model, resolver, runtime API, admin API, permissions, and the Studio screens belong to `plugins/core` (PHP) and `plugins/core/web/react` (`@lasabro/core-react`). No new Composer or npm package is created. Rationale: an edition that enables the `rail` layout must always be able to configure it; and every new plugin costs a split repository, an npm publish, a starter-catalogue entry and release plumbing.

**D-03 Where web code goes.**

| Kind | Package | Path |
|---|---|---|
| Types and **pure** functions (tree build, active trail, search scoring, label resolution, validation) — no React | `@lasabro/kit` | `kit/web-core/src/navigation.ts` (+ `navigation.test.ts`) |
| Hooks, provider, components (`NavRail`, `NavPanel`, `NavDrawer`, `CommandPalette`, `NavBreadcrumbs`) | `@lasabro/ui` | `kit/ui/src/navigation/` |
| Layout (`RailLayout`) and its registration | Edition shell | `editions/enterprise/web/src/layouts/RailLayout.tsx`, `layouts/index.ts` |
| Studio screens | `@lasabro/core-react` | `plugins/core/web/react/src/pages/NavigationStudioPage.tsx` and `src/navigation-studio/` |
| Shell translation keys | Edition shell | `editions/enterprise/web/src/i18n/features/app.ts` |
| Studio translation keys | `@lasabro/core-react` | `plugins/core/web/react/src/i18n/core.ts` |

The starter copy is regenerated, never edited (see row 2 of section 2).

**D-04 Rollout through the layout registry.** The new shell is the layout id `rail`. An organization selects it with the existing setting `appearance.layout` (`sidebar` | `rail`). The default stays `sidebar` until bundle N-15, which changes the preset default to `rail`. The `sidebar` layout MUST keep working unchanged.

**D-05 Fixed three-level tree; a node is a group xor a link.**
- Level 1 = module (rail). Level 2 = section heading or link (panel). Level 3 = link under a section.
- A **group** has no `route` and no `external_url` and MUST have at least one visible child to be shown.
- A **link** has exactly one of `route` or `external_url` and MUST NOT have children.
- Maximum depth is 3 and is **not configurable**. Any operation that would produce depth > 3, a cycle, a link with children, or a level-3 group is rejected (HTTP 422, code `navigation.invalid_structure`).

**D-06 Profiles.**
- Organization-owned only (`organization_id` NOT NULL). The **system navigation** is virtual and addressed by the literal id `system` in the API.
- A profile has an optional `base_profile_id`. A base MUST be another profile of the same organization that has **no base itself** (so chains are at most two long: profile → base → system). `null` base = system.
- The organization's default profile is stored in setting `navigation.default_profile_id` (text, ULID). If missing, empty, dangling, or inactive, the resolver falls back to system.
- A profile MUST NOT be deleted while it is another profile's base, or while it is the organization default (HTTP 409, code `navigation.profile_in_use`). Role assignments to it are removed on delete.

**D-07 Which profile a user gets.** Evaluate in order:
1. Among the user's roles in the current organization that have an assigned profile, take the role with the **highest `level`**; if several share it, the one whose `code` sorts first ascending (byte order). Its profile applies.
2. Else the organization default profile.
3. Else `system`.

**D-08 Overrides never touch `menu_items`.** Plugin seeders and handlers rewrite declared rows at will. Everything an administrator changes about a declared item is stored in `navigation_profile_items` (+ its labels table). The only rows administrators may create, edit and delete in `menu_items` are **custom** items (`is_custom = true`, `organization_id` set).

**D-09 Data conventions.** ULID primary keys (`$t->ulid('id')->primary()`, `HasUlids`); foreign keys with `foreignUlid`; **no JSON columns, no ENUM columns**; per-language text in child tables keyed by `language_id` (precedent: lookup translations); booleans, small integers and strings only. Tenant models use `Lasabro\Core\Support\BelongsToOrganization`.

**D-10 Declarations.** New declaration type `navigation` (`resources/navigation.php`), handled by `NavigationDeclarationHandler` implementing `Lasabro\Framework\Contracts\DeclarationHandler`, registered next to the others in `CoreServiceProvider` (`afterResolving(DeclarationRegistry::class, …)`). Rows are **positional tuples** like every other declaration file (the shape checker `DeclarationShape` refuses named keys). The legacy `menu` type is unchanged.

**D-11 No platform layer.** System navigation changes only by code (plugin declarations, seeders) or CLI. There is no permission that edits it from the UI.

**D-12 Labels are translated by the client.** The API returns `label_key` (always `menu.<code>` for declared items) and, only where an override or custom label exists, a `labels` map keyed by language code. The client chooses the text (R-51). The server never translates.

**D-13 Deterministic order.** Siblings are ordered by effective `sort_order` ascending (null sorts as 0), then `created_at` ascending, then `id` ascending. (`id` is a monotonic ULID, which reproduces the practical insertion order of the shipped menu.)

**D-14 Caching.** Server: per-user resolved result cached 300 s with a self-invalidating key (R-22). Client: TanStack Query key `['navigation', organizationId, userId]`, `staleTime` 60 s. There is no conditional HTTP caching (see 6.6).

**D-15 Compatibility promise.** Throughout 1.x: `GET /api/v1/menu` returns the legacy shape; the `sidebar` layout works; menu codes and routes never change; `menu.php` declarations keep working; existing seeders keep working.

**D-16 No new runtime dependencies except two in Studio only:** `@dnd-kit/core` and `@dnd-kit/sortable` (exact versions fixed in N-09 after `npm audit`). The end-user shell and the command palette use only Mantine, React Router and TanStack Query.

**D-17 Naming of the feature.** User-facing: **Navigation**. Admin screen title: **Navigation Studio**. Code namespace: `Lasabro\Core\…\Navigation`. Permission codes start `navigation.`. Audit entities `navigation_profile`, `navigation_item`.

---
## 4. Data model

All migrations live in `plugins/core/database/migrations/`, run on **SQLite and MySQL 8**, are **guarded** (`Schema::hasTable` / `Schema::hasColumn`, as in `2026_11_03_000002_create_approval_tables.php`), and are reversible. File names use the prefix `2026_12_20_` and the sequence below. Never edit an existing migration.

### 4.1 Limits and safe-value rules (R-01)

Create `plugins/core/src/Support/Navigation/Limits.php` (`final class Limits`, constants only) and `Safe.php` (`final class Safe`, static pure functions). Every limit in this document is read from `Limits`; no other file may repeat a number.

```php
final class Limits
{
    public const MAX_DEPTH = 3;
    public const MAX_FAVORITES = 12;
    public const MAX_RECENTS = 20;           // stored per user per organization
    public const RECENTS_RETURNED = 8;       // returned by GET /navigation
    public const MAX_PROFILES_PER_ORG = 20;
    public const MAX_CUSTOM_ITEMS_PER_ORG = 200;
    public const LABEL_MAX = 80;
    public const URL_MAX = 500;
    public const ROUTE_MAX = 200;
    public const CACHE_TTL_SECONDS = 300;
    public const PROFILE_NAME_MAX = 120;
    public const PROFILE_CODE_MAX = 60;
    public const SORT_MAX = 65535;
}
```

`Safe` (all return `bool`, none throws):

| Function | Rule (exact) |
|---|---|
| `route(string $v)` | Matches `#^/(?!/)[A-Za-z0-9._~\-/]*$#`; length ≤ `ROUTE_MAX`; no segment equals `..`; does **not** match `#^/(api\|storage\|sanctum\|broadcasting\|up)(/\|$)#`; not `/login`. No query string, no fragment. |
| `externalUrl(string $v)` | Length ≤ `URL_MAX`; no whitespace or control characters; `parse_url` gives scheme exactly `https`, a non-empty host, **no** user/password. (`http`, `javascript`, `data`, `mailto`, `tel` are all rejected.) |
| `icon(string $v)` | Matches `^Icon[A-Za-z0-9]{1,56}$`. (Whether the web registry knows the icon is a UI concern; unknown names render the fallback icon.) |
| `label(string $v)` | After `trim`, `mb_strlen` between 1 and `LABEL_MAX`, and `preg_match('/\p{C}/u')` is false. |
| `code(string $v)` | Matches `^[a-z][a-z0-9_]*(\.[a-z][a-z0-9_]*)*$`, length ≤ 80. |

### 4.2 Migration `2026_12_20_000001_extend_menu_items_for_navigation.php` (R-02)

Adds columns to `menu_items`. Existing rows are untouched (all new columns nullable or defaulted).

```php
Schema::table('menu_items', function (Blueprint $t) {
    if (! Schema::hasColumn('menu_items', 'plugin_id'))        $t->string('plugin_id', 80)->nullable()->after('code')->index();
    if (! Schema::hasColumn('menu_items', 'is_custom'))        $t->boolean('is_custom')->default(false)->after('plugin_id');
    if (! Schema::hasColumn('menu_items', 'description_key'))  $t->string('description_key', 160)->nullable()->after('label');
    if (! Schema::hasColumn('menu_items', 'external_url'))     $t->string('external_url', 500)->nullable()->after('route');
    if (! Schema::hasColumn('menu_items', 'open_in_new_tab'))  $t->boolean('open_in_new_tab')->default(false)->after('external_url');
    if (! Schema::hasColumn('menu_items', 'created_by'))       $t->ulid('created_by')->nullable()->after('is_active');
});
```

`down()` drops the index on `plugin_id` first, then the six columns (SQLite requires this order). `MenuItem` gains casts `is_custom`, `open_in_new_tab` (boolean) and relation `labels()` (HasMany `MenuItemLabel`). The existing `$guarded = []` stays.

Meaning of the columns:

| Column | Declared item | Custom item |
|---|---|---|
| `organization_id` | `NULL` | the organization |
| `plugin_id` | manifest id, e.g. `Lasabro.Hr` (set when the row is created by a `navigation` declaration; `NULL` for rows still created by legacy seeders) | `NULL` |
| `is_custom` | `false` | `true` |
| `code` | declared code | `custom.` + lower-case ULID of the row (33 characters) |
| `label_key` | `menu.<code>` | `NULL` |
| `label` | `NULL` | required default text |
| `external_url` | `NULL` | optional (then `route` is `NULL`) |
| `created_by` | `NULL` | user id |

### 4.3 Migration `2026_12_20_000002_create_navigation_tables.php` (R-03 … R-08)

Create the tables below **in this order**; `down()` drops them in reverse order. `Blueprint` is the core `ShortNameBlueprint` through the connection; still pass explicit short index names where a generated name could exceed 64 characters.

```php
// R-03  Named sets of overrides, owned by one organization.
Schema::create('navigation_profiles', function (Blueprint $t) {
    $t->ulid('id')->primary();
    $t->foreignUlid('organization_id')->constrained()->cascadeOnDelete();
    $t->string('code', 60);                                   // generated slug, immutable
    $t->string('name', 120);
    $t->string('description', 500)->nullable();
    $t->ulid('base_profile_id')->nullable();                  // NULL = system navigation
    $t->unsignedInteger('version')->default(1);               // optimistic concurrency, +1 on every structural save
    $t->ulid('created_by')->nullable();
    $t->timestamps();
    $t->unique(['organization_id', 'code'], 'nav_profiles_org_code_uq');
    $t->foreign('base_profile_id', 'nav_profiles_base_fk')->references('id')->on('navigation_profiles')->restrictOnDelete();
});

// R-03  One row = what this profile changes about one item.
Schema::create('navigation_profile_items', function (Blueprint $t) {
    $t->ulid('id')->primary();
    $t->foreignUlid('profile_id')->constrained('navigation_profiles')->cascadeOnDelete();
    $t->foreignUlid('menu_item_id')->constrained('menu_items')->cascadeOnDelete();
    $t->boolean('is_hidden')->default(false);
    $t->boolean('reparent')->default(false);                  // true = parent_menu_item_id is an override (NULL then means "module level")
    $t->ulid('parent_menu_item_id')->nullable();
    $t->unsignedSmallInteger('sort_order')->nullable();       // NULL = inherit
    $t->string('icon', 60)->nullable();                       // NULL = inherit
    $t->timestamps();
    $t->unique(['profile_id', 'menu_item_id'], 'nav_pitems_profile_item_uq');
    $t->foreign('parent_menu_item_id', 'nav_pitems_parent_fk')->references('id')->on('menu_items')->cascadeOnDelete();
});

// R-04  Label overrides of a profile item, one row per language.
Schema::create('navigation_profile_item_labels', function (Blueprint $t) {
    $t->foreignUlid('profile_item_id')->constrained('navigation_profile_items')->cascadeOnDelete();
    $t->foreignUlid('language_id')->constrained('languages')->cascadeOnDelete();
    $t->string('label', 80);
    $t->primary(['profile_item_id', 'language_id'], 'nav_pil_pk');
});

// R-04  Translations of a custom item's label, one row per language (the default text is menu_items.label).
Schema::create('menu_item_labels', function (Blueprint $t) {
    $t->foreignUlid('menu_item_id')->constrained('menu_items')->cascadeOnDelete();
    $t->foreignUlid('language_id')->constrained('languages')->cascadeOnDelete();
    $t->string('label', 80);
    $t->primary(['menu_item_id', 'language_id'], 'menu_item_labels_pk');
});

// R-05  A role has at most one profile.
Schema::create('navigation_profile_roles', function (Blueprint $t) {
    $t->foreignUlid('role_id')->primary()->constrained()->cascadeOnDelete();
    $t->foreignUlid('profile_id')->constrained('navigation_profiles')->cascadeOnDelete();
    $t->foreignUlid('organization_id')->constrained()->cascadeOnDelete();   // denormalised for tenant checks
    $t->timestamps();
});

// R-06  Personal favorites.
Schema::create('navigation_favorites', function (Blueprint $t) {
    $t->ulid('id')->primary();
    $t->foreignUlid('organization_id')->constrained()->cascadeOnDelete();
    $t->foreignUlid('user_id')->constrained()->cascadeOnDelete();
    $t->foreignUlid('menu_item_id')->constrained('menu_items')->cascadeOnDelete();
    $t->unsignedSmallInteger('sort_order')->default(0);
    $t->timestamps();
    $t->unique(['user_id', 'organization_id', 'menu_item_id'], 'nav_fav_uq');
    $t->index(['user_id', 'organization_id', 'sort_order'], 'nav_fav_order_ix');
});

// R-07  Personal recent pages.
Schema::create('navigation_recents', function (Blueprint $t) {
    $t->ulid('id')->primary();
    $t->foreignUlid('organization_id')->constrained()->cascadeOnDelete();
    $t->foreignUlid('user_id')->constrained()->cascadeOnDelete();
    $t->foreignUlid('menu_item_id')->constrained('menu_items')->cascadeOnDelete();
    $t->timestamp('visited_at');
    $t->unique(['user_id', 'organization_id', 'menu_item_id'], 'nav_recent_uq');
    $t->index(['user_id', 'organization_id', 'visited_at'], 'nav_recent_time_ix');
});

// R-08  Personal shell state (one row per user per organization).
Schema::create('user_navigation_preferences', function (Blueprint $t) {
    $t->ulid('id')->primary();
    $t->foreignUlid('organization_id')->constrained()->cascadeOnDelete();
    $t->foreignUlid('user_id')->constrained()->cascadeOnDelete();
    $t->boolean('panel_collapsed')->default(false);
    $t->timestamps();
    $t->unique(['user_id', 'organization_id'], 'nav_pref_uq');
});
```

Eloquent models (namespace `Lasabro\Core\Models`): `NavigationProfile`, `NavigationProfileItem`, `NavigationProfileRole`, `NavigationFavorite`, `NavigationRecent`, `UserNavigationPreference`, `MenuItemLabel`. Models with an `organization_id` use `BelongsToOrganization` and `HasUlids` exactly as `Department` does; label pivot models have `$incrementing = false`, `$timestamps = false`. `NavigationProfile` has `items()`, `roles()`, `base()`; `NavigationProfileItem` has `labels()`.

### 4.4 Default profile (R-09)
Stored with the existing service: `SettingsService::set($organizationId, 'navigation.default_profile_id', $profileId)`; cleared by setting `''`. There is no table for it.

### 4.5 Permissions (R-10)
Add to `plugins/core/resources/permissions.php` (tuple `[code, group, name]`, group `organization` which already exists):

```php
['navigation.view',   'organization', 'View navigation profiles and preview them'],
['navigation.manage', 'organization', 'Create and edit navigation profiles, custom links and role assignments'],
```

Existing installations: add migration `2026_12_20_000003_grant_navigation_permissions.php` that (a) calls `Declared::permissions([...these two tuples...], true)` so the rows exist even if declaration sync has not yet run, then (b) `Declared::grant(['admin' => ['navigation.view', 'navigation.manage']])`. It is idempotent and a no-op on a database without organizations. Fresh installs get the grant because the `admin` role is created with every declared permission by `editions/enterprise/api/database/seeders/DemoOrganizationSeeder.php` (verify with the existing `PermissionGateTest`, which iterates every declared code). No other default role receives either permission.

---

## 5. Plugin registration contract: `resources/navigation.php`

### 5.1 File format (R-11)
`resources/navigation.php` returns a list of **positional tuples**, identical in order to `Declared::menu()` so that migrating a plugin is a copy-paste of its array:

```php
<?php

/**
 * Navigation items owned by this plugin:
 * [code, parent code|null, icon, route|null, permission|null, sort order, description_key (optional)].
 * A row with a route is a link; a row without one is a group. Labels are the web translation keys `menu.<code>`.
 */
return [
    ['people',               null,     'IconUsersGroup', null,                    null,           40],
    ['people.employees',     'people', 'IconUsers',      '/hr/employees',         'employee.view', 1],
    ['people.my_employment', 'people', 'IconUser',       '/me/employment',        'hr.self.view',  5],
];
```

Rules checked by `DeclarationShape::navigation(string $pluginId, array $rows)` (add it beside `permissions()` / `lookups()`; same exception type `PluginException`, same message style `"Lasabro.X: entry N of resources/navigation.php …"`):

1. Each entry is a list (not an associative array) of **6 or 7** items.
2. `code` passes `Safe::code`; codes are unique within the file.
3. `parent` is `null` or a code that is either declared in this file or already exists as a **global** row in `menu_items` (checked after the file's own rows are staged).
4. `icon` passes `Safe::icon`.
5. `route` is `null` or passes `Safe::route`. `external_url` cannot be declared by a plugin.
6. `permission` is `null` or the code of an existing permission. **An unknown permission code throws** (fail closed). This is deliberately stricter than `Declared::menu()`, which silently stores `NULL` and would make the item visible to everyone.
7. `sort order` is an integer 0 … `Limits::SORT_MAX`.
8. Optional 7th element `description_key` is `null` or a string ≤ 160 characters.
9. After staging, the resulting **global** tree must satisfy D-05: depth ≤ 3, no link has children, no cycle.

### 5.2 Handler `NavigationDeclarationHandler` (R-12)
`plugins/core/src/Support/Lasabro/NavigationDeclarationHandler.php`, `final`, `type(): 'navigation'`, registered in `CoreServiceProvider` right after `MenuVisibilityHandler`.

`sync(Manifest $plugin, array $items): array`, inside **one DB transaction**:
1. Run `DeclarationShape::navigation`.
2. Order rows so that a parent is written before its children (topological, ties by code ascending).
3. For each row, `updateOrCreate(['code' => $code], …)` with: `organization_id = NULL`, `plugin_id = $plugin->id`, `is_custom = false`, `label_key = "menu.$code"`, `label = NULL`, `parent_id`, `icon`, `route`, `external_url = NULL`, `permission_id`, `sort_order`, `description_key`, `is_active = true`.
4. **Ownership guard:** if an existing row with that code has `is_custom = true`, or has a non-null `plugin_id` different from this plugin, throw `PluginException("<plugin>: menu code <code> belongs to <other>")`. A row with `plugin_id IS NULL` (created by a legacy seeder) is **adopted** (its `plugin_id` is set).
5. Bump the global navigation epoch (R-22).
6. Return the list of codes written.

`setActive(Manifest $plugin, bool $active, array $codes): void` — `UPDATE menu_items SET is_active = ? WHERE plugin_id = ? AND code IN (…)`; bump the global epoch.

`remove(Manifest $plugin, array $codes): void` — in one transaction: (a) set `parent_id = NULL` on **custom** rows whose parent is among the removed rows (administrator data must survive), then (b) delete the declared rows (profile overrides cascade); bump the global epoch.

The handler is idempotent: running `sync` twice produces identical rows and identical return value.

### 5.3 Manifest and docs (R-13)
A plugin using the new file adds `"navigation"` to `extra.lasabro.declares` in its `composer.json`. If `kit/contracts/manifest.schema.json` enumerates declaration types, add `navigation`; run `node kit/tools/check-contracts.mjs`. Document the type in `docs/PLUGIN-DEVELOPMENT.md` (file layout and the example in 5.1) and in `docs/ARCHITECTURE.md`.

### 5.4 Coexistence with the legacy contract (R-14, R-15)
- Legacy `menu.php` + seeders keep working unchanged and indefinitely (D-15).
- A plugin MUST NOT list the same code in both `menu.php` and `navigation.php`. The bundle that adds `navigation.php` to a plugin **removes** that plugin's `menu.php` and the menu portion of its seeders in the same commit.
- A plugin declaring both files for **different** codes is allowed.
- Existing installations migrate by re-running activation (`php artisan lasabro:plugin:activate <Plugin.Id>`), which syncs declarations idempotently and adopts the existing rows (5.2 step 4). Document this in the release notes.

---

## 6. Resolution

### 6.1 Classes (R-16)
All under `Lasabro\Core\Services\Navigation\` (folder `plugins/core/src/Services/Navigation/`):

| Class | Responsibility |
|---|---|
| `NavigationCatalog` | Loads active, tenant-visible items (+ permission codes, + custom labels). No logic. |
| `NavigationProfileSelector` | Implements D-07 and D-06 fallbacks. |
| `NavigationResolver` | Pure transformation: catalog + override layers + permission set → tree (6.2). |
| `NavigationCache` | Epoch keys and cached resolved trees (6.4). |
| `NavigationProfileService` | Write side: create/update/delete profiles, bulk item save, role assignment, default profile (section 7.3). Every public method runs in a transaction and writes an audit record. |
| `CustomItemService` | Create/update/delete custom items. |
| `PersonalNavigationService` | Favorites, recents, preferences. |

`NavigationResolver` has exactly one entry point used by the runtime endpoint, the legacy adapter, and the Studio preview — **there is no second implementation anywhere** (including the frontend):

```php
public function resolve(string $organizationId, ?string $profileId, array $permissionCodes, ?callable $canCheck = null): array
```
`$profileId` is a profile ULID or `null` (= system). `$permissionCodes` is the user's (or the previewed role's) permission set.

### 6.2 Algorithm (R-17)
Execute **exactly** these steps. "Layer" means a profile in the chain `[base, profile]` (or just `[profile]`, or none).

1. **Catalog.** `menu_items` with `is_active = true` and (`organization_id IS NULL` or `= $organizationId`).
2. **Layers.** If `$profileId` is set, load the profile; if its `base_profile_id` is set, the base is the first layer. Load each layer's `navigation_profile_items` and their labels. Profiles of another organization are never loaded (X-01).
3. **Effective attributes per item**, starting from the row (`parent = parent_id`, `sort = sort_order`, `icon = icon`, `hidden = false`, `labels` = the custom item's `menu_item_labels`). For each layer in order (base first), if an override exists for the item:
   - `hidden = override.is_hidden`
   - if `override.reparent`: `parent = override.parent_menu_item_id`
   - if `override.sort_order !== null`: `sort = override.sort_order`
   - if `override.icon !== null`: `icon = override.icon`
   - for each language in the override's labels: `labels[lang] = label` (per-language replace; other languages keep the earlier value).
4. **Structural safety** (guards against data drift; the API prevents these on write). Process items ordered by `code` ascending. An item's override of `parent` is **discarded** (parent reverts to the row's own `parent_id`) when the new parent: does not exist in the catalog, is a link (has `route` or `external_url`), or would create a cycle, or would put the item at depth > `Limits::MAX_DEPTH`, or would give a group (an item that has children) depth 3 (a level-3 item must be a link). Each discard is logged once with `Log::warning('navigation.override_ignored', ['item' => $code, 'profile' => $profileId])`.
5. **Visibility.** An item is *visible* iff `is_active` ∧ ¬`hidden` ∧ (`permission` is null ∨ the permission code is in `$permissionCodes`). An item appears in the output only if it **and every ancestor** are visible.
6. **Tree.** Build from `parent = null`. Sort siblings by D-13 (effective `sort` ascending, then `created_at`, then `id`).
7. **Prune.** Remove groups (no `route`, no `external_url`) that have no children left, bottom-up. Links are never removed by pruning.
8. **Normalise** each node to the output shape (6.3).
9. **Version.** `version = substr(sha1(json_encode($items, JSON_UNESCAPED_SLASHES|JSON_UNESCAPED_UNICODE)), 0, 16)` where `$items` is the final nested array with the key order of 6.3.

### 6.3 Output node (R-18)
Key order is fixed (it feeds the version hash):

```json
{
  "id": "01JX…",
  "code": "people.employees",
  "label_key": "menu.people.employees",
  "label": null,
  "labels": null,
  "icon": "IconUsers",
  "route": "/hr/employees",
  "external_url": null,
  "open_in_new_tab": false,
  "description_key": null,
  "is_custom": false,
  "children": []
}
```
`labels` is `null` or an object `{ "<language code>": "<text>" }` containing only the languages that exist. `children` is always an array (empty for links). For declared items `label` is `null`.

### 6.4 Profile selection and caching (R-19 … R-22)
- **R-19 Selection.** `NavigationProfileSelector::forUser(OrganizationContext $ctx): ?string` implements D-07 using `$ctx->roleIds()`, `roles.level`, `roles.code`, `navigation_profile_roles`, then setting `navigation.default_profile_id`. A selected profile id that no longer exists in this organization is treated as absent.
- **R-20 Preview.** Preview resolves with the *role's* permission codes and the **saved** state of the chosen profile (unsaved edits are never previewed).
- **R-21 Source tag.** The runtime response reports how the profile was chosen: `profile.source` ∈ `system` | `default` | `role`.
- **R-22 Cache.** Only the resolved *tree* is cached (favorites, recents and preferences are read fresh).
  - Epoch keys: `nav:epoch:global` and `nav:epoch:org:<organizationId>`, stored with `Cache::forever`; a missing key reads as `1`; bumping = `Cache::add(key, 1)` then `Cache::increment(key)`.
  - Tree key: `nav:v1:<globalEpoch>:<orgEpoch>:<userId>:<fp>` with `fp = substr(sha1(sorted permission codes joined by "," . "|" . sorted role ids joined by ","), 0, 16)`; TTL `Limits::CACHE_TTL_SECONDS`.
  - **Bump global** on: declaration `sync`/`setActive`/`remove`; plugin activation or deactivation; any change to a declared row.
  - **Bump org** on: any write by `NavigationProfileService` or `CustomItemService`; change of the default-profile setting.
  - Role/permission edits need no bump (the fingerprint changes with the user's permission set).
  - The test environment uses `CACHE_STORE=array`; behaviour MUST be identical.

### 6.5 Legacy adapter (R-23, R-24)
`MenuController::index` is rewritten to call the resolver for the **current user's selected profile** and to map each node to the legacy shape `{id, code, label_key, label, icon, route, children}`. Differences from 1.0.0, all intended and documented in the changelog:
1. Items with an `external_url` are omitted (legacy clients cannot open them).
2. Equal `sort_order` values order by `created_at`, then `id` (D-13).
3. A profile, if the organization has one for the user, is honored.

With no profiles and no custom items, the adapter's tree **membership and parent/child structure** equal 1.0.0 exactly (test T-02).

### 6.6 No HTTP caching (R-25)
Core's `SecurityHeaders` middleware sets `Cache-Control: no-store, private` on **every** JSON response. It MUST NOT be changed or bypassed, so browsers never store or revalidate `GET /api/v1/navigation`, and no `ETag`/`304` handling is built. Cost control is the server-side cache of 6.4 plus the client's `staleTime`. Clients detect a changed tree by comparing `data.version`.

---
## 7. HTTP API

All routes are added to `plugins/core/routes/api.php`, inside the file's existing authenticated, organization-scoped group (the framework mounts it under `/api/v1`). Controllers are in `Lasabro\Core\Http\Controllers\` and validate with `$request->validate([...])` exactly as `RoleController` does (no FormRequest classes). Responses use the `{ "data": … }` envelope. Paths below omit the `/api/v1` prefix.

### 7.1 Route table (R-30)

| Method & path | Middleware | Controller@method | Purpose |
|---|---|---|---|
| `GET /menu` | — | `MenuController@index` | Legacy tree (6.5). Unchanged shape. |
| `GET /navigation` | — | `NavigationController@show` | Resolved navigation + favorites, recents, preferences (7.2). |
| `PUT /me/navigation/preferences` | `throttle:60,1` | `MeNavigationController@preferences` | Save panel state. |
| `PUT /me/navigation/favorites` | `throttle:60,1` | `MeNavigationController@favorites` | Replace the ordered favorites list. |
| `POST /me/navigation/recents` | `throttle:120,1` | `MeNavigationController@recent` | Record a visit. |
| `DELETE /me/navigation/recents` | `throttle:60,1` | `MeNavigationController@clearRecents` | Clear recent pages. |
| `GET /navigation/profiles` | `perm:navigation.view` | `NavigationProfileController@index` | List profiles. |
| `POST /navigation/profiles` | `perm:navigation.manage`, `throttle:60,1` | `…@store` | Create a profile. |
| `PATCH /navigation/profiles/{profile}` | `perm:navigation.manage`, `throttle:60,1` | `…@update` | Rename / change description / base. |
| `DELETE /navigation/profiles/{profile}` | `perm:navigation.manage`, `throttle:60,1` | `…@destroy` | Delete. |
| `GET /navigation/profiles/{profile}/tree` | `perm:navigation.view` | `NavigationProfileController@tree` | Editable tree of a profile (`{profile}` = ULID or `system`). |
| `PUT /navigation/profiles/{profile}/items` | `perm:navigation.manage`, `throttle:60,1` | `…@saveItems` | Bulk save of overrides (atomic). |
| `PUT /navigation/profiles/{profile}/roles` | `perm:navigation.manage`, `throttle:60,1` | `…@assignRoles` | Replace the roles that use this profile. |
| `GET /navigation/profiles/{profile}/preview` | `perm:navigation.view` | `…@preview` | Resolve the saved profile for a role. |
| `PUT /navigation/default-profile` | `perm:navigation.manage`, `throttle:60,1` | `…@setDefault` | Set or clear the organization default. |
| `POST /navigation/custom-items` | `perm:navigation.manage`, `throttle:60,1` | `CustomNavigationItemController@store` | Create custom group/link. |
| `PATCH /navigation/custom-items/{item}` | `perm:navigation.manage`, `throttle:60,1` | `…@update` | Edit. |
| `DELETE /navigation/custom-items/{item}` | `perm:navigation.manage`, `throttle:60,1` | `…@destroy` | Delete. |

Route-model binding is **not** used for tenant data: controllers resolve ids with an explicit organization filter and return `404` when the row belongs to another organization or does not exist (X-01).

### 7.2 `GET /navigation` (R-31)

Any authenticated user. Body:

```json
{
  "data": {
    "version": "9f2c1ab04d7e5c13",
    "profile": { "id": "system", "code": "system", "name": null, "source": "system" },
    "items": [ /* nodes as in 6.3 */ ],
    "favorites": ["people.employees"],
    "recents": ["dashboard", "approvals"],
    "preferences": { "panel_collapsed": false }
  }
}
```
- `profile.id` is a ULID when `source` is `default` or `role`; `name` is the profile name then, else `null`.
- `favorites` and `recents` are **codes** of items that are visible links *for this user right now*; stored rows that are no longer visible are silently skipped (not deleted).
- `recents` is newest first, at most `Limits::RECENTS_RETURNED`.
- No cache headers are added (6.6).

### 7.3 Write endpoints (R-32 … R-38)

**R-32 `POST /navigation/profiles`**
Body: `name` (required, 1–120, `Safe::label`-style), `description` (nullable, ≤ 500), `base_profile_id` (nullable ULID), `copy_from` (nullable: ULID or the string `system`).
Rules: the organization has fewer than `MAX_PROFILES_PER_ORG` profiles (else 422 `navigation.profile_limit`); `base_profile_id` is a profile of this organization with `base_profile_id IS NULL` (else 422 `navigation.invalid_base`); `code` = slug of `name` (lower-case ASCII, non-alphanumerics → `_`, trimmed to 60; on collision append `_2`, `_3`, …); `copy_from` = a ULID copies that profile's override rows and labels into the new profile (not its role assignments or base); `system` or `null` copies nothing. → `201 { data: { id, code, name, description, base_profile_id, version: 1 } }`.

**R-33 `PATCH /navigation/profiles/{profile}`**
Body: `version` (required integer) plus any of `name`, `description`, `base_profile_id`. A stale `version` → `409`. Changing the base: allowed only if the new base satisfies R-32 **and** this profile is not itself the base of another profile. Success increments `version`. → `200` the profile.

**R-34 `DELETE /navigation/profiles/{profile}`**
`409 navigation.profile_in_use` if it is another profile's base or the organization default. Otherwise delete (overrides, labels and role assignments cascade). → `204`.

**R-35 `GET /navigation/profiles/{profile}/tree`**
The **editable** tree: every active item of the catalog, **not** filtered by permission and **not** pruned, with effective values resolved through the profile's layers. Node shape = 6.3 plus:

```json
{
  "plugin_id": "Lasabro.Hr",
  "permission": "employee.view",
  "hidden": false,
  "empty": false,
  "inherited": { "parent_id": "01J…|null", "sort_order": 1, "icon": "IconUsers", "hidden": false },
  "overridden": { "hidden": false, "parent": false, "sort": true, "icon": false, "labels": false }
}
```
`inherited` is the value this item would have from the layers *below* this profile (system, or the base). `empty` is true for a group with no children. The envelope adds `profile: { id, code, name, version, base_profile_id }` (for `system`: `id: "system"`, `version: 0`).

**R-36 `PUT /navigation/profiles/{profile}/items`** — the atomic structural save.
`{profile}` MUST be a real profile id (`system` → 422 `navigation.system_readonly`).

```json
{
  "version": 7,
  "items": [
    { "item_id": "01J…", "hidden": true },
    { "item_id": "01J…", "parent_id": "01J…", "sort_order": 3, "icon": "IconStar",
      "labels": { "en": "Staff", "fr": "Personnel" } }
  ]
}
```
- `items` holds **only rows that differ from the inherited state**; the server **replaces** all of the profile's override rows with this list.
- Field semantics: `hidden` (bool, default `false`); `parent_id` **present** → reparent (`null` = module level), **absent** → inherit; `sort_order` (integer 0–`SORT_MAX`, absent = inherit); `icon` (`Safe::icon`, absent = inherit); `labels` (object language-code → `Safe::label` text; absent = none). No other field is accepted; route, permission and plugin cannot be overridden.
- Maximum 500 entries; each `item_id` unique and present in the catalog (global or this organization's), else 422.
- The server **drops** entries whose every field equals the inherited state (no-ops).
- Structural validation runs on the **effective tree** (D-05): depth ≤ 3, no cycle, a link never gains children, a level-3 item must be a link, new parent must be a group. Failure → `422` with `code: "navigation.invalid_structure"` and `errors["items.<index>.parent_id"]` messages.
- `version` mismatch → `409 navigation.version_conflict` with `current_version`.
- Success (one transaction): replace rows, `version = version + 1`, audit `navigation_item.overrides_saved`, bump org epoch. → `200 { data: { version: <new> } }`.

**R-37 `PUT /navigation/profiles/{profile}/roles`**
`{ "role_ids": ["01J…"] }` (0–200 ids, unique). Every id is a role of this organization (else 422). The profile's role set becomes exactly this list; a role previously assigned to another profile is moved here. → `200 { data: { role_ids: [...] } }`. Audit `navigation_profile.roles_assigned` with old/new role **codes**.

**R-38 `PUT /navigation/default-profile`**
`{ "profile_id": "01J…" | null }`. Profile must belong to the organization. → `204`. Audit `navigation_profile.set_default`.

**R-39 Custom items**
`POST` body: `label` (required, `Safe::label`), `labels` (object language → text, optional), `icon` (required, `Safe::icon`), `kind` (required: `group` | `route` | `external`), `route` (required iff `route`; `Safe::route`), `external_url` (required iff `external`; `Safe::externalUrl`), `open_in_new_tab` (bool; forced `true` for `external`, forced `false` otherwise), `permission_code` (nullable; must exist), `parent_id` (nullable ULID of a **group** in the catalog), `sort_order` (integer, default 100).
Rules: the new node's depth ≤ 3; a `group` may only be created at level 1 or 2; the organization has fewer than `MAX_CUSTOM_ITEMS_PER_ORG` custom items (else 422 `navigation.custom_limit`); `code` is set by the server (`custom.<lower-case ULID>`); `created_by` = current user; `plugin_id = NULL`, `is_custom = true`, `is_active = true`.
`PATCH` accepts the same fields except `kind` (immutable). Changing `parent_id` re-validates structure. `DELETE`: `409 navigation.item_has_children` if it has children; otherwise delete (overrides, favorites, recents, labels cascade). Audit `navigation_item.created|updated|deleted`; bump org epoch. A custom item whose `permission_code` is `null` is visible to every signed-in member of the organization.

### 7.4 Preview (R-40) — `GET /navigation/profiles/{profile}/preview?role_id=<ULID>`
`role_id` is required and must be a role of this organization. Resolves the **saved** profile (`system` allowed) with that role's permission codes through `NavigationResolver::resolve` and returns `{ data: { items: [...] } }` (nodes as in 6.3). It never changes what any real user sees, and it grants nothing: the permission set used is the role's, not the previewer's.

### 7.5 Personal endpoints (R-41 … R-44)

- **R-41 `PUT /me/navigation/preferences`** `{ "panel_collapsed": true|false }` → `200 { data: { panel_collapsed } }`. Upsert on `(user, organization)`.
- **R-42 `PUT /me/navigation/favorites`** `{ "codes": ["…"] }`: at most `MAX_FAVORITES`, unique, each the code of a *visible link* for this user (else 422 with `errors["codes.<index>"]`). Replaces the list in one transaction; `sort_order` = array index. → `200 { data: { codes } }`.
- **R-43 `POST /me/navigation/recents`** `{ "code": "…" }`: must be a visible link (else 422). Upsert `visited_at = now()`; then delete rows beyond the newest `MAX_RECENTS`. → `204`.
- **R-44 `DELETE /me/navigation/recents`** → `204`.

### 7.6 Error contract (R-45)

| Status | When | Body |
|---|---|---|
| 401 | no session | framework default |
| 403 | missing permission | `{"message":"forbidden"}` (what `RequirePermission` returns) |
| 404 | unknown id, or id of another organization | framework default |
| 409 | stale `version`; profile in use; item has children | `{"message":"…","code":"navigation.<reason>","current_version":N?}` |
| 422 | validation or structure | Laravel validation body; structural/limit errors add `"code":"navigation.<reason>"` |
| 429 | throttle | framework default |

Codes in use: `navigation.version_conflict`, `navigation.profile_in_use`, `navigation.item_has_children`, `navigation.invalid_structure`, `navigation.invalid_base`, `navigation.profile_limit`, `navigation.custom_limit`, `navigation.system_readonly`.

---

## 8. Security, audit and cross-cutting rules

**X-01 Tenant isolation.** Every query on an organization-owned table is filtered by `OrganizationContext::organizationId()` (via `BelongsToOrganization` or an explicit `where`). Ids coming from a request are never trusted: verify they belong to the organization (profiles, roles, custom items) or to the global/own catalog (`menu_items`). Cross-tenant ids answer `404`, never `403`, never data.

**X-02 Navigation is not authorization.** Hiding an item never grants or removes access. Every API route and every web route keeps its own permission check (`perm:` middleware, `RequirePermission`). Tests MUST prove that a user who knows a hidden item's route is still refused by the API when they lack the permission, and still allowed when they have it though it is hidden.

**X-03 Input safety.** All route, URL, icon and label inputs pass `Safe::*` on the server regardless of client checks. Labels are rendered as React text (never as HTML). External links are rendered with `target="_blank"` and `rel="noopener noreferrer"` only when `open_in_new_tab`, and always with `rel="noopener noreferrer"`.

**X-04 Transactions and audit.** Every write in `NavigationProfileService`, `CustomItemService` and `NavigationDeclarationHandler::sync/remove` runs in `DB::transaction`. Every structural write calls `AuditLogger::log($action, $entity, $old, $new)` with the codes in the table below. Personal endpoints (favorites, recents, preferences) are **not** audited.

| Action | Entity | `old` / `new` fields |
|---|---|---|
| `navigation_profile.created` | `NavigationProfile` | `[]` / `name, code, base_profile_id` |
| `navigation_profile.updated` | `NavigationProfile` | `name, description, base_profile_id` |
| `navigation_profile.deleted` | `NavigationProfile` | `name, code` / `[]` |
| `navigation_profile.set_default` | `NavigationProfile` (or `null` when cleared) | `default_profile_id` |
| `navigation_profile.roles_assigned` | `NavigationProfile` | `roles` (codes, comma separated) |
| `navigation_item.overrides_saved` | `NavigationProfile` | `version` and counts `hidden`, `moved`, `reordered`, `renamed`, `reiconed` |
| `navigation_item.created` / `updated` / `deleted` | `MenuItem` | `label, icon, route, external_url, parent_id, permission` |

**X-05 Audit wording.** The CI step `node kit/tools/audit-actions.mjs --check` fails for any audit **entity** without an activity label. Add `navigation_profile` and `navigation_item` and the verbs `created`, `updated`, `deleted`, `set_default`, `roles_assigned`, `overrides_saved` to `kit/tools/activity-labels.py` in **all four languages**, then regenerate `plugins/core/web/react/src/i18n/activity.ts` with that script (read its header for the exact command) and commit both. Mirror the style of the existing `role` / `department` entries. Proposed text:

| | entity `navigation_profile` | entity `navigation_item` |
|---|---|---|
| en | navigation profile | navigation item |
| fr | profil de navigation | élément de navigation |
| sw | wasifu wa urambazaji | kipengee cha urambazaji |
| rw | *(proposed by the developer, **must be reviewed by a native speaker** before release — gate G-5)* | *(same)* |

**X-06 Translations.** Every user-visible string introduced by this work exists in `en`, `fr`, `rw` and `sw` in the correct slice (section 11). The repository's completeness tests (`translations.test.ts`, `required.test.ts` pattern) MUST pass without adding entries to `known-gaps.json`.

**X-07 Migrations.** Guarded, additive, reversible, portable (no raw MySQL-only SQL), explicit short index names. Test with `RefreshDatabase` on SQLite and run the manual MySQL gate (15.4). Existing data is never rewritten by a migration in this work.

**X-08 Code style.** PHP: `./vendor/bin/pint --test` clean (CI). TypeScript: `npm run typecheck` clean, no `any` outside generated files. `declare(strict_types=1)` is **not** added to existing files; new framework-contract classes may follow the style of their neighbours.

**X-09 Logging.** Do not log labels, URLs or user names. The only log line this work adds is `navigation.override_ignored` (6.2 step 4) with item code and profile id.

**X-10 Web package boundaries.** `kit/ui/src/navigation/**` and `plugins/core/web/react/**` may import only: relative paths inside the package, `@lasabro/kit`, `@lasabro/kit-react`, `@lasabro/ui` (for core-react only), and third-party libraries. They MUST NOT import the edition (`@/…`) or another plugin's package. `python3 kit/tools/check-web.py` MUST pass. The edition shell (`editions/enterprise/web/src`) may import anything.

---
## 9. Web shell specification

### 9.1 Pure logic: `@lasabro/kit` (`kit/web-core/src/navigation.ts`) (R-50)
No React, no DOM, no network. Exported from `kit/web-core/src/index.ts`. Covered by `navigation.test.ts` (vitest, `npm test --workspace kit/web-core`).

```ts
export interface NavNode {
  id: string; code: string; label_key: string | null; label: string | null;
  labels: Record<string, string> | null; icon: string | null;
  route: string | null; external_url: string | null; open_in_new_tab: boolean;
  description_key: string | null; is_custom: boolean; children: NavNode[];
}
export interface NavigationPayload {
  version: string;
  profile: { id: string; code: string; name: string | null; source: 'system' | 'default' | 'role' };
  items: NavNode[]; favorites: string[]; recents: string[];
  preferences: { panel_collapsed: boolean };
}
export type Translate = (key: string, opts?: { defaultValue?: string }) => string;
export interface NavLeaf { node: NavNode; trail: NavNode[] }          // trail = ancestors, then the node itself
export interface SearchHit { leaf: NavLeaf; score: number }
```

| Function | Contract |
|---|---|
| `isLink(n)` / `isGroup(n)` | link ⇔ `route !== null \|\| external_url !== null`; group otherwise. |
| `flattenLinks(items): NavLeaf[]` | Depth-first, document order, links only. |
| `findByCode(items, code): NavLeaf \| null` | |
| `activeTrail(items, pathname): NavNode[]` | Exact `route === pathname` wins. Otherwise the link whose `route` is the **longest** segment-prefix of `pathname` (`pathname === r \|\| pathname.startsWith(r + '/')`); equal length → first in document order. External links never match. No match → `[]`. Query string and hash are ignored by the caller. |
| `nodeLabel(n, lang, t): string` | (1) `n.labels?.[lang]` if present; (2) else if `n.label_key`: `t(n.label_key, { defaultValue: n.label ?? n.code })`; (3) else `n.label ?? n.code`. (R-51) |
| `normalizeText(s): string` | `s.normalize('NFD')`, remove `\p{M}`, lower-case, collapse whitespace, trim. |
| `searchLinks(leaves, query, ctx): SearchHit[]` | See 9.6. |
| `quickAccess(leaves, favorites, recents): { favorites: NavLeaf[]; recents: NavLeaf[] }` | Preserves the order of `favorites` (as given) and `recents` (newest first); skips codes not among `leaves`; `recents` excludes codes already in `favorites`; at most 8 recents. |

### 9.2 Data layer: `@lasabro/ui` (`kit/ui/src/navigation/`) (R-52 … R-54)

Files (exact):

```
kit/ui/src/navigation/
  api.ts                 // fetch + mutation functions (use `api` from ../api/client)
  NavigationProvider.tsx // context + hooks below
  NavRail.tsx  NavPanel.tsx  NavDrawer.tsx
  CommandPalette.tsx  NavBreadcrumbs.tsx  QuickAccess.tsx
  index.ts               // public exports
  *.test.tsx
```

**R-52 Query.** `useNavigationQuery()` uses TanStack Query with `queryKey: ['navigation', organizationId, userId]`, `queryFn: GET /navigation` (returns `data.data`), `staleTime: 60_000`. No conditional-request code is written (6.6). `organizationId` and `userId` come from `useAuth().me`. The query is enabled only when `me` exists.

**R-53 Provider.** `NavigationProvider` exposes `useNavigation()` returning:
`{ status, payload, tree, leaves, trail, label(node), favorites: Set<string>, recents: string[], panelCollapsed, setPanelCollapsed(b), toggleFavorite(code), moveFavorite(code, delta), recordVisit(code), clearRecents(), refetch() }` where `trail = activeTrail(tree, useLocation().pathname)` and `label(node)` calls `nodeLabel(node, i18n.language, t)`.

**R-54 Mutations.** Optimistic for favorites and preferences: update the cached payload first, call the endpoint, on failure restore the previous payload and show a Mantine notification with `t('nav.error.save')`. `recordVisit` is fire-and-forget, debounced 1000 ms, skipped when the code equals `recents[0]`, never called for external links, and never called while the route's item is not a link in the tree.
Cache invalidation: invalidate **both** `['navigation']` and `['menu']` (a) after any successful Studio write, (b) after the Plugin Manager activates or deactivates a plugin (add the call in `plugins/plugin-manager/web/react`, using the `QueryClient` from TanStack Query), (c) on organization switch. Sign-out clears the query cache as it does today.
Browser storage: the value of `panel_collapsed` is mirrored in `localStorage` under `lasabro.nav.panel_collapsed.<organizationId>.<userId>`, every access wrapped in `try/catch`, used **only** to render the first frame before the payload arrives; the server value wins afterwards.

### 9.3 The `rail` layout (R-55)

**Files.**
- `editions/enterprise/web/src/layouts/RailLayout.tsx` (new)
- `editions/enterprise/web/src/components/ShellHeader.tsx` (new): the header currently inline in `AppLayout.tsx`, extracted **without behaviour change** with props `{ burger?: ReactNode; onOpenSearch?: () => void }`. `AppLayout.tsx` is edited to use it and must behave and render exactly as before (T-31).
- `editions/enterprise/web/src/layouts/index.ts`: register `rail: RailLayout`. The default layout id and fallback stay `sidebar`.
- `kit/tools/build-starter.mjs`: add the two new files to the `SHELL` array; run `node kit/tools/build-starter.mjs` and commit the regenerated `kit/starter` output (CI: `--check`).

**Geometry** (CSS variables set by the layout, from theme tokens, no new tokens):
- `--lasabro-rail-width: 72px` (constant).
- `--lasabro-panel-width: clamp(240px, theme.tokens.navbarWidth px, 320px)`.
- Header height: `theme.tokens.headerHeight` (unchanged).
- Mantine `AppShell` config: `navbar={{ width: 72 + (panelDocked ? panelWidth : 0), breakpoint: 'md', collapsed: { mobile: true } }}`. At and above Mantine's `md` breakpoint the rail (and, when docked, the panel) are shown. Below it the navbar is always collapsed and the burger opens `NavDrawer`.
- `panelDocked = !panelCollapsed`.

**Structure.**
```
<a class="skip" href="#main">   (visible on focus only; text t('nav.skip'))
AppShell
  Header  → <ShellHeader burger={<Burger hiddenFrom="md" …/>} onOpenSearch={palette.open} />
  Navbar  → [ Slot sidebar.top ] NavRail | NavPanel (when docked) [ Slot sidebar.bottom inside the panel column ]
  Main id="main" tabIndex={-1}
      OfflineBanner
      NavBreadcrumbs
      Slot page.header
      RouteBoundary → Outlet
      Slot page.footer
      Slot shell.floating
NavDrawer (below md)   CommandPalette (all sizes)
```
`sidebar.top` is rendered here for the first time (it is declared in `@lasabro/kit` but unused by `AppLayout`).

### 9.4 Rail (R-56)
`NavRail` renders `<nav aria-label={t('nav.primary')}>` containing a `<ul>`.
1. **First item:** the *Quick access* pseudo-module (`code: '__quick'`, icon `IconStar`, label `t('nav.quick')`).
2. Then every level-1 node of `tree` in the order received.
3. **Item box:** 72 × 64 px, icon 22 px (stroke 1.7) above a 11 px / line-height 1.2 label, centred, at most two lines, ellipsis; Mantine `Tooltip` (position `right`, `openDelay` 500) with the full label.
4. **Element type:** a level-1 *link* is an anchor (React Router `Link` for `route`; `<a target rel>` for `external_url` with a 12 px `IconExternalLink` badge at the top-right of the icon). A level-1 *group* and the Quick access item are `<button type="button">` with `aria-expanded` and `aria-controls="nav-panel"`.
5. **States.** *Active module* = `trail[0]` (or Quick access when `trail` is empty); it has `aria-current="true"` and the Mantine `light` background. *Previewed module*: clicking a group button sets component state `previewCode`, which the panel shows without navigating; `previewCode` is cleared whenever `pathname` changes. The panel shows `previewCode ?? activeModuleCode`.
6. **Keyboard** (roving tabindex, one tab stop): `ArrowDown`/`ArrowUp` move focus to the next/previous item (wrapping is **not** done), `Home`/`End` first/last, `Enter`/`Space` activate (a group button selects the module and moves focus to the first focusable element of the panel), `Escape` returns focus to the rail item when the panel was opened as an overlay (9.5).
7. **Bottom of the rail:** when the panel is collapsed, an expand button (`IconLayoutSidebarLeftExpand`, `aria-label={t('nav.expand_panel')}`).
8. The rail scrolls on its own (`overflow-y: auto`, thin scrollbar) only when its content is taller than the viewport.

### 9.5 Panel (R-57)
`NavPanel` renders `<nav id="nav-panel" aria-label={moduleLabel}>` of width `--lasabro-panel-width`.
- **Header row** (48 px): module icon (20 px) + module label (weight 600) + collapse button (`IconLayoutSidebarLeftCollapse`, `aria-label={t('nav.collapse_panel')}`) which calls `setPanelCollapsed(true)`.
- **Body** (own `ScrollArea`):
  - Selected module is a **group** → for each level-2 node: a *link* → one row; a *group* → a section: heading (12 px, uppercase, weight 600, dimmed, `role="presentation"` text inside a `div role="group" aria-labelledby`) followed by its level-3 links. **No accordions, no collapsing.**
  - Selected module is a **link** or Quick access → the Quick access content (`QuickAccess.tsx`): section *Favorites* (`t('nav.favorites')`) with each favorite as a row plus *move up / move down* icon buttons (`aria-label`s `nav.move_up`, `nav.move_down`) and the pin toggle; section *Recent pages* (`t('nav.recent')`) with up to 8 rows and a "Clear" text button (`t('nav.clear_recent')`); empty states `nav.favorites_empty`, `nav.recent_empty`; a hint line `t('nav.search_hint')`.
- **Row:** 36 px high, icon 17 px, label (one line, ellipsis, Tooltip with full label), active row uses Mantine `light` and `aria-current="page"`. External link rows show a trailing 14 px `IconExternalLink` and have `title={t('nav.external')}`. **Pin toggle:** an `ActionIcon` (`IconStar` / `IconStarFilled`, `aria-pressed`, `aria-label` `t('nav.pin', { label })` / `t('nav.unpin', { label })`) shown on row hover or `:focus-within`, and always shown when pinned; disabled with tooltip `t('nav.favorites_full', { max: 12 })` when 12 are pinned and the row is not.
- **Collapsed mode** (`panelCollapsed = true`, desktop): the panel is not docked. Selecting a rail group button opens the panel as an **overlay** (Mantine `Popover`-style absolutely positioned layer anchored to the right edge of the rail, same width and content, with a transparent click-outside closer). Overlay closes on: link activation, `Escape`, click outside, route change.
- **Slot:** `sidebar.bottom` is rendered at the bottom of the docked panel (not in overlay).

### 9.6 Command palette (R-58)
`CommandPalette` is a Mantine `Modal` (`size={560}`, `withCloseButton={false}`, `yOffset="12vh"`, `trapFocus`, `returnFocus`), mounted once in the layout. Opening: `mod+K` anywhere (including inside inputs; ignored in `contenteditable` rich-text editors) and the header search button; the shortcut hint shown on the button is `⌘K` on macOS/iOS and `Ctrl K` elsewhere.

- Input: `role="combobox"`, `aria-expanded`, `aria-controls`, `aria-activedescendant`, placeholder `t('nav.search_placeholder')`. List: `role="listbox"`, options `role="option"` with stable ids, `aria-selected` on the active one. A visually hidden `aria-live="polite"` region announces `t('nav.palette_count', { count })`.
- **Empty query:** groups *Favorites* then *Recent pages* (from `quickAccess`); if both are empty show `t('nav.search_hint')`.
- **Non-empty query:** `searchLinks`:
  1. `tokens = normalizeText(query).split(' ')` (empty tokens removed).
  2. For each leaf, let `L = normalizeText(label(node))`, `W` = the words of `L`, `P = normalizeText(ancestor labels joined by ' ')`, `C = normalizeText(node.code)`.
  3. Every token must match somewhere, else the leaf is excluded. A token's score is the **first** that applies: `100` if `L` starts with it; `80` if any word in `W` starts with it; `50` if `L` contains it; `30` if `P` contains it; `20` if `C` contains it. The leaf's score is the sum over tokens.
  4. Sort by score descending; ties: favorites first, then recents (newest first), then `label.localeCompare(other, i18n.language)`, then `code`.
  5. Return at most **20** results.
- **Result row:** icon (17 px), label, dimmed trail `Module › Section` (ancestors only, joined with ` › `), a filled star if pinned, `IconExternalLink` if external.
- **Keys:** `ArrowDown`/`ArrowUp` move (wrapping **is** done in the palette), `Home`/`End`, `Enter` opens (internal: `navigate(route)` and `recordVisit`; external: `window.open(url, '_blank', 'noopener,noreferrer')`) and closes; `Ctrl/Cmd+Enter` opens the target in a new tab (`window.open(location.origin + route, '_blank', 'noopener')`); `Escape` closes; footer hint `t('nav.palette_keys')`.
- The palette searches only links that are in the user's resolved tree; therefore it can never reveal an item the user may not see.

### 9.7 Breadcrumbs (R-59)
`NavBreadcrumbs` renders nothing when `trail.length < 2`. Otherwise `<nav aria-label={t('nav.breadcrumb')}><ol>` with each `nodeLabel`, separated by `›`; the last entry has `aria-current="page"`; entries are plain text (groups have no route). Rendered at the top of `<main>`, above `page.header`.

### 9.8 Mobile drawer (R-60)
Below `md`: the burger sets `drawerOpened`. `NavDrawer` is a Mantine `Drawer` (`position="left"`, `size="min(86vw, 320px)"`, `trapFocus`, `returnFocus`). View 1 lists Quick access and every module as full-width 52 px rows (icon + label); a group row has a trailing `IconChevronRight`. Tapping a group switches to **view 2**: a back button (`aria-label={t('nav.back')}`) and the module's sections/links exactly as in the panel (without the pin toggle's hover rules: the pin button is always visible). Tapping a link navigates and closes the drawer. The drawer also closes on route change. The header search button is visible on mobile as an icon only.

### 9.9 Accessibility and motion (R-61)
- Landmarks: one `<nav>` for the rail, one for the panel (distinct `aria-label`s), one `<main id="main" tabIndex={-1}>`, one breadcrumb `<nav>`; the skip link is the first focusable element.
- Every interactive element has an accessible name; icons alone never carry meaning; `aria-current` as specified; focus rings are Mantine's default and MUST NOT be removed.
- Minimum target size 24 × 24 CSS px (WCAG 2.2 AA 2.5.8) — rail items and rows exceed it.
- No animations are added. If any transition is ever added it is wrapped in `@media (prefers-reduced-motion: no-preference)`.
- Colours come from Mantine theme variables so both colour schemes and the `cops-classic` and `lasabro` presets stay legible; do not hard-code colours.
- Print: the existing `@media print` rule that hides `nav`, `aside` and the Mantine navbar already covers the new shell; verify (T-36).
- Styling uses Mantine style props / theme variables. A global CSS rule is allowed only if unavoidable and then goes into `editions/enterprise/web/src/styles.css` under the comment `/* navigation */` (a SHELL file, so it propagates to the starter).

### 9.10 Icons (R-62)
`kit/ui/src/lib/icons.ts` gains `export const ICON_NAMES: string[]` (sorted, every key of the registry) and registers these additional icons: `IconStar`, `IconStarFilled`, `IconSearch`, `IconExternalLink`, `IconLayoutSidebar`, `IconLayoutSidebarLeftCollapse`, `IconLayoutSidebarLeftExpand`, `IconChevronLeft`, `IconChevronRight`, `IconBookmark`, `IconFolder`, `IconFile`, `IconLink`, `IconWorld`, `IconBuilding`, `IconChartBar`, `IconChartPie`, `IconCalendar`, `IconMail`, `IconPhone`, `IconMessage`, `IconHelp`, `IconInfoCircle`, `IconTool`, `IconLock`, `IconDatabase`, `IconCloud`, `IconDownload`, `IconUpload`, `IconPrinter`, `IconReport`, `IconClipboard`, `IconBriefcase`, `IconHome`, `IconTruck`, `IconCreditCard`, `IconReceipt`, `IconTag`, `IconBell`, `IconBulb`, `IconFlag`, `IconHeart`. If a name does not exist in the installed `@tabler/icons-react`, `tsc` fails: substitute the closest icon and record it under Assumptions. `icons.test.ts` is extended so that **every** icon name used in the shipped menu (from the baseline fixture, T-03) and every name above resolves to a real icon and not the fallback circle.

---

## 10. Navigation Studio specification

Location: `plugins/core/web/react/src/pages/NavigationStudioPage.tsx` (lazy, registered with the `page()` helper like the other pages) and helpers in `plugins/core/web/react/src/navigation-studio/`. Route `/admin/navigation`, permission `navigation.view`. A user with `navigation.view` but without `navigation.manage` sees everything read-only with an info banner (`navstudio.readonly`).

### 10.1 Page layout (R-70)
- **Toolbar:** profile `Select` (first option "System navigation", read-only; then the organization's profiles, the default one marked with a badge), buttons *New profile*, *Duplicate*, *Edit details*, *Delete*, **Save**, *Discard*, *Preview*, a badge *Unsaved changes* when dirty, and the profile `version`.
- **Tabs:** *Structure* (default) and *Roles & default*.
- **Structure tab:** two panes — left the **tree editor**, right the **details** of the selected node. Below `md` the panes stack and details open in a Drawer.
- **Preview** opens a right Drawer (R-76).

### 10.2 Tree editor (R-71)
- Data: `GET /navigation/profiles/{profile}/tree`. The tree shows **all** items, including hidden and permission-protected ones, labelled with `nodeLabel` in the admin's language.
- Row content (left to right): drag handle, expand chevron (groups), icon, label, badges (*Custom*, *Hidden*, *Moved*, *Renamed*, *Plugin: <plugin id>*), visibility toggle (`IconEye`/`IconEyeOff`), row menu (*Move up*, *Move down*, *Indent*, *Outdent*, *Rename…*, *Change icon…*, *Reset to default*, *Delete* — custom only).
- ARIA: container `role="tree"`; rows `role="treeitem"` with `aria-level`, `aria-expanded` (groups), `aria-selected`.
- **Keyboard:** `↑`/`↓` previous/next visible row; `→` expand, or move to first child; `←` collapse, or move to parent; `Home`/`End`; `Alt+↑`/`Alt+↓` move among siblings; `Alt+→` **indent** (become the last child of the previous sibling, only if that sibling is a group at level ≤ 2); `Alt+←` **outdent** (become the next sibling of the parent); `Enter` moves focus to the details form.
- **Drag and drop** with `@dnd-kit/core` and `@dnd-kit/sortable` (pin exact versions in N-09 after `npm audit`; add them to `plugins/core/web/react/package.json` only). Drops are validated by the same pure functions as the keyboard actions; an invalid drop is rejected silently with the row snapping back, and an `aria-live` message `navstudio.invalid_move`.
- **Pure helpers** in `navigation-studio/treeOps.ts` with `treeOps.test.ts`:
  - `canPlace(tree, nodeId, newParentId): boolean` — enforces D-05 (parent is a group; resulting depth ≤ 3; no cycle; a node that has children cannot go to level 3; a link cannot receive children).
  - `moveNode(tree, nodeId, newParentId, index): Tree` — after every move, the `sort_order` of **every sibling in the affected parent(s)** is rewritten to `(position + 1) * 10`.
  - `indent`, `outdent`, `moveUp`, `moveDown` — thin wrappers over `moveNode`.
  - `toOverrides(inheritedTree, editedTree): OverrideRow[]` — emits one row per item whose effective `hidden`, `parent_id`, `sort_order`, `icon` or `labels` differ from the **inherited** value; fields equal to inherited are omitted; this is exactly the body of `PUT …/items`.
  - `resetNode(tree, nodeId)` — restores inherited values for that node only.

### 10.3 Details form (R-72)
Read-only block: code, owning plugin, required permission (code), route or URL. Editable (when the user can manage and the profile is not `system`):
- **Label**: one text input per language `en`, `fr`, `rw`, `sw` (max 80). Empty = use the default translation. For a custom item an additional required *Default label*.
- **Icon**: a searchable grid of `ICON_NAMES`; the current icon highlighted.
- **Visible** switch.
- **Parent** `Select` listing only groups for which `canPlace` is true.
- For **custom** items only: route / external URL, *Open in a new tab* (external only), *Permission* (select from the permissions the Roles screen already lists — inspect `RolesPage.tsx` for the data source), and *Delete*.

### 10.4 Custom items (R-73)
Toolbar menu *Add* → *Group*, *Page link*, *External link* open a modal with the fields of R-39. Creation calls `POST /navigation/custom-items` immediately (it is a separate resource, not part of the profile's unsaved state), then reloads the tree. Client-side hints: for a *Page link*, warn (not block) when the route is not among the application's registered routes (`useKit().resolved.routes`); for an *External link*, show the host and a confirmation checkbox *I trust this destination*. The server rules of `Safe` remain the authority.

### 10.5 Save, conflicts, dirty state (R-74)
- *Save* collects `toOverrides(...)` and calls `PUT /navigation/profiles/{id}/items` with the loaded `version`. Success → toast, reload the tree, invalidate `['navigation']` and `['menu']`.
- `409 navigation.version_conflict` → modal *This profile was changed by someone else* with **Reload (discard my changes)** and **Keep editing**. There is no automatic merge.
- Dirty state: a `beforeunload` handler is registered while dirty; switching profile or *Discard* while dirty asks for confirmation. (The application uses a non-data router, so route-change blockers are not available; this is a documented limitation.)
- *Save* is disabled when nothing differs from the loaded state.

### 10.6 Roles and default tab (R-75)
A multi-select of the organization's roles for the selected profile; a table of **every** role with the profile it currently uses (or *Default / System*); a `Select` for the organization default profile (including *System navigation*); an explanatory text of D-07. Saving calls `PUT …/roles` and `PUT /navigation/default-profile`.

### 10.7 Preview (R-76)
Drawer with a `Select` of roles (from the same roles endpoint) and the resolved tree for `GET …/preview?role_id=` rendered as an indented read-only list with badges for external and custom items. The *Preview* button is disabled while the editor is dirty (`navstudio.preview_requires_save`). A line states that preview reflects **saved** data and that hiding an item does not change what a role is allowed to do.

### 10.8 Studio translation keys (R-77)
All in `plugins/core/web/react/src/i18n/core.ts`, four languages each. English source (keys are normative; fr/rw/sw are written by the developer and reviewed, gate G-5):

`navstudio.title` Navigation Studio · `navstudio.subtitle` Organize what each role sees in the menu · `navstudio.system` System navigation · `navstudio.system_readonly` The system navigation is read-only. Duplicate it to customize. · `navstudio.readonly` You can view but not change navigation. · `navstudio.profile` Profile · `navstudio.new_profile` New profile · `navstudio.duplicate` Duplicate · `navstudio.edit_details` Edit details · `navstudio.delete_profile` Delete profile · `navstudio.delete_confirm` Delete this profile? Roles using it will fall back to the default. · `navstudio.default_badge` Default · `navstudio.unsaved` Unsaved changes · `navstudio.save` Save · `navstudio.discard` Discard · `navstudio.preview` Preview · `navstudio.preview_requires_save` Save your changes to preview. · `navstudio.preview_note` Preview shows saved settings. Hiding a page does not remove anyone’s access to it. · `navstudio.tab_structure` Structure · `navstudio.tab_roles` Roles & default · `navstudio.add` Add · `navstudio.add_group` Group · `navstudio.add_page` Page link · `navstudio.add_external` External link · `navstudio.badge_custom` Custom · `navstudio.badge_hidden` Hidden · `navstudio.badge_moved` Moved · `navstudio.badge_renamed` Renamed · `navstudio.move_up` Move up · `navstudio.move_down` Move down · `navstudio.indent` Indent · `navstudio.outdent` Outdent · `navstudio.rename` Rename… · `navstudio.change_icon` Change icon… · `navstudio.reset` Reset to default · `navstudio.delete_item` Delete · `navstudio.invalid_move` This item cannot be placed there. · `navstudio.label` Label · `navstudio.default_label` Default label · `navstudio.icon` Icon · `navstudio.visible` Visible · `navstudio.parent` Parent · `navstudio.route` Page address · `navstudio.external_url` Web address (https) · `navstudio.new_tab` Open in a new tab · `navstudio.permission` Required permission · `navstudio.trust_destination` I trust this destination · `navstudio.route_unknown` This page address is not a known screen of this application. · `navstudio.conflict_title` This profile was changed by someone else · `navstudio.conflict_reload` Reload (discard my changes) · `navstudio.conflict_keep` Keep editing · `navstudio.saved` Navigation saved · `navstudio.roles_for_profile` Roles using this profile · `navstudio.default_profile` Organization default profile · `navstudio.rule_note` A user gets the profile of their highest-level role that has one; otherwise the default profile; otherwise the system navigation. · `navstudio.preview_as` Preview as role · `navstudio.limit_profiles` You can have up to 20 profiles. · `navstudio.limit_custom` You can add up to 200 custom items.

---

## 11. Translations and documentation

### 11.1 Where strings live (R-80)
| Strings | File | Notes |
|---|---|---|
| `nav.*` (shell: rail, panel, palette, drawer, breadcrumbs) | `editions/enterprise/web/src/i18n/features/app.ts` | SHELL file; regenerate the starter. |
| `navstudio.*` | `plugins/core/web/react/src/i18n/core.ts` | |
| `menu.admin.navigation` (menu label of Studio) | `editions/enterprise/web/src/i18n/features/app.ts` next to the other `menu.admin.*` keys | |
| Audit wording | `kit/tools/activity-labels.py` → `plugins/core/web/react/src/i18n/activity.ts` | X-05 |

Bundle files keep their format: one `const en: D = {…}; const fr: D = {…}; const rw: D = {…}; const sw: D = {…}; export default { en, fr, rw, sw };` per file (the Vite slice plugin and `slice.test.ts` depend on it).

### 11.2 Shell keys (R-81)
English source (normative keys): `nav.skip` Skip to main content · `nav.primary` Main navigation · `nav.quick` Quick access · `nav.favorites` Favorites · `nav.recent` Recent pages · `nav.favorites_empty` Pin pages with the star to find them quickly. · `nav.recent_empty` Pages you open will appear here. · `nav.clear_recent` Clear · `nav.pin` Pin {{label}} · `nav.unpin` Unpin {{label}} · `nav.favorites_full` You can pin up to {{max}} pages. · `nav.move_up` Move up · `nav.move_down` Move down · `nav.collapse_panel` Hide menu panel · `nav.expand_panel` Show menu panel · `nav.back` Back to all modules · `nav.breadcrumb` Breadcrumb · `nav.external` Opens in a new tab · `nav.search` Search pages · `nav.search_placeholder` Search pages and settings… · `nav.search_hint` Press Ctrl K to search every page. · `nav.palette_count` {{count}} results · `nav.palette_none` No page matches “{{query}}”. · `nav.palette_keys` Enter to open · Ctrl Enter for a new tab · Esc to close · `nav.error.save` Could not save your navigation settings. · `menu.admin.navigation` Navigation.

### 11.3 Documentation deliverables (R-82)
- `CHANGELOG.md`: a `[1.1.0]` entry (Added / Changed), including the three intentional differences of the legacy adapter (6.5), the new permissions, and the upgrade step `lasabro:plugin:activate`.
- `docs/NAVIGATION.md` (new): administrator guide (profiles, roles, custom links, preview), user guide (rail, panel, palette, favorites), and a developer section (the `navigation.php` contract, the API, the layout registry).
- `docs/PLUGIN-DEVELOPMENT.md`, `docs/ARCHITECTURE.md`, `docs/WEB-KIT.md` (layout registry, `rail`, `sidebar.top` now rendered), `docs/AUTHORIZATION.md` (new permissions, X-02).
- `plugins/core/README.md` and `plugins/core/CHANGELOG.md` entries.
- `baseline/README.md`: note the new fingerprint reference file produced by N-00.

---

## 12. Repository wiring checklist

Everything a bundle must touch, so nothing is forgotten (each item names its bundle):

| Item | Where | Bundle |
|---|---|---|
| Migrations 000001–000004 | `plugins/core/database/migrations/` | N-01, N-09 |
| Models | `plugins/core/src/Models/` | N-01 |
| `Limits`, `Safe` | `plugins/core/src/Support/Navigation/` | N-01 |
| Permissions | `plugins/core/resources/permissions.php` | N-01 |
| Resolver and services | `plugins/core/src/Services/Navigation/` | N-02, N-04, N-05 |
| Handler registration | `plugins/core/src/CoreServiceProvider.php` (`afterResolving(DeclarationRegistry::class …)`) | N-03 |
| `DeclarationShape::navigation` | `plugins/core/src/Support/Lasabro/DeclarationShape.php` | N-03 |
| Routes | `plugins/core/routes/api.php` | N-02, N-04, N-05 |
| Controllers | `plugins/core/src/Http/Controllers/` | N-02, N-04, N-05 |
| Audit labels | `kit/tools/activity-labels.py` + generated `activity.ts` | N-04 |
| Web pure logic | `kit/web-core/src/navigation.ts`, `index.ts` | N-06 |
| Web components and data layer | `kit/ui/src/navigation/`, `kit/ui/src/lib/icons.ts`, `kit/ui/package.json` (peer `@mantine/hooks`) | N-06, N-07, N-08 |
| Layout | `editions/enterprise/web/src/layouts/`, `components/ShellHeader.tsx` | N-07 |
| Starter regeneration | `kit/tools/build-starter.mjs` (`SHELL`), output in `kit/starter/` | N-07 and every bundle that touches a SHELL file |
| Shell strings | `editions/enterprise/web/src/i18n/features/app.ts` | N-07, N-08 |
| Studio | `plugins/core/web/react/src/pages/`, `…/navigation-studio/`, `…/i18n/core.ts`, `…/index.ts` (route) | N-09 |
| Route snapshot | `editions/enterprise/web/src/plugins/enterprise.routes.snapshot.json` (update with the repo's own routes test procedure) | N-09 |
| Plugin Manager invalidation | `plugins/plugin-manager/web/react/` | N-08 |
| Per-plugin declaration migration | `plugins/<name>/resources/navigation.php`, `composer.json` (`declares`), seeder cleanup | N-10 … N-14 |
| Default flip | `kit/web-core/src/theme.ts` (both presets `layout: 'rail'`), contracts unchanged | N-15 |

---

## 13. Non-functional requirements (R-85)

| Area | Requirement |
|---|---|
| Query budget | `GET /navigation`: ≤ 10 queries when the tree cache is cold, ≤ 4 when warm (asserted with `DB::enableQueryLog()`, T-12). |
| Latency | Warm `GET /navigation` p95 ≤ 60 ms on the seeded dataset (81 declared items) in a local run; not a CI gate, recorded in the N-02 Bundle Report. |
| Web budget | First-load JavaScript growth caused by the shell ≤ 20 KB gzip; `npm run build:check --workspace editions/enterprise/web` MUST pass **without** raising the budget in `scripts/check-bundle-size.mjs`. Studio and `@dnd-kit` live in a lazy chunk. |
| Search cost | `searchLinks` over 500 leaves ≤ 5 ms (measured in a unit test with a generous 50 ms assertion). |
| Accessibility | WCAG 2.2 AA for every new screen; keyboard-only operation of rail, panel, palette, drawer, and Studio tree. |
| Browsers | Whatever Vite 7's default build target supports; no polyfills added. |
| Data | No JSON/ENUM columns; no destructive migration; reversible. |
| Compatibility | D-15 holds; the `sidebar` layout and `/menu` pass the 1.0.0 regression tests unchanged. |

---
## 14. Delivery plan: bundles

### 14.1 Rules for every bundle
1. **One bundle = one branch = one pull request.** Branch `feat/nav-n<nn>-<slug>` (e.g. `feat/nav-n02-resolver`); commit subjects start with `Navigation:` in the repository's short imperative style (`Navigation: add resolver and /navigation endpoint`).
2. **Size.** At most 25 changed files and about 1,200 added lines, **not counting** tests, translation dictionaries, lock files and generated files (`kit/starter/**`, `activity.ts`, `plugins.generated.ts`). Over the limit → split into `N-nn-a`, `N-nn-b`; both keep the same dependencies.
3. **`main` stays green and deployable after every bundle.** New capability is inert until used (nothing changes for a user until N-07 + the `appearance.layout` setting, and nothing changes by default until N-15).
4. **Never mix bundles.** A bundle contains only what its section lists. A needed change that belongs to another bundle is recorded as a *Suggestion*, not made.
5. **Generated files are regenerated, never hand-edited:** `kit/starter/**` (`node kit/tools/build-starter.mjs`), `plugins/core/web/react/src/i18n/activity.ts` (`kit/tools/activity-labels.py`), `editions/enterprise/web/src/plugins.generated.ts` (`npm run plugins:sync --prefix editions/enterprise/web`, which runs `lasabro-web-sync`), `package-lock.json` (`npm install`).
6. **Definition of done** for any bundle: all commands in 14.5 that apply are green *and their output is quoted in the Bundle Report*; every listed test exists and passes; no `TODO` without an issue reference; docs of that bundle updated.

### 14.2 Order and parallel tracks

```
N-00 ─► N-01 ─► N-02 ─┬─► N-03 ─────────────────────────────┐
                      ├─► N-04 ─┐                            ├─► N-10 … N-14 (independent batches)
                      └─► N-05  │                            │
N-00 ─► N-06 ─► N-07 ─► N-08 ───┴─► N-09 (needs N-04, N-08) ─┴─► N-15
```
Backend (N-01…N-05) and web (N-06…N-08) can run in parallel after N-00, because the payloads are fixed by sections 6–7 and the web track starts from the fixture created in N-00. N-09 needs N-04 and N-08. N-10…N-14 need N-03 and may run in parallel with each other. N-15 needs everything else.

### 14.3 Bundle Report (mandatory section of every pull request description)
```
Bundle: N-nn <title>
Spec version: 2.0   Base commit: <sha>
Files: created / modified (list)
Commands run (exact command, exit code, last 5 lines of output)
Tests added (T-ids) and where
Assumptions (spec silent → what I chose, which neighbouring file I copied)
Spec Deviations (rule id, finding, proposal)   — or "none"
Suggestions (out of scope ideas)               — or "none"
Manual checks performed (e.g. keyboard walkthrough)  — or "n/a"
```
A report that claims a command passed without quoting its output is treated as not done.

### 14.4 The bundles

#### N-00 Baseline and guardrails *(no behaviour change)*
- **Goal:** freeze what 1.0.0 does so every later bundle can prove it did not regress it; give the web track its fixture.
- **Create**
  - `baseline/after-v1.0.0.json` — produced with the repo's fingerprint command (`LasabroFingerprint`, see `baseline/README.md`); never edited by hand.
  - `plugins/core/tests/fixtures/menu-legacy.v1.0.0.json` — the legacy `/menu` structure on a freshly seeded database with every plugin booted (`LASABRO_BOOT_ALL=true`): for each parent code (or `null`), the **set** of child codes, plus the ordered child list only for parents whose children have pairwise distinct `sort_order`.
  - `plugins/core/tests/Feature/MenuLegacyParityTest.php` — **T-02**.
  - `plugins/core/tests/Unit/MenuShapeInvariantsTest.php` — **T-01**: unique codes; no routed row has children; no group is a leaf; depth ≤ 3; every parent exists; every `label_key` equals `menu.<code>`.
  - `kit/ui/src/lib/menu-icons.fixture.json` (distinct icon names of the baseline menu) and its use in `icons.test.ts` — **T-03** (fails today for any name the registry lacks: add the missing names to the registry in this bundle if any).
  - `kit/web-core/src/__fixtures__/navigation.sample.json` — the baseline menu converted to the payload of 7.2 (nodes as 6.3, `profile.source = "system"`).
- **Done when:** T-01…T-03 pass on unmodified application code; no production file other than the icon registry changed.

#### N-01 Core schema and foundations
- **Create:** migrations `…000001`, `…000002`, `…000003` (4.2, 4.3, 4.5); `Limits.php`, `Safe.php`; the seven models (4.3); update `MenuItem` (casts, `labels()`); permissions (4.5).
- **Tests:** **T-04** migrations up/down/up on SQLite and column/table assertions; **T-05** `Safe` table-driven (≥ 12 accepted and ≥ 12 refused samples per function, including `//evil.com`, `/api/x`, `/../x`, `http://a.b`, `https://u:p@a.b`, `javascript:alert(1)`, `data:text/html,…`, `https://a.b/\t`, 81-character label, label with `\u0000`); **T-06** tenant scoping of org-owned models; **T-07** permissions declared and granted (admin only); **T-08** grant migration idempotent and a no-op without organizations.
- **Done when:** `php artisan test` (edition) green; `pint --test` clean; migrations reversible.

#### N-02 Resolver and runtime read API
- **Create:** `NavigationCatalog`, `NavigationProfileSelector`, `NavigationResolver`, `NavigationCache` (6.1–6.4); `NavigationController@show`; route `GET /navigation`; rewrite `MenuController@index` as the adapter (6.5).
- **Tests:** **T-09** layering/hidden/reparent/sort/icon/label-merge; **T-10** structural guard + log; **T-11** selection (D-07 incl. level tie, role without profile, dangling default); **T-12** query budget (cold ≤ 10, warm ≤ 4), epoch invalidation, permission-set fingerprint; **T-13** `version` is identical for identical state and changes when a visible item, its order, label or icon changes, and the response still carries `Cache-Control: no-store, private`; **T-14** visibility and **X-02** (hidden-but-allowed still reachable through the API; denied-but-known refused). T-02 must still pass.
- **Done when:** `GET /navigation` returns the sample shape for the seeded admin and for `staff`; `/menu` parity passes.

#### N-03 Declaration contract
- **Create:** `DeclarationShape::navigation`, `NavigationDeclarationHandler`, registration in `CoreServiceProvider`; docs (`PLUGIN-DEVELOPMENT.md`, `ARCHITECTURE.md`); contract schema update if needed.
- **Tests:** **T-15** shape accept/refuse (named keys, 5 elements, bad icon, route `//x`, unknown permission, duplicate code, link with children, depth 4); **T-16** sync idempotent, adoption of a legacy row (`plugin_id` set, other columns rewritten), ownership conflict (other plugin, custom row), fail-closed on unknown permission; **T-17** `setActive` and `remove` (custom child re-parented to module level, overrides cascade); **T-18** fresh install + `lasabro:plugin:activate` produce an empty fingerprint diff on the `menu` section; `node kit/tools/check-contracts.mjs` green.
- **Read first:** `kit/framework/src/Plugin/PluginManager.php` — record in the Bundle Report in which order declarations are synced relative to seeders during a fresh install (needed by N-10 … N-14).

#### N-04 Administration API and audit
- **Create:** `NavigationProfileService`, `CustomItemService`; `NavigationProfileController`, `CustomNavigationItemController`; routes (7.1); audit codes and activity labels (X-04, X-05).
- **Tests:** **T-19** profiles (limit 20, base rule, delete-in-use 409, slug collisions); **T-20** tree endpoint flags; **T-21** bulk save (replace, no-op drop, all structural errors with `navigation.invalid_structure`, 409 conflict leaves data untouched, atomicity on mid-save failure); **T-22** role assignment move semantics; **T-23** default profile; **T-24** custom items (every `Safe` rejection through HTTP, limit 200, delete with children 409, kind immutable); **T-25** preview uses the role's permissions only; **T-26** two-organization isolation on every endpoint (404, never data); **T-27** matrix none/view/manage; **T-28** one audit record per action with the specified fields, and `node kit/tools/audit-actions.mjs --check` green.

#### N-05 Personal API
- **Create:** `PersonalNavigationService`, `MeNavigationController`, routes (7.5).
- **Tests:** **T-29** favorites replace/order/limit 12/duplicate/invisible code 422; recents upsert, cap 20 trimmed oldest-first, clear; preferences upsert; **T-30** isolation across users and organizations; items made invisible later are skipped, not deleted.

#### N-06 Web logic, data layer, icons
- **Create:** `kit/web-core/src/navigation.ts` (+ export); `kit/ui/src/navigation/api.ts`, `NavigationProvider.tsx`, `index.ts`; icon additions and `ICON_NAMES` (9.10); `@mantine/hooks` peer dependency in `kit/ui/package.json`.
- **Tests:** **T-32** (`activeTrail` exact/prefix/longest/none/external; `nodeLabel` 4 branches; `normalizeText`; `flattenLinks`; `quickAccess`); **T-33** `searchLinks` scoring table (each score tier, multi-token AND, diacritics, tie-break order, 20-result cap); provider tests with a mocked `api` (query key, optimistic favorite with rollback on failure, debounced `recordVisit`, no call for external links); **T-03** extended; **T-45** (`typecheck`, `check-web.py`).

#### N-07 Rail layout
- **Create:** `ShellHeader.tsx` extraction (+ `AppLayout.tsx` edit), `NavRail`, `NavPanel`, `NavDrawer`, `QuickAccess`, `RailLayout.tsx`, registry entry, `nav.*` keys (those used here) in four languages, SHELL list update, regenerated starter.
- **Tests:** **T-31** `AppLayout` renders the same landmarks, slots and header controls as before; **T-34** rail ARIA and keyboard; **T-35** panel sections without accordion, pin toggle and limit, external rows; **T-36** drawer flows and print rule; **T-46** layout selection through manifest tokens and fallback; **T-44** completeness for these keys; **T-48** starter check.
- **Manual:** keyboard-only walkthrough (G-3) recorded in the Bundle Report.

#### N-08 Command palette, favorites, recents, breadcrumbs
- **Create:** `CommandPalette`, `NavBreadcrumbs`, wiring of pin toggles and recents, preference persistence (R-54), Plugin Manager invalidation, remaining `nav.*` keys.
- **Tests:** **T-37** palette (hotkey incl. inside an input, combobox/listbox ARIA, arrows with wrapping, Home/End, Enter, Ctrl/Cmd+Enter opens a new tab, Esc, empty-state groups, no-result text); **T-38** optimistic updates and rollback; **T-39** breadcrumbs (hidden for one level, `aria-current`); **T-44**.

#### N-09 Navigation Studio
- **Create:** `NavigationStudioPage`, `navigation-studio/` helpers and components, route in `plugins/core/web/react/src/index.ts`, `navstudio.*` and `menu.admin.navigation` keys in four languages, `@dnd-kit/core` + `@dnd-kit/sortable` (exact versions pinned after `npm audit --omit=dev --audit-level=high`), migration `2026_12_20_000004_add_navigation_studio_menu_row.php` (guarded: inserts `['admin.navigation','admin.system','IconLayoutSidebar','/admin/navigation','navigation.view',8]` only if `admin.system` exists and the row does not) and the same row in `MenuAndWidgetSeeder` for fresh installs; route snapshot update.
- **Tests:** **T-40** `treeOps`; **T-41** page behaviour (render, keyboard moves, dirty guard, exact PUT body, conflict flow, read-only mode, preview disabled while dirty); **T-42** custom-item modal; **T-43** route snapshot and permission guard; **T-44**; **T-45** (bundle budget).

#### N-10 Core declares its own navigation
- Move every menu row Core creates (inventory them per R-90; they come from `MenuAndWidgetSeeder`, plus the Studio row of N-09) into `plugins/core/resources/navigation.php`; add `"navigation"` to Core's `declares` (Core has no `menu.php`); remove the menu part of the seeder. Apply the **plugin migration recipe** (14.6). **T-47** must show an empty `menu` fingerprint diff. Because Core owns `admin.*`, this bundle also proves the fresh-install ordering recorded in N-03.

#### N-11 / N-12 / N-13 / N-14 Plugin batches
Apply the recipe (14.6) to:
- **N-11:** `hr`, `attendance`, `leave`, `payroll`, `recruitment`, `trips`.
- **N-12:** `projects`, `time-tracking`, `procurement`, `billing`, `clients`. *Procurement:* give the five `procurement.*` children **distinct** `sort_order` values `1…5` in the order the rows are created by the procurement seeders (requisitions, suppliers, orders, invoices, rfqs — the same order as the `menu.procurement.*` translation keys); this is the only intended fingerprint difference, list it in the report.
- **N-13:** `meetings`, `portal`, `reports`, `files`, `approvals`, `rules`.
- **N-14:** `service-desk`, `archive`, `compliance`, `plugin-manager`.
A plugin with no menu rows needs no change. Each batch ends with **T-47** for every plugin in it.

#### N-15 Default flip and release preparation
- `kit/web-core/src/theme.ts`: both presets get `layout: 'rail'`; update the snapshots/tests that assert the old default; the `sidebar` layout remains selectable and is the documented rollback (`appearance.layout = sidebar`).
- `CHANGELOG.md` `[1.1.0]`, docs (11.3), `node kit/tools/build-starter.mjs --check`, `node kit/tools/release.mjs plan`, `create-lasabro` smoke job; run the release gates (15.4).
- **Do not** edit package versions: the release owner runs the release workflow. The release owner may defer **only this bundle** to 1.2.0 without affecting any other bundle.

### 14.5 Commands (taken from `.github/workflows/ci.yml` and `package.json` at `187d7a2`; confirm each runs in your environment)

| Purpose | Directory | Command |
|---|---|---|
| API tests | `editions/enterprise/api` | `php artisan test` |
| API style | `editions/enterprise/api` | `./vendor/bin/pint --test` |
| Framework tests | `kit/framework` | `vendor/bin/phpunit` |
| Web typecheck, tests | repo root | `npm run typecheck` · `npm test` |
| Web build + size budget | repo root | `npm run build:check --workspace editions/enterprise/web` |
| Contracts | repo root | `node kit/tools/check-contracts.mjs` |
| Audit wording | repo root | `node kit/tools/audit-actions.mjs --check` |
| Starter in sync | repo root | `node kit/tools/build-starter.mjs --check` |
| Web boundaries | repo root | `python3 kit/tools/check-web.py` |
| Tool tests | repo root | `node --test kit/tools/tests/*.test.mjs` |
| Release plan | repo root | `node kit/tools/release.mjs plan` |

Runtime baseline: PHP 8.4, Laravel `^13.17`, Node 24, React 19.2, TypeScript 7.0.2, Vite 7, Mantine 9.7.2, React Router 7, TanStack Query 5, i18next 25. Do not change any of them.

### 14.6 Plugin migration recipe (R-90 … R-93)
For each plugin in N-10…N-14, in one commit:
1. **R-90 Inventory.** List every menu row the plugin creates (`Declared::menu([...])` tuples, `MenuItem::updateOrCreate`, and codes in `resources/menu.php`).
2. **R-91 Write `resources/navigation.php`** with exactly those rows as 6-tuples (7 only if a description key is needed). A **parent group owned by another plugin** may be referenced only if that plugin is in this plugin's `requires` (directly or transitively) so declaration sync order is guaranteed; otherwise file a Spec Deviation. A group shared by several plugins is declared once, by the plugin the others depend on (e.g. `people` → Lasabro.Hr, `admin*` → Lasabro.Core).
3. **R-92 Manifest.** In `composer.json` add `"navigation"` to `declares`; if every code of `resources/menu.php` moved, delete `menu.php` and remove `"menu"` from `declares`; delete the menu part of the seeders (keep everything else).
4. **R-93 Parity.** Run the fingerprint tool before and after (fresh install **and** an upgrade rehearsal: seed at 1.0.0, then `lasabro:plugin:activate <Plugin.Id>`); the `menu` section diff must be empty (except the procurement ordering). Add/adjust the plugin's own test so it asserts its codes exist and are owned (`plugin_id`).

---

## 15. Testing specification

### 15.1 Principles
- Backend tests extend the existing helpers (`CopsTestHelpers`, `bootCops`, `makeUser($roleCode)`), use `RefreshDatabase`, run on SQLite in memory with `CACHE_STORE=array`, and live in `plugins/core/tests/{Feature,Unit}` next to `KitManifestTest`, `PermissionGateTest` and `DeclarationShapeTest`.
- Web tests use Vitest and Testing Library (already configured); components are tested through roles and accessible names, never through CSS classes.
- A test is **required** when it has a T-id in this document. A bundle without its tests is not done.
- Tests must not depend on the order of ULIDs created in the same millisecond except where D-13 defines it.

### 15.2 Required tests
The T-ids are defined inside the bundle descriptions (14.4). Summary by area:

| Area | IDs |
|---|---|
| Baseline and invariants | T-01, T-02, T-03 |
| Schema, safety, permissions | T-04 … T-08 |
| Resolver, cache, version | T-09 … T-14 |
| Declarations | T-15 … T-18 |
| Administration API, tenancy, audit | T-19 … T-28 |
| Personal API | T-29, T-30 |
| Web logic and layout | T-31 … T-36, T-46 |
| Palette, favorites, breadcrumbs | T-37 … T-39 |
| Studio | T-40 … T-43 |
| Translations, boundaries, budgets, starter | T-44, T-45, T-48 |
| Plugin migration parity | T-47 |

### 15.3 Fixtures
`navigation.sample.json` (N-00) is the single source for web tests. Backend resolver tests build their own catalog with factories in the test (a 3-level tree with two organizations) and assert **exact arrays**, not counts.

### 15.4 Release gates (manual, recorded in the release notes)
| Gate | Check |
|---|---|
| **G-1** | Migrations 000001–000004 run **up and down** on MySQL 8.4 against a copy of a populated 1.0.0 database; no index-name error. |
| **G-2** | Upgrade rehearsal from a 1.0.0 dump: update packages, run migrations, `lasabro:plugin:activate` for every plugin, fingerprint `menu` diff empty (procurement excepted). |
| **G-3** | Keyboard-only walkthrough: reach every module, open a page, pin it, open the palette, open Studio, move an item with `Alt+↑/→`, save. |
| **G-4** | Screen-reader smoke test (NVDA or VoiceOver): rail, panel, palette, Studio tree announce names, levels and states. |
| **G-5** | Native-speaker review of the rw, sw and fr strings added by this work. |
| **G-6** | Performance numbers of section 13 recorded. |
| **G-7** | Rollback rehearsal: set `appearance.layout = sidebar`, confirm the old sidebar works with `/menu`; run migrations down on a copy. |

---

## 16. Acceptance criteria
The work is accepted when **all** are true:

1. `appearance.layout = rail` shows rail + panel on desktop and the drawer on mobile; `sidebar` is unchanged.
2. `GET /api/v1/menu` returns the legacy shape; with no profiles/customs its structure equals `menu-legacy.v1.0.0.json` (T-02).
3. `GET /api/v1/navigation` returns the 6.3 shape, keeps `Cache-Control: no-store, private`, and obeys the query budget.
4. Every shipped menu code and route is unchanged; no declared row is edited by an administrator action.
5. An administrator can create a profile, hide/rename/re-icon/reorder/regroup items, add a group, a page link and an external link, assign roles, set the default, preview as a role, and save atomically with conflict detection — all by keyboard as well as mouse.
6. The effective profile for a user follows D-07 in every tested case, including ties.
7. Hiding an item never changes API authorization (X-02), and the palette never reveals items outside the user's resolved tree.
8. Tenant isolation holds on every endpoint (T-26, T-30).
9. External URLs are `https` only, rendered with `rel="noopener noreferrer"`; routes and icons are validated server-side (T-05, T-24).
10. Every structural write is audited with readable activity text in four languages; `audit-actions.mjs --check` is green.
11. Favorites (max 12, reorderable), recents (max 20 stored / 8 shown), and panel state persist per user per organization.
12. The `navigation` declaration type works: shape-checked, idempotent, fail-closed on unknown permissions, adopts legacy rows, survives deactivation/removal; every plugin that declared menu rows is migrated with an empty fingerprint diff.
13. All four languages are complete (no new entries in `known-gaps.json`).
14. CI is fully green: API tests, pint, typecheck, web tests, `build:check` within budget, contracts, audit-actions, starter check, web boundaries, tool tests, `release.mjs plan`, `create-lasabro` smoke.
15. Gates G-1 … G-7 are recorded.
16. No new runtime dependency except the two named for Studio; no JSON/ENUM column; no destructive migration.

---

## 17. Rules for developers and AI coding agents

1. **Read before you write.** Open every file named in your bundle and its neighbours (Appendix A) before editing. Quote the file you copied a convention from in your Assumptions.
2. **This document is the contract.** Use its names, numbers, shapes and algorithms verbatim (0.3). Do not "improve" them. Disagreement → Spec Deviation Report (0.4).
3. **Do only your bundle.** Do not refactor unrelated code, rename files, reformat untouched files, or fix unrelated bugs; list them under Suggestions.
4. **One resolver, one set of limits, one `Safe`.** No second implementation of resolution (including in the frontend), no duplicated constants, no duplicated validation.
5. **Never trust the client.** Re-validate everything server-side; scope every query to the organization; answer cross-tenant ids with 404.
6. **No new dependency** beyond those named in D-16. No network calls at runtime to third parties. No analytics.
7. **No JSON or ENUM columns**, no raw SQL that only one database understands, no destructive migration, no editing of existing migrations.
8. **Do not hand-edit generated files** (14.1 rule 5); regenerate them and commit the result.
9. **Do not weaken** existing security headers, permission middleware, or tests. Do not delete or skip an existing test.
10. **Accessibility is functionality.** A component without correct roles, names, keyboard behaviour and focus handling is incomplete.
11. **Every user-visible string goes through i18n** in all four languages; no hard-coded English in components.
12. **Run the commands** of 14.5 that apply to your bundle, and paste their output in the Bundle Report. Never state that something passes unless you ran it. If a command cannot run in your environment, say so explicitly and list what remains unverified.
13. **Keep `main` green.** If your bundle leaves any CI check red, it is not done.
14. **Small, reviewable commits** inside the bundle (schema → logic → API → tests is a good order); no force-push of shared branches.
15. **No secrets, tokens or real personal data** in code, tests, fixtures or logs.
16. **When blocked or uncertain, stop and ask** with a precise question and the rule id, rather than guessing silently. Ambiguities discovered in this document are reported as Suggestions with a proposed wording.

### 17.1 Kick-off prompt for an AI coding agent (copy, fill, send)
```
You are implementing bundle <N-nn> of the LASABRO Navigation & Menu Management
specification (version 2.0) in the repository github.com/dabani/lasabro at tag
v1.0.0 / commit 187d7a2 (or newer main — if main moved, rebase and re-check).

1. Read the whole specification, then re-read sections: <sections for this bundle>.
2. Read every file listed in Appendix A for this bundle.
3. Implement ONLY bundle <N-nn>. Use the specification's names, shapes and
   algorithms verbatim. Where it is silent, copy the nearest existing code and
   record the choice under "Assumptions".
4. Write every test whose T-id the bundle lists.
5. Run every command of section 14.5 that applies and paste exact outputs.
6. Finish with the Bundle Report of section 14.3. Do not claim anything passed
   that you did not run. Report contradictions as "Spec Deviation".
Do not touch other bundles, do not add dependencies, do not edit generated files
by hand.
```

---

## Appendix A — Files to read before coding (by bundle)

| Bundle | Read |
|---|---|
| N-00 | `plugins/core/src/Http/Controllers/MenuController.php`, `Models/MenuItem.php`, `database/migrations/2026_10_14_000005_create_menu_dashboard_audit_tables.php`, `src/Console/LasabroFingerprint.php`, `src/Support/Fingerprint/*`, `baseline/README.md`, `baseline/after-bundle-04.json`, `kit/ui/src/lib/icons.ts`, `icons.test.ts` |
| N-01 | `plugins/core/database/migrations/2026_11_03_000001_create_department_scope_tables.php` (guards), `src/Models/Department.php`, `src/Support/BelongsToOrganization.php`, `src/Support/Database/ShortName*.php`, `src/Support/Declared.php`, `database/seeders/PermissionSeeder.php`, `resources/permissions.php`, `tests/Feature/PermissionGateTest.php`, `CopsTestHelpers.php` |
| N-02 | `src/Services/OrganizationContext.php`, `src/Support/Lookup.php`, `src/Services/SettingsService.php`, `src/Http/Middleware/SecurityHeaders.php`, `routes/api.php`, `Models/Role.php`, `tests/Feature/KitManifestTest.php` |
| N-03 | `kit/framework/src/Contracts/DeclarationHandler.php`, `kit/framework/src/Plugin/DeclarationRegistry.php`, `PluginManager.php`, `plugins/core/src/Support/Lasabro/{CodeVisibilityHandler,MenuVisibilityHandler,DeclarationShape}.php`, `src/CoreServiceProvider.php`, `tests/Unit/DeclarationShapeTest.php`, `kit/contracts/manifest.schema.json`, `docs/PLUGIN-DEVELOPMENT.md` |
| N-04 | `src/Http/Controllers/RoleController.php` (validation, `AuditLogger::log` usage), `src/Services/AuditLogger.php`, `kit/tools/audit-actions.mjs`, `kit/tools/activity-labels.py`, `plugins/core/web/react/src/i18n/activity.ts` |
| N-05 | `src/Http/Controllers/MeController.php`, N-02 classes |
| N-06 | `kit/web-core/src/{index,theme,types}.ts`, `kit/ui/src/api/client.ts`, `auth/AuthContext.tsx`, `lib/icons.ts`, `types.ts`, `kit/tools/check-web.py` |
| N-07 | `editions/enterprise/web/src/{App.tsx,layouts/*,components/SidebarMenu.tsx,components/RouteBoundary.tsx,kit/KitRoot.tsx,styles.css,i18n/*}`, `kit/web-react/src/*`, `kit/tools/build-starter.mjs`, `docs/WEB-KIT.md` |
| N-08 | N-06/N-07 files, `plugins/plugin-manager/web/react/src/*` |
| N-09 | `plugins/core/web/react/src/{index.ts,pages/RolesPage.tsx,pages/DepartmentsPage.tsx,i18n/core.ts}`, `editions/enterprise/web/src/plugins/routes.test.ts`, `enterprise.routes.snapshot.json`, `scripts/check-bundle-size.mjs` |
| N-10…N-14 | the plugin's `database/seeders/*.php`, `resources/{menu,seeders,permissions}.php`, `composer.json`, its `tests/` |
| N-15 | `kit/web-core/src/theme.ts`, `kit/tools/release.mjs`, `.github/workflows/{ci,release}.yml`, `CHANGELOG.md` |

## Appendix B — Decisions deliberately deferred (not for this release)
1. Per-user profile assignment (and a self-service "my menu" editor beyond favorites).
2. Navigation usage analytics.
3. An allow-list policy for external link hosts per organization.
4. Edition-level (code-owned) alternative system profiles.
5. Server-side label translation for non-React renderers.
6. Removal of the `sidebar` layout and `GET /menu` (a 2.0 topic).
7. A depth beyond three levels.

## Appendix C — Worked example (normative for tests)

System navigation excerpt (codes are real; orders abbreviated):

```
people (group)                      order 40
  people.employees      /hr/employees      perm employee.view      order 1
  people.my_employment  /me/employment     perm hr.self.view       order 5
procurement (group)
  procurement.requisitions  …              procurement.invoices …
```

Profile `field_staff` (base = system), saved with:

```json
{ "version": 1, "items": [
  { "item_id": "<procurement.invoices>", "hidden": true },
  { "item_id": "<people.my_employment>", "sort_order": 10, "labels": { "fr": "Mon dossier" } },
  { "item_id": "<procurement.requisitions>", "parent_id": "<people>", "sort_order": 20 }
]}
```
Resolution for a user whose role grants `hr.self.view` and the permission of `procurement.requisitions` (but not `employee.view`), role → `field_staff`:
- `people` group is kept: it has visible children (`people.my_employment` at 10, then `procurement.requisitions` re-parented at 20). `people.employees` is dropped (no permission).
- `procurement.invoices` is hidden; the `procurement` group, now without visible children, is **pruned**.
- French UI shows “Mon dossier”; other languages show the normal translation of `menu.people.my_employment`.
- Server returns `profile.source = "role"`; `version` changes with the saved structure.

Profile selection cases (D-07):

| User's roles (level, code, profile) | Org default | Result |
|---|---|---|
| manager (60, `manager`, `p_mgr`), staff (20, `staff`, —) | `p_def` | `p_mgr` (role) |
| manager (60, —), staff (20, `staff`, `p_staff`) | `p_def` | `p_staff` (role: only roles *with* a profile count) |
| a (50, `a`, `p1`), b (50, `b`, `p2`) | — | `p1` (tie → `code` ascending) |
| staff (20, —) | `p_def` | `p_def` (default) |
| staff (20, —) | dangling id | system |

## Appendix D — Baseline facts used by this specification
Measured on `after-bundle-04.json` (generated 2026-11-26): 81 menu rows — 16 modules, 50 second-level, 15 third-level; 69 routed links, 12 groups; 61 distinct icons; every `label_key` = `menu.<code>`; no inactive rows; no duplicate routes; no routed row with children; sibling `sort_order` collisions exist at module level and among the five `procurement.*` rows. N-00 regenerates the baseline from `main`; **if its numbers differ, the regenerated baseline governs and Appendix D is informational only.**

## Appendix E — Revision history
| Version | Date | Change |
|---|---|---|
| 1.0 | 13 Dec 2026 | Preliminary specification against a pre-release snapshot. |
| 2.0 | 15 Dec 2026 | Rewritten against LASABRO v1.0.0: decisions D-01…D-17, exact schema and API contracts, deterministic resolver, bundle plan N-00…N-15, test catalogue T-01…T-48, release gates, agent protocol. |
