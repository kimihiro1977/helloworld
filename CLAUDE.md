# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Rails 4.2.5 application with two resources: Users and Articles. Articles belong to Users (`article.user_id` foreign key). The app supports both HTML and JSON responses for all CRUD actions.

## Database

PostgreSQL is used in all environments. Default credentials: username `ubuntu`, password `password`.

- Development DB: `hellowolrd_development`
- Test DB: `hellowolrd_test`

To set up or reset the database:
```bash
bundle exec rake db:create
bundle exec rake db:migrate
bundle exec rake db:seed
```

To load schema directly (preferred over re-running all migrations):
```bash
bundle exec rake db:schema:load
```

## Common Commands

```bash
# Start the server
bundle exec rails server

# Rails console
bundle exec rails console

# Run all tests
bundle exec rake test

# Run a single test file
bundle exec ruby -Itest test/controllers/articles_controller_test.rb

# Run a single test by name
bundle exec ruby -Itest test/controllers/articles_controller_test.rb -n "test_should_get_index"

# View all routes
bundle exec rake routes

# Generate a migration
bundle exec rails generate migration AddColumnToTable column:type
```

## Architecture

### Data Model

- **User**: `name` (string), `gender` (integer), `birthday` (date)
- **Article**: `title` (string), `body` (text), `post_date` (datetime), `is_public` (boolean), `user_id` (integer, FK to users)
- `Article belongs_to :user`; `User` has no explicit `has_many` declared yet

### Controllers

Both `ArticlesController` and `UsersController` follow standard Rails scaffold patterns with `respond_to` blocks returning HTML and JSON. Strong parameters are used: articles permit `[:title, :body, :post_date, :is_public, :user_id]`; users permit `[:name, :gender, :birthday]`.

### Views & JSON

Views use ERB for HTML. JSON responses use jbuilder templates (`_article.json.jbuilder`, `_user.json.jbuilder`).

### Tests

Tests use Rails' built-in `ActionController::TestCase` with YAML fixtures (`test/fixtures/`). Fixtures for articles currently have `user_id` blank — assign a fixture user if writing tests that require the association.

## Notes

- The app module is named `Workspace` (defined in `config/application.rb`), not `Helloworld`.
- The database name has a typo in the config (`hellowolrd` instead of `helloworld`) — do not rename it without also updating `config/database.yml`.
- `rails_12factor` is loaded only in production (required for Heroku-style deploys).
