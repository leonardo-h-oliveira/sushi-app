# MVP Release Checklist

This checklist defines when Sushi App can be considered a complete MVP. Each item must have verifiable evidence, such as a CI run, a deployment link, or a test record.

## Evidence recorded on October 28, 2026

The items below document features and tests. The remaining operational checks require acceptance in the actual deployment environment. See [issue #14](https://github.com/leonardo-h-oliveira/sushi-app/issues/14) for current release tracking.

- [x] PR #56 merged after the delivery test was fixed and passed.
- [x] PR #57 merged with order total confirmation and safe loading of store settings.
- [x] PR #58 merged with delivery areas, opening hours, exceptions, Pix, and operational approval controls.
- [x] PR #59 merged with persistent staff accounts and revocable sessions.
- [x] PR #60 merged with tests at 320 and 390 pixels, keyboard and accessibility checks, and PostgreSQL coverage.
- [x] PR #61 merged with structured, validated cash change amounts.
- [x] Migrations, seeding, ordering, the staff dashboard, tracking, and restore passed against an isolated PostgreSQL database in PR #60 CI run `40764970252`.
- [x] Payment and PostgreSQL tests passed in PR #61 CI run `40765359341`.
- [ ] Approve pricing, the menu, and restaurant information.
- [ ] Decide on production accounts, hosting plans, domain, cost limits, and owners.
- [ ] Provision a staff account in the selected environment and verify cookies in the actual browsers.
- [ ] Verify automated backups, monitoring, and provider database restore.
- [ ] Record final operational acceptance before opening the store and tagging `v0.1.0`.

Read-only checks on October 28 returned HTTP 200 for the frontend and API. The catalog returned 124 products. Operational approval was still disabled, and the store was closed for orders. These checks do not replace final production acceptance.

See the [production and recovery guide](production-acceptance.md) and the [customer information review](customer-information-review.md) for the remaining procedures and decisions.

## Code and review

- [ ] Feature branches have been merged through pull requests.
- [ ] CI passed on the latest commit on `main`.
- [ ] No local changes or required changes remain outside `main`.
- [ ] The README accurately describes the release status.

## Security and privacy

- [ ] No `.env` files, credentials, or local databases are committed.
- [ ] Production credentials differ from example values.
- [ ] Administrative routes reject unauthenticated requests.
- [ ] Public order tracking does not expose phone numbers or addresses.
- [ ] CORS allows only the origins used in production.

## MVP acceptance criteria

- [ ] A customer can open the menu on a phone.
- [ ] A customer can choose a product, variant, add-on, quantity, and notes.
- [ ] The cart supports quantity changes and item removal.
- [ ] Delivery calculates its fee and requires an address.
- [ ] Pickup does not require an address or incur a delivery fee.
- [ ] Customers can select Pix, card on delivery, or cash.
- [ ] An order is created and assigned a number.
- [ ] The order appears on the restaurant dashboard with all operational information.
- [ ] Restaurant staff can move the order through its statuses to completion.
- [ ] The customer can see status changes on the tracking page.
- [ ] Staff can manage products, prices, images, categories, and availability.
- [ ] Staff can enable or disable incoming orders and configure delivery, pickup, fees, minimum order amount, and payment methods.

## Quality

- [ ] Backend tests, frontend tests, linting, and the build pass locally and in CI.
- [ ] An end-to-end test covers the main order flow.
- [ ] Loading, empty, and error states have been checked.
- [ ] The layout has been tested on Android and iPhone or using equivalent emulation.
- [ ] PWA installation has been checked in production.
- [ ] The browser console shows no relevant errors.

## Deployment

- [ ] PostgreSQL and migrations are configured in staging.
- [ ] The staging frontend and backend communicate over HTTPS.
- [ ] The full workflow passed in staging.
- [ ] A database backup schedule is in place.
- [ ] The `v0.1.0` tag was created only after all required items were approved.

## Final evidence

Record the deployed commit, application URL, CI result, tested devices, validation date, and accepted known issues in the release notes.
