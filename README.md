# Venka Realty — enhanced website (December 2026)

This repo hosts the Venka Realty static website, retaining the existing blue/orange branding and original assets in `assets/`.

## Build and hosting

- Node 18+ recommended. Run `npm run build` to generate `dist/`.
- AWS Amplify is configured to publish `dist/` from `amplify.yml` when connected to the Git branch.
- `index.html` is the homepage. SEO/service pages live in their own folders with `index.html` for clean URLs.
- Weekly mortgage rate workflow remains in `.github/workflows/rates.yml` and `scripts/rates.js`.

## Included improvements

- Premium existing-brand responsive homepage, prominent buy/sell lead paths, updated professional introduction.
- Real estate service pages for buyers, sellers, renters, investors, commercial real estate, new construction, sold properties, agent bio, home value and mortgage planning.
- Nine dedicated local SEO community pages, updated sitemap and privacy policy.
- Mortgage calculator includes illustrative HOA and PMI estimates, in addition to principal, interest, tax and insurance.
- Original featured property cards, pricing, form handling, branding, and public property-source links remain on the homepage.

## Required production configuration and approvals

1. **Contact delivery:** Current forms submit to `https://formsubmit.co/ajax/venkarealty@gmail.com`. Confirm that FormSubmit recipient activation and delivery are working; test all forms end-to-end. No new contact backend is introduced.
2. **Listings:** Current cards are a time-sensitive snapshot. Live MLS/IDX requires an approved Bright MLS/IDX vendor, authorization and integration credentials. Do not describe snapshot listings as live data.
3. **Photos:** Verify listing photo licensing and permissions with the rights holders before public publication.
4. **Compliance:** Broker should approve PA/DE advertising, trade name, license numbers, privacy policy, and any mortgage referral wording. No unverifiable sales totals or fabricated testimonials are displayed.
5. **Deployment:** A push updates AWS only when Amplify is actually connected to this repository and branch; manually deployed apps are not automatically affected.
6. **Analytics:** No analytics tracking has been installed without an approved GA4 measurement ID/consent decisions.
7. **Images:** Original Venka Realty logo artwork is unchanged. Add a verified professional headshot only with permission.

The public contact phone is (484) 636-6268. Broker: Tesla Realty Group, LLC, 941 N Providence Road, Media, PA 19063. PA: RS-350408; DE: RS-0038692.
