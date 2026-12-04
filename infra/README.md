# infra — makeitmoreinteresting.com

Self-contained Terraform project for the *interesting* website, built the same way
[BoardingFlow/infra](https://github.com/outrightmental/BoardingFlow/tree/main/infra) is (which
follows FishCareers', which follows outrightmental.com's, which follows TransformationLab's).
One project owns the whole stack for one property — including the GitHub repository it lives in.

## What this project owns

| File | Resources | Purpose |
| ---- | --------- | ------- |
| `repo.tf` | `github_repository.interesting` | The repository itself — `outrightmental/interesting` is repo-as-code: name, visibility, merge settings, all here. It pre-existed this configuration, so the first apply **adopts** it via an import block; `archive_on_destroy` means a destroy archives rather than deletes it. There is no `pages` block, which is how GitHub Pages stays retired. |
| `issue-labels.tf` | `github_issue_label.steer`, `github_issue_label.broken` | The two labels the issue forms in [`.github/ISSUE_TEMPLATE/`](../.github/ISSUE_TEMPLATE) ask for, so the way a visitor steers the site is owned here with the repository rather than created by hand. A form naming a label the repository lacks is not an error — GitHub files the issue without it — so the forms work before this is applied and the labels stick once it has been. |
| `dns.tf` | `aws_route53_zone.primary`, `aws_route53domains_registered_domain.primary` | The `makeitmoreinteresting.com` hosted zone, and the domain's registration pointed at it. The site used to live at `interesting.outright.io`, a subdomain of a studio-wide zone this project could only read; its own apex domain has nothing in it but this site, so the zone is owned here with the rest of the stack. The domain is registered with Amazon Registrar in this same account, so its nameservers are set from the zone here too, and a registration pointing anywhere else is a plan diff rather than a site nobody can resolve. The registration is adopted, never registered or transferred: a destroy leaves it alone. |
| `dns.tf` (mail) | `aws_ses_domain_identity.primary` + verification, DKIM, MAIL FROM; `aws_route53_record.mx` | The domain's half of its mail: the SES identity that lets SES receive for `makeitmoreinteresting.com`, the DKIM and MAIL FROM records Mailbot publishes for the domains it manages, and the inbound MX. The routing — `webmaster@` and `support@` to `charneykaye@gmail.com` — is [Mailbot](https://github.com/outrightmental/mailbot)'s; see [Mail](#mail). |
| `website.tf` + `modules/website` | S3 bucket + CloudFront distribution, ACM certificate + DNS validation, A/AAAA alias records | The static site at https://makeitmoreinteresting.com/, also served at `www.` from the same distribution (one certificate with www as a SAN, both hostnames as CloudFront aliases, four alias records from one `for_each`). The module is copied from BoardingFlow/infra, with the three changes listed under [Notes](#notes). |
| `iam-deploy.tf` | `makeitmoreinteresting-com-deploy` IAM user + key + policy | Dedicated deploy credentials for the GitHub Actions workflow (S3 sync + CloudFront invalidation), scoped to exactly this bucket and this distribution. |
| `github.tf` | Repository Actions secrets | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_S3_BUCKET`, `AWS_CLOUDFRONT_DISTRIBUTION_ID` — set from this project's own resources so the deploy can never drift from the infrastructure. A single apply rotates the deploy credentials end to end. Plus `GA_MEASUREMENT_ID`, the GA4 property the site reports to (`ga_measurement_id` in `locals.tf`): not a credential, since the deploy publishes it in every page, but owned here so the repository itself holds no measurement ID. And `CLICKADU_BANNER_SRC` and `CLICKADU_IN_PAGE_PUSH_SRC`, the two Clickadu zones the worlds serve ads from (`clickadu_banner_src` and `clickadu_in_page_push_src` in `locals.tf`, each the `src` of the `<script>` Clickadu's *get code* gives for the zone), for the same reason; a zone left empty there sets no secret, and the site is published without that format. |
| `data.tf` | *(read-only)* | The AWS account id, read from the caller rather than written down. Nothing else is read from outside this project any more: the hosted zone used to be, back when the site was a subdomain of `outright.io`. |

## Usage

Terraform here is applied by hand, locally — no workflow in this repository runs
`terraform plan` or `terraform apply`, and none should. The infrastructure changes when the
studio decides it does, not when a branch merges. The only Terraform in CI is
`fmt -check` + `validate` in [`test.yml`](../.github/workflows/test.yml), which reads no state
and needs no credentials.

```bash
export GITHUB_TOKEN=$(gh auth token)   # for the github provider (repo + secrets)
terraform -chdir=infra init            # add -reconfigure if a previous init pointed elsewhere
terraform -chdir=infra plan
terraform -chdir=infra apply
```

PowerShell equivalent for the token: `$env:GITHUB_TOKEN = (gh auth token)`.

State is kept in the shared S3 backend under the `makeitmoreinteresting.com` key (`main.tf`),
independent of every other property's state. It was under `interesting.outright.io` until the
domain moved; see [Moving the domain](#moving-the-domain) for the migration.

## First-time order

Unlike a fresh bootstrap, the repository and its content already exist, so the first apply
adopts rather than creates the repo:

1. `terraform apply` from a local checkout — **imports the existing repo**, creates the bucket,
   distribution, certificate, DNS, deploy user, and the repo's Actions secrets. The same apply
   asks GitHub to turn the repository's Pages site off, since `repo.tf` no longer configures one;
   confirm that under *Settings → Pages* afterwards.
2. `git push` to `main` (or run the *Deploy site* workflow by hand) — the workflow builds `site/`,
   syncs the result to the bucket, and invalidates the distribution.

The certificate is DNS-validated automatically (validation records land in this project's own
`makeitmoreinteresting.com` zone and `aws_acm_certificate_validation` blocks until issued), so a
first apply takes a few minutes — most of it CloudFront distribution creation. It can only
succeed once the domain's nameservers point at that zone: ACM resolves the validation record over
public DNS, so an undelegated zone makes the apply wait until it times out. Create and delegate
the zone first, as step 2 of [Moving the domain](#moving-the-domain) does.

**Run step 1 around the time the retirement of GitHub Pages merges.** Until it has run there is
no live deploy at all: the Pages publisher is gone from `deploy.yml`, and the AWS job finds no
secrets, so it says so in its summary and finishes green rather than failing on every hourly
commit. The first push after the apply publishes for real, with no change needed to the workflow.

## Moving the domain

The site was served from `interesting.outright.io` until the studio acquired
**makeitmoreinteresting.com**. Everything in this project now names the new domain, and three of
those things cannot simply be updated in place: the **bucket** is named after the domain, so it is
replaced; the **backend state key** is too, so the state has to be migrated; and the **hosted
zone** is a different zone altogether, which the registrar has to be pointing at before anything
that depends on it can apply. So the move is not one `terraform apply` — it is this order, once,
by hand.

Run it with the token exported, as in [Usage](#usage): `export GITHUB_TOKEN=$(gh auth token)`.

1. **Migrate the state.** `main.tf`'s backend key changed with the domain, so the first `init`
   after this merges has to carry the state across:

   ```bash
   terraform -chdir=infra init -migrate-state
   ```

   Terraform notices the key is different and offers to copy the state from
   `interesting.outright.io` to `makeitmoreinteresting.com`; answer `yes`. The old object is left
   where it was — delete it once the move is finished (step 6), not before.

2. **Create the zone, then delegate the domain to it.** Nothing else can be applied until public
   DNS answers for names in the new zone, because that is how ACM validates the certificate. The
   registered domain takes its nameservers from the zone, so targeting it creates both and points
   the registration at the zone:

   ```bash
   terraform -chdir=infra apply -target=aws_route53domains_registered_domain.primary
   terraform -chdir=infra output route53_name_servers
   ```

   Then wait until the delegation is live:

   ```bash
   dig +short NS makeitmoreinteresting.com @1.1.1.1
   ```

   Do not go on until that answers with the four `route53_name_servers`. A `.com` delegation is
   usually minutes, but it is the registry's clock, not ours, and a premature step 4 just sits in
   `aws_acm_certificate_validation` until it times out.

3. **Empty the old bucket.** Renaming the bucket means replacing it, and Terraform cannot delete a
   bucket that still has objects in it (`modules/website` sets no `force_destroy`, deliberately —
   it is shared with BoardingFlow). The bucket holds nothing but a mirror of the last build, so
   emptying it costs nothing that the next deploy will not put back:

   ```bash
   aws s3 rm s3://interesting.outright.io --recursive
   ```

   From here until step 5 the old host serves errors. It is being retired anyway.

4. **Apply the rest.**

   ```bash
   terraform -chdir=infra plan
   terraform -chdir=infra apply
   ```

   One apply does all of the rest: the new certificate is requested and DNS-validated in the new
   zone; the `makeitmoreinteresting.com` bucket is created and the old one destroyed; the
   distribution's aliases, origin and certificate are updated in place; the apex and `www` alias
   records are created; and the old `interesting.` A/AAAA and cert-validation records are deleted
   out of the `outright.io` zone, which is what retires the old host. The deploy IAM user is
   renamed in place, but its access key is replaced — `aws_iam_access_key.deploy` is keyed on the
   user's name — and the same apply writes the new key and the new bucket name into the
   repository's Actions secrets, so the deploy never holds a credential or a target that no longer
   exists. Budget ten to twenty minutes, nearly all of it the CloudFront update.

5. **Publish.** Run *Deploy site* by hand (or push to `main`): the new bucket is empty until the
   workflow syncs a build into it and invalidates `/*`.

6. **Then, by hand, the things Terraform does not own:**

   - Delete the old `interesting.outright.io` object from the `outrightmental-terraform-state`
     bucket, now that step 1's copy has been proven by a successful apply.
   - Delete the second `makeitmoreinteresting.com` hosted zone, the one commented *HostedZone
     created by Route53 Registrar*. Registering the domain made it, and the registration pointed at
     it until step 2. Wait two days after step 2 first: that is the `.com` NS TTL, so until then
     a resolver can still be asking it.
   - Point the GA4 data stream at `https://makeitmoreinteresting.com/`. The measurement ID is
     unchanged (`ga_measurement_id` in `locals.tf`) — GA4 measures a stream, not a hostname — so
     nothing in this project or the repository changes with it.
   - Check that `https://makeitmoreinteresting.com/` and `https://www.makeitmoreinteresting.com/`
     both serve the site over HTTPS, and that a made-up path still gets `error.html` with a 404.

### What the move deliberately leaves out

- **`interesting.outright.io` redirects, outside this project.** The move left the old
  distribution (`E2S9S7F5QABLLI`), its certificate, its records in the `outright.io` zone and its
  bucket in place, still serving the last build. On 2026-12-03 the bucket was emptied and its
  website configuration set to redirect every request to `https://makeitmoreinteresting.com`,
  path and all (a 301 from S3, through the old distribution). None of it is in this project's
  state; the old `interesting.outright.io` state object in `outrightmental-terraform-state` still
  describes the bucket as a website, so never apply against that key: it would put the old
  configuration back.
- **`www` serves the same site rather than redirecting to the apex.** Both hostnames are aliases on
  one distribution, which is one certificate SAN and two more records; making `www` 301 to the apex
  instead would need a CloudFront Function and a reason. The site publishes no canonical URL in any
  page (every link in `/site` is relative, and `sitemap.xml` uses relative `<loc>` values), so it
  has no absolute address to disagree with.

## Mail

`webmaster@makeitmoreinteresting.com` and `support@makeitmoreinteresting.com` forward to
`charneykaye@gmail.com`. No other address on the domain receives anything: mail to one matches no
SES receipt rule in the account and bounces as *address does not exist*.

Two projects share the work, split at the zone's edge:

- **This project owns everything published in the zone** (`dns.tf`): the SES domain identity and
  its `_amazonses` verification `TXT`, the three Easy DKIM `CNAME`s, the custom MAIL FROM
  (`mail.makeitmoreinteresting.com`, its `MX` to `feedback-smtp.us-east-1.amazonses.com` and its
  SPF `TXT`), and the apex `MX`, `10 inbound-smtp.us-east-1.amazonaws.com`. Apart from the
  verification wait, they are the same records Mailbot writes for the domains it manages itself,
  so a domain looks the same whichever state verified it.
- **[Mailbot](https://github.com/outrightmental/mailbot) owns the routing.** Its
  `src/forwarder/config.json` lists `webmaster@` in its existing *Operations* mailbox and
  `support@` in its existing *Support* mailbox, both of which deliver to `charneykaye@gmail.com`.
  Its Terraform derives the receipt rule (`mailbot-makeitmoreinteresting-com`) and the forwarder's
  send permission from that file, so the two addresses are the whole of Mailbot's change. Mailbot
  must **not** also list the domain in `mx_enabled_domains` or `managed_identity_domains`: the MX
  and the identity are owned here, and two states writing one record fight over it on every
  apply.

Forwarded mail arrives From a `relay.outright.io` address Mailbot derives per sender, shown as
`<sender> via Operations` or `<sender> via Support`, with `Reply-To` set to the original sender.

### Turning it on

Once, by hand, in this order. Run it with `GITHUB_TOKEN` exported as in [Usage](#usage).

1. **Apply here.**

   ```bash
   terraform -chdir=infra apply
   ```

   This creates the identity and its records and publishes the MX, then waits in
   `aws_ses_domain_identity_verification` until SES has resolved the verification record. That
   takes minutes in a zone that is already delegated, which this one is once
   [Moving the domain](#moving-the-domain) is done. DKIM verifies on its own clock afterwards:

   ```bash
   aws sesv2 get-email-identity --email-identity makeitmoreinteresting.com \
     --query '{verified: VerifiedForSendingStatus, dkim: DkimAttributes.Status}'
   dig +short MX makeitmoreinteresting.com @1.1.1.1
   ```

   Until step 3, mail for the domain reaches SES, matches no rule and bounces. Before this change
   the domain had no MX at all, so senders got a failure then too.

2. **Check there is exactly one zone named `makeitmoreinteresting.com`.** Mailbot reads every
   receiving domain's zone by name (`data "aws_route53_zone" "domain"` in its `infra/data.tf`),
   and that lookup fails if two public zones answer to the name. The second one is the zone the
   registrar made, which step 6 of [Moving the domain](#moving-the-domain) deletes:

   ```bash
   aws route53 list-hosted-zones-by-name --dns-name makeitmoreinteresting.com \
     --query "HostedZones[?Name=='makeitmoreinteresting.com.'].[Id, Config.Comment]" --output text
   ```

   This should print one line, the zone commented `owned by outrightmental/interesting`.

3. **Route the addresses in Mailbot.** In a Mailbot checkout, add the two addresses to
   `src/forwarder/config.json`, run its tests, and apply:

   ```diff
          {
            "id": "operations",
            "name": "Operations",
            "inbound": [
              …
   -        "press@auth.outrightmental.com"
   +        "press@auth.outrightmental.com",
   +        "webmaster@makeitmoreinteresting.com"
            ],
   …
          {
            "id": "support",
            "name": "Support",
            "inbound": [
              …
   -        "hiya@auth.outrightmental.com"
   +        "hiya@auth.outrightmental.com",
   +        "support@makeitmoreinteresting.com"
            ],
   ```

   ```bash
   node --test src/*/ tools/
   terraform -chdir=infra apply
   ```

   The plan should add exactly one receipt rule, `mailbot-makeitmoreinteresting-com`, listing the
   two addresses. It should also update the forwarder's code (it bundles `config.json`) and its
   IAM policy, and change nothing else.

4. **Verify end to end.** Send a message to each address from a mailbox other than
   `charneykaye@gmail.com`. Gmail can file a message you sent yourself under *Sent* rather than
   *Inbox*, so a test from that mailbox proves nothing. Then check each message:

   - lands in Mailbot's archive bucket, under `inbound/`;
   - is logged by the forwarder in `/aws/lambda/mailbot-forwarder`, with mailbox `operations`
     (webmaster@) or `support` (support@);
   - arrives at `charneykaye@gmail.com`, and replying to it addresses the original sender.

   A message to any other address on the domain should bounce.

## Publishing

[`.github/workflows/deploy.yml`](../.github/workflows/deploy.yml) is the pipeline for `main`:
test, then build `site/` and sync the result to the bucket (`--delete` keeps the bucket an exact
mirror) and invalidate `/*`. `site/` is source now, not the finished artifact: `npm ci` and
`npm run build` render its templates and compile its Sass into a folder under `RUNNER_TEMP` (see
the repository's own README for the pipeline), and it is that built folder — never the checkout —
that is published. The deploy refuses to sync a build with no `index.html` or `error.html`.

One file is changed on the way, and only one: `js/analytics.js` ships a
`__GA_MEASUREMENT_ID__` placeholder, and the deploy replaces it with the `GA_MEASUREMENT_ID` secret
in the built artifact — the build copies the file through verbatim, placeholder and all — after
checking the value against `^G-[A-Z0-9]+$`. The same file ships `__CLICKADU_BANNER_SRC__` and
`__CLICKADU_IN_PAGE_PUSH_SRC__`, which the next step replaces with the two Clickadu secrets after
checking each is an `https:` or protocol-relative address and nothing else (issue #110, see the
repository's own README under *Advertising*). So no measurement ID and no ad zone is committed, and
a checkout the deploy has not run over keeps every placeholder, which switches that file off: no
Google tag, no ads, no consent banner, no cookies. If a secret is not set the site is published
without that part rather than not published at all.

To start serving ads: create a *Banner* zone and an *In-Page Push* zone for the site in Clickadu's
publisher dashboard (no other format — the site serves no popunder or interstitial), copy the `src`
of each zone's *get code* `<script>` into `clickadu_banner_src` and `clickadu_in_page_push_src` in
`locals.tf`, `terraform apply`, and deploy. Either can be left empty. A banner zone that asks which
element to fill is pointed at `#site-ad-banner`.

Not-found requests are served `site/error.html` by a CloudFront custom error response
(`modules/website/cloudfront.tf`): a key that is not in the bucket makes the S3 *website*
endpoint answer 404 — 403 if an object is there but unreadable — and the distribution maps both
to `/error.html`, kept as a 404 status so caches and crawlers are never told the page exists.
That replaces the `site/404.html` copy the GitHub Pages deploy made.

A page is also served at its address without the extension: `/terms` answers with `terms.html`
and `/privacy` with `privacy.html` (issue #108), as does `/quiet-room` or any other page. A
CloudFront Function on viewer-request (`modules/website/extensionless.js`) rewrites any request
whose last segment has no dot to that name plus `.html`, before the cache, so both addresses share
one cached copy. It is a rewrite, not a redirect: the browser stays at `/terms`, which sits in the
same folder as `/terms.html`, so every relative link on the page resolves the same either way, and
the `.html` addresses the nav, the sitemap and every cross-link name keep working untouched. The
rule reads the shape of the address rather than a list of pages, so a page the hourly run adds has
its short address on its first deploy, with no apply; a name no page has still gets `error.html`
with a 404. Building `terms/index.html` instead would not do: the S3 website endpoint answers
`/terms` for a folder with a redirect to `/terms/`, and from there every relative link the site is
written with resolves one folder too deep. After an apply that changes the function, check that
`https://makeitmoreinteresting.com/terms` and `/privacy` answer 200 with those pages, and that
`/terms.html` still does.

GitHub Pages is retired: no `pages` job in `deploy.yml`, no `pages` block in `repo.tf`, and
CloudFront is the site's only publisher.

## Notes

- `modules/website` is BoardingFlow's module with three changes, all in `cloudfront.tf`:
  the `custom_error_response` blocks that serve the error document (BoardingFlow has none —
  its site has no equivalent of `error.html`), an empty `blacklist_locations` now meaning
  no geo restriction rather than an apply CloudFront must reject, and the `extensionless`
  CloudFront Function that serves `/terms` with `terms.html`, whose code is the one file the
  module adds (`extensionless.js`). `_inputs.tf` and `_outputs.tf`
  are byte-identical and `s3.tf` differs only in its header comment, so a fix in either property
  ports to the other.
- The distribution geo-blocks `CN`, the studio default inherited with the module
  (`blacklist_locations` in `modules/website/_inputs.tf`). Pass `[]` from `website.tf` to serve
  everywhere.
- `PriceClass_100` keeps edge locations to North America and Europe.
- `validate` reports two deprecation warnings, both from the `github` provider and both deliberate.
  One is for `vulnerability_alerts` on `github_repository.interesting`: there is a dedicated resource
  for it now, but it is kept inline because written that way it is adopted by the repo's own import,
  where a separate resource would need its own import block. The other is for `plaintext_value` on
  the Actions secrets, which the provider would rather have as `value`; identical warnings collapse
  into one, so it is reported against whichever secret comes last in `github.tf` and covers all five.
  The provider is pinned to `~> 6.2`, so neither argument can disappear underneath this project.
- `.terraform.lock.hcl` is committed, as `terraform init` wrote it — currently byte-identical to
  BoardingFlow's, so both properties run the same provider versions. It carries the registry's
  platform-independent hashes, so an `init` verifies on any OS; the first `init` on a new one
  also appends that platform's own hash. To record them all up front instead:
  `terraform -chdir=infra providers lock -platform=linux_amd64 -platform=darwin_arm64`.

## Costs

A static site behind CloudFront's `PriceClass_100` with a handful of visitors rounds to pennies
per month: S3 storage (`site/` is a few hundred KB), CloudFront requests, one Route53 query
volume. The one fixed charge rather than a usage one is the hosted zone, at $0.50 a month: it used
to be the shared `outright.io` zone, already paid for, and `makeitmoreinteresting.com`'s is this
property's own (`dns.tf`), so its bill is too. The domain registration is a yearly Amazon
Registrar charge: `dns.tf` adopts the registration to set its nameservers, but never registers
or pays for the domain.

Mail adds nothing here: an SES identity and its records cost nothing to hold, and the per-message
charges for receiving and forwarding are billed to Mailbot's resources, which do that work.

The hourly AI iteration makes this busier than a normal property: roughly 720 deploys a month,
each one an `aws s3 sync` and an invalidation. An invalidation of `/*` counts as one path, so
that stays inside CloudFront's 1,000 free paths a month. The extensionless-address function runs
once per request, and CloudFront Functions' first two million invocations a month are free.
