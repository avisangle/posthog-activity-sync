# Changelog

All notable changes to this application are documented in this file.

## 0.1.0

- First release.
- Hourly sync: PostHog Last Seen, PostHog Last Page, PostHog Pageviews (30d) and PostHog Profile
  fields on People, matched by email and written only when a value changes.
- Daily recount: 30-day page views decay as visits age out; people deleted from PostHog and seen
  in the last 31 days have their fields cleared.
- Product activity widget on the Person Home tab: the latest PostHog events, read live.
- Recently active people view in the sidebar.
- Health check on the settings page that names the setting to fix.
- Function role limited to reading and updating People.
- Marketplace listing: animated logo (CSS keyframes, respects reduced motion) and a README covering
  setup, privacy, permissions, PostHog usage, pricing and support.
