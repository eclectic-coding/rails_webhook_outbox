# RailsWebhookOutbox

[![CI](https://github.com/eclectic-coding/rails_webhook_outbox/actions/workflows/main.yml/badge.svg)](https://github.com/eclectic-coding/rails_webhook_outbox/actions/workflows/main.yml)
[![Gem Version](https://img.shields.io/gem/v/rails_webhook_outbox)](https://rubygems.org/gems/rails_webhook_outbox)
[![Gem Downloads](https://img.shields.io/gem/dt/rails_webhook_outbox)](https://rubygems.org/gems/rails_webhook_outbox)
[![Ruby](https://img.shields.io/badge/ruby-%3E%3D%203.3-red)](https://www.ruby-lang.org)
[![Rails](https://img.shields.io/badge/rails-%3E%3D%207.2-red)](https://rubyonrails.org)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Codecov](https://codecov.io/gh/eclectic-coding/rails_webhook_outbox/graph/badge.svg)](https://codecov.io/gh/eclectic-coding/rails_webhook_outbox)

A Rails engine for sending outgoing webhooks with HMAC signing, ActiveJob-based retry, and delivery logging.

## Table of Contents

- [Installation](#installation)
- [Configuration](#configuration)
- [Subscriptions](#subscriptions)
- [Deliveries](#deliveries)
- [Async Delivery](#async-delivery)
- [Instrumentation](#instrumentation)
- [Logging](#logging)
- [HTTP Request Format](#http-request-format)
- [HMAC Signing](#hmac-signing)
- [Secret Rotation](#secret-rotation)
- [Circuit Breaker](#circuit-breaker)
- [Dashboard](#dashboard)
- [Rake Tasks](#rake-tasks)
- [Usage](#usage)
- [Manual Dispatch](#manual-dispatch)
- [Testing](#testing)
- [Development](#development)
  - [Dummy App](#dummy-app)
- [Upgrading](#upgrading)
- [Contributing](#contributing)
- [License](#license)

## Installation

Add this line to your application's Gemfile:

```ruby
gem "rails_webhook_outbox"
```

And then execute:

```bash
$ bundle install
```

Run the install generator, then migrate:

```bash
$ rails generate rails_webhook_outbox:install
$ rails db:migrate
```

The generator creates `config/initializers/rails_webhook_outbox.rb`. It does not copy any migrations:
the engine adds its own to your app's migration paths, so `rails db:migrate` creates the tables.

## Configuration

```ruby
# config/initializers/rails_webhook_outbox.rb
RailsWebhookOutbox.configure do |config|
  config.events = %w[
    order.created
    order.updated
    user.signed_up
  ]

  config.signing_algorithm  = :sha256
  config.signing_header     = "X-Webhook-Signature"
  config.max_retries        = 8
  config.retry_backoff      = :exponential
  config.request_timeout    = 5
  config.delivery_job_queue = :webhooks
  config.max_payload_size   = 65_536  # bytes; set to nil or 0 to disable
  config.secret_rotation_grace_period = 24.hours
  config.circuit_breaker_threshold = 10  # consecutive permanent failures before auto-disabling; nil or 0 disables
  config.dashboard_enabled = true        # enable the mountable dashboard UI; defaults to true in development
  config.retention_period = 30.days      # how long PruneDeliveriesJob keeps finished deliveries; nil (default) keeps them forever
  config.on_dead_letter = ->(delivery) { }  # called when a delivery exhausts all retries; defaults to nil
  config.latency_sample_size = 1000      # most recent deliveries used for the latency figures
  config.overview_cache_ttl = 30.seconds # cache the overview latency figures; nil (default) disables caching
  config.default_payload_version = 1     # version sent for events with no entry in payload_versions
  config.payload_versions = { "order.created" => 2 }  # per-event payload version; defaults to {}
end
```

When `config.events` is set, both `dispatch` and `Dispatchable` callbacks will raise `ArgumentError` if the event name is not in the list. Leave `config.events` empty to skip validation entirely.

If the JSON-serialised payload exceeds `config.max_payload_size` bytes, `RailsWebhookOutbox::PayloadSizeError` is raised before any `Delivery` record is created or job enqueued. The default limit is 64 KB (`65_536` bytes).

[Back to top](#table-of-contents)

## Subscriptions

A `RailsWebhookOutbox::Subscription` represents an endpoint that receives webhook events.

```ruby
sub = RailsWebhookOutbox::Subscription.create!(
  url: "https://example.com/webhooks",
  events: ["order.created", "order.updated"]
)

sub.secret          # => "a3f9..." (auto-generated 64-char hex string)
sub.active?         # => true (default)
sub.subscribes_to?("order.created")  # => true
sub.subscribes_to?("payment.failed") # => false
```

Use the `active` scope to find enabled subscriptions:

```ruby
RailsWebhookOutbox::Subscription.active
```

Disable a subscription by setting `active: false`:

```ruby
sub.update!(active: false)
```

### Rate limiting

Set `rate_limit_per_minute` to cap how many delivery attempts a subscription gets in any rolling minute, so a burst of events can't overwhelm its endpoint. It must be a positive integer; `nil` (the default) means unlimited. You can also set it on the dashboard's subscription form.

```ruby
sub.update!(rate_limit_per_minute: 60)
```

Before each send, `DeliveryJob` counts the subscription's attempts from the last minute. At the limit, the job puts itself back on the queue to run once the oldest of those attempts leaves the window, instead of sending. A deferral is not an attempt: it doesn't increment `attempts`, record a `DeliveryAttempt`, or use up a retry. The delivery stays `pending` until it is sent.

The count is read just before sending, so with several workers the limit is approximate: a few concurrent jobs can briefly overshoot it.

[Back to top](#table-of-contents)

## Deliveries

A `RailsWebhookOutbox::Delivery` records each attempt to send a webhook event to a subscription endpoint.

```ruby
delivery = RailsWebhookOutbox::Delivery.create!(
  subscription: subscription,
  event: "order.created",
  payload: { id: 42, total: "99.00" }
)

delivery.pending?    # => true (default)
delivery.delivered!
delivery.delivered?  # => true
```

Filter deliveries by status:

```ruby
RailsWebhookOutbox::Delivery.retryable   # pending — awaiting delivery or retry
RailsWebhookOutbox::Delivery.delivered   # successfully delivered
RailsWebhookOutbox::Delivery.failed      # exhausted all retries
```

Latency is the time from creation to successful delivery, computed from existing columns:

```ruby
delivery.latency                                       # => 1.84 (seconds; nil until delivered)
RailsWebhookOutbox::Delivery.average_latency           # last 24 hours; nil with no deliveries
RailsWebhookOutbox::Delivery.p95_latency(window: 7.days)
```

Latency queries use the `delivered_at` index added in 0.5.0 (`bin/rails db:migrate`; see
[UPGRADING.md](UPGRADING.md#upgrading-to-050)). To keep the cost bounded on busy apps, the aggregates use only the most recent
`config.latency_sample_size` deliveries (default 1000) in the window. The dashboard overview
recomputes its 24-hour figures whenever it re-renders; set `config.overview_cache_ttl` (for
example `30.seconds`) to cache them in `Rails.cache` instead. Caching is off by default, needs a
shared cache store (Redis, Memcached, solid_cache) to be shared across processes, and lets the
latency tile lag by up to the TTL.

Every HTTP attempt is also recorded as a `RailsWebhookOutbox::DeliveryAttempt`, so earlier failures
are kept after a retry succeeds (the delivery itself only stores the latest response):

```ruby
delivery.delivery_attempts.each do |attempt|
  attempt.attempt_number  # => 1, 2, 3, ...
  attempt.outcome         # => "failed" or "delivered"
  attempt.response_code   # => 503
  attempt.response_body   # => truncated to 1000 characters
  attempt.duration_ms     # => 182
  attempt.created_at
end
```

Attempts are deleted with their delivery, including by `webhook_outbox:cleanup`. Upgrading from a
version before 0.4.0 requires a migration — see [Upgrading](#upgrading).

[Back to top](#table-of-contents)

## Async Delivery

`RailsWebhookOutbox::DeliveryJob` handles HTTP dispatch for each `Delivery` record. It is an `ActiveJob` subclass, so it works with any queue backend (Sidekiq, Solid Queue, GoodJob, etc.).

Configure the queue and retry behaviour in the initializer:

```ruby
RailsWebhookOutbox.configure do |config|
  config.delivery_job_queue = :webhooks  # default
  config.max_retries        = 8          # default
end
```

The job uses polynomial backoff (`:polynomially_longer`) between retries — wait time grows with each attempt. On each failed attempt it updates the delivery record before re-raising so progress is always persisted:

| Execution | Outcome | Delivery status |
|-----------|---------|-----------------|
| 1–(n-1) | non-2xx response | `pending` — will retry |
| n (`max_retries`) | non-2xx response | `failed` — no further retry |
| any | 2xx response | `delivered` |

Every attempt (success or failure) increments `delivery.attempts` and stores the `response_code` and `response_body`. Successful deliveries also set `delivered_at`. Retryable failures set `next_retry_at` to the estimated time of the next attempt (based on the polynomial formula `executions⁴ + 2` seconds); it is cleared to `nil` once all retries are exhausted.

Enqueue a delivery manually:

```ruby
RailsWebhookOutbox::DeliveryJob.perform_later(delivery)
```

[Back to top](#table-of-contents)

## Instrumentation

`DeliveryJob` publishes `ActiveSupport::Notifications` events you can subscribe to for logging, metrics, or alerting:

| Event | When |
|-------|------|
| `webhook.delivered.rails_webhook_outbox` | Delivery succeeded (2xx response) |
| `webhook.failed.rails_webhook_outbox` | All retries exhausted — permanent failure |
| `webhook.circuit_breaker_tripped.rails_webhook_outbox` | A permanent failure auto-disabled the subscription — see [Circuit Breaker](#circuit-breaker) |

`webhook.delivered` / `webhook.failed` payloads include:

| Key | Type | Description |
|-----|------|-------------|
| `event` | String | Webhook event name, e.g. `"order.created"` |
| `subscription_id` | Integer | ID of the `Subscription` record |
| `delivery_id` | Integer | ID of the `Delivery` record |
| `duration` | Integer | HTTP round-trip time in milliseconds |

`webhook.circuit_breaker_tripped` payloads include `subscription_id` and `consecutive_failures`.

Subscribe in an initializer:

```ruby
ActiveSupport::Notifications.subscribe("webhook.delivered.rails_webhook_outbox") do |*args|
  event = ActiveSupport::Notifications::Event.new(*args)
  Rails.logger.info "[webhook] delivered #{event.payload[:event]} in #{event.payload[:duration]}ms"
end

ActiveSupport::Notifications.subscribe("webhook.failed.rails_webhook_outbox") do |*args|
  event = ActiveSupport::Notifications::Event.new(*args)
  Sentry.capture_message("Webhook permanently failed", extra: event.payload)
end
```

### Dead letter hook

To act on a permanently failed delivery with the record in hand (alert, open a ticket, queue a
manual review), set `config.on_dead_letter` to anything that responds to `call`:

```ruby
RailsWebhookOutbox.configure do |config|
  config.on_dead_letter = ->(delivery) do
    Sentry.capture_message("Webhook failed: #{delivery.event}", extra: { delivery_id: delivery.id })
  end
end
```

The hook is called once, with the `Delivery`, after it has been marked `failed`, the
`webhook.failed` notification has been published, and the circuit breaker has been updated. It runs
inside the delivery job, so keep it quick, or enqueue your own job from it.

It is **not** called for retryable failures, nor when a delivery is skipped because its
subscription is inactive (no HTTP attempt was made). If the hook raises, the error is logged at
`error` level with the `[RailsWebhookOutbox]` prefix and swallowed, so it can't break the job.

[Back to top](#table-of-contents)

## Logging

`Sender` and `DeliveryJob` emit structured `Rails.logger` output for every delivery lifecycle event. All lines are prefixed `[RailsWebhookOutbox]` in key=value format, making them easy to grep and compatible with Logfmt-aware log aggregators (Datadog, Papertrail, etc.).

| Source | Level | When | Keys logged |
|--------|-------|------|-------------|
| `Sender` | `info` | Before each HTTP call | `event`, `key` (idempotency key), `url` |
| `DeliveryJob` | `info` | Successful delivery | `event`, `delivery_id`, `subscription_id`, `status`, `duration` |
| `DeliveryJob` | `warn` | Retryable failure | `event`, `delivery_id`, `subscription_id`, `status`, `attempt`, `next_retry_at` |
| `DeliveryJob` | `error` | Permanent failure (all retries exhausted) | `event`, `delivery_id`, `subscription_id`, `status`, `attempts` |
| `DeliveryJob` | `warn` | Circuit breaker tripped | `subscription_id`, `consecutive_failures` |

Example lines:

```
[RailsWebhookOutbox] attempt event=order.created key=550e8400-e29b-41d4-a716-446655440000 url=https://example.com/webhooks
[RailsWebhookOutbox] delivered event=order.created delivery_id=1 subscription_id=1 status=200 duration=45ms
[RailsWebhookOutbox] retry event=order.created delivery_id=1 subscription_id=1 status=503 attempt=1 next_retry_at=2026-07-01T00:00:13Z
[RailsWebhookOutbox] failed event=order.created delivery_id=1 subscription_id=1 status=503 attempts=3
[RailsWebhookOutbox] circuit_breaker_tripped subscription_id=1 consecutive_failures=10
```

No configuration is required — logging is always on and respects your application's log level.

[Back to top](#table-of-contents)

## HTTP Request Format

Each webhook delivery is an HTTP POST to the subscription URL with the following headers and body:

```
POST https://example.com/webhooks
Content-Type: application/json
X-Webhook-Signature: sha256=a1b2c3d4...
X-Webhook-Event: order.created
X-Webhook-Delivery: 550e8400-e29b-41d4-a716-446655440000
X-Webhook-Timestamp: 1719100800
X-Webhook-Version: 2

{
  "event": "order.created",
  "version": 2,
  "delivered_at": "2026-06-26T10:00:00Z",
  "data": { "id": 42, "total": "99.00" }
}
```

`X-Webhook-Delivery` is the delivery's `idempotency_key` — a UUID generated once when the `Delivery` record is created and reused on every retry attempt. Subscribers can use this value to deduplicate incoming webhooks.

`version` (also sent as `X-Webhook-Version`) is the payload version, so you can change an event's `data` shape without breaking subscribers that expect the old one. Set it per event with `config.payload_versions`; events without an entry use `config.default_payload_version` (default `1`). The version is global per event, not per subscription. It is stored on the `Delivery` when it is created, so retries send the version that was first queued even if you change the config in between, and the dashboard's delivery detail view shows it. Deliveries created before upgrading to 0.5.0 have no stored version and are sent with the default.

Non-2xx responses raise `RailsWebhookOutbox::DeliveryError`, which carries `response_code` and `response_body` for logging and retry decisions.

[Back to top](#table-of-contents)

## HMAC Signing

Every outgoing request includes an `X-Webhook-Signature` header (configurable) containing an HMAC digest of the request body:

```
X-Webhook-Signature: sha256=a1b2c3d4...
```

Subscribers can verify the signature. The header may contain more than one comma-separated
`algorithm=digest` pair while a subscription's secret is [rotating](#secret-rotation), so check
each one and accept the request if any match:

```ruby
expected = RailsWebhookOutbox::Signature.sign(raw_body, subscription.secret, :sha256)
signatures = request.headers["X-Webhook-Signature"].to_s.split(",")
valid = signatures.any? { |sig| Rack::Utils.secure_compare(sig, "sha256=#{expected}") }
```

You can also call the primitives directly:

```ruby
# Produce a hex digest with an explicit algorithm
RailsWebhookOutbox::Signature.sign(payload, secret, :sha256)
# => "a1b2c3d4..."

# Produce the full header value using the configured algorithm
RailsWebhookOutbox::Signature.header_value(payload, secret)
# => "sha256=a1b2c3d4..."
```

`header_value` also accepts an array of secrets, signing the payload with each one and joining the
results with a comma — this is how dual-secret signing works during [secret rotation](#secret-rotation).

[Back to top](#table-of-contents)

## Secret Rotation

Rotate a subscription's HMAC secret without dropping any webhook deliveries:

```ruby
sub.rotate_secret!
```

This generates a new secret and moves the old one to `previous_secret`, valid until
`previous_secret_expires_at` (set from `config.secret_rotation_grace_period`, default 24 hours).
Pass `grace_period:` to override it for a single rotation:

```ruby
sub.rotate_secret!(grace_period: 3.days)
```

Calling `rotate_secret!` again while a previous secret is still within its grace period raises
`RailsWebhookOutbox::SecretRotationError`, since the schema only holds one previous secret — doing
so would silently invalidate a secret subscribers may not have finished transitioning to yet. Pass
`force: true` to rotate anyway and discard it immediately.

While `previous_secret` is still active, every outgoing request is signed with **both** secrets —
`X-Webhook-Signature` carries a comma-separated list of `algorithm=digest` pairs:

```
X-Webhook-Signature: sha256=<new-secret-digest>,sha256=<previous-secret-digest>
```

See [HMAC Signing](#hmac-signing) for how subscribers should verify a header that may contain more
than one signature.

[Back to top](#table-of-contents)

## Circuit Breaker

Each `Subscription` tracks `consecutive_failures` — how many deliveries in a row have permanently
failed (all retries exhausted). A successful delivery resets it to zero.

Once `consecutive_failures` reaches `config.circuit_breaker_threshold` (default 10), the
subscription is automatically disabled (`active: false`) so a persistently failing endpoint stops
being hammered — deliveries already in flight are skipped rather than retried further once their
subscription is disabled — and `webhook.circuit_breaker_tripped.rails_webhook_outbox` is published:

```ruby
ActiveSupport::Notifications.subscribe("webhook.circuit_breaker_tripped.rails_webhook_outbox") do |*args|
  event = ActiveSupport::Notifications::Event.new(*args)
  Sentry.capture_message("Webhook subscription auto-disabled",
    extra: event.payload.slice(:subscription_id, :consecutive_failures))
end
```

Set `config.circuit_breaker_threshold` to `nil` or `0` to disable auto-disabling entirely. Retryable
(non-final) failures don't count towards the threshold — only a delivery that has exhausted all
retries counts as one consecutive failure. Re-enable a tripped subscription with
`sub.update!(active: true)`; `consecutive_failures` resets to zero immediately on reactivation, so a
single subsequent failure won't instantly re-trip the breaker.

[Back to top](#table-of-contents)

## Dashboard

Mount the engine to get a browser dashboard for managing subscriptions and browsing deliveries:

```ruby
# config/routes.rb
mount RailsWebhookOutbox::Engine => "/admin/webhooks"
```

The dashboard is gated by `config.dashboard_enabled` (default: `true` in development, `false`
elsewhere) — set it explicitly to control access, and put the mount behind your own
authentication/authorization in `routes.rb` (e.g. `constraints AdminConstraint.new do ... end`) since
the engine itself has no concept of users.

Pages:

| Page | Purpose |
|------|---------|
| `/` | Overview — subscription/delivery counts, 24-hour average and p95 latency, recent failures |
| `/subscriptions` | List, create, and edit subscriptions; enable/disable with one click |
| `/subscriptions/:id` | Detail — masked signing secret with reveal/copy, rotate-secret button |
| `/deliveries` | Filterable delivery log (status, event, date range) with live status updates via Turbo Streams, and an Export CSV link |
| `/deliveries.csv` | CSV export of the deliveries matching the same filters (see below) |
| `/stats.json` | JSON metrics for monitoring: counts, success rate, and latency (see below) |
| `/deliveries/:id` | Detail — attempt timeline, payload, response, and a manual retry button for failed deliveries |
| `/events` | Registered events with subscriber counts and a recent payload example |

**CSV export.** The Export CSV link on the deliveries page downloads the deliveries matching the
current filters (the page number is ignored), most recently created first (by insertion order, which
follows `created_at` unless rows were backfilled), with the columns `id`, `event`,
`subscription_url`, `status`, `attempts`, `response_code`, `created_at`, `delivered_at`, and
`next_retry_at` (UTC, ISO 8601). It is streamed in batches and capped at the newest 10,000
deliveries; when the cap cuts rows off, the first line of the file is a `# WARNING: ...` row, so
narrow the filters to export the rest. Cells that begin with `=`, `+`, `-`, or `@` are prefixed
with a `'` so spreadsheets don't run them as formulas. Like the rest of the dashboard it is gated by
`dashboard_enabled`, so protect the mount with your own authentication.

**Stats endpoint.** `GET /stats.json` (also `/stats`) returns JSON for monitoring and alerting,
built from the same `Overview` the dashboard uses:

```json
{
  "generated_at": "2026-10-28T14:00:00Z",
  "subscriptions": { "total": 4, "active": 3 },
  "deliveries": { "pending": 2, "delivered": 1840, "failed": 12 },
  "window": { "duration": "24h", "seconds": 86400, "delivered": 310, "failed": 4, "success_rate": 0.9873 },
  "latency": { "average_seconds": 1.2, "p95_seconds": 3.4 }
}
```

The `deliveries` counts are all-time. `window` and `latency` cover deliveries created (and, for latency,
delivered) in the last `?window=` — `15m`, `24h`, `7d`, and so on, from `1m` to `30d`, default `24h`.
`success_rate` is delivered ÷ (delivered + failed) and ignores pending deliveries; it, and the
latency figures, are `null` when there is nothing to measure. An invalid `window` returns `400` with
`{"error": "..."}`. The endpoint is gated by `dashboard_enabled` and has no authentication of its own,
so protect the mount (a monitoring job needs a way past it). The window query uses the `created_at`
index added in 0.5.0 (`bin/rails db:migrate`; see [UPGRADING.md](UPGRADING.md#upgrading-to-050)), and
`config.overview_cache_ttl` caches the figures if you poll it often on a busy app.

The UI ships its own assets (CSS inlined, JS via importmap) and follows the system light/dark color
scheme automatically — no asset pipeline configuration is required beyond what a standard Rails 7+
app already has.

[Back to top](#table-of-contents)

## Rake Tasks

```bash
bin/rails webhook_outbox:retry_failed         # re-enqueue all failed deliveries for retry
bin/rails webhook_outbox:list_subscriptions   # list subscriptions with status, events, and failure count
bin/rails webhook_outbox:cleanup[7]           # delete delivered/failed deliveries older than N days
bin/rails webhook_outbox:cleanup              # same, using config.retention_period
```

`retry_failed` resets each failed delivery to `pending` and enqueues a `DeliveryJob`; deliveries
whose subscription has since been disabled are skipped by the job itself, not by the task.
`cleanup[days]` takes a positive integer, or falls back to `config.retention_period` when no
argument is given, and only removes deliveries in a terminal state (`delivered` or `failed`) —
`pending` deliveries are never deleted. Deleting in batches keeps the locks short, and a delivery's
attempt history goes with it.

### Scheduled cleanup

To keep the table from growing without bound, set a retention period and schedule
`RailsWebhookOutbox::PruneDeliveriesJob`:

```ruby
# config/initializers/rails_webhook_outbox.rb
config.retention_period = 30.days
```

```yaml
# config/recurring.yml (solid_queue)
production:
  prune_webhook_deliveries:
    class: RailsWebhookOutbox::PruneDeliveriesJob
    schedule: every day at 3am
```

The job is a plain ActiveJob, so any scheduler works (cron with `rails runner`, sidekiq-cron, ...);
the gem does not ship one. With `retention_period` left at `nil` the job does nothing.

[Back to top](#table-of-contents)

## Usage

Include `RailsWebhookOutbox::Dispatchable` in any ActiveRecord model to automatically dispatch webhooks on lifecycle events:

```ruby
class Order < ApplicationRecord
  include RailsWebhookOutbox::Dispatchable

  dispatches_webhook "order.created", on: :create
  dispatches_webhook "order.updated", on: :update
  dispatches_webhook "order.cancelled", on: :update,
    if: -> { cancelled_at_previously_changed? }
end
```

When a callback fires, the concern finds every active `Subscription` that includes that event, creates a `Delivery` record for each one, and enqueues a `DeliveryJob`. No other wiring is required.

The `if:` option accepts a lambda that is evaluated in the context of the model instance, so any attribute or method is available.

**Payload**

By default the full record is sent as the webhook payload via `as_json`. Override `webhook_payload` to control exactly what is sent:

```ruby
class Order < ApplicationRecord
  include RailsWebhookOutbox::Dispatchable

  dispatches_webhook "order.created", on: :create

  def webhook_payload
    { id:, total: total.to_s, items: line_items.count }
  end
end
```

[Back to top](#table-of-contents)

## Manual Dispatch

Dispatch a webhook event outside of model callbacks using `RailsWebhookOutbox.dispatch`:

```ruby
RailsWebhookOutbox.dispatch("payment.completed", {
  id: payment.id,
  amount: payment.amount,
  currency: payment.currency
})
```

`dispatch` validates the event name against `config.events` (if configured), then finds every active `Subscription` that includes the given event, creates a `Delivery` record for each one, and enqueues a `DeliveryJob`. Subscriptions that are inactive or do not subscribe to the event are skipped silently.

You can also validate an event name directly without dispatching:

```ruby
RailsWebhookOutbox.validate_event!("payment.completed")
# raises ArgumentError if the event is not in config.events
```

This is the same delivery pipeline used by `Dispatchable` callbacks, so retries, HMAC signing, and delivery logging all apply.

[Back to top](#table-of-contents)

## Testing

Enable test mode in your `rails_helper.rb` to suppress HTTP calls and DB writes during specs:

```ruby
require "rails_webhook_outbox/rspec_matchers"

RailsWebhookOutbox.configure { |c| c.test_mode = true }

RSpec.configure do |config|
  config.before { RailsWebhookOutbox::Testing.clear_deliveries! }
end
```

When `test_mode` is `true`, dispatched events are captured in memory instead of creating `Delivery` records or enqueuing jobs. Use the `dispatch_webhook` matcher to assert on them:

```ruby
expect { order.save! }.to dispatch_webhook("order.created")
expect { order.save! }.to dispatch_webhook("order.created").with_payload({ id: order.id })
expect { order.save! }.not_to dispatch_webhook("order.updated")
```

Inspect captured events directly if needed:

```ruby
RailsWebhookOutbox::Testing.deliveries
# => [{ event: "order.created", payload: { "id" => 1, ... } }]
```

`DeliveryJob` also respects `test_mode` — if a job is enqueued and performed directly in a test, it marks the delivery as `delivered` without making an HTTP call.

[Back to top](#table-of-contents)

## Development

```bash
$ bundle install
$ bundle exec rspec
$ bin/rubocop
```

### Dummy App

The gem includes a full dummy Rails app at `spec/dummy/` for end-to-end testing in a running server. It has an `Order` model wired to `Dispatchable`, an `OrdersController`, and seed data.

**Setup**

From the repo root:

```bash
$ cd spec/dummy
$ bin/setup          # installs deps, runs db:prepare, then starts the server
```

Or set up without starting the server:

```bash
$ bin/rails db:create db:migrate
$ bin/rails db:schema:load:queue
$ bin/rails db:seed
```

**Start the server**

`bin/dev` runs the web server and solid_queue worker together via foreman:

```bash
$ bin/dev
```

The engine and its dashboard are mounted at `http://localhost:3000/rails_webhook_outbox`. The orders API used in the examples below is at `http://localhost:3000`.

**Try it with curl**

Create an order (fires `order.created`):

```bash
curl -X POST http://localhost:3000/orders \
  -H "Content-Type: application/json" \
  -d '{"order": {"title": "Widget Pack", "total": "49.99", "status": "pending"}}'
```

Update an order (fires `order.updated`):

```bash
curl -X PATCH http://localhost:3000/orders/1 \
  -H "Content-Type: application/json" \
  -d '{"order": {"status": "confirmed"}}'
```

Cancel an order (fires `order.cancelled`):

```bash
curl -X PATCH http://localhost:3000/orders/1 \
  -H "Content-Type: application/json" \
  -d '{"order": {"status": "cancelled", "cancelled_at": "2026-06-29T12:00:00Z"}}'
```

The seed data creates a subscription pointing to `http://localhost:4000/webhooks`. Point it at any local receiver (e.g. a `webhook.site` URL or a local listener) by updating the subscription record directly:

```ruby
RailsWebhookOutbox::Subscription.first.update!(url: "https://webhook.site/your-id")
```

[Back to top](#table-of-contents)

## Upgrading

Some releases need action from you, such as a database migration. Read [UPGRADING.md](UPGRADING.md)
before updating the gem, and check the **BREAKING** entries in the [CHANGELOG](CHANGELOG.md).

**0.4.0 requires a new table** (`webhook_outbox_delivery_attempts`): run `bin/rails db:migrate`
before deploying. See [Upgrading to 0.4.0](UPGRADING.md#upgrading-to-040).

[Back to top](#table-of-contents)

## Contributing

Bug reports and pull requests are welcome on [GitHub](https://github.com/eclectic-coding/rails_webhook_outbox).

[Back to top](#table-of-contents)

## License

The gem is available as open source under the terms of the [MIT License](https://opensource.org/licenses/MIT).

[Back to top](#table-of-contents)
