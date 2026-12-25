# circleCi-dynamic-config

This is the home of the global configuration for [CapSens](https://www.capsens.eu/) project's CircleCI pipelines.

It runs RSpec, handles the assets (Webpacker and Sprockets), and much more.

1. Enable dynamic config for your project in CircleCI (Project Settings > Advanced > Enable dynamic config using setup workflows).
2. Copy the file `config.yml.example` to your project's `.circleci/config.yml`.
3. Choose the appropriate template file (e.g.: `configs/rails_config.yml`).
4. If applicable, copy the file `database.yml.ci.example` (or `database_mysql.yml.ci.example` if you are using the MySQL template file `configs/rails_config_mysql.yml`) to your project's `config/database.yml.ci`.
5. Adapt your `.circleci/config.yml` file with the appropriate parameters (the full list of available parameters can be found inside the template file).
    * The `project-name` config file parameter must match the `username` and `database` variables of the CI database file.
6. Don't forget to activate your project (if necessary) on CircleCI (https://app.circleci.com/projects/project-dashboard/github/CapSens/ => "Set up Project")

## Tests parallelism

You can enable the tests parallelism by providing the `tests-parallelism` variable with a value greater than 1.
It will split the RSpec suite in X smaller pipelines that should really speed up the execution time if your project's tests are slow.
Be careful, as it will spawn **real** containers. So, for example, if you set `tests-parallelism` to 3, each pipeline (commit) running on your project will effectively run 4 pipelines. That leaves that much less spots in the queue for your other projects and other pipelines to run. So, consider this option **ONLY** if this is worth it.

## Optimized specs

`configs/rails_terraform.yml` has an opt-in mode that shortens the `spec` job. Without the flag, the pipeline is unchanged. Enable it in the parameters of `continuation/continue`:

```json
"optimized": true,
"spec-processes": 2
```

What it does:

* Elasticsearch is no longer started, which frees about 1.4 GB of memory for RSpec.
* `save_and_restore_caches` precompiles the assets once and caches them, `spec` restores them. The cache key covers the sources of the assets (assets folders, JavaScript, `config`, `vendor`, lock files) and has no fallback. If the precompilation fails or the cache is missing, a `[warn]` line is printed and RSpec compiles on the fly as before.
* Each test container runs `spec-processes` RSpec processes. Specs are split by timings across all the processes of all the containers. Set it to the vCPU count of `resource-class` (2 for `medium`), and lower it if a process ends with exit status 137 (out of memory).
* The yarn cache is saved under the checksum of `yarn.lock` (it is otherwise saved under the one of `Gemfile.lock` and never matches exactly).

What the application must provide:

1. A test database named after the process in `config/database.yml.ci`. The job stops at once if this is missing and `spec-processes` is above 1:
    ```yaml
    test:
      database: myapp<%= ENV["TEST_ENV_NUMBER"] %>
    ```
    `TEST_ENV_NUMBER` follows the convention of `parallel_tests`: empty for the first process, `2` for the second one.
2. No spec that needs Elasticsearch.
3. A Redis database read from `REDIS_DB`. Process N gets `REDIS_DB + N - 1`, which must stay below 16. An application that only reads `REDIS_URL` shares its Redis between processes.
4. No spec that writes to a fixed path another process could use.
5. If it commits its own `.simplecov`, a `command_name` that includes `TEST_ENV_NUMBER`, otherwise the processes of a container overwrite each other's coverage.

Not supported with `spec-processes` above 1: several databases in the `test` section (the check stops the job), and a project that defines `DATABASE_URL` (every process would use that database, and the check does not see it). Not supported at all yet: Webpacker and Shakapacker, whose digest lives in `tmp/` and is not cached, so every process compiles again in the same folder.

The `Test` step shows the output of all the RSpec processes live, mixed together. It ends with one summary per process, and with the full output of the ones that failed. The output of each process is also stored in the `rspec-logs` artifacts.

`rake assets:precompile` runs with `RAILS_ENV=test` in a job that has neither PostgreSQL nor Redis: an initializer that needs one of them makes it fail, and the gain is lost. If a cached asset is ever wrong, change `caches-base-key`.

Keep `tests-parallelism` at 2 or more: CircleCI only provides historical timings to parallel jobs, the split falls back to file names without them.

## Coverage report

The pipeline collects SimpleCov coverage during the `spec` job. Each parallel test container stores its raw `coverage/.resultset.json` as a CI artifact under `coverage_results/<CIRCLE_NODE_INDEX>/`; these are collated on the intra side to produce the final report. With several RSpec processes per container, the file holds one entry per process (`RSpec-0`, `RSpec-0-2`).

To enable it, add the gem and keep the usual `SimpleCov.start` in your test helper (`spec/spec_helper.rb`):

```ruby
group :test do
  gem "simplecov", require: false
end
```

The CI drops [`support/dot_simplecov`](support/dot_simplecov) at the project root as `.simplecov`, which SimpleCov auto-loads before `SimpleCov.start` to enable branch coverage and groups. Edit it to change the default for every project, or commit your own `.simplecov` to override it per project (the CI never overwrites an existing one).

https://www.capsens.eu/
