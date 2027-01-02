# Growlight — public site

The pages served at <https://growlight.github.io/>: a studio landing page, and privacy and
support pages for each app. Plain static HTML, one stylesheet, no build step.

This repo is public so that GitHub Pages serves it for free. The apps themselves are private.

## This repo is a submodule of the app it describes

It is vendored into the CouplesBudget project at `external/growlight`, and the pointer on that
project's `main` records which version of the policy a given app version expects.

That means **editing a file here is not publishing it.** Publishing takes three steps, and it is
the middle one that gets forgotten:

1. Commit here.
2. **Push to `growlight/growlight.github.io`.** Until this happens nobody can read the change.
3. Commit the bumped submodule pointer in CouplesBudget, so `main` pins what is live.

There used to be a second copy of these files under `_docs/site/` in the app repo. It was deleted
because two copies of a legal document drift — and within a day, they had.

## Layout

One repo serves every app, each under its own directory:

```
growlight.github.io/
├── index.html                        → https://growlight.github.io/
├── style.css                           shared by every page
├── .nojekyll                           serve as-is, no Jekyll
└── couplesbudget/
    ├── index.html                    → /couplesbudget/
    ├── privacy/index.html            → /couplesbudget/privacy/
    └── support/index.html            → /couplesbudget/support/
```

App Store Connect wants a privacy URL, a support URL and an optional marketing URL per app;
those are the three `couplesbudget/` paths. A second app is a new directory and a card on the
landing page — no new repo, no Pages setup.

Every link is relative, so nothing depends on the hostname. The site can be served from any
origin unchanged.

## Renaming things

Nothing here is locked in, but the privacy URL is compiled into shipped app binaries and handed
to the App Store, so it has to keep resolving for builds already on people's phones.

**Renaming an app directory:** never delete the old path. Leave a stub at it —

```html
<meta http-equiv="refresh" content="0; url=/newname/privacy/">
<link rel="canonical" href="https://growlight.github.io/newname/privacy/">
<p>This page has moved to <a href="/newname/privacy/">/newname/privacy/</a>.</p>
```

Old builds keep working forever, for free. This is the advantage of one repo with directories:
you own the whole path namespace and can keep any URL alive.

**Renaming the org:** `growlight.github.io` stops resolving immediately, with no redirect. The
old name is released rather than destroyed, so claim it back at once — a new free org named
`growlight` holding a `growlight.github.io` repo full of redirect stubs. Have it ready *before*
renaming. A custom domain is the only genuinely rename-proof option.

## Keeping the policy honest

The app repo's `CLAUDE.md` section "Changes to what we collect are privacy-policy changes" says
when a code change obliges a policy review. This is the checklist it refers to — every claim
below was verified against the code and the live Supabase project, and each must be rechecked
when the code moves:

- Data is hosted by Supabase in AWS `us-west-2` (Oregon, USA) — the basis for the PIPEDA
  cross-border disclosure.
- No analytics, telemetry, crash-reporting or advertising SDKs. `supabase-swift` is the only
  package the project depends on directly; the transitive pins collect nothing. CI enforces the
  direct list.
- The operator (the developer) has administrative dashboard access to the database and can read
  account holders' data in plain text; it is NOT end-to-end encrypted. The policy says so in "How
  we protect your information" and lists "diagnosing and fixing problems" as a legitimate-interests
  purpose. Only add claims about how that access is limited (MFA, no copies outside the database)
  once they are actually practised.
- Production uses Supabase Free, which has no automatic database backups. CouplesBudget keeps
  no operator-run server backups. Recheck the backup and deletion disclosures before changing
  the Supabase plan or enabling backups (app repo issue #261).
- Transaction deletion is a hard delete, with no tombstone rows, and removes its payment method selection.
- Payment method options are household-managed labels and are visible to both members in a
  synced household. A retired option stays on transactions that used it. A saved method is
  optional and appears in the transactions CSV. Clearing the method removes the saved choice
  from the transaction. These are manually entered labels such as Cash or Visa.
- Account deletion removes the user's transactions, incomes, profile and unreferenced per-person
  budgets, and reassigns per-person budgets that still hold others' spending. It also removes
  their personal budget display order.
- Sign in with Apple requests `.fullName` and `.email`; a Hide My Email user only ever yields a
  relay address.
- Everything in a household is visible to both members — including which member bought the paid
  version, which the entitlement table's RLS policy deliberately exposes to the other member.
- Each member's budget display order is stored per user (`category_sort_orders`, app repo issue
  #151) and is READABLE household-wide but writable only by its owner. It is the first thing in
  the schema that differs per member rather than being wholly shared, so the "both members see
  everything" claim stays true while "both members can change everything" no longer is — the
  policy says so explicitly in "What your partner can see".
- Past budget amounts are stored (`category_budget_history`, app repo issue #271) when a member
  changes an amount "starting this month/year": one row per change, holding the amount the
  earlier months had. Household-scoped like the category itself, and cascades with it — deleting
  a category, a per-person budget on account deletion, or a whole household removes its history.
  "All months" rewrites those rows to the new amount rather than keeping the old one anywhere.
  The "Budget categories" row of the stored-records table says so; a change to what is kept, or
  any per-member visibility, changes that row.
- Monthly and annual carryover settings are stored with the budget category (`carryover_enabled`
  and `annual_carryover_enabled`, app repo issues #126 and #308). They sync with the category for
  signed-in households. The app calculates balances from budget and transaction history.
- Purchase records store an Apple transaction identifier, the product, the purchase time and a
  revocation time. No card number or payment credential is stored, and Apple — not us — processes
  the payment. Adding a payment processor of our own, or storing anything Apple sends beyond the
  transaction reference, changes this.
- Purchase records SURVIVE account deletion. `user_entitlements` has no FK to `auth.users` and
  `delete_own_account` does not touch it, deliberately: a refund can arrive after the account is
  gone. This is the one exception to the policy's "deletion is real" promise and it is disclosed
  in "What deletion actually does" — if the deletion function is ever changed to remove these
  rows, that paragraph must go with it.

Per-app privacy policies are deliberate. Apple expects each app's privacy URL to match that
app's App Privacy disclosures, and a shared studio-wide policy would either over-disclose for a
simple app or under-disclose for a complex one. Duplicate the boilerplate between apps instead;
a shared document drifts out of sync with at least one of them.

`policy-drift.yml` in the app repo fetches these pages daily and fails when they stop matching
the pinned submodule commit — catching both a commit that was never pushed here, and a push here
that `main` never pinned.

## The account-free tier

The app runs with no Supabase account at all (app repo issue #140): no sign-in, no sync, every
row on the device. The policy's "Two ways to use the app" section draws that line, and every
account-dependent claim after it — our database, cross-border transfer, sharing with the hosting
provider, backups, partner visibility, account deletion, the California categories — is scoped to
account holders explicitly.

Keep that scoping intact. If the free tier ever starts sending anything to a server, this is the
part of the policy that becomes false first, and it is currently the strongest privacy claim on
the page.
