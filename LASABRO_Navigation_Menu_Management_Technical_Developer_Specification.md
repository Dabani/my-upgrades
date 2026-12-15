# LASABRO Framework --- Navigation & Menu Management

## Technical Developer Specification

**Document version:** 1.0\
**Date:** 13 December 2026\
**Repository reviewed:** `https://github.com/dabani/lasabro`\
**Review input:** Uploaded source archive `lasabro-main-01.zip`\
**Target:** LASABRO Framework, LASABRO Enterprise Edition, future
LASABRO editions\
**Status:** Repository-aligned implementation specification\
**Audience:** Backend developers, frontend developers, technical leads
and coding agents

------------------------------------------------------------------------

## 1. Purpose and executive decision

LASABRO's current accordion sidebar is no longer an adequate navigation
experience as the number of modules and plugin-contributed menu items
grows. The solution must address both sides of the problem:

1.  **Navigation experience:** help users reach modules and pages
    quickly without expanding a long, deeply nested accordion.
2.  **Navigation administration:** let authorized administrators
    organize, configure and preview navigation without editing seeders
    or source code.

The repository already contains a menu foundation. This work is
therefore an **evolution of the existing Core menu infrastructure**, not
a greenfield replacement.

### 1.1 Architecture decision

Adopt a shared LASABRO Navigation capability with these ownership
boundaries:

  ---------------------------------------------------------------------------------------------
  Layer                   Responsibility          Repository location
  ----------------------- ----------------------- ---------------------------------------------
  Navigation registry,    Canonical backend       Extend `plugins/core`
  resolution,             navigation services     
  permissions, tenant                             
  context and APIs                                

  Reusable navigation     Edition-independent     `kit/web-react` and shared UI contracts
  shell, rail, contextual React/Mantine           
  panel and command       experience              
  palette                                         

  Navigation Studio       Optional first-party    New `plugins/navigation-studio`
                          administrative          
                          interface               

  Plugin navigation       Declare destinations    `plugins/<plugin>/resources/navigation.php`
  contributions           owned by each plugin    

  Existing plugin         Continue controlling    Existing `resources/menu.php` and framework
  lifecycle declarations  legacy menu ownership   declaration system
                          and activation during   
                          transition              

  Edition integration     Mount the shared shell  `editions/<edition>/web` and `kit/starter`
                          and choose the          
                          edition's default       
                          profile                 
  ---------------------------------------------------------------------------------------------

**Do not create a second menu registry, duplicate the existing
`menu_items` data, or put tenant authorization in the frontend.**

Core must continue to provide the minimum navigation API and renderer
data even if Navigation Studio is not installed. Navigation Studio is
the optional management experience, not a runtime dependency for every
user.

### 1.2 Desired user experience

Use a hybrid three-area layout:

-   **Primary navigation rail:** compact icons for major modules and
    global destinations.
-   **Contextual navigation panel:** the selected module's pages, groups
    and functions.
-   **Main workspace:** the selected page, with breadcrumbs and
    page-level actions.

Add: - Global navigation search and command palette (`Ctrl+K` /
`Cmd+K`). - Personal favorites and recently visited pages. - Responsive
desktop, tablet and mobile behavior. - Accessible keyboard navigation
and clear active states.

The rail should be compact by default, but the user must be able to
expand it to display labels. The contextual panel should not require
users to expand multiple accordion levels to find common destinations.

------------------------------------------------------------------------

## 2. Repository assessment

### 2.1 Repository technology baseline

The uploaded archive identifies the following active repository
architecture:

  -----------------------------------------------------------------------
  Area                                Existing technology
  ----------------------------------- -----------------------------------
  Backend                             Laravel 13, PHP 8.4 in the
                                      Enterprise API

  Plugin framework                    `lasabro/framework`, Composer
                                      packages and service providers

  Frontend                            React 19, TypeScript 7, Vite 7

  UI                                  Mantine 9.7.2

  Routing                             React Router 7

  Server state                        TanStack Query 5

  Icons                               Tabler Icons React

  Shared frontend packages            `kit/web-core`, `kit/web-react`,
                                      `kit/ui`

  Plugin frontend packages            `plugins/*/web/react`

  Edition                             `editions/enterprise/api` and
                                      `editions/enterprise/web`

  Starter                             `kit/starter`
  -----------------------------------------------------------------------

The monorepo uses Composer path repositories and npm workspaces. Keep
this packaging model intact.

### 2.2 Existing navigation implementation

The following components already exist:

  ----------------------------------------------------------------------------------------------------------------
  Existing component        Location                                                       Current responsibility
  ------------------------- -------------------------------------------------------------- -----------------------
  `MenuItem`                `plugins/core/src/Models/MenuItem.php`                         Eloquent menu model

  `MenuController`          `plugins/core/src/Http/Controllers/MenuController.php`         Builds
                                                                                           permission-filtered
                                                                                           menu tree

  `MenuVisibilityHandler`   `plugins/core/src/Support/Lasabro/MenuVisibilityHandler.php`   Activates/deactivates
                                                                                           plugin-owned menu codes

  `CodeVisibilityHandler`   `plugins/core/src/Support/Lasabro/CodeVisibilityHandler.php`   Common code-based
                                                                                           visibility behavior

  `Declared::menu()`        `plugins/core/src/Support/Declared.php`                        Idempotently seeds menu
                                                                                           rows

  `MenuAndWidgetSeeder`     `plugins/core/database/seeders/MenuAndWidgetSeeder.php`        Seeds Core menu and
                                                                                           dashboard widgets

  `SidebarMenu`             `editions/enterprise/web/src/components/SidebarMenu.tsx`       Accordion renderer

  `SidebarMenu`             `kit/starter/web/src/components/SidebarMenu.tsx`               Duplicate starter
                                                                                           accordion renderer

  `AppLayout`               `editions/enterprise/web/src/layouts/AppLayout.tsx`            Mantine application
                                                                                           shell

  `AppLayout`               `kit/starter/web/src/layouts/AppLayout.tsx`                    Starter application
                                                                                           shell

  Shared `MenuNode`         `kit/ui/src/types.ts`                                          Frontend menu response
                                                                                           type

  `iconFor()`               `kit/ui/src/lib/icons.ts`                                      Database icon-name
                                                                                           resolver
  ----------------------------------------------------------------------------------------------------------------

