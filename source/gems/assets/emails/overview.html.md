# Email templates

LesliAssets provides responsive transactional email templates written in MJML and compiled to Rails ERB views.

## Templates

| Email | MJML source | Generated Rails view |
| --- | --- | --- |
| Welcome | `source/mails/lesli/welcome.mjml` | `app/views/lesli_assets/emails/lesli/welcome.html.erb` |
| Confirmation | `source/mails/devise/confirmation_instructions.mjml` | `app/views/lesli_assets/emails/devise/confirmation_instructions.html.erb` |
| Password reset | `source/mails/devise/reset_password_instructions.mjml` | `app/views/lesli_assets/emails/devise/reset_password_instructions.html.erb` |
| Account invitation | `source/mails/lesli_shield/invitation_mailer/account_invitation.mjml` | `app/views/lesli_shield/invitation_mailer/account_invitation.html.erb` |

Shared MJML fragments for the head, header, footer, logo, and social content live in `source/mails/partials`.

## Shared design

### Shared email identity

Configure email identity in the host application's Lesli initializer, using the
existing `config.mailer` hash:

```ruby
Lesli.configure do |config|
    config.mailer.merge!(
        name: "Hola.gt",
        logo_url: "email-logo.png",
        website_url: "https://hola.gt",
        social_links: {},
        store_links: {}
    )
end
```

Core provides Lesli's name, public logo, website, social links, and store links
by default. Merge individual settings to preserve the other defaults, including
`templates`. Replace `social_links` or `store_links` with an empty hash when the
application has no links to show. Social keys are `facebook`, `x`, `instagram`,
and `linkedin`; store keys are `app_store` and `google_play`.

`logo_url` accepts a logical Rails image path, such as `email-logo.png` or
`lesli_assets/brand/app-logo.png`, as well as an absolute public HTTP(S) URL.
Place local images under `app/assets/images` in the host application. Core resolves
the path at email generation time through Rails, preserving host asset overrides,
the fingerprinted filename and any configured asset host. It then makes the URL
absolute using `config.action_mailer.default_url_options`. Do not call asset
helpers in the initializer or hardcode the generated hash.

A root-relative public path, such as `/images/email-logo.png`, is also supported,
but files under `public/` do not receive an asset fingerprint. External logo URLs
are preserved. Prefer HTTPS and PNG for email compatibility. Website, social and
store destination URLs must still be absolute public HTTP(S) URLs.

Configure the mailer host, protocol and any development port so generated image
URLs are reachable by email recipients. In production, precompile and publish the
assets before sending emails; a development localhost URL is not publicly accessible.

Mailers expose these settings as `@app[:mailer]`, including `:name`, `:logo_url`,
`:website_url`, `:social_links`, and `:store_links`. This is application branding;
`@app[:company]` remains the recipient's account information and `@app[:host]`
remains the host built from Action Mailer URL options. Configure
`config.action_mailer.default_url_options` separately for authentication links.

All four compiled templates read this identity at render time. Social and store
sections disappear entirely when their configured links are empty, and individual
links are displayed only when present.

Visible shared copy and the confirmation, recovery, and welcome messages use
`lesli_assets.emails.*` keys in `config/locales/translations.en.yml` and
`translations.es.yml`. Override the same keys in the host application to adapt
the wording to its product. Interpolations include `%{app}`, `%{name}`, and
`%{year}`. Invitation content continues to use the translated parameters prepared
by LesliShield; its preheader and shared frame use the Assets translations.

All transactional emails use the same small design system defined in `source/mails/partials/head.mjml`:

| Element | Shared treatment |
| --- | --- |
| Canvas | Neutral 50 background (`#F8FAFC`) and a 600px maximum width |
| Card | White surface, Neutral 200 border, 16px radius, and responsive padding |
| Brand | Configured application logo and canonical Lesli Blue (`#276AD6`) |
| Type | System font stack with shared title, greeting, body, note, and footer styles |
| Action | One primary button style with a high-contrast white label |
| Footer | App Store and Google Play badges, social profiles, and compact copyright information |

`header.mjml`, `logo.mjml`, and `footer.mjml` provide the shared frame. The footer composes `appstore.mjml`, `social.mjml`, and `copy.mjml`, so updates to those fragments reach every transactional email. Each template supplies only its preheader, title, message, primary action, and any message-specific artwork or note.

