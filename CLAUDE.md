<laravel-boost-guidelines>
=== foundation rules ===

# Laravel Boost Guidelines

The Laravel Boost guidelines are specifically curated by Laravel maintainers for this application. These guidelines should be followed closely to ensure the best experience when building Laravel applications.

## Foundational Context

This application is a Laravel application and its main Laravel ecosystems package & versions are below. You are an expert with them all. Ensure you abide by these specific packages & versions.

- php - 8.2
- filament/filament (FILAMENT) - v5
- laravel/framework (LARAVEL) - v12
- laravel/prompts (PROMPTS) - v0
- livewire/livewire (LIVEWIRE) - v4
- laravel/boost (BOOST) - v2
- laravel/mcp (MCP) - v0
- laravel/pail (PAIL) - v1
- laravel/pint (PINT) - v1
- laravel/sail (SAIL) - v1
- pestphp/pest (PEST) - v3
- phpunit/phpunit (PHPUNIT) - v11
- tailwindcss (TAILWINDCSS) - v4

## Skills Activation

This project has domain-specific skills available in `**/skills/**`. You MUST activate the relevant skill whenever you work in that domain—don't wait until you're stuck.

## Conventions

- You must follow all existing code conventions used in this application. When creating or editing a file, check sibling files for the correct structure, approach, and naming.
- Use descriptive names for variables and methods. For example, `isRegisteredForDiscounts`, not `discount()`.
- Check for existing components to reuse before writing a new one.

## Verification Scripts

- Do not create verification scripts or tinker when tests cover that functionality and prove they work. Unit and feature tests are more important.

## Application Structure & Architecture

- Stick to existing directory structure; don't create new base folders without approval.
- Do not change the application's dependencies without approval.

## Frontend Bundling

- If the user doesn't see a frontend change reflected in the UI, it could mean they need to run `npm run build`, `npm run dev`, or `composer run dev`. Ask them.

## Documentation Files

- You must only create documentation files if explicitly requested by the user.

## Replies

- Be concise in your explanations - focus on what's important rather than explaining obvious details.

=== boost rules ===

# Laravel Boost

## Tools

- Laravel Boost is an MCP server with tools designed specifically for this application. Prefer Boost tools over manual alternatives like shell commands or file reads.
- Use `database-query` to run read-only queries against the database instead of writing raw SQL in tinker.
- Use `database-schema` to inspect table structure before writing migrations or models.
- Use `get-absolute-url` to resolve the correct scheme, domain, and port for project URLs. Always use this before sharing a URL with the user.
- Use `browser-logs` to read browser logs, errors, and exceptions. Only recent logs are useful, ignore old entries.

## Searching Documentation (IMPORTANT)

- Always use `search-docs` before making code changes. Do not skip this step. It returns version-specific docs based on installed packages automatically.
- Pass a `packages` array to scope results when you know which packages are relevant.
- Use multiple broad, topic-based queries: `['rate limiting', 'routing rate limiting', 'routing']`. Expect the most relevant results first.
- Do not add package names to queries because package info is already shared. Use `test resource table`, not `filament 4 test resource table`.

### Search Syntax

1. Use words for auto-stemmed AND logic: `rate limit` matches both "rate" AND "limit".
2. Use `"quoted phrases"` for exact position matching: `"infinite scroll"` requires adjacent words in order.
3. Combine words and phrases for mixed queries: `middleware "rate limit"`.
4. Use multiple queries for OR logic: `queries=["authentication", "middleware"]`.

## Artisan

- Run Artisan commands directly via the command line (e.g., `php artisan route:list`). Use `php artisan list` to discover available commands and `php artisan [command] --help` to check parameters.
- Inspect routes with `php artisan route:list`. Filter with: `--method=GET`, `--name=users`, `--path=api`, `--except-vendor`, `--only-vendor`.
- Read configuration values using dot notation: `php artisan config:show app.name`, `php artisan config:show database.default`. Or read config files directly from the `config/` directory.

## Tinker

- Execute PHP in app context for debugging and testing code. Do not create models without user approval, prefer tests with factories instead. Prefer existing Artisan commands over custom tinker code.
- Always use single quotes to prevent shell expansion: `php artisan tinker --execute 'Your::code();'`
  - Double quotes for PHP strings inside: `php artisan tinker --execute 'User::where("active", true)->count();'`

=== php rules ===

# PHP