The Core API exposes `GET /menu` from `plugins/core/routes/api.php`.

The current controller: - Loads active menu items. - Includes global
rows and rows for the current organization. - Checks the menu item's
permission through `OrganizationContext`. - Builds a nested tree. -
Stops recursion after three levels. - Removes a parent if it has neither
a route nor visible children. - Returns `id`, `code`, `label_key`,
`label`, `icon`, `route` and `children`.

The frontend: - Uses Mantine `NavLink`. - Fetches `/menu` using TanStack
Query. - Uses React Router for navigation. - Maintains open accordion
branches in component-local React state. - Opens one sibling branch at a
time. - Uses exact `pathname` equality for active route matching.

### 2.3 Plugin contribution model

The repository has 21 plugin `resources/menu.php` files.

Important distinction: these files currently declare **the menu codes a
plugin owns**, not a complete menu definition. The actual menu rows are
created by plugin seeders, often through `MenuItem::updateOrCreate()` or
`Declared::menu()`.

The framework's `Manifest` supports `declares`, and the Core provider
registers a `MenuVisibilityHandler`. During plugin activation, the
framework reads each declared resource, records its codes in the
resource ledger and activates the corresponding rows. Deactivation hides
the rows without deleting their data.

Preserve this lifecycle behavior.

### 2.4 Material gaps confirmed in the source

1.  No Navigation Studio or equivalent menu CRUD interface was found.
2.  No menu-management CRUD endpoints were found.
3.  No navigation profile model or profile assignment system was found.
4.  No user favorites or recent-navigation persistence was found.
5.  No command palette implementation was found.
6.  The Enterprise and starter `SidebarMenu.tsx` components are
    duplicated.
7.  The current menu table has a globally unique `code` and an optional
    `organization_id`; this is not a sufficient profile/override model
    for arbitrary tenant-specific structures.
8.  The existing three-level limit is hard-coded in `MenuController`.
9.  The current menu response is presentation-oriented and lacks
    metadata needed for richer navigation.
10. The Plugin Manager is responsible for plugin installation and
    lifecycle, not visual menu editing.

### 2.5 Important compatibility observations

-   `menu_items.is_active` is used by plugin lifecycle visibility. Do
    not repurpose it as a user's or tenant's visibility preference.
-   Existing menu codes are stable identifiers and are referenced by
    plugin declarations, seeders and translations. Do not rename them
    during this project.
-   Existing routes are internal application paths such as `/dashboard`
    and `/admin/users`. Continue to support these.
-   `OrganizationContext` is request-scoped and derives tenant, roles
    and permissions from the authenticated membership. Reuse it; do not
    invent a parallel tenant resolver.
-   Route authorization already exists independently through permission
    middleware and frontend route guards. Hiding a menu item must never
    be treated as authorization.
-   Existing layout slots (`header.*`, `sidebar.bottom`, `page.header`,
    `page.footer`, `shell.floating`) must remain available during the
    shell transition.

**Review limitation:** this is a static source inspection of the
uploaded ZIP snapshot. The archive contains no `.git` directory, so its
exact commit SHA and branch cannot be verified. Automated PHP tests,
TypeScript tests and production builds have not been executed as part of
this review.

------------------------------------------------------------------------

## 3. Functional and non-functional requirements

### 3.1 Functional requirements

The system shall:

1.  Register navigation items from Core and active plugins.
2.  Resolve navigation for the current edition, organization, profile,
    role and user permissions.
3.  Render a primary navigation rail and contextual secondary
    navigation.
4.  Support groups and nested destinations.
5.  Allow authorized administrators to create and manage navigation
    profiles.
6.  Allow administrators to reorder items using drag-and-drop and
    keyboard-accessible alternatives.
7.  Allow administrators to hide or show eligible items in a profile
    without deactivating the owning plugin.
8.  Allow administrators to create organization-owned custom links.
9.  Support role-to-profile assignment with a default organization
    profile.
10. Support personal favorites and recently visited pages.
11. Support keyboard-driven navigation search.
12. Preserve existing plugin activation/deactivation behavior.
13. Preserve the existing `/menu` endpoint during migration.
14. Support multilingual labels through the existing translation
    approach.
15. Provide audit records for administrative changes.

### 3.2 Non-functional requirements

-   No authorization decisions may depend solely on frontend visibility.
-   No plugin may directly manipulate the global navigation shell.
-   Navigation resolution must be deterministic and tenant-isolated.
-   All write operations must be validated and audited.
-   Profile updates must be transactional.
-   The system must prevent cycles in the menu tree.
-   The system must have a configurable maximum depth; initial default
    remains three levels, with a hard maximum of five.
-   The initial navigation payload should be cached safely, with cache
    keys including all relevant scope dimensions.
-   The system must work with the current React, Mantine, React Router
    and TanStack Query versions.
-   Avoid introducing dependencies when the existing stack can meet the
    requirement.
-   Do not add JSON database columns; keep consistency with the
    repository's existing migration conventions.
-   Preserve mobile/PWA usability and keyboard accessibility.

------------------------------------------------------------------------

## 4. Target architecture and responsibilities

### 4.1 Core navigation services

Extend `plugins/core` with the following backend responsibilities:

-   **NavigationRegistry:** canonical access to registered navigation
    definitions.
