# BC Esports backend

Ruby on Rails API for the Belgium Campus Esports platform. The React/Vite frontend lives in a separate repository and will consume this backend's API.

The repository already contains the initial Rails application. This setup builds on that scaffold. Rocket League is the first planned game; the esports database tables and feature endpoints are still to be implemented.

## Requirements

| Tool | Version / purpose |
| --- | --- |
| Ruby | **3.4.11**, defined in `.ruby-version` and checked by Bundler |
| Bundler | **2.6.9**, recorded in `Gemfile.lock` |
| Rails | **8.1.4**, installed by `bundle install` |
| PostgreSQL | **15+**; local setup verified with PostgreSQL 16 |
| libpq development headers | Needed for the PostgreSQL gem |
| libvips | Used by the existing image-processing dependency |
| Git | Clone, branch and contribute to the project |

The Windows setup below uses **WSL2 with Ubuntu 24.04**. Run backend commands inside Ubuntu. Node.js, npm and Vite are needed for the separate frontend, not to start this Rails application. Docker is optional; the included Dockerfile is for production and is not used by these local instructions.

## 1. Prepare Ubuntu

On Windows, install WSL from PowerShell if it is not already available:

```powershell
wsl --install --distribution Ubuntu-24.04
```

Restart Windows if requested, open Ubuntu, and complete its username/password prompts. Keep your checkout in the Linux filesystem, for example `~/projects`, and open it in VS Code using the Microsoft WSL extension.

Inside Ubuntu, install the system dependencies:

```bash
sudo apt-get update
sudo apt-get install -y build-essential rustc libssl-dev libyaml-dev zlib1g-dev \
  libgmp-dev libreadline-dev libffi-dev pkg-config libpq-dev postgresql \
  postgresql-contrib libvips-tools curl git
```

Install Ruby through a version manager. These commands use Mise, as in the [Rails installation guide](https://guides.rubyonrails.org/install_ruby_on_rails.html):

```bash
curl https://mise.run | sh
```

Add this line once to `~/.bashrc`, then open a new Ubuntu terminal:

```bash
eval "$(~/.local/bin/mise activate bash)"
```

Install the project versions:

```bash
~/.local/bin/mise use --global ruby@3.4.11
gem install bundler --version 2.6.9 --no-document
ruby --version
bundle --version
```

If Ruby is not found after installation, open a new Ubuntu terminal or run `source ~/.bashrc`.

## 2. Clone and configure local PostgreSQL

```bash
mkdir -p ~/projects
cd ~/projects
git clone https://github.com/Fourie-c0der/esports-hub-backend.git
cd esports-hub-backend
sudo service postgresql start
```

The existing development/test configuration uses a local PostgreSQL socket. With no explicit database username, PostgreSQL uses your Ubuntu username. Create the matching role once:

```bash
sudo -u postgres createuser --createdb "$(whoami)"
```

If PostgreSQL says that role already exists, keep it and continue after checking that it has permission to create development databases. Do not recreate an existing role or use the PostgreSQL superuser as the application account.

For a local connection check:

```bash
psql --dbname postgres --command 'SELECT current_user, current_database();'
```

The default application database names in `config/database.yml` are:

- Development: `esports_hub_backend_development`
- Test: `esports_hub_backend_test`

Use local development/test databases for these commands. Team-wide environment-based connection configuration is tracked separately in [issue #13](https://github.com/Fourie-c0der/esports-hub-backend/issues/13). Keep real credentials out of Git; Rails does not automatically load `.env` files with the current dependencies.

## 3. Install the bundle and prepare the application

From the backend folder:

```bash
bundle install
bin/setup --skip-server
bundle exec rails --version
```

`bin/setup --skip-server` checks/installs the bundle and runs `db:prepare` without starting a server. It uses development mode by default and accepts only development or test environments. It preserves existing logs and temporary files. The existing `--reset` option deletes/recreates the selected environment's database; use it only when you deliberately want to discard local data.

To check test-environment setup explicitly:

```bash
RAILS_ENV=test bin/setup --skip-server
```

The current primary application database has no esports migrations or tables. Preparing an empty database does not install the supplied SQL schema. Its Rails migrations are tracked in [issue #14](https://github.com/Fourie-c0der/esports-hub-backend/issues/14).

## 4. Start and verify Rails

```bash
bin/dev --binding 127.0.0.1 --port 3000
```

Leave this terminal open. From another terminal, check the existing Rails health route:

```bash
curl -i http://127.0.0.1:3000/up
```

Expected: **HTTP 200** and Rails' HTML health page. `/up` checks application boot; it does not query PostgreSQL or return an esports JSON response. There is no application route for `/` yet. Press **Ctrl+C** in the server terminal to stop Rails.

Verify the database separately through Rails:

```bash
bin/rails runner 'puts ActiveRecord::Base.connection.select_value("SELECT 1")'
RAILS_ENV=test bin/rails runner 'puts ActiveRecord::Base.connection.select_value("SELECT 1")'
```

Each command should print `1`. Check eager loading and API-only configuration with:

```bash
bin/rails zeitwerk:check
bin/rails runner 'puts Rails.application.config.api_only'
```

The configuration check should print `true`. The application uses `ActionController::API`; business controllers, models and JSON endpoints will be added in later issues.

## Project structure

| Location | Purpose |
| --- | --- |
| `app/controllers/` | Request handling; currently the API base controller |
| `app/models/` | ActiveRecord models; currently the base model |
| `config/application.rb` | Shared configuration, including `config.api_only = true` |
| `config/environments/` | Development, test and production settings |
| `config/database.yml` | PostgreSQL connections for each environment |
| `config/routes.rb` | Routes; currently the built-in `/up` route |
| `db/` | Seeds and generated database files; no primary esports migrations yet |
| `test/` | Rails test structure and helper; feature tests are still to be added |
| `bin/setup`, `bin/dev`, `bin/rails` | Local setup, server and Rails commands |
| `.github/workflows/ci.yml` | Existing lint, security and test jobs |

## Checks and current limits

```bash
bundle check
bin/rubocop
```

The existing CI test command is `bin/rails db:test:prepare test`. At this initial stage it fails because the primary `db/schema.rb` has not been generated by migrations. Do not disable PostgreSQL support or invent esports tables to hide that dependency. The migration work in #14 and automated verification in #19 must establish the full database/test workflow.

Security scans are available through `bin/brakeman --no-pager` and `bin/bundler-audit`. Keep security findings visible and review dependency updates separately; this setup does not upgrade the locked gems.

The `.gitignore` protects new environment files, keys, logs and generated cache. Ignore rules do not remove files already tracked in Git. This repository's existing tracked key, logs and cache require maintainer cleanup; do not reuse the exposed key for shared credentials. Local development boot works without that key. Request any required private configuration from the maintainer.

## Troubleshooting

- **`connection refused` / missing PostgreSQL socket:** run `sudo service postgresql start`, then check `pg_lsclusters`.
- **`role ... does not exist`:** create the PostgreSQL role matching your Ubuntu username as described above.
- **Bundler reports a different Ruby version:** activate Ruby 3.4.11, open a new terminal and rerun `bundle check`.
- **`pg` native extension fails:** install `libpq-dev` and the build tools, then rerun `bundle install`.
- **libvips cannot be loaded:** install `libvips-tools`.
- **Port 3000 is in use:** stop your other Rails terminal or choose a free port with `bin/dev --port 3001`.

Before committing, review `git status` and stage only your intended changes. The existing repository tracks generated runtime files, so local startup can mark them modified even with ignore rules. Use a personal feature branch and submit a PR linked to your issue for team review.
