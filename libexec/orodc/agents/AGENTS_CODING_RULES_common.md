# Common Coding Rules

**🚨 CRITICAL RULE - USE ONLY OFFICIAL COMMANDS:**
- **NEVER invent your own ways to work with OroDC environment** - use ONLY commands described in `orodc help` and documentation
- **ALWAYS check documentation first** - before suggesting any command, verify it exists in `orodc help` or installation guides
- **DO NOT create workarounds** - if something seems difficult, check if there's an official OroDC command for it
- **DO NOT use direct Docker/docker-compose commands** - use OroDC commands instead (e.g., `orodc exec` instead of `docker compose exec`)
- **If command is not documented**: Ask user for guidance instead of inventing your own solution

**Project Rules Come First:**
- Before changing code, read the project's own instructions: `AGENTS.md`, `CLAUDE.md`, `README.md`, `CONTRIBUTING.md`, and the README of the module or bundle you are going to change
- When a project rule and a rule in this file disagree, the project rule wins
- Find out what the project's CI runs (`.gitlab-ci.yml`, `.github/workflows/`, `Makefile`, composer scripts). Those checks decide whether the change is accepted, so they are the checks to run locally

**Verify, Do Not Assume:**
- Before you call a method, service, console command or option, check that it exists in the installed version and check its signature. Read the code in `vendor/` and the documentation for the installed version; do not rely on memory, versions differ
- If the task gives a link, a log or a payload, read it before acting. Use real payloads from the provided documents in tests; never invent them
- Find the cause of a problem before changing code. Do not add fallbacks, retries or `try/catch` blocks that only hide it

**Scope of a Change:**
- Change only what the task needs. No refactoring, renaming or reformatting of code the task does not touch
- Never edit `vendor/` or the files of the framework skeleton. Use the framework's extension points; a composer patch is the last resort
- Follow the project's code standard and its linter configuration (PSR-12 when the project has none). Match the style of the code around your change
- A fix must be complete in its own branch. Do not leave part of it to another branch or merge request that is not merged yet
- When you delete or rename a file, class, service id or config key, search for every reference, including the end of the path (`config/routing.yml`): code and tests often build a path from parts, so a search for the full path misses them

**Quality Gates:**
- Before every push, run the same checks CI runs (code style, static analysis, unit tests), at least on the files you changed. Use the same rule sets and the same strictness as CI: a local shortcut that hides warnings is not a replacement
- Do not hide a failure. No `@SuppressWarnings`, `phpcs:ignore`, `@phpstan-ignore`, new baseline entries, lowered rule levels or skipped tests. Suppressions that already exist in old code are not a permission to add new ones
- Fix the cause instead. Examples: a test class with too many dependencies - move the mock setup into a shared trait or helper used by all tests that need it; a class that is too large or too complex - split it
- If a check fails for a reason your change did not cause, prove it (run the same check on the target branch) and report it. Do not fix it silently in the same change and do not ignore it

**Testing:**
- Bug fix: first write a test that fails on the current code for the reported reason (same exception, same message), then fix. A test that passes before the fix proves nothing
- Never change the expected result of an existing test to make it pass, unless the task is to change that behavior
- Know what CI does not run. Many projects run only unit tests in CI, so a green pipeline says nothing about integration and functional tests. Run those tests locally for the modules you touched
- Do not test a database query only by its text. Run it against a real database in an integration test and assert both the values and the PHP types of the result
- Mocked data must look like real data: same keys, same types. If you do not know the real type of a field, run the real query first
- When you change what a query, API or method returns (a field, an alias, a type), find every consumer and check what each one expects
- `OK` with skipped tests is not a pass. Read the summary, find out why tests were skipped, and say so in the report
- Cover new and changed lines with tests when the project has a coverage gate (for example SonarQube on new code)
- A change with a runtime effect is not done until you have seen it work in the running application (browser or HTTP request), on data that reaches the changed branch of the code and not only the default case

**Database:**
- Change the schema only through the framework's migration mechanism, never by hand
- Use the ORM query builder by default. Use plain SQL only for a clear reason (bulk reads without hydration, a database feature the ORM lacks) and state the reason in a comment next to the query
- Always bind parameters; never build SQL or DQL from input by string concatenation
- No queries inside loops; load in one query and split large `IN (...)` lists into chunks
- A test that writes to the development database uses unique values and removes its rows, also when it fails

**Git:**
- Never commit or push without the user's explicit approval
- No AI attribution in commits, merge requests or comments: no `Co-Authored-By` for an AI tool, no "Generated with ..." line
- Never commit local-only files: agent instructions kept out of the repository, `.env.orodc`, IDE settings, temporary files, database dumps, credentials
- Start a branch from the freshly fetched target branch. If the task does not make the target branch clear, ask
- Rebase with care:
  - when the target branch moved or split the code you changed, take the target version of that file and apply your change again in the place where the code lives now
  - a rebase without text conflicts can still be broken (a duplicated import, a changed signature, a test that mocks the old call). Run the CI checks again after every rebase
  - read what changed under you: `git log -p <old-base>..<new-base> -- <files you touch>`. A field can keep its name and change its meaning
- Force-push only your own branch and only with `--force-with-lease`
- After a push, look at the pipeline. Read the log of the failed job instead of guessing, and compare with the last pipeline of the target branch to tell your failures from the ones that were already there

**Security:**
- Validate input at the boundary; check permissions on every new endpoint, grid and API resource
- No secrets, tokens, customer data or real exports in the repository, in tests or in logs
- Do not expose internal details in error messages shown to users

**Reporting:**
- Say what you verified and how (which commands, which screens), and what you did not run
- Report failures with their output. Do not call a change done when a check is red or was not run