-   **NavigationResolver:** computes the effective navigation tree for a
    request.
-   **NavigationProfileService:** creates, validates and resolves
    profiles and profile overrides.
-   **NavigationPreferenceService:** manages user preferences, favorites
    and recent pages.
-   **NavigationAuditService:** records profile and custom-item changes
    through the existing audit infrastructure.

Suggested classes:

``` text
plugins/core/src/
  Contracts/
    NavigationItemProvider.php
  Models/
    NavigationProfile.php
    NavigationProfileItem.php
    NavigationFavorite.php
    NavigationRecentItem.php
    UserNavigationPreference.php
  Services/Navigation/
    NavigationRegistry.php
    NavigationResolver.php
    NavigationProfileService.php
    NavigationPreferenceService.php
  Http/Controllers/
    NavigationController.php
    NavigationProfileController.php
    NavigationPreferenceController.php
  Support/Lasabro/
    NavigationDeclarationHandler.php
```

Names may be adjusted to existing namespace conventions, but keep
responsibilities separate and testable.

### 4.2 Shared frontend

-   `kit/web-core` remains UI-framework-independent. It may own shared
    navigation types, permission helpers or pure resolution utilities
    where appropriate.
-   `kit/web-react` owns reusable React/Mantine navigation shell
    components and layout integration.
-   `kit/ui` owns shared API-facing types, API helpers and reusable UI
    primitives where they are already the established home.
-   Edition applications mount the shared shell and supply edition
    configuration.
-   Plugin screens remain in their own frontend packages.

Do not move all plugin screens into the kit.

### 4.3 Navigation Studio plugin

Create an optional first-party plugin:

``` text
plugins/navigation-studio/
  composer.json
  resources/
    permissions.php
    navigation.php
  routes/
    api.php
  web/react/
    package.json
    src/
      pages/NavigationStudioPage.tsx
      components/
        NavigationTreeEditor.tsx
        NavigationItemEditor.tsx
        ProfileSelector.tsx
        NavigationPreview.tsx
```

The plugin: - Depends on `Lasabro.Core`. - Provides the Navigation
Studio screen and its translations. - Declares its own navigation
entry. - Does not own the canonical navigation database or permission
resolver. - Does not modify other plugins' source files. - Is activated
through the existing Plugin Manager.

Core APIs remain available independently of the Studio UI.

### 4.4 Plugin Manager boundary

Do not turn the Plugin Manager into a menu editor.

The Plugin Manager continues to manage: - Package installation. - Plugin
activation and deactivation. - Dependency checks. - Plugin history and
lifecycle.

Navigation Studio manages: - Menu profiles. - Menu hierarchy and
ordering. - Custom links. - Profile assignments. - Preview and
validation.

The two systems interact only through the existing plugin lifecycle and
navigation registration contracts.

------------------------------------------------------------------------

## 5. Data model and migration design

### 5.1 Preserve the existing `menu_items` table

Do not drop or replace `menu_items`.

Retain: - ULID primary key. - Existing stable `code`. - `parent_id`. -
`label_key` and `label`. - `icon`. - `route`. - `permission_id`. -
`sort_order`. - `is_active`. - Existing plugin visibility behavior.

Add only fields needed for new item types and ownership, after verifying
naming conventions:

  -----------------------------------------------------------------------
  Field                               Purpose
  ----------------------------------- -----------------------------------
  `source_type`                       Distinguish
                                      legacy/plugin/core/custom records

  `source_plugin_id` nullable         Identify the owning plugin for new
                                      declarative registrations

  `description` nullable              Accessible/help text and editor
                                      description

  `external_url` nullable             Explicit external destination,
                                      separate from internal route

  `open_in_new_tab` boolean           External-link behavior
  -----------------------------------------------------------------------

Use strings rather than database ENUMs. Existing rows should receive a
safe legacy source value. Do not infer plugin ownership from labels or
route strings.

Keep the existing global `code` uniqueness for compatibility in the
first migration. Custom codes must be generated as globally unique
stable identifiers, for example `custom.<ULID>`. Revisit composite
uniqueness only in a separate, explicitly tested migration if there is a
demonstrated need.

### 5.2 Add `navigation_profiles`

Purpose: named navigation configurations for an organization, with
optional role-specific profiles.

Suggested columns:

  Column              Type / rule
  ------------------- -----------------------------------------------
  `id`                ULID primary key
  `organization_id`   Nullable ULID; null for platform default
  `base_profile_id`   Nullable self-referencing ULID
  `code`              String, globally unique stable code
  `name`              String
  `description`       Nullable text
  `edition_code`      Nullable string for edition-specific defaults
  `is_default`        Boolean
  `is_active`         Boolean
  `version`           Unsigned integer for optimistic concurrency
  `created_by`        Nullable user ULID
  timestamps          Standard timestamps

Use `base_profile_id` for controlled inheritance: the global default
profile is the root; an organization profile can inherit from it; a
role-specific profile can inherit from the organization profile. Enforce
a maximum inheritance depth and reject cycles.

### 5.3 Add `navigation_profile_items`

This is an override table, not a second copy of every plugin menu
definition.

Suggested columns:

  -----------------------------------------------------------------------
  Column                              Purpose
  ----------------------------------- -----------------------------------
  `id`                                ULID primary key

  `profile_id`                        Profile being customized

  `menu_item_id`                      Existing canonical menu item

  `is_visible` nullable               Visibility override; null means
                                      inherit

  `parent_menu_item_id` nullable      Parent override

  `parent_is_overridden` boolean      Distinguishes "move to root" from
                                      "inherit parent"

  `sort_order` nullable               Ordering override

  `label_override` nullable           Profile-specific display label

  `icon_override` nullable            Profile-specific icon

  timestamps                          Standard timestamps
  -----------------------------------------------------------------------

