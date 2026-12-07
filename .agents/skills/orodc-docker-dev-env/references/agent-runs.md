# Running orodc from Agents and Scripts

Internal reference. Read this when `orodc` runs without a terminal (an AI agent, CI, a script) or when a
command behaves differently from the same command typed by hand. Notes name the orodc version they were
checked on; run `orodc --version` first.

## Without a terminal

- Since 1.3.46 commands work without a TTY and resolve relative PHP file paths.
- Check the output of every command. A failed command may print only its usage line, and a filter such
  as `| tail -1` hides that.

## Arguments with spaces, quotes or special characters

- Some command paths join the arguments into a `bash -c` string (seen on 1.3.46 with
  `orodc bin/console dbal:run-sql "DELETE ... WHERE id = 1"`): quotes are lost, the console gets
  `DELETE` as the SQL and the rest as extra arguments, and parentheses or `|` break the shell.
- For SQL use `orodc psql -c "..."` (or `orodc mysql -e "..."`).
- For anything else with spaces, quotes, `|` or `()`, write a script in the project and run
  `orodc sh script.sh`, or keep the arguments free of these characters (for example, no `|` in
  `--filter`).

## Environment variables

- Host shell variables and `-e` are not passed to the containers. Only the variables listed in the
  compose files reach them.
- To set a variable for one command, set it inside the container:
  `orodc sh -c 'export NAME=value; bin/console ...'` (or `orodc tests sh -c '...'`).
- For test-only values, use the project's local `phpunit.xml` instead.

## Files just written on macOS (mutagen)

- With `DC_ORO_MODE=mutagen` the container sees code through a mutagen sync, which lags behind the host.
- Before running a file you have just written or changed (`orodc sh script.sh`, a new test, a config
  change), run `mutagen sync flush <session>` (`mutagen sync list` shows the session). Without it the
  container can report "No such file" or run the old version.

## Caches in the containers

- The web containers may run the `prod` environment. After changing `config/*.yml`, API config or
  bundle configuration, rebuild its cache (`orodc bin/console cache:clear`, or remove `var/cache/prod`
  with a script run through `orodc sh`), otherwise the browser and console keep the old configuration.

## Oro functional tests

- Install the test application once with `orodc tests install`, then run
  `orodc tests bin/phpunit --no-coverage <dir> --filter <TestName>`.
- Before 1.3.49 a `*.php` argument is passed to PHP itself (`orodc tests bin/phpunit X.php` becomes
  `php tests ...`, "Could not open input file: tests"): pass the test directory and `--filter`.
- Before 1.3.48 `orodc tests install` could report success while `oro:install` failed.
- "You must install an application in the test environment" while `orodc tests install` says it is
  installed: the test containers may point to another database than the one that was installed (for
  example after installing with a newer orodc). Compare `orodc tests sh -c 'env | grep ORO_DB'` with the
  databases from `orodc psql -c '\l'`. Upgrade orodc, or set `ORO_DB_URL` and `ORO_DB_DSN` to the
  installed test database inside `orodc tests sh -c '...'` for each run.
- A missing `var/cache/test/doctrine/orm/Proxies/__CG__*.php` file: run
  `orodc tests bin/console cache:clear` (with the same variables as the test run) and retry.
