# Configuration and presentation

LesliDate reads `Lesli.config.datetime` from the Lesli initializer. Database
timestamps are interpreted as UTC; the active Rails timezone controls presentation. The fluent
API stays the same:

```ruby
LesliDate::Formatter.new(value).date.to_s
LesliDate::Formatter.new(value).time.to_s
LesliDate::Formatter.new(value).date_time.to_s
LesliDate::Formatter.new(value).date_words.to_s
```

## Initializer formats

Each selector reads the same-named symbol key from `datetime[:formats]`. These
are the patterns supplied by the Lesli initializer:

```ruby
config.datetime = {
  time_zone: "America/Guatemala",
  start_week_on: "monday",
  formats: {
    date: "%d/%m/%Y",
    time: "%H:%M",
    date_time: "%d/%m/%Y %H:%M",
    date_words: "%A, %B %d, %Y",
    date_time_words: "%A, %B %d, %Y, %H:%M",
    date_time_words_pm: "%A, %B %d, %Y, %I:%M %p",
    date_time_words_day: "%A, %B %d, %Y, %H:%M"
  }
}
```

`date_words_day` is also configurable. When omitted, it uses its fallback.
`start_week_on` remains part of Lesli's configuration and does not change how
this formatter parses or presents a value.

## Missing settings and validation

The entire `formats` hash is optional: absent, `nil`, or empty hashes use the
fallback patterns listed in the [Formatter API](/gems/date/api/formatter).
Partial hashes override only the supplied keys, and individual `nil` values
also use the fallback. Defaults are merged without modifying the initializer.
Existing formatters retain their patterns if configuration changes later.

Output patterns must be nonempty strings. Empty or whitespace-only strings,
invalid text encoding, and other value types raise `LesliDate::InvalidFormat`
when constructing the formatter. A non-hash `formats` value also raises this
error. Every configured pattern is checked, even if its selector is not used.

Syntax checks delegate to Ruby's `strftime`; there is no directive allowlist or
custom pattern compiler. Directives that Ruby preserves as literal text retain
that behavior. Native formatting exceptions are exposed as `InvalidFormat`.

## Profile timezone

Output zone precedence is:

1. An explicit `zone:` argument (an IANA name or `ActiveSupport::TimeZone`).
2. `LesliDate.time_zone` for the current execution context.
3. `Lesli.config.datetime[:time_zone]`.
4. The active Rails `Time.zone`, then UTC.

Core assigns the profile zone once per request:

```ruby
LesliDate.time_zone = current_user.effective_timezone
Date2.new(event.start_at).date_time.to_s
```

The context uses `ActiveSupport::CurrentAttributes`; Rails clears it around
requests and jobs, including failures. It does not change `Time.zone`. Outside
the Rails executor (for example, a standalone script), clear it explicitly with
`LesliDate.time_zone = nil` when finished, or pass `zone:` to each formatter.

`current_user.effective_timezone` falls back to the Lesli initializer, then the
Rails application timezone. Existing formatter instances retain their selected
zone. Login does not store a timezone in the session.

`input_zone:` defaults to UTC for strings without an offset. Unknown zones
raise `LesliDate::InvalidTimeZone`. Database storage remains UTC.

## Jobs and emails

Pass the recipient's zone where dates are formatted, including in queued jobs
and mailer templates. Neither a session nor a controller callback is needed:

```ruby
# Inside a job, service, or mailer template with the recipient available:
Date2.new(event.start_at, zone: recipient.effective_timezone).date_time.to_s
```

For multiple recipients, format each recipient's content in their own zone.
This does not alter stored timestamps or the Rails execution timezone.

## Native Rails translations

`to_s` calls `I18n.localize` with the configured pattern. It uses the backend,
locale data, fallbacks and customizations already configured by the Rails
application. LesliDate does not register locales, ship translations, change the
backend or alter `I18n.locale`.

By default, each call to `to_s` uses the current `I18n.locale`. Set `locale:` to
choose a language for one formatter:

```ruby
I18n.with_locale(:es) do
  LesliDate::Formatter.new("2026-10-22").date_words.to_s
  # => "jueves, octubre 22, 2026", with the initializer above
end

LesliDate::Formatter.new("2026-10-22", locale: :en).date_words.to_s
# => "Thursday, October 22, 2026"
```

The pattern controls order and punctuation; I18n supplies words for directives
such as `%A`, `%a`, `%B`, `%b`, `%p` and `%P`. Ruby/Rails also determine casing,
so `%p` uses uppercase AM/PM text. The input parser is unchanged and does not
use this output locale to interpret strings.

Use the translations Rails already loads, including the application's existing
Rails locale-data dependencies. Only add keys in Lesli or the host application's
locale files when customization is desired. For example, an optional override
file can contain just:

```yaml
es:
  time:
    am: "a. m."
    pm: "p. m."
```

All other translations remain with the existing I18n backend. Missing locales
or translations follow Rails/I18n's configured behavior; LesliDate does not add
a separate fallback language or translation-loading mechanism.

<section class="lesli-markdown-info">
    <p><a target="blank" href="https://github.com/LesliTech/LesliDate/tree/master/docs/about/configuration.md"><i class="ri-external-link-fill"></i>&nbsp;Edit this page</a><p/>
    <p><b>Last Update: </b>2026/11/21</p>
</section>

<!-- This code was automatically generated -->
<!-- to update this docs please run rake docs:build -->