Add a unique constraint on `(profile_id, menu_item_id)` and indexes for
profile/parent/order resolution.

The resolver must apply base profile settings first, then child profile
overrides. It must validate that all referenced items are eligible for
the current organization and edition.

### 5.4 Add organization default profile settings

Create `organization_navigation_settings`:

-   `organization_id` primary key / foreign key.
-   `default_profile_id` foreign key.
-   timestamps.

If no organization setting exists, fall back to the applicable
edition/global default profile.

### 5.5 Add role-to-profile assignment

Create `navigation_profile_roles`:

-   `profile_id`.
-   `role_id`.
-   Composite primary key.
-   Unique `role_id` if the business rule is one navigation profile per
    role.
-   Foreign keys and indexes.

A role-specific profile inherits from the organization's default
profile. A user with multiple roles must resolve deterministically: use
the profile assigned to the highest-level applicable role, or the
organization default if there is no assignment. Document and test the
chosen rule. Do not let role profile selection grant permissions.

### 5.6 Add personal navigation tables

`user_navigation_preferences`: - `user_id`. - `organization_id`. -
`rail_collapsed` boolean. - timestamps. - Unique
`(user_id, organization_id)`.

`user_navigation_favorites`: - ULID primary key. - `user_id`,
`organization_id`, `menu_item_id`. - `sort_order`. - timestamps. -
Unique `(user_id, organization_id, menu_item_id)`.

`user_navigation_recent`: - ULID primary key. - `user_id`,
`organization_id`, `menu_item_id`. - `last_visited_at`. -
`visit_count`. - timestamps. - Unique
`(user_id, organization_id, menu_item_id)`. - Index
`(user_id, organization_id, last_visited_at)`.

Do not store recent-page history indefinitely. Apply a configurable cap,
initially 20 recent items per user/organization, and prune older rows.

### 5.7 Migration rules

-   Use additive migrations.
-   Never drop `menu_items` or change existing stable menu codes.
-   Do not use JSON or ENUM columns.
-   Use ULIDs and foreign keys consistently with the current Core
    schema.
-   Provide safe `down()` methods.
-   Ensure rollback does not delete legacy menu data.
-   Seed the global default profile idempotently.
-   Do not overwrite administrator customizations when plugins are
    upgraded.
-   Add an explicit backfill command for ownership metadata if needed;
    do not make a migration depend on fragile assumptions about
    installed plugin source files.

------------------------------------------------------------------------

## 6. Plugin navigation registration contract

### 6.1 Keep the legacy contract working

Existing `resources/menu.php` files are ownership declarations used by
the framework's `menu` declaration handler. They must continue to work
during migration.

Do not silently reinterpret their current list-of-codes format as a new
menu-definition format.

### 6.2 Introduce `resources/navigation.php`

Add a new declarative resource type named `navigation`. Register a
`NavigationDeclarationHandler` in `CoreServiceProvider` through the
existing `DeclarationRegistry`.

Example:

``` php
<?php

return [
    [
        'code' => 'hr.employees',
        'parent' => 'hr',
        'label_key' => 'menu.hr.employees',
        'label' => 'Employees',
        'icon' => 'IconUsers',
        'route' => '/hr/employees',
        'permission' => 'hr.employees.view',
        'sort_order' => 10,
        'description' => 'View and manage employees',
    ],
    [
        'code' => 'hr.attendance',
        'parent' => 'hr',
        'label_key' => 'menu.hr.attendance',
        'label' => 'Attendance',
        'icon' => 'IconCalendarTime',
        'route' => '/hr/attendance',
        'permission' => 'hr.attendance.view',
        'sort_order' => 20,
    ],
];
```

This is a proposed v2 contract. Validate it against actual routes,
permissions and plugin ownership before migrating each plugin.

### 6.3 Registration rules

-   `code` is stable and globally unique.
-   `parent` references another stable menu code or is null.
-   A plugin may only own and update its own definitions.
-   A plugin cannot overwrite another plugin's code.
-   `permission` must refer to a declared permission or a valid shared
    permission.
-   `route` must be an internal application path.
-   External URLs must use the separate `external_url` field and pass
    strict scheme validation.
-   Labels should use translation keys; literal labels are fallback
    values.
-   Icons must resolve through the shared icon registry.
-   Definitions must not contain arbitrary JavaScript, component imports
    or executable callbacks.
-   Plugin activation registers/activates its items.
-   Plugin deactivation hides its items without deleting them.
-   Plugin uninstall retains data unless the existing lifecycle
    explicitly purges it.

Add `navigation` to the plugin manifest's `declares` list and
documentation. The current manifest schema already models declarations
as resource names; update descriptions and contract tests rather than
inventing a parallel manifest format.

### 6.4 Gradual plugin migration

Migrate plugins in batches: 1. Core and Navigation Studio. 2. Platform
plugins. 3. HR and related plugins. 4. Business-domain plugins. 5.
Remaining plugins and future editions.

For each plugin, compare the new descriptor with its existing seeder
output. Do not create duplicate menu rows. Keep old seeders as
compatibility fallback until parity tests pass.

------------------------------------------------------------------------

## 7. Navigation resolution and authorization

### 7.1 Resolution pipeline

For every authenticated navigation request:

1.  Resolve the authenticated user.
2.  Resolve `OrganizationContext`.
3.  Determine the active edition.
4.  Determine installed and active plugins.
5.  Load active canonical menu definitions.
6.  Resolve the user's applicable profile.
7.  Apply base profile and child profile overrides.
8.  Apply organization scope.
9.  Apply role and permission visibility.
10. Remove inactive, unavailable or unauthorized destinations.
11. Remove empty groups that have no visible route or children.
12. Validate the final tree and maximum depth.
13. Return the normalized navigation payload.