Email styling intentionally uses explicit color values instead of application CSS variables. Most email clients isolate or rewrite styles and cannot resolve the Rails application's runtime theme. Keep the values synchronized with the stable tokens documented in the [Lesli brand palette](/gems/assets/theme/brand).

## Build workflow

Install the locked Node dependencies, then edit the MJML source and compile readable development output with:

```shell
make build.mails
```

Generate minified production output with:

```shell
make prod.mails
```

The HTML ERB files under `app/views/lesli_assets/emails` are generated artifacts. Make lasting changes in the MJML source or shared includes, then rebuild.

The compiler expects the source and destination folders tracked by the repository to exist. Add any new template folder before adding its path to `MJML_FILES`.

## Validation

Run the complete email build validation with:

```shell
make test.mails
```

This command compiles every template in development and production modes. The production build runs last, leaving the committed Rails views in their release format.

The Ruby test suite handles template syntax and renders each generated view with representative user and URL data:

```shell
bundle exec rake test
```

To run only the email template checks:

```shell
bundle exec ruby -Itest test/email_templates_test.rb
```

These tests render all four generated templates with the default Lesli identity
and a custom Hola identity in English and Spanish. They check logo and website
substitution, optional links, interpolation, authentication URLs, encoded token
preservation, and the shared design colors. No messages are delivered.

For visual review, render the messages to HTML using a Rails preview or the
mailer's `.message` method. For a multipart message, preview
`message.html_part.decoded`; otherwise use `message.body.decoded`. Check the
result at desktop and 375 px mobile widths:

- Images load, the logo retains its proportions, and content does not overflow.
- Primary buttons remain readable and point to the intended host and route.
- Confirmation and password-reset query parameters preserve the supplied token.
- Custom branding replaces visible Lesli names and navigation destinations.
- Empty social and store hashes remove their sections, including headings;
  individual unconfigured links also disappear.
- Both locales render without missing translation messages.

The configured logo URL must be publicly reachable after deployment. A local
preview can serve the host's PNG at that URL to check its appearance, but that
does not verify production availability. Shared decorative icons may continue
to use the Lesli CDN; their URLs are image resources, not navigation links.

The branding update was checked in Chromium at 960 px and 375 px for all four
messages, both identities, and both locales (32 rendered previews). Checks
covered horizontal overflow, loaded images, visible branding, optional sections,
and action destinations. The unchanged primary button colors, white on
`#276AD6`, have a contrast ratio of approximately 5.10:1. Hola's logo was served
from its local public PNG during this review; its deployed URL still needs an
availability check after release. Authentication mailer checks also verified
HTTPS host routes and recovery/confirmation token encoding with reserved
characters. These checks render messages without sending them or redeeming
tokens against user records.

Before a release, also preview the emails at desktop and mobile widths and send them to Gmail, Apple Mail, and Outlook test inboxes. These clients use different rendering engines, so this final compatibility check cannot be replaced by HTML compilation alone.

## Rails integration

Lesli loads these views through the LesliAssets Rails engine and uses `lesli_assets/emails` as the default Action Mailer template path. The host application remains responsible for its sender and public URL:

```ruby
# config/environments/production.rb
config.action_mailer.default_options = {
    from: ENV.fetch("LESLI_MAILER_FROM", "no-reply@lesli.dev")
}

config.action_mailer.default_url_options = {
    host: ENV.fetch("LESLI_HOST"),
    protocol: "https"
}
```

LesliShield uses these settings for confirmation, password-reset, welcome, and
account-invitation emails. `LESLI_MAILER_FROM` can override the sender
directly. Custom headers supplied by Devise, such as `from`, `reply_to`,
`subject`, and `to`, are preserved.

When LesliMailer is installed, Rails exposes deterministic previews that do not require database records:

```text
/rails/mailers/lesli_mailer/devise_mailer/welcome
/rails/mailers/lesli_mailer/devise_mailer/confirmation_instructions
/rails/mailers/lesli_mailer/devise_mailer/reset_password_instructions
```

<section class="lesli-markdown-info">
    <p><a target="blank" href="https://github.com/LesliTech/LesliAssets/tree/master/docs/emails/overview.md"><i class="ri-external-link-fill"></i>&nbsp;Edit this page</a><p/>
    <p><b>Last Update: </b>2026/11/29</p>
</section>

<!-- This code was automatically generated -->
<!-- to update this docs please run rake docs:build -->

