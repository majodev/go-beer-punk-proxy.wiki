# Walkthrough: go-beer-punk-proxy 

- [Walkthrough: go-beer-punk-proxy](#walkthrough-go-beer-punk-proxy)
	- [Our goal](#our-goal)
	- [Ressources](#ressources)
	- [0. Checkout & Setup VSCode](#0-checkout--setup-vscode)
	- [1. API Spec](#1-api-spec)
	- [2. ERM Spec](#2-erm-spec)
	- [3. Types and models](#3-types-and-models)
	- [4. Implement handlers / TDD](#4-implement-handlers--tdd)
	- [5. Running/debugging the compiled binary locally](#5-runningdebugging-the-compiled-binary-locally)
	- [6. Posting beers from an admin route](#6-posting-beers-from-an-admin-route)
	- [7. Preemptive scheduling](#7-preemptive-scheduling)
	- [8. Going Live / Ops (docs only)](#8-going-live--ops-docs-only)

This is a (guided) walkthrough of a typical dev workflow with [allaboutapps/go-starter](https://github.com/allaboutapps/go-starter).

## Our goal
We are going to reimplement the [Beer PUNK API v2 🍺🍻](https://punkapi.com/documentation/v2) (and protect its routes with our default OAuth2 flow).

## Ressources
The source-code of this project is available at [majodev/go-beer-punk-proxy](https://github.com/majodev/go-beer-punk-proxy). However, we expect you to start from scratch with a brand new cloned/forked go-starter project and write (or copy) the referenced files in the upcoming sections yourself.

If you have questions about the general setup, ensure you visit our **[allaboutapps/go-starter FAQ](https://github.com/allaboutapps/go-starter/wiki/FAQ)**. Otherwise, feel free to raise an issue at [majodev/go-beer-punk-proxy/issues](https://github.com/majodev/go-beer-punk-proxy/issues).

It's recommended to clone this wiki (*yes, separately, it does not come with the main repo!*) by issuing `git clone https://github.com/majodev/go-beer-punk-proxy.wiki.git`. Through that, you also get a copy of the `_walkthrough/**` directory which holds all files used in the next sections.

Additionally the completed service is available at [beer-workshop-dev.allaboutapps.at](https://beer-workshop-dev.allaboutapps.at/documentation/) for you to play around with.

## 0. Checkout & Setup VSCode

[go-starter: Quickstart](https://github.com/allaboutapps/go-starter#quickstart)

> Running on Windows? WSL2 setup done? No, then head to [FAQ: WSL2 (Windows only)](https://github.com/allaboutapps/go-starter/wiki/FAQ#wsl2-windows-only).

```bash
# Windows WSL 2 specific:
# ensure you are at ~ (not in /mnt/c) in your WSL2 environment
# ensure git is installed and your config is also set in the WSL2 environment
# apt-get install git

# ---

# See https://github.com/allaboutapps/go-starter#quickstart
# Let's setup a brand new go-starter project!
git clone https://github.com/allaboutapps/go-starter.git go-beer-punk-proxy

cd go-beer-punk-proxy

# Throw away the original remote, feel free to also add your GitHub remote then
git remote -v
git remote rm origin

code . # (however, please don't attach to your devcontainer yet however - it's easier to see any Docker related errors directly in your terminal)

./docker-helper.sh --up

# You are now attached to the container in an interactive shell (exit via CMD+D).

# It will be easier if we all use the **same** modulename, but you may customize it of course (you will need to slightly adapt some go import paths when copying over our files)
make set-module-name
# github.com/majodev/go-beer-punk-proxy

# Fully initialize the project, build it, test it.
make all
```

You may now attach to the devContainer through VSCode. See this guide: [FAQ: How does our VSCode setup work?](https://github.com/allaboutapps/go-starter/wiki/FAQ#how-does-our-vscode-setup-work)

[![vscode](https://public.allaboutapps.at/go-beer-punk-proxy/vscode.png)](https://public.allaboutapps.at/go-beer-punk-proxy/vscode.png)

**Showcase**:
* `./docker-helper.sh --up`, **`make all`**, `make`, `make test`, **`make help`**
* Inspect `Dockerfile` and `docker-compose.yml`
* Check VSCode test and debug support
* [FAQ: Why do we need to use Docker containers / VSCode devContainers for local development?](https://github.com/allaboutapps/go-starter/wiki/FAQ#why-do-we-need-to-use-docker-containers--vscode-devcontainers-for-local-development)
* [FAQ: I don't understand the projects' directory layout!](https://github.com/allaboutapps/go-starter/wiki/FAQ#i-dont-understand-the-projects-directory-layout)
* [FAQ: Your Makefile is massive, I don't understand.](https://github.com/allaboutapps/go-starter/wiki/FAQ#your-makefile-is-massive-i-dont-understand)
* **Completion criteria**: 
  * `make all` works in your Docker container (which you are attached to).
  * VSCode is attached to your Docker container.
  * Code Completion (go tools are installed) and executing a test through VSCode works

## 1. API Spec

> See our defined dev workflow at [FAQ: How does our dev workflow work? - 1. API specification (Swagger-first)](https://github.com/allaboutapps/go-starter/wiki/FAQ#1-api-specification-swagger-first) and the whole [FAQ: Swagger](https://github.com/allaboutapps/go-starter/wiki/FAQ#swagger) section.

First, we are going to spec this new api through OpenAPI v2 / Swagger files.

[![swagger](https://public.allaboutapps.at/go-beer-punk-proxy/swagger.png)](https://public.allaboutapps.at/go-beer-punk-proxy/swagger.png)

**Showcase:**
* Type (or copy/paste if you are lazy) from the following urls (or from this wiki's `/_walkthrough/01_api_spec/**`) to the respective spot in your project:
  * [`/docs/beers.json`](https://github.com/majodev/go-beer-punk-proxy/blob/dev/docs/beers.json): a dump of what punkapi_v2 sends
  * [`/api/definitions/beers.yml`](https://github.com/majodev/go-beer-punk-proxy/blob/dev/api/definitions/beers.yml): OpenAPI v2 / swagger data spec, mostly generated from `beers.json` via [quicktype.io](https://quicktype.io/)
  * [`/api/paths/beers.yml`](https://github.com/majodev/go-beer-punk-proxy/blob/dev/api/paths/beers.yml): OpenAPI v2 / Swagger path spec
* `make swagger`, `make watch-swagger` (interactive changes), `make` (will yield that these routes are not implemented yets)
* Try to add errors into your definitions or path files and see how `make swagger` behaves
* **Inspect the auto-generated `/internal/types`**
* **Completion criteria**: Head to your [local swagger UI at localhost:8081](http://localhost:8081) and check if all 3 routes are available there:
  * GET /api/v1/beers
  * GET /api/v1/beers/{id}
  * GET /api/v1/beers/random

## 2. ERM Spec

> See our defined dev workflow at [FAQ: How does our dev workflow work? - 2. ERM specification and migrations (SQL-first)](https://github.com/allaboutapps/go-starter/wiki/FAQ#2-erm-specification-and-migrations-sql-first)

We will need a place for the beers in our database, thus we are going to add a `beers` table through a migration.

[![schema](https://public.allaboutapps.at/go-beer-punk-proxy/schema.png)](https://public.allaboutapps.at/go-beer-punk-proxy/schema.png)

```bash
sql-migrate new create-beers
# Created migration migrations/20201105145136-create-beers.sql
```

**Showcase:**
* Type (or copy/paste if you are lazy) from the following urls (or from this wiki's `/_walkthrough/02_erm_spec/**`) to the respective spot in your project:
  * [`/migrations/20201105145136-create-beers.sql`](https://github.com/majodev/go-beer-punk-proxy/blob/dev/migrations/20201105145136-create-beers.sql): a new database migration, adds the `beers` table
* `make sql`, `make watch-sql` (interactive changes)
* **Inspect the auto-generated `/internal/models`**
* Toy around with VSCode pgFormatter (try to format your `migration.sql` file badly) and try to make errors to see how `make sql` behaves (checkout our sql related make targets (`make help | grep sql`))
* [FAQ: What's in your /migrations?](https://github.com/allaboutapps/go-starter/wiki/FAQ#whats-in-your-migrations)
* **Completion criteria**: 
  * Ensure `make` and `make test` execute successfully.
  * You may try `psql spec` and `SELECT * FROM beers;` to see if the model got actually applied (there will be 0 rows).


## 3. Types and models

> See our defined dev workflow at [FAQ: How does our dev workflow work? - 3. Types and models](https://github.com/allaboutapps/go-starter/wiki/FAQ#3-types-and-models)

We will now (in a TDD driven manner) try to validate that the generated SQLBoiler models and go-swagger types work as expected.

[![vscode_debug_test](https://public.allaboutapps.at/go-beer-punk-proxy/vscode_debug_test.png)](https://public.allaboutapps.at/go-beer-punk-proxy/vscode_debug_test.png)

**Showcase:**
* Type (or copy/paste if you are lazy) from the following urls (or from this wiki's `/_walkthrough/03_types_and_models/**`) to the respective spot in your project:
  * [`/internal/data/beers.go`](https://github.com/majodev/go-beer-punk-proxy/blob/dev/internal/data/beers.go): [quicktype.io](https://quicktype.io/) generated (un-)marshaling of `/docs/beers.json`. we use that to ...
  * [`/internal/data/upsertable_beers.go`](https://github.com/majodev/go-beer-punk-proxy/blob/dev/internal/data/upsertable_beers.go): ... try to load our beers into our database `/models` ...
  * [`/internal/data/marshal_beers.go`](https://github.com/majodev/go-beer-punk-proxy/blob/dev/internal/data/marshal_beers.go): ... and we will try to marshal database stored beers into the generated `/types`.
  * [`/internal/data/upsertable_beers_test.go`](https://github.com/majodev/go-beer-punk-proxy/blob/dev/internal/data/upsertable_beers_test.go) automated testing for above logic
  * [`/internal/data/marshal_beers_test.go`](https://github.com/majodev/go-beer-punk-proxy/blob/dev/internal/data/marshal_beers_test.go) automated testing for above logic
* `make`, **`make test`**
* Inspect code and ensure all tests execute as expected.
* VSCode test debugging
* [FAQ: Why should I use this?](https://github.com/allaboutapps/go-starter/wiki/FAQ#why-should-i-use-this)
* **Completion criteria**: 
  * Ensure `make` and `make test` work (with the new test files)
  * Execute a **single** one of the above tests via VSCode (go test runs automatically in `-v` verbose mode there) and copy the integresql database name that got used.
    * e.g. the test logs: `upsertable_beers_test.go:18: WithTestDatabase: "integresql_test_7f74ebb2bc5c148cc943fb12e6fc4685_643"`
    * `psql integresql_test_7f74ebb2bc5c148cc943fb12e6fc4685_643`
    * `SELECT id, name FROM beers ORDER BY id;` should show you all the beers your upserted in your test.

## 4. Implement handlers / TDD

> See our defined dev workflow at [FAQ: How does our dev workflow work? - 4. Implement handlers / TDD](https://github.com/allaboutapps/go-starter/wiki/FAQ#4-implement-handlers--tdd)

We will implement and test the actual beer handlers we have specced and use the models/types we have generated and already tested.

For this we will:
* add a new route group to our server and apply the (O)Auth middleware for it
* make beers available in all integration tests that utilize test DBs by configuring our [IntegreSQL](https://github.com/allaboutapps/integresql) template database creation mechanism.
* implement the handlers
* test the handlers

You need to make the following changes to some `*.go` files:

```go
// File: internal/api/server.go
// https://github.com/majodev/go-beer-punk-proxy/blob/dev/internal/api/server.go
type Router struct {
	// [...]
    APIV1Beers *echo.Group
    // [...]
}
// [...]

// File: internal/api/router/router.go
// https://github.com/majodev/go-beer-punk-proxy/blob/dev/internal/api/router/router.go
	// [...]
	// Your other endpoints, typically secured by bearer auth, available at /api/v1/**
	APIV1Beers: s.Echo.Group("/api/v1/beers", middleware.Auth(s)),
	// [...]

// File: internal/test/test_database.go
// https://github.com/majodev/go-beer-punk-proxy/blob/dev/internal/test/test_database.go
	// [...]
	// we will compute a db template hash over the following dirs/files
	// [...]
	beersJSONFile = filepath.Join(pUtil.GetProjectRootDir(), "/docs/beers.json")
	// [...]

func initTestDatabaseHash(t *testing.T) {
	// [...]
	h, err := util.GetTemplateHash(migDir, fixFile, selfFile, beersJSONFile)
	// [...]
}
// [...]
func insertFixtures(ctx context.Context, t *testing.T, db *sql.DB) error {
	// [...]
	beers, err := data.GetUpsertableBeerModels()

	if err != nil {
		return err
	}

	for _, beer := range beers {
		if err := beer.Insert(ctx, tx, boil.Infer()); err != nil {
			if err := tx.Rollback(); err != nil {
				return err
			}

			return err
		}
	}

	// Typically we do not use serial ids (auto-incrementing), resetting the sequence after bulk-importing is neccessary
	// https://stackoverflow.com/questions/4448340/postgresql-duplicate-key-violates-unique-constraint/21639138
	_, err = tx.ExecContext(ctx, `SELECT setval('beers_id_seq', (SELECT MAX(id) FROM beers)+1);`)

	if err != nil {
		return err
	}
	// [...]
}
// [...]
```

[![vscode_handlers_test](https://public.allaboutapps.at/go-beer-punk-proxy/vscode_handlers_test.png)](https://public.allaboutapps.at/go-beer-punk-proxy/vscode_handlers_test.png)

**Showcase:**
* New OAuth2 protected route group and autoload beers to test-dbs (see above)
* Type (or copy/paste if you are lazy) from the following urls (or from this wiki's `/_walkthrough/04_implement_handlers_tdd/**`) to the respective spot in your project:
  * [`/internal/api/handlers/beers/get_beers.go`](https://github.com/majodev/go-beer-punk-proxy/blob/dev/internal/api/handlers/beers/get_beers.go) GET /api/v1/beers implementation
  * [`/internal/api/handlers/beers/get_beer.go`](https://github.com/majodev/go-beer-punk-proxy/blob/dev/internal/api/handlers/beers/get_beer.go) GET /api/v1/beers/{id} implementation
  * [`/internal/api/handlers/beers/get_random_beer.go`](https://github.com/majodev/go-beer-punk-proxy/blob/dev/internal/api/handlers/beers/get_random_beer.go) GET /api/v1/beers/random implementation
  * [`/internal/api/handlers/beers/get_beers_test.go`](https://github.com/majodev/go-beer-punk-proxy/blob/dev/internal/api/handlers/beers/get_beers_test.go) GET /api/v1/beers integration testing
  * [`/internal/api/handlers/beers/get_beer_test.go`](https://github.com/majodev/go-beer-punk-proxy/blob/dev/internal/api/handlers/beers/get_beer_test.go) GET /api/v1/beers/{id} integration testing
  * [`/internal/api/handlers/beers/get_random_beer_test.go`](https://github.com/majodev/go-beer-punk-proxy/blob/dev/internal/api/handlers/beers/get_random_beer_test.go) GET /api/v1/beers/random integration testing
* **`make`**, `make go-generate`, **`make test`**
* [FAQ: Most tests use `WithTestServer`, whats that?](https://github.com/allaboutapps/go-starter/wiki/FAQ#most-tests-use-withtestserver-whats-that)
* [FAQ: What are `.golden` files? What is snapshot testing?](https://github.com/allaboutapps/go-starter/wiki/FAQ#what-are-golden-files-what-is-snapshot-testing)
* [FAQ: How does IntegreSQL assign test-databases? How does it know about changes to my migrations / fixtures?](https://github.com/allaboutapps/go-starter/wiki/FAQ#how-does-integresql-assign-test-databases-how-does-it-know-about-changes-to-my-migrations--fixtures)
* **Completion criteria**: 
  * Ensure `make` and `make test` work (with the new test files)
  * Debug the new tests to see how our integration testing ([*blackbox testing*](https://github.com/allaboutapps/go-starter/wiki/FAQ#blackbox-testing)) of our endpoints actually works.
  * Ensure not implemented errors (previously via `make info`) are now away
  * Investigate the created snapshots (`.golden` files)
  * `Toogle code coverage` in VSCode via the command line palette within `internal/api/handlers/beers` package to see if we still need to increase the test coverage there.

## 5. Running/debugging the compiled binary locally

We now have tested our new endpoints, let's run our server!

The only thing that's still missing currently is a way to seed (upsert) the beers into our actual `development` database from the compiled `app` binary. This binary is going to be the entrypoint of the final [`Dockerfile` (stage `app`)](https://github.com/majodev/go-beer-punk-proxy/blob/dev/Dockerfile#L227)).

You need to do the following change to a single `*.go` file:

```go
// File: cmd/db_seed.go
// https://github.com/majodev/go-beer-punk-proxy/blob/dev/cmd/db_seed.go
func applyFixtures() error {
	// [...]
	beers, err := data.GetUpsertableBeerModels()

	if err != nil {
		return err
	}

	for _, beer := range beers {
		if err := beer.Upsert(ctx, tx, true, nil, boil.Infer(), boil.Infer()); err != nil {
			if err := tx.Rollback(); err != nil {
				return err
			}

			return err
		}
	}

	// Typically we do not use serial ids (auto-incrementing), resetting the sequence after bulk-importing is neccessary
	// https://stackoverflow.com/questions/4448340/postgresql-duplicate-key-violates-unique-constraint/21639138
	_, err = tx.ExecContext(ctx, `SELECT setval('beers_id_seq', (SELECT MAX(id) FROM beers)+1);`)

	if err != nil {
		return err
	}

	// [...]
}
```

Do the following to start the server via the compiled `app` binary and automatically migrate up the `development` database and seed all fixtures.
```bash
make # compile up
app --help
app server --migrate --seed # or "app db migrate && app db seed && app server"
```

[![vscode_running](https://public.allaboutapps.at/go-beer-punk-proxy/vscode_running.png)](https://public.allaboutapps.at/go-beer-punk-proxy/vscode_running.png)

[![swagger_exe](https://public.allaboutapps.at/go-beer-punk-proxy/swagger_exe.png)](https://public.allaboutapps.at/go-beer-punk-proxy/swagger_exe.png)

**Showcase:**
* Migrate and seed beers into our `development` database through our `app` binary (see above)
* [FAQ: How can I authenticate my user though Swagger-UI?](https://github.com/allaboutapps/go-starter/wiki/FAQ#how-can-i-authenticate-my-user-though-swagger-ui)
* [FAQ: Why are you using separate spec, integresql_* and development PostgreSQL databases while developing locally?](https://github.com/allaboutapps/go-starter/wiki/FAQ#why-are-you-using-separate-spec-integresql_-and-development-postgresql-databases-while-developing-locally)
* [FAQ: Should I use sql-migrate up or app db migrate or app server --migrate?](https://github.com/allaboutapps/go-starter/wiki/FAQ#should-i-use-sql-migrate-up-or-app-db-migrate-or-app-server---migrate)
* [FAQ: I need to deploy this on top of docker-compose!](https://github.com/allaboutapps/go-starter/wiki/FAQ#i-need-to-deploy-this-on-top-of-docker-compose)
* **Completion criteria**: 
  * Ensure **`app server --migrate --seed`** works. Try out `app --help` for other options.
  * You will need to [authenticate a user](https://github.com/allaboutapps/go-starter/wiki/FAQ#how-can-i-authenticate-my-user-though-swagger-ui) through the Swagger UI, use the following endpoints:
    * `POST /api/v1/auth/register`, Payload: `{"password": "pass", "username": "user@example.com"}`
    * `POST /api/v1/auth/login`, Payload: `{"password": "pass", "username": "user@example.com"}`
    * Then copy/paste the `Bearer` token into your Swagger UI Authorize Dialog (see [FAQ](https://github.com/allaboutapps/go-starter/wiki/FAQ#how-can-i-authenticate-my-user-though-swagger-ui))
    * *Note*: the default go-starter project does not enforce any password requirements yet, that's up to you.
  * Try to successfully get beers 🍻, a single beer 🍺, a random beer 🍺 through the [local swagger UI at localhost:8081](http://localhost:8081) (requires your app server to be running).
  * Locally debug a call triggered from Swagger-UI by running the service via VSCode
  * Try out `POST /api/v1/auth/forgot-password` via your locally hosted [mailhog](https://github.com/mailhog/MailHog) on http://localhost:8025/ by locally starting the `app` server via `SERVER_MAILER_TRANSPORTER=SMTP app server` (no emails are actually sent).
  * Take a look into the `development` database by issuing `psql` and `SELECT id, name FROM beers ORDER BY id;`.
  * Try to get the whole service running in a production like docker-compose environment *locally*. See [FAQ: I need to deploy this on top of docker-compose!](https://github.com/allaboutapps/go-starter/wiki/FAQ#i-need-to-deploy-this-on-top-of-docker-compose).

## 6. Posting beers from an admin route

Let's allow to `POST` to `/api/v1/admin/beers` to add new beers into our database. We only want to allow that for an administration user (management key auth) and will thus bypass our typical OAuth flow...

```go
// File: internal/api/server.go
type Router struct {
	// [...]
	APIV1Admin *echo.Group
	// [...]
}

// File: internal/api/router/router.go
APIV1Admin: s.Echo.Group("/api/v1/admin", echoMiddleware.KeyAuthWithConfig(echoMiddleware.KeyAuthConfig{
			KeyLookup: "query:mgmt-secret",
			Validator: func(key string, c echo.Context) (bool, error) {
				return key == s.Config.Management.Secret, nil
			},
		})),


// File: internal/test/helper_request.go
// Optional for testing basePayload overwrites only

// Deep copies GenericPayload (map[string]interface{})
// Supports nested GenericPayload and []GenericPayload
// Based on ideas from https://stackoverflow.com/questions/23057785/how-to-copy-a-map
func (g GenericPayload) Copy() GenericPayload {
	cp := make(GenericPayload)
	for k, v := range g {
		if vm, ok := v.(GenericPayload); ok {
			cp[k] = vm.Copy()
		} else if vm, ok := v.([]GenericPayload); ok {
			slice := make([]GenericPayload, 0, len(vm))
			for _, vv := range vm {
				slice = append(slice, vv.Copy())
			}
			cp[k] = slice
		} else {
			// Note that we expect this to be a copyable primitive type
			cp[k] = v
		}
	}
	return cp
}
```

**Showcase:**
* Implement the `POST /api/v1/admin/beers` endpoint, so we can actually add something to the database from a REST endpoint.
* Type (or copy/paste if you are lazy) from the following urls (or from this wiki's `/_walkthrough/06_posting_beers_as_admin/**`) to the respective spot in your project. These are the most important ones:
  * [`/api/definitions/admin.yml`](https://github.com/majodev/go-beer-punk-proxy/blob/dev/api/definitions/admin.yml) Data spec for posting beers
  * [`/api/paths/admin.yml`](https://github.com/majodev/go-beer-punk-proxy/blob/dev/api/paths/admin.yml) Path spec for posting beers
  * [`/internal/api/handlers/admin/post_beer.go`](https://github.com/majodev/go-beer-punk-proxy/blob/dev/internal/api/handlers/admin/post_beer.go) Post beers implementation
  * [`/internal/api/handlers/admin/post_beer_test.go`](https://github.com/majodev/go-beer-punk-proxy/blob/dev/internal/api/handlers/admin/post_beer_test.go) Post beers testing
* Try to play with testing this endpoint (basePayload / copy payload), inspect the database isolation mechanics while running these tests.
* Try to use the SwaggerUI to post new beers
* Reinspect the created snapshots
* **Completion criteria**: 
  * Ensure `make` and `make test` work (with the new test files)
  * Investigate the created snapshots (`.golden` files)
  * `Toogle code coverage` in VSCode via the command line palette within `internal/api/handlers/admin` package to see if we still need to increase the test coverage there.
  * Also inspect and try out other endpoints that use the management authentication:
    * [`/internal/api/handlers/common/get_healthy.go`](https://github.com/majodev/go-beer-punk-proxy/blob/dev/internal/api/handlers/common/get_healthy.go) GET /-/healthy
    * [`/internal/api/handlers/common/get_ready.go`](https://github.com/majodev/go-beer-punk-proxy/blob/dev/internal/api/handlers/common/get_ready.go) GET /-/ready

## 7. Preemptive scheduling

Here is a very naive endpoint that sums up a received count e.g.:
```
1: 1=1
2: 1+2=3
3: 1+2+3=6
```

```go
// /internal/api/handlers/common/get_sum.go
package common

import (
	"fmt"
	"net/http"

	"github.com/labstack/echo/v4"
	"github.com/majodev/go-beer-punk-proxy/internal/api"
)

func GetSumRoute(s *api.Server) *echo.Route {
	return s.Router.Management.GET("/sum/:count", getSumHandler(s))
}

func getSumHandler(s *api.Server) echo.HandlerFunc {
	return func(c echo.Context) error {

		var cnt int64 = 1

		if err := echo.PathParamsBinder(c).Int64("count", &cnt).BindError(); err != nil {
			return c.String(400, "Please provide a integer.")
		}

		if cnt == 0 {
			return c.String(400, "Count cannot be 0")
		}

		var sum int64 = 1

		fmt.Printf("Received: %v: %v", cnt, &cnt)

		var i int64 = 1
		for ; i != cnt; i++ {
			sum += (i + 1)
			fmt.Println(sum)
		}

		return c.String(http.StatusOK, fmt.Sprintf("%v", sum))
	}
}
```

**Showcase:**
* Try to add testcases (0 and for positive numbers) for this piece of code without fixing anything yet
* Inspect how this piece of code does perform while running with `app server` (e.g. `http://localhost:8080/-/sum/21?mgmt-secret=mgmtpass`).
  * What happens to others users, if we have a malicious user who is requesting the sum of `-1`?
* Whats preemptive scheduling (see [Cooperative vs. Preemptive: a quest to maximize concurrency power](https://medium.com/traveloka-engineering/cooperative-vs-preemptive-a-quest-to-maximize-concurrency-power-3b10c5a920fe) and [Go: Asynchronous Preemption](https://medium.com/a-journey-with-go/go-asynchronous-preemption-b5194227371c).
* In which ways does that differ to async programming in other languages (which mostly use cooperative scheduling of their async work)?
* **Completion criteria**: 
  * After investigating how this works, try to fix it (int64 boundaries?).
  * Also visit [FAQ: I need to (remotely) pprof my running service!](https://github.com/allaboutapps/go-starter/wiki/FAQ#i-need-to-remotely-pprof-my-running-service)

## 8. Going Live / Ops (docs only)

This is typically a guided tour into our CI and Kubernetes architecture at all about apps, so I'm afraid, we can only provide some docs here.

See:
* [FAQ: How can I docker build and docker run the final image?](https://github.com/allaboutapps/go-starter/wiki/FAQ#how-can-i-docker-build-and-docker-run-the-final-image)
* [FAQ: I need to deploy this on top of Kubernetes!](https://github.com/allaboutapps/go-starter/wiki/FAQ#i-need-to-deploy-this-on-top-of-kubernetes)
* [FAQ: What does your deployment flow look like?](https://github.com/allaboutapps/go-starter/wiki/FAQ#what-does-your-deployment-flow-look-like)
* [FAQ: What about those Dockerfile development -> builder -> app build stages?](https://github.com/allaboutapps/go-starter/wiki/FAQ#what-about-those-dockerfile-development---builder---app-build-stages)

**Showcase (mostly all about apps internal):**
* CI: [Drone](https://www.drone.io/) vs. [GitHub Actions](https://github.com/features/actions)
* health endpoint (probes) vs. [uptimerobot](https://uptimerobot.com/) vs. k8s liveness-, readiness-, startup-checks (`/-/healthy`, `/-/ready`)
* [netdata](https://github.com/netdata/netdata)
* [pghero](https://github.com/ankane/pghero)
* [GoAccess](https://goaccess.io/)
* [trivi](https://github.com/aquasecurity/trivy)
* [gosec](https://github.com/securego/gosec) (run by our linters suite https://github.com/golangci/golangci-lint)
* [dependabot](https://github.com/allaboutapps/go-starter/pulls?q=is%3Apr+is%3Aclosed+dependabot)
* [FAQ: I need to (remotely) pprof my running service!](https://github.com/allaboutapps/go-starter/wiki/FAQ#i-need-to-remotely-pprof-my-running-service)
* [distroless](https://github.com/GoogleContainerTools/distroless) (secure minimal Docker base images)
  * [FAQ: What about those Dockerfile development -> builder -> app build stages?](https://github.com/allaboutapps/go-starter/wiki/FAQ#what-about-those-dockerfile-development---builder---app-build-stages)
  * [FAQ: Should I use distroless/base or debian:buster-slim in the Dockerfile app stage?](https://github.com/allaboutapps/go-starter/wiki/FAQ#should-i-use-distrolessbase-or-debianbuster-slim-in-the-dockerfile-app-stage)
* Intro [Kubernetes](https://kubernetes.io/docs/home/) at all about apps
  * Logs ([`stern`](https://github.com/wercker/stern) on k8s)
  * general maintenace perspective via https://codeberg.org/hjacobs/kube-ops-view
  * several fancy graphical dashboards are available (e.g. [octant](https://github.com/vmware-tanzu/octant), [k9s](https://github.com/derailed/k9s)), however mostly `kubectl` based flows directly in the terminal are preferred by our engineers.
  * Infrastructure as code walkthrough
 