### 7.2 Security rules

-   `OrganizationContext` remains the authority for organization and
    permissions.
-   Menu visibility is not authorization.
-   Backend route middleware and controller authorization remain
    mandatory.
-   A hidden item must not make an endpoint inaccessible to a user who
    otherwise has permission.
-   A visible item must not bypass backend authorization.
-   A custom link must be scoped to its organization.
-   A profile cannot reference another organization's custom menu item.
-   Profile administrators cannot grant permissions or create routes.
-   Do not expose inaccessible item labels or route metadata in search
    results.
-   Re-check permission before returning favorites and recent items.
-   Validate internal paths and external URLs; reject `javascript:`,
    `data:`, protocol-relative URLs and unsafe schemes.
-   External links opening in a new tab must use safe browser link
    behavior (`noopener` and `noreferrer`).

### 7.3 Caching

Cache only resolved data, not authorization decisions across users.

Cache key dimensions must include: - organization ID; - user ID or a
safe permission/role fingerprint; - selected profile ID and version; -
edition code; - active plugin registry version; - locale.

Invalidate when: - a plugin is activated/deactivated; - a profile or
profile item changes; - a role-profile assignment changes; - permissions
or role membership changes; - a custom menu item changes.

Favorites, recents and user preferences should have separate user-scoped
cache keys.

------------------------------------------------------------------------

## 8. Backend API specification

Keep `/menu` operational as a compatibility endpoint. New frontend work
should consume `/navigation`.

### 8.1 Runtime endpoints

  ---------------------------------------------------------------------------------------
  Method                  Endpoint                                Purpose
  ----------------------- --------------------------------------- -----------------------
  GET                     `/navigation`                           Resolve current user's
                                                                  navigation

  GET                     `/menu`                                 Legacy response adapter

  GET                     `/me/navigation/preferences`            Read personal
                                                                  navigation preferences

  PATCH                   `/me/navigation/preferences`            Update rail state and
                                                                  other preferences

  GET                     `/me/navigation/favorites`              List favorites

  POST                    `/me/navigation/favorites`              Add a favorite

  PATCH                   `/me/navigation/favorites/reorder`      Reorder favorites

  DELETE                  `/me/navigation/favorites/{menuItem}`   Remove a favorite

  POST                    `/me/navigation/recent/{menuItem}`      Record a permitted page
                                                                  visit
  ---------------------------------------------------------------------------------------

### 8.2 Navigation Studio endpoints

All endpoints require the appropriate navigation-management permission
and current organization context.

  ------------------------------------------------------------------------------------------
  Method                  Endpoint                                   Purpose
  ----------------------- ------------------------------------------ -----------------------
  GET                     `/navigation/profiles`                     List available profiles

  POST                    `/navigation/profiles`                     Create a profile

  GET                     `/navigation/profiles/{profile}`           Read profile and
                                                                     effective tree

  PATCH                   `/navigation/profiles/{profile}`           Update profile metadata

  DELETE                  `/navigation/profiles/{profile}`           Delete eligible
                                                                     non-default profile

  PUT                     `/navigation/profiles/{profile}/items`     Bulk save visibility,
                                                                     hierarchy and order

  PUT                     `/navigation/profiles/{profile}/roles`     Assign roles to a
                                                                     profile

  POST                    `/navigation/custom-items`                 Create an
                                                                     organization-owned
                                                                     custom link

  PATCH                   `/navigation/custom-items/{item}`          Update custom link

  DELETE                  `/navigation/custom-items/{item}`          Delete custom link

  POST                    `/navigation/profiles/{profile}/preview`   Preview effective
                                                                     navigation for a
                                                                     selected role
  ------------------------------------------------------------------------------------------

Use Laravel request validation and API response conventions already
established in Core.

### 8.3 Navigation response contract

Proposed response:

``` json
{
  "data": {
    "version": 1,
    "profile": {
      "id": "01...",
      "code": "enterprise-default",
      "name": "Enterprise Default",
      "version": 4
    },
    "items": [
      {
        "id": "01...",
        "code": "hr",
        "label": "Human Resources",
        "label_key": "menu.hr",
        "icon": "IconUsers",
        "route": null,
        "children": []
      }
    ],
    "favorites": [],
    "recent": [],
    "preferences": {
      "rail_collapsed": true
    }
  }
}
```

The example is illustrative. Follow the API's existing `{ data: ... }`
envelope and avoid exposing unnecessary database fields.

`GET /menu` must adapt the new resolver output to the current
`MenuNode[]` shape until all supported frontends have migrated.

### 8.4 Bulk reorder semantics

The profile save endpoint must: - Accept the complete intended order for
the edited branch or profile. - Validate every item belongs to the
profile's effective, eligible item set. - Reject duplicate IDs. - Reject
cycles and invalid parent references. - Validate maximum depth. - Use a
database transaction. - Check the submitted profile `version` to detect
concurrent edits. - Increment the profile version on success. - Return
the new effective tree and version.

Do not implement drag-and-drop by issuing one HTTP request per moved
item.

------------------------------------------------------------------------

## 9. Permissions and audit

Add Core permissions using the existing `resources/permissions.php`
convention:

  -----------------------------------------------------------------------
  Permission                          Purpose
  ----------------------------------- -----------------------------------
  `navigation.manage`                 Manage organization navigation
                                      profiles and custom links

  `navigation.profiles.view`          View profile definitions and
                                      previews

  `navigation.analytics.view`         View navigation usage analytics,
                                      when implemented

  `navigation.manage_global`          Platform-level management of global
                                      defaults; restrict to platform
                                      administrators
  -----------------------------------------------------------------------

The exact permission granularity can be simplified if it matches the
current role administration model better. The essential requirement is
that organization administrators cannot edit platform defaults or
another tenant's profiles.