- Always use curly braces for control structures, even for single-line bodies.
- Use PHP 8 constructor property promotion: `public function __construct(public GitHub $github) { }`. Do not leave empty zero-parameter `__construct()` methods unless the constructor is private.
- Use explicit return type declarations and type hints for all method parameters: `function isAccessible(User $user, ?string $path = null): bool`
- Use TitleCase for Enum keys: `FavoritePerson`, `BestLake`, `Monthly`.
- Prefer PHPDoc blocks over inline comments. Only add inline comments for exceptionally complex logic.
- Use array shape type definitions in PHPDoc blocks.

=== deployments rules ===

# Deployment

- Laravel can be deployed using [Laravel Cloud](https://cloud.laravel.com/), which is the fastest way to deploy and scale production Laravel applications.

=== laravel/core rules ===

# Do Things the Laravel Way

- Use `php artisan make:` commands to create new files (i.e. migrations, controllers, models, etc.). You can list available Artisan commands using `php artisan list` and check their parameters with `php artisan [command] --help`.
- If you're creating a generic PHP class, use `php artisan make:class`.
- Pass `--no-interaction` to all Artisan commands to ensure they work without user input. You should also pass the correct `--options` to ensure correct behavior.

### Model Creation

- When creating new models, create useful factories and seeders for them too. Ask the user if they need any other things, using `php artisan make:model --help` to check the available options.

## APIs & Eloquent Resources

- For APIs, default to using Eloquent API Resources and API versioning unless existing API routes do not, then you should follow existing application convention.

## URL Generation

- When generating links to other pages, prefer named routes and the `route()` function.

## Testing

- When creating models for tests, use the factories for the models. Check if the factory has custom states that can be used before manually setting up the model.
- Faker: Use methods such as `$this->faker->word()` or `fake()->randomDigit()`. Follow existing conventions whether to use `$this->faker` or `fake()`.
- When creating tests, make use of `php artisan make:test [options] {name}` to create a feature test, and pass `--unit` to create a unit test. Most tests should be feature tests.

## Vite Error

- If you receive an "Illuminate\Foundation\ViteException: Unable to locate file in Vite manifest" error, you can run `npm run build` or ask the user to run `npm run dev` or `composer run dev`.

=== laravel/v12 rules ===

# Laravel 12

- CRITICAL: ALWAYS use `search-docs` tool for version-specific Laravel documentation and updated code examples.
- Since Laravel 11, Laravel has a new streamlined file structure which this project uses.

## Laravel 12 Structure

- In Laravel 12, middleware are no longer registered in `app/Http/Kernel.php`.
- Middleware are configured declaratively in `bootstrap/app.php` using `Application::configure()->withMiddleware()`.
- `bootstrap/app.php` is the file to register middleware, exceptions, and routing files.
- `bootstrap/providers.php` contains application specific service providers.
- The `app/Console/Kernel.php` file no longer exists; use `bootstrap/app.php` or `routes/console.php` for console configuration.
- Console commands in `app/Console/Commands/` are automatically available and do not require manual registration.

## Database

- When modifying a column, the migration must include all of the attributes that were previously defined on the column. Otherwise, they will be dropped and lost.
- Laravel 12 allows limiting eagerly loaded records natively, without external packages: `$query->latest()->limit(10);`.

### Models

- Casts can and likely should be set in a `casts()` method on a model rather than the `$casts` property. Follow existing conventions from other models.

=== pint/core rules ===

# Laravel Pint Code Formatter

- If you have modified any PHP files, you must run `vendor/bin/pint --dirty --format agent` before finalizing changes to ensure your code matches the project's expected style.
- Do not run `vendor/bin/pint --test --format agent`, simply run `vendor/bin/pint --format agent` to fix any formatting issues.

=== pest/core rules ===

## Pest

- This project uses Pest for testing. Create tests: `php artisan make:test --pest {name}`.
- The `{name}` argument should not include the test suite directory. Use `php artisan make:test --pest SomeFeatureTest` instead of `php artisan make:test --pest Feature/SomeFeatureTest`.
- Run tests: `php artisan test --compact` or filter: `php artisan test --compact --filter=testName`.
- Do NOT delete tests without approval.

=== filament/filament rules ===

## Filament

- Filament is a Laravel UI framework built on Livewire, Alpine.js, and Tailwind CSS. UIs are defined in PHP via fluent, chainable components. Follow existing conventions in this app.
- Use the `search-docs` tool for official documentation on Artisan commands, code examples, testing, relationships, and idiomatic practices. If `search-docs` is unavailable, refer to https://filamentphp.com/docs.

### Artisan

- Always use Filament-specific Artisan commands to create files. Find available commands with the `list-artisan-commands` tool, or run `php artisan --help`.
- Inspect required options before running, and always pass `--no-interaction`.

### Patterns

Always use static `make()` methods to initialize components. Most configuration methods accept a `Closure` for dynamic values.

Use `Get $get` to read other form field values for conditional logic:

<code-snippet name="Conditional form field visibility" lang="php">
use Filament\Forms\Components\Select;
use Filament\Forms\Components\TextInput;
use Filament\Schemas\Components\Utilities\Get;

Select::make('type')
    ->options(CompanyType::class)
    ->required()
    ->live(),

TextInput::make('company_name')
    ->required()
    ->visible(fn (Get $get): bool => $get('type') === 'business'),

</code-snippet>

Use `Set $set` inside `->afterStateUpdated()` on a `->live()` field to mutate another field reactively. Prefer `->live(onBlur: true)` on text inputs to avoid per-keystroke updates:

<code-snippet name="Reactive field update" lang="php">
use Filament\Schemas\Components\Utilities\Set;
use Illuminate\Support\Str;

TextInput::make('title')
    ->required()
    ->live(onBlur: true)
    ->afterStateUpdated(fn (Set $set, ?string $state) => $set(
        'slug',
        Str::slug($state ?? ''),
    )),

TextInput::make('slug')
    ->required(),

</code-snippet>

Compose layout by nesting `Section` and `Grid`. Children need explicit `->columnSpan()` or `->columnSpanFull()`:

<code-snippet name="Section and Grid layout" lang="php">
use Filament\Schemas\Components\Grid;
use Filament\Schemas\Components\Section;

Section::make('Details')
    ->schema([
        Grid::make(2)->schema([
            TextInput::make('first_name')
                ->columnSpan(1),
            TextInput::make('last_name')
                ->columnSpan(1),
            TextInput::make('bio')
                ->columnSpanFull(),
        ]),
    ]),

</code-snippet>

Use `Repeater` for inline `HasMany` management. `->relationship()` with no args binds to the relationship matching the field name:

<code-snippet name="Repeater for HasMany" lang="php">
use Filament\Forms\Components\Repeater;

Repeater::make('qualifications')
    ->relationship()
    ->schema([
        TextInput::make('institution')
            ->required(),
        TextInput::make('qualification')
            ->required(),
    ])
    ->columns(2),

</code-snippet>

Use `state()` with a `Closure` to compute derived column values:

<code-snippet name="Computed table column value" lang="php">
use Filament\Tables\Columns\TextColumn;

TextColumn::make('full_name')
    ->state(fn (User $record): string => "{$record->first_name} {$record->last_name}"),

</code-snippet>

Use `SelectFilter` for enum or relationship filters, and `Filter` with a `->query()` closure for custom logic:

<code-snippet name="Table filters" lang="php">
use Filament\Tables\Filters\Filter;
use Filament\Tables\Filters\SelectFilter;
use Illuminate\Database\Eloquent\Builder;

SelectFilter::make('status')
    ->options(UserStatus::class),

SelectFilter::make('author')
    ->relationship('author', 'name'),

Filter::make('verified')
    ->query(fn (Builder $query) => $query->whereNotNull('email_verified_at')),

</code-snippet>

Actions are buttons that encapsulate optional modal forms and behavior:

<code-snippet name="Action with modal form" lang="php">
use Filament\Actions\Action;

Action::make('updateEmail')
    ->schema([
        TextInput::make('email')
            ->email()
            ->required(),
    ])
    ->action(fn (array $data, User $record) => $record->update($data)),

</code-snippet>

### Testing

Testing setup (requires `pestphp/pest-plugin-livewire` in `composer.json`):

- Always call `$this->actingAs(User::factory()->create())` before testing panel functionality.
- For edit pages, pass `['record' => $user->id]`, use `->call('save')` (not `->call('create')`), and do not assert `->assertRedirect()` (edit pages do not redirect after save).

<code-snippet name="Table test" lang="php">
use function Pest\Livewire\livewire;

livewire(ListUsers::class)
    ->assertCanSeeTableRecords($users)
    ->searchTable($users->first()->name)
    ->assertCanSeeTableRecords($users->take(1))
    ->assertCanNotSeeTableRecords($users->skip(1));

</code-snippet>

<code-snippet name="Create resource test" lang="php">
use function Pest\Laravel\assertDatabaseHas;

livewire(CreateUser::class)
    ->fillForm([
        'name' => 'Test',
        'email' => 'test@example.com',
    ])
    ->call('create')
    ->assertNotified()
    ->assertHasNoFormErrors()
    ->assertRedirect();

assertDatabaseHas(User::class, [
    'name' => 'Test',
    'email' => 'test@example.com',
]);

</code-snippet>

<code-snippet name="Edit resource test" lang="php">
livewire(EditUser::class, ['record' => $user->id])
    ->fillForm(['name' => 'Updated'])
    ->call('save')
    ->assertNotified()
    ->assertHasNoFormErrors();

assertDatabaseHas(User::class, [
    'id' => $user->id,
    'name' => 'Updated',
]);

</code-snippet>

<code-snippet name="Testing validation" lang="php">
livewire(CreateUser::class)
    ->fillForm([
        'name' => null,
        'email' => 'invalid-email',
    ])
    ->call('create')
    ->assertHasFormErrors([
        'name' => 'required',
        'email' => 'email',
    ])
    ->assertNotNotified();

</code-snippet>

Use `->callAction(DeleteAction::class)` for page actions, or `->callAction(TestAction::make('name')->table($record))` for table actions:

<code-snippet name="Calling actions" lang="php">
use Filament\Actions\Testing\TestAction;

livewire(ListUsers::class)
    ->callAction(TestAction::make('promote')->table($user), [
        'role' => 'admin',
    ])
    ->assertNotified();

</code-snippet>

### Correct Namespaces

- Form fields (`TextInput`, `Select`, `Repeater`, etc.): `Filament\Forms\Components\`
- Infolist entries (`TextEntry`, `IconEntry`, etc.): `Filament\Infolists\Components\`
- Layout components (`Grid`, `Section`, `Fieldset`, `Tabs`, `Wizard`, etc.): `Filament\Schemas\Components\`
- Schema utilities (`Get`, `Set`, etc.): `Filament\Schemas\Components\Utilities\`
- Table columns (`TextColumn`, `IconColumn`, etc.): `Filament\Tables\Columns\`
- Table filters (`SelectFilter`, `Filter`, etc.): `Filament\Tables\Filters\`
- Actions (`DeleteAction`, `CreateAction`, etc.): `Filament\Actions\`. Never use `Filament\Tables\Actions\`, `Filament\Forms\Actions\`, or any other sub-namespace for actions.
- Icons: `Filament\Support\Icons\Heroicon` enum (e.g., `Heroicon::PencilSquare`)

### Common Mistakes

- **Never assume public file visibility.** File visibility is `private` by default. Always use `->visibility('public')` when public access is needed.
- **Never assume full-width layout.** `Grid`, `Section`, `Fieldset`, and `Repeater` do not span all columns by default.
- **Use `Select::make('author_id')->relationship('author', 'name')` for BelongsTo fields.** `BelongsToSelect` does not exist in v4.
- **`Repeater` uses `->schema()`, not `->fields()`.**
- **Never add `->dehydrated(false)` to fields that need to be saved.** It strips the value from form state before `->action()` or the save handler runs. Only use it for helper/UI-only fields.
- **Use correct property types when overriding `Page`, `Resource`, and `Widget` properties.** These properties have union types or changed modifiers that must be preserved:
  - `$navigationIcon`: `protected static string | BackedEnum | null` (not `?string`)
  - `$navigationGroup`: `protected static string | UnitEnum | null` (not `?string`)
  - `$view`: `protected string` (not `protected static string`) on `Page` and `Widget` classes

</laravel-boost-guidelines>

# SusuApp Project Overview

SusuApp is a susu (rotating savings / micro-finance collection) application for the micro-finance industry. It ships on three platforms that must stay in feature parity:

- **Web application (this repository)** — `c:\xampp\htdocs\Projects\SusuApp`. Laravel 12 + Filament v5 + Livewire. Serves users who prefer the web path.
- **Mobile application** — `D:\Mobile\susu-mobile-app`. Expo / React Native (TypeScript, expo-router). Serves field agents (offline-first: local SQLite via WatermelonDB with an outbox/sync queue, so collections work without connectivity) and customers (online). It consumes this Laravel application's API and holds no business logic of its own; offline records carry client-generated UUIDs and replay idempotently through `/api/v1/sync/batch`.
- **Desktop application (offline)** — `D:\Desktop App\susuDesktop`. JavaFX (Java 25, Maven; run with `mvn clean javafx:run`). Serves users who need offline capability: it works against local storage while disconnected and syncs with this Laravel application's API when back online. The Laravel backend remains the source of truth its data reconciles against.

<!-- ogua-family:start — identical in every Ogua repo's CLAUDE.md; edit all six together (see checklist below) -->
## Ogua Product Family

This repo is one of six sites run by **OguSes IT Solutions** (Accra, Ghana). They all link to each other, and this block is the shared reference for every product, where its code lives and what to update when one changes.

| Product | What it is | Web repo (local path · git branch · remote) | Stack | Public site · staff login | Accent colours | Client apps |
|---|---|---|---|---|---|---|
| **OguSes IT Solutions** (company) | Company site and the **product registry** | `C:\xampp\htdocs\Projects\website\oguses-IT-Solutions` · `website-redesign` · `github.com/ogua/OguSes-Website` | Plain PHP + Bootstrap 5 + Gulp SCSS | ogusesitsolutions.com | Indigo `#2541B2` / navy `#1B2A4E` | — |
| **OguaSchoolz** | School management (Basic, Secondary, Tertiary) | `C:\xampp\htdocs\Projects\oguaschoolz` · `main` · `ogua/oguaschoolz` | Laravel 8, Bootstrap 4 (PHP 7.3-compatible) | oguaschoolz.com · `/admin` | Blue `#2E5AAC` | Android `com.ogua.OguaSchoolz`, iOS `id6766593615` |
| **OguaPOS** | Point of sale & inventory | `C:\xampp\htdocs\Projects\POS` · `main` · `ogua/oguapos_v2` | Laravel 12, Filament 5, Tailwind 4 | pos.oguaschoolz.com · `/admin/login`, `/cashier/login` | Green `#1E9E6B` (text `#147F58`) | Desktop `D:\Desktop App\POS`, mobile `D:\Mobile\ogua-pos` |
| **OguaFinance** | Susu, savings, loans & microfinance | `C:\xampp\htdocs\Projects\SusuApp` · `main` · `ogua/Susu` | Laravel 12, Filament 5, Tailwind 4 | finance.oguaschoolz.com · `/admin/login` | Amber gold `#D99A1E` (text `#9C5E14`) | Mobile `D:\Mobile\susu-mobile-app` (branch `mobileapp`), desktop `D:\Desktop App\susuDesktop` (branch `desktopapp`), both on `ogua/Susu` |
| **OguaChurch** | Church management | `C:\xampp\htdocs\Projects\oguachurch` · `main` · `ogua/OguaChurch` | Laravel 12, **Filament 4**, Tailwind 4 | oguachurch.oguaschoolz.com · `/admin/login` | Navy `#0E3C5D` + gold `#BC9842` | Installable PWA; mobile `D:\Mobile\ogua-church` (Expo, branch `church-mobile` on `ogua/OguaChurch`) |
| **OguaCare+** | Hospital & clinic management | `C:\xampp\htdocs\Projects\OguaCare+` · `main` · no remote yet | Laravel 12, Filament 5, stancl/tenancy (one database per hospital), Tailwind 4 | oguacareplus.com · hospitals at `{subdomain}.oguacareplus.com/app`, platform at `/platform` | Emerald `#059669` (text `#047857`) | Mobile `D:\Mobile\oguacare-mobile` |

**Shared services:** SMS through Arkesel (`sms.oguaschoolz.com`), and one Paystack webhook URL shared by every product through the `oguapaymentwebhook` gateway.

### How the products link to each other

- **The registry is the company site.** `includes/config.php`'s `$products` array is the single source of truth (name, category, tagline, accents, `website_url`, `login_url`). `products-feed.php` publishes it as **`https://ogusesitsolutions.com/products.json`** (schema v1). The company site's own nav, footer and product pages read `$products` directly.
- **Every product site reads the feed.** Each Laravel app has `App\Services\OguaFamily` + `config/ogua_family.php` (`feed_url`, this product's `current` slug, and a bundled `fallback` snapshot) + `php artisan ogua-family:refresh` (scheduled daily at 05:00) + the `<x-ogua-family.links>` Blade component. Page requests never call the network: they read the cache, or the fallback. A failed or invalid fetch keeps the old cache, and non-http(s) URLs from the feed are dropped.
- **Where the links show:** a top "Also from Ogua" bar and an "Ogua family" footer column on OguaFinance, OguaChurch and OguaCare+; an "Ogua family" footer strip on OguaPOS; the footer, `/products` page, home solutions section and demo-form options on OguaSchoolz.
- **Schema v1 is a public contract.** Adding fields is safe. Renaming or removing a field means bumping `schema` and updating every consumer, because consumers reject a schema they don't know.

### When a product changes (renamed, new URL, new product, retired)

1. Update the company site's `$products` in `includes/config.php`. For a new product, also update the SCSS accent maps, a hero gradient, an icon, a two-line page file, `sitemap.xml`, and the product count in the copy. The company CLAUDE.md has the full list.
2. Update the `fallback` snapshot in **every** consumer's `config/ogua_family.php`: OguaSchoolz, OguaPOS, OguaFinance, OguaChurch and OguaCare+.
3. Update this block, between the `ogua-family` markers, in all six CLAUDE.md files.
4. Commit in each repo. After deploying the company site, run `php artisan ogua-family:refresh` on each product server.
<!-- ogua-family:end -->

## Cross-Platform Parity Rules

The Laravel backend is the **single source of truth**. All business logic, validation, and data live here; all frontends (web, mobile, desktop) are thin views over it.

1. **Backend-first, logic in one place.** Implement every feature's business rules in shared code — models, Action/Service classes, Form Requests, and policies — never inside a Filament resource, Livewire component, or controller. Both the web UI and the API must call the same underlying class so a change automatically applies to both platforms.
2. **Every feature ships with an API surface.** When adding or changing a feature, expose it via versioned API routes (`routes/api.php`, `/api/v1/...`) using Eloquent API Resources and Sanctum token auth, alongside the Filament/Livewire UI. A feature is not "done" until both the web UI and the API endpoint exist.
3. **Update the client apps in the same work session.** After changing an API endpoint, response shape, or validation rule, apply the matching change in `D:\Mobile\susu-mobile-app` (its API client and affected screens/types) and in `D:\Desktop App\susuDesktop` (its API/sync layer and affected views). If a client change cannot be made now, tell the user explicitly what is pending on that platform.
4. **Never break the API contract silently.** Mobile and desktop releases lag behind the server. Additive changes (new fields, new endpoints) are safe; renaming/removing fields or changing types requires a new API version (`/api/v2/...`) or explicit user approval.
5. **Feature parity checklist** for any user-facing feature:
   - Migration / model / factory
   - Shared Action or Service class + Form Request validation + policy
   - Filament resource / Livewire UI (web)
   - API endpoint + Eloquent API Resource (mobile & desktop)
   - Pest feature tests covering both the web flow and the API endpoint
   - Mobile screen / API client update in `D:\Mobile\susu-mobile-app`
   - Desktop view / API-sync update in `D:\Desktop App\susuDesktop` (including offline local-storage handling and sync behavior for the feature)

## Git Workflow

All three codebases are tracked in the single repo `git@github.com:ogua/Susu.git` so the whole product can be followed from one place:

- **`main`** — this web app (`c:\xampp\htdocs\Projects\SusuApp`).
- **`mobileapp`** — the mobile app (`D:\Mobile\susu-mobile-app`), pushed from its own local clone's `master` branch.
- **`desktopapp`** — the desktop app (`D:\Desktop App\susuDesktop`), pushed from its own local clone's `master` branch.

Each app repo has `origin` set to `git@github.com:ogua/Susu.git` with a push refspec mapping its local `master` to its branch above (e.g. `git push` from the mobile repo lands on `mobileapp`, not `main`). Commit and push in whichever repo you're working in as usual — `git push` targets the right branch automatically. These are independent histories (not merged into `main`); do not attempt to merge `mobileapp`/`desktopapp` into `main` or vice versa without explicit user approval.

**Commit discipline: commit every completed feature or update immediately, in whichever of the three repos it was made, before moving to the next task.** Don't batch unrelated changes into one commit. Write a concise commit message describing the "why". This applies across all three codebases (SusuApp, mobile, desktop) whenever Claude finishes a unit of work in them.
