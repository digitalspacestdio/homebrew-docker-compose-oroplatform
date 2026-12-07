# Oro Platform Coding Rules

Rules for OroPlatform, OroCommerce, OroCRM and Marello projects. The common coding rules apply as well.

**Before You Start:**
- Find the Oro version: `orodc exec composer show oro/platform`. Syntax depends on it: 6.x uses PHP attributes (`#[Config]`, `#[Acl]`, `#[Route]`), 5.1 and older use annotations
- Copy the pattern from `vendor/oro` of the installed version or from an existing project bundle, not from memory. Read the documentation for the same version (`https://doc.oroinc.com/<version>/`)
- Read the README of the bundle you are going to change. If there is none, look at its entities, controllers, configuration and integrations first

**Bundles:**
- Project code lives in the project's own namespace (`Acme\Bundle\{Name}Bundle`), not in `Oro\Bundle\...`
- Register a bundle only in its `Resources/config/oro/bundles.yml`. Do not use `config/bundles.php` or the kernel class
- Every bundle with services needs `DependencyInjection/{Vendor}{Name}Extension` that loads `services.yml`. Without it Oro does not load the services
- Oro reads bundle configuration from `Resources/config/oro/*.yml` (`datagrids.yml`, `acls.yml`, `api.yml`, `api_frontend.yml`, `navigation.yml`, `system_configuration.yml`, `workflows.yml`, `search.yml`, `entity.yml`, ...) and merges it across bundles. Put configuration there, not in the application `config/` directory
- Never edit `vendor/oro`. Customize through service decoration, compiler passes, event listeners, form and datagrid extensions and layout updates. A composer patch is the last resort

**Schema and Data:**
- A schema change needs both: a versioned migration in `Migrations/Schema/vX_Y/` (for existing databases) and the bundle installer `Migrations/Schema/{Bundle}Installer.php` with the same final schema and a higher `getMigrationVersion()` (for new installations)
- Apply migrations only with `orodc exec bin/console oro:platform:update --force` (add `--skip-search-reindexation` when the change does not touch indexed data)
- Never use `doctrine:schema:update`, `doctrine:migrations:*` or manual DDL
- Add fields to Oro entities through a migration with extend options (`oro_options`, `ExtendExtension`), never by changing the vendor entity
- Enum codes and option ids: lowercase letters, digits and underscores only
- Data fixtures: `Migrations/Data/ORM` (always loaded) and `Migrations/Data/Demo/ORM` (demo data). Load them with `orodc exec bin/console oro:migration:data:load --no-interaction` (`--fixtures-type=demo` for demo data). A loaded fixture does not run again: add a new fixture instead of editing an old one
- System configuration is declared in `system_configuration.yml` and read and written through the config manager for the right scope (global, organization, website, user). Do not write to the config tables with SQL. An entity field on a page and a scoped configuration value with a similar name are different things

**Doctrine and Queries:**
- Put queries in repositories and use the QueryBuilder or DQL. Plain SQL needs a reason stated in a comment (for example: bulk export without hydration, a sharded table such as product prices, which needs Oro's shard hint in DQL)
- Result types differ: `getArrayResult()` keeps the PHP type of a mapped field (a date is a `DateTime`), but a computed expression (`COALESCE`, `CASE`, `CAST`, functions), `getScalarResult()` and DBAL queries return strings or `null`. When you turn a field into an expression, every consumer that expects the old type breaks. Convert types inside the repository and cover the query with an integration test that runs it
- Pass array parameters with an explicit type (for example `Connection::PARAM_INT_ARRAY`)
- Lists that users see go through datagrids and `AclHelper`, so access rules apply to the query

**Access Control:**
- Every new controller action, datagrid, navigation item and API resource needs an ACL: `#[Acl]` / `#[AclAncestor]` (annotations before 6.x) or `acls.yml`, and `acl_resource` in the datagrid or menu configuration
- Back-office users and storefront customer users are different entities with separate roles and permissions. Check the change for both when it touches both sides
- The back-office API and the storefront API are configured separately (`api.yml` and `api_frontend.yml`)

**Frontend:**
- Back-office pages use Twig templates. Storefront pages use layout updates in `Resources/views/layouts/{theme}/`; do not render storefront pages with plain Twig controllers
- JavaScript modules are registered in `jsmodules.yml` (`Resources/config/oro/` for the back-office, `Resources/views/layouts/{theme}/config/` for the storefront). Page components extend `oroui/js/app/components/base/component` and implement `dispose()`
- After changing JS or SCSS run a one-time build: `orodc exec bin/console oro:assets:build` (add a theme name to build one theme). **Never run it with `--watch` / `-w` from an agent or a script: watch mode does not exit**
- After adding public files run `orodc exec bin/console oro:assets:install --symlink`
- User-visible text goes to `Resources/translations/messages.en.yml` (`jsmessages.en.yml` for JavaScript) as translation keys, not as strings in code or templates

**Cache and Long-Running Processes:**
- In the `dev` environment Oro rebuilds the container, Twig and YAML configuration by itself. Do not run `cache:clear` after an ordinary code change: it takes minutes. Run it only for stale-cache errors
- Check which environment the application runs in (`ORO_ENV` in `.env-app.local` or `.env-app`). In `prod`, a change in `config/*.yml` or bundle configuration is visible only after `orodc exec bin/console cache:clear`
- The message queue consumer and the websocket server keep the old code in memory. After changing a message processor, a topic or code they use, restart them: `orodc compose restart consumer websocket`
- A change in `search.yml`, website search mapping or indexed fields needs a reindex: `orodc exec bin/console oro:search:reindex` (back-office) or `oro:website-search:reindex` (storefront). A full reindex is slow; use `--class` to reindex one entity

**Tests:**
- Pure logic (resolver, formatter, value object): unit test, `orodc exec bin/phpunit --testsuite=unit` or a path
- Repository query: a test that runs the query on a database and asserts values and PHP types, not only the DQL text
- Entity configuration, ACL, API resource, migration, fixture: functional test (`WebTestCase`, `RestJsonApiTestCase`, data through `loadFixtures()`)
- Functional and Behat tests need the test environment with its own database: `orodc tests install` once (again after new migrations), then `orodc tests bin/phpunit <directory> --filter <TestName>` or `orodc tests bin/behat`. They do not run against the development database
