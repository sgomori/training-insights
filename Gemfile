source "https://rubygems.org"

# Bundle edge Rails instead: gem "rails", github: "rails/rails", branch: "main"
gem "rails", "~> 8.1.4"
# The modern asset pipeline for Rails [https://github.com/rails/propshaft]
gem "propshaft"
# Use postgresql as the database for Active Record
gem "pg", "~> 1.7"
# Use the Puma web server [https://github.com/puma/puma]
gem "puma", ">= 5.0"
# Use JavaScript with ESM import maps [https://github.com/rails/importmap-rails]
gem "importmap-rails"
# Hotwire's SPA-like page accelerator [https://turbo.hotwired.dev]
gem "turbo-rails"
# Hotwire's modest JavaScript framework [https://stimulus.hotwired.dev]
gem "stimulus-rails"
# Use Tailwind CSS [https://github.com/rails/tailwindcss-rails]
gem "tailwindcss-rails"

# Use Active Model has_secure_password [https://guides.rubyonrails.org/active_model_basics.html#securepassword]
# gem "bcrypt", "~> 3.1.7"

# Windows does not include zoneinfo files, so bundle the tzinfo-data gem
gem "tzinfo-data", platforms: %i[ windows jruby ]

# Use the database-backed adapters for Rails.cache, Active Job, and Action Cable
gem "solid_cache"
gem "solid_queue"
gem "solid_cable"

# Reduces boot times through caching; required in config/boot.rb
gem "bootsnap", require: false

# Official Ruby SDK for the Model Context Protocol — powers the analytical tool server
#
# Held to 1.14.x. Each widening is checked the same way: initialize, tools/list
# and tools/call are diffed over the mounted endpoint against the version being
# left behind. 1.4.0 came back identical to 1.2.0 across every protocol version
# the connector can name, including the modern one, which still negotiates down
# to 2025-11-25. The duplicate-request-id rejection added in 1.3.0 is scoped to
# a session, and stateless mode gives every POST its own, so concurrent
# connector calls reusing an id cannot collide. 1.8.2 changed only initialize,
# which no longer advertises listChanged — a stateless server cannot send those
# notifications — and error paths normal traffic does not reach. 1.10.0 came
# back identical to 1.8.2, error paths included. 1.12.0 matched 1.10.0 on every
# tool call and the Mcp-Name header check, and changed two error paths: an
# integer id wider than 128 bits is refused, and resources/read without a uri
# is invalid params rather than empty contents. 1.13.1 matched 1.12.0 on all
# of those and on tool calls whose arguments are absent or null. Its one change
# is that a tools/list cursor of false is refused rather than ignored. 1.14.0
# matched 1.13.1 except that a 2026-07-28 request carrying a session id is
# served, with the header ignored, rather than refused.
gem "mcp", "~> 1.14.0"

# Anthropic API client for the website's chat and pre-generated content
#
# Held to 2.20.x. This is the only paid API path and the one a visitor's
# question crosses, so a change to refusal or fallback behaviour should arrive
# as a reviewable Dependabot PR rather than with a routine bundle update.
gem "anthropic", "~> 2.20.0"

# IP-based rate limiting for the public MCP endpoint and chat
gem "rack-attack"

group :development, :test do
  # Behaviour-driven testing [https://rspec.info]
  gem "rspec-rails"

  # Test data factories [https://github.com/thoughtbot/factory_bot_rails]
  gem "factory_bot_rails"

  # Generated data for factories [https://github.com/faker-ruby/faker]
  gem "faker"

  # Load .env into ENV during development and test
  gem "dotenv-rails"

  # See https://guides.rubyonrails.org/debugging_rails_applications.html#debugging-with-the-debug-gem
  gem "debug", platforms: %i[ mri windows ], require: "debug/prelude"

  # Audits gems for known security defects (use config/bundler-audit.yml to ignore issues)
  gem "bundler-audit", require: false

  # Static analysis for security vulnerabilities [https://brakemanscanner.org/]
  gem "brakeman", require: false

  # Omakase Ruby styling [https://github.com/rails/rubocop-rails-omakase/]
  gem "rubocop-rails-omakase", require: false
end

group :development do
  # Use console on exceptions pages [https://github.com/rails/web-console]
  gem "web-console"
end