Use the existing `AuditLogger` and audit tables. Record: - Profile
created, updated and deleted. - Menu item added, removed, hidden or
restored. - Item moved or reordered. - Role-profile assignment
changed. - Custom external link created or modified.

Record actor, organization, affected entity, outcome and meaningful
before/after values. Do not record every page visit in the audit log;
recent-page tracking is separate.

------------------------------------------------------------------------

## 10. Frontend experience specification

### 10.1 Desktop layout

Use a single shared shell with: - Header. - Primary navigation rail. -
Contextual navigation panel. - Main content region.

Suggested initial dimensions (theme-tokenized, not hard-coded throughout
components): - Rail: 64--72 px collapsed. - Expanded rail: 200--224
px. - Contextual panel: 240--280 px. - Header: retain current theme
token. - Main content: existing responsive padding tokens.

The rail and contextual panel must not create competing scrollbars. The
navigation panel may scroll independently; the main workspace must
retain its existing behavior.

### 10.2 Primary rail

-   One entry per major module or global destination.
-   Icon and accessible label.
-   Active module indicator.
-   Tooltip when labels are collapsed.
-   Keyboard focus and arrow-key support.
-   Click selects the module and opens its contextual panel.
-   If an item is a direct leaf destination, clicking navigates
    directly.
-   If a root has both a route and children, expose its overview route
    in the contextual panel.

### 10.3 Contextual panel

-   Display only the selected module's visible destinations.
-   Support headings/groups and nested links.
-   Show active page and active ancestor.
-   Preserve the user's place when navigating within the module.
-   Avoid an accordion that requires repeated expansion to reach common
    pages.
-   Support a clear module heading and optional module description.
-   Keep the existing maximum-depth default of three until the new
    renderer is fully validated.

### 10.4 Responsive behavior

  -----------------------------------------------------------------------
  Viewport                            Behavior
  ----------------------------------- -----------------------------------
  Desktop                             Rail and contextual panel visible

  Tablet                              Rail visible; contextual panel can
                                      collapse to a drawer

  Mobile                              Navigation opens as an accessible
                                      off-canvas drawer; selecting a page
                                      closes it
  -----------------------------------------------------------------------

Use existing Mantine responsive primitives and breakpoints. Preserve
touch-friendly target sizes.

### 10.5 Command palette

Keyboard shortcuts: - `Ctrl+K` on Windows/Linux. - `Cmd+K` on macOS. -
`Escape` closes. - Arrow keys move selection. - Enter opens the selected
destination.

Initial search scope: - Accessible modules. - Accessible pages and
subpages. - Favorites. - Recent pages.

Search results must be permission-filtered. Do not imply that this first
release searches arbitrary business records; record search is a future
extension.

The command palette should be implemented with existing Mantine
primitives unless a dependency is justified by a tested accessibility or
usability benefit.

### 10.6 Favorites and recent pages

-   Allow users to pin and unpin eligible pages.
-   Allow reordering favorites.
-   Show a short recent list.
-   Cap recents at 20 by default.
-   Revalidate permission and tenant scope on every response.
-   Remove or omit items that become inactive, unavailable or
    unauthorized.
-   Keep user personalization separate from organization profile
    configuration.

### 10.7 Breadcrumbs

Generate breadcrumbs from the resolved navigation ancestry and current
route. If a page is not registered in navigation, allow the page to
provide its own breadcrumb metadata through an existing or new shared
page-header contract.

### 10.8 Accessibility

-   Use semantic navigation landmarks.
-   Use `aria-current="page"` for the active destination.
-   Provide accessible labels for icon-only controls.
-   Ensure visible focus indicators.
-   Support keyboard-only navigation.
-   Respect reduced-motion preferences.
-   Ensure sufficient contrast in light and dark themes.
-   Do not communicate active state by color alone.

------------------------------------------------------------------------

## 11. Navigation Studio specification

### 11.1 Main screen

Navigation Studio should provide:

1.  Profile selector.
2.  Search/filter field.
3.  Hierarchical tree editor.
4.  Item details panel.
5.  Preview mode.
6.  Save/publish controls.
7.  Unsaved-changes indicator.

### 11.2 Tree editor

Administrators can: - Expand/collapse groups. - Drag items to reorder. -
Move items between groups. - Add custom links. - Hide/show eligible
items. - Edit profile-specific label and icon overrides. - Preview the
resulting rail and contextual panel.

Use a maintained drag-and-drop library only after verifying React 19
compatibility, keyboard support and bundle impact. No drag-and-drop
package was found in the uploaded repository's package manifests. Prefer
a narrowly scoped dependency such as the appropriate `@dnd-kit` packages
if the evaluation passes; do not introduce an unmaintained drag-and-drop
package. Provide non-drag keyboard controls for reordering.

### 11.3 Item editor

For plugin-owned items: - Show owning plugin and source code. - Permit
profile-specific display overrides. - Do not permit an administrator to
change the plugin's canonical route, permission or ownership. - Do not
allow deletion of plugin-owned definitions from Navigation Studio.

For custom items: - Allow title, icon, parent, order and destination
configuration. - Support internal application paths and safe external
HTTPS/HTTP links according to policy. - Require a confirmation for
external destinations. - Do not allow custom items to define executable
code or permission grants.

### 11.4 Preview

Preview must be able to simulate: - The selected profile. - A selected
role. - The current edition. - Current plugin availability.

Preview is not an authorization bypass. It is a visual simulation using
the selected role's existing permission set.

### 11.5 Change workflow

-   Load current profile version.
-   Edit locally.
-   Validate client-side for usability.
-   Submit one transactional save.
-   Server validates all invariants again.
-   On success, refresh navigation query cache and invalidate relevant
    profile caches.
-   On version conflict, show a clear conflict message and allow
    reload/reconciliation.
-   Audit successful administrative changes.

------------------------------------------------------------------------

## 12. Migration and rollout plan

### Phase 0 --- Baseline and safety

1.  Record current menu tree for each supported edition and
    active-plugin set.
2.  Record menu item counts and plugin ownership declarations.
3.  Capture screenshots of current desktop and mobile navigation.
4.  Add tests around current `/menu` behavior before refactoring.
5.  Record current role/permission visibility behavior.
6.  Verify existing seeded menu codes and route mappings.

**Exit condition:** current behavior is reproducible in automated tests.

### Phase 1 --- Core data and resolver

1.  Add additive migrations for profiles, profile overrides, role
    assignments and user preferences.
2.  Add source metadata fields to `menu_items`.
3.  Seed the global default profile idempotently.
4.  Implement `NavigationRegistry` and `NavigationResolver`.
5.  Add cycle, tenant, depth and permission validation.
6.  Implement `GET /navigation`.
7.  Keep `/menu` as a compatibility adapter.
8.  Add unit and feature tests.

**Exit condition:** `/navigation` returns the same eligible destinations
as `/menu` for the default profile.

### Phase 2 --- Plugin declarations

1.  Add the `navigation` declaration handler.
2.  Add the `resources/navigation.php` contract.
3.  Update manifest documentation and schema descriptions.
4.  Migrate Core and selected platform plugins.
5.  Compare new definitions with legacy seeder data.
6.  Add activation/deactivation/upgrade tests.
7.  Migrate remaining plugins in controlled batches.

**Exit condition:** activating and deactivating plugins changes visible
navigation correctly without deleting menu data or overwriting profile
overrides.

### Phase 3 --- Shared adaptive shell

1.  Build reusable shell components in `kit/web-react`.
2.  Add shared types/API helpers in the established shared package.
3.  Replace Enterprise accordion renderer with the new shell behind a
    feature flag.
4.  Integrate starter template.
5.  Preserve existing shell slots.
6.  Test desktop, tablet, mobile, light and dark modes.
7.  Remove duplicated renderer only after both applications use the
    shared implementation.

**Exit condition:** Enterprise and starter use the same tested
navigation implementation.

### Phase 4 --- Navigation Studio

1.  Add the `plugins/navigation-studio` package.
2.  Add permissions and translations.
3.  Implement profile CRUD.
4.  Implement tree editing and bulk save.
5.  Implement custom links.
6.  Implement role assignment.
7.  Implement preview and conflict handling.
8.  Add audit integration.

**Exit condition:** an authorized administrator can configure a profile
without editing code or database rows manually.

### Phase 5 --- Personalization and command palette

1.  Add favorites.
2.  Add recent pages.
3.  Add rail preference persistence.
4.  Add command palette and shortcuts.
5.  Add breadcrumbs.
6.  Add usage analytics only after privacy and retention requirements
    are defined.

**Exit condition:** users can personalize their navigation without
affecting other users or organizational defaults.

### Phase 6 --- Default rollout and cleanup

1.  Run regression tests across all active plugins.
2.  Verify tenant isolation and role-profile resolution.
3.  Verify MySQL migrations and rollback.
4.  Verify API compatibility.
5.  Enable adaptive navigation by default.
6.  Retain a temporary rollback flag for the legacy shell.
7.  Remove legacy renderer only after all supported editions have
    migrated.

------------------------------------------------------------------------

## 13. Testing specification

### 13.1 Backend unit tests

-   Profile inheritance and override precedence.
-   Maximum depth.
-   Cycle detection.
-   Route and external URL validation.
-   Permission filtering.
-   Tenant filtering.
-   Role-profile resolution.
-   Plugin activation/deactivation.
-   Stable plugin ownership.
-   Cache key isolation and invalidation.
-   Favorites and recent-page caps.
-   Optimistic concurrency/version conflicts.

### 13.2 Backend feature tests

-   `GET /navigation` for multiple roles.
-   `GET /menu` compatibility.
-   Organization A cannot read or modify Organization B profiles.
-   User cannot see unauthorized menu items.
-   Hiding a menu item does not change backend authorization.
-   A visible menu item cannot bypass route middleware.
-   Inactive plugin destinations disappear.
-   Plugin reactivation restores destinations and preserves profile
    overrides.
-   Custom links reject unsafe schemes.
-   Profile save is atomic.
-   Profile deletion is blocked when it is default or assigned.
-   Favorites/recent responses omit unauthorized items.
-   Audit records are written for management operations.

### 13.3 Frontend tests

-   Rail selection and active state.
-   Contextual panel rendering.
-   Direct-route root items.
-   Nested item navigation.
-   Desktop collapse and mobile drawer.
-   Keyboard operation.
-   Command palette shortcuts and selection.
-   Search filtering.
-   Favorites and recents.
-   Profile editor drag-and-drop and keyboard reorder.
-   Unsaved-changes warning.
-   Conflict handling.
-   Light/dark theme.
-   Loading, empty and error states.

### 13.4 Integration and regression

-   Every active plugin's declared navigation item resolves.
-   Every registered route exists in the edition's route registry or is
    explicitly external.
-   Every permission code exists.
-   Icon registry resolves all seeded icon names.
-   Plugin deactivation does not delete menu rows.
-   Plugin upgrade does not overwrite profile customizations.
-   The Enterprise and starter applications consume the same shared
    shell.
-   Existing shell slots continue to work.
-   TypeScript typecheck and frontend tests pass.
-   PHP test suite passes.
-   Production build and bundle-size check pass.
-   MySQL migration and rollback are tested against the supported MySQL
    version.

------------------------------------------------------------------------

## 14. Acceptance criteria

The work is complete only when all of the following are true:

1.  The accordion-first sidebar is replaced by the adaptive
    rail/contextual-panel experience.
2.  The shared shell is implemented once and reused by Enterprise and
    starter.
3.  Existing menu codes and plugin lifecycle behavior are preserved.
4.  Active plugins contribute navigation through a documented contract.
5.  Administrators can create, edit, reorder and preview navigation
    profiles through Navigation Studio.
6.  Tenant and role profile assignment works without cross-tenant data
    leakage.
7.  Custom links are validated and safe.
8.  Navigation visibility is permission-filtered on the backend.
9.  Backend authorization remains independent of menu visibility.
10. Favorites and recent pages are user-specific and tenant-scoped.
11. Command palette supports keyboard navigation and only shows
    accessible destinations.
12. Existing `/menu` consumers continue working during the compatibility
    period.
13. All structural edits are audited.
14. No plugin can overwrite another plugin's navigation definitions.
15. Tests cover activation, deactivation, tenant isolation,
    authorization, profile inheritance and frontend behavior.
16. No existing menu data is lost during migration or rollback.

------------------------------------------------------------------------

## 15. Coding-agent execution instructions

Coding agents must follow these rules:

1.  **Inspect before editing.** Re-read the current branch's relevant
    files and confirm that the uploaded source snapshot still matches
    the working tree.
2.  Do not assume this specification's suggested file names are already
    present.
3.  Do not replace the existing menu subsystem wholesale.
4.  Do not remove or rename stable menu codes.
5.  Do not modify plugin lifecycle semantics without regression tests.
6.  Do not use menu visibility as an authorization mechanism.
7.  Do not add a second tenant resolver or permission engine.
8.  Do not duplicate shared UI between Enterprise and starter.
9.  Do not introduce dependencies without checking compatibility,
    maintenance, accessibility and bundle impact.
10. Keep migrations additive and reversible.
11. Follow existing coding, namespace, translation, API envelope and
    test conventions.
12. Run focused tests after each phase; run the complete available suite
    before declaring completion.
13. Update relevant plugin manifests, resource declarations,
    translations and generated frontend registries where required.
14. Document any deviation from this specification with the reason and
    migration impact.
15. Do not silently skip failed tests or claim a build passed without
    executing it.

### Suggested implementation order

``` text
A. Core navigation resolver and compatibility tests
B. Additive database migrations and profile model
C. Navigation declaration contract and lifecycle handler
D. New navigation API and legacy adapter
E. Shared adaptive shell in kit/web-react
F. Enterprise and starter integration
G. Navigation Studio plugin and management API
H. Favorites, recents and command palette
I. MySQL, security, performance and full regression
J. Enable by default and retire legacy renderer
```

------------------------------------------------------------------------

## 16. Final architectural recommendation

Adopt **LASABRO Navigation as a shared framework capability**,
implemented by extending the existing Core menu registry and adding a
reusable shell to the shared React kit.

Create **Navigation Studio as an optional first-party plugin** for
administrative management.

Do not: - Create a competing navigation registry. - Replace the plugin
lifecycle declaration system. - Put menu CRUD into Plugin Manager. -
Build an Enterprise-only navigation implementation. - Treat hidden menu
entries as protected routes. - Force every edition to use the same menu
profile.

Do: - Preserve existing menu codes and plugin ownership. - Add
profile-based organization and role customization. - Keep personal
preferences separate. - Provide a three-area responsive navigation
experience. - Use a command palette for fast discovery. - Migrate
gradually with `/menu` compatibility and regression coverage.

This gives LASABRO a scalable navigation foundation while protecting the
modularity and edition-reuse goals already established in the
repository.

------------------------------------------------------------------------

## Appendix A --- Key source files inspected

The implementation should begin by reviewing these files in the current
working tree:

``` text
README.md
composer.json
package.json

kit/contracts/manifest.schema.json
kit/framework/src/Plugin/Manifest.php
kit/framework/src/Plugin/PluginManager.php
kit/framework/src/Plugin/DeclarationRegistry.php

kit/web-core/src/manifest.ts
kit/web-core/src/permissions.ts
kit/web-react/src/
kit/ui/src/types.ts
kit/ui/src/lib/icons.ts

plugins/core/composer.json
plugins/core/src/CoreServiceProvider.php
plugins/core/src/Models/MenuItem.php
plugins/core/src/Http/Controllers/MenuController.php
plugins/core/src/Services/OrganizationContext.php
plugins/core/src/Support/Declared.php
plugins/core/src/Support/Lasabro/CodeVisibilityHandler.php
plugins/core/src/Support/Lasabro/MenuVisibilityHandler.php
plugins/core/database/migrations/2026_10_14_000005_create_menu_dashboard_audit_tables.php
plugins/core/database/seeders/MenuAndWidgetSeeder.php
plugins/core/resources/permissions.php
plugins/core/routes/api.php

editions/enterprise/web/src/components/SidebarMenu.tsx
editions/enterprise/web/src/layouts/AppLayout.tsx
kit/starter/web/src/components/SidebarMenu.tsx
kit/starter/web/src/layouts/AppLayout.tsx

plugins/*/resources/menu.php
plugins/*/database/seeders/
plugins/plugin-manager/
```

## Appendix B --- Decisions deliberately deferred

The following should not block the first implementation phase, but
require a documented decision before the relevant feature is released:

-   Whether global navigation profiles are edition-specific or supplied
    by each edition's starter configuration.
-   Whether an organization may assign different profiles to individual
    users in addition to roles.
-   Whether Navigation Studio supports profile publishing/approval
    workflows.
-   Whether analytics records individual page visits or only aggregate
    usage.
-   Whether the future command palette searches authorized business
    records in addition to navigation destinations.
-   Whether navigation profiles can be exported/imported between
    organizations.

Until those decisions are made, implement the defaults defined in this
specification and avoid premature complexity.
