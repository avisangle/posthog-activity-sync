# PostHog Activity

Shows each person's PostHog website and product activity on their Twenty record, so sales and
customer success can see who is active, what they looked at last and who has gone quiet.

## What you get

- A **Product activity** widget on each person's Home tab: their latest PostHog events, read live
  from PostHog when the record is opened.
- Four fields on People: **PostHog Last Seen**, **PostHog Last Page**, **PostHog Pageviews (30d)**
  and **PostHog Profile** (a link to the person in PostHog). They can be sorted, filtered and used
  in workflows like any other field.
- A **Recently active people** view in the sidebar, most recently seen first.

## How it works

- **Hourly sync.** Once an hour the app asks PostHog which identified people were active since the
  last run, matches them to Twenty people by email (ignoring case) and updates their four fields.
  A person is written only when a value actually changed.
- **Daily recount.** Once a day (03:30 UTC) the app recounts page views for everyone seen in the
  last 31 days, so the 30-day count goes down as old visits age out, and clears the fields of
  people who no longer exist in PostHog.
- **Live widget.** The Product activity widget fetches the 20 most recent events from the last
  90 days each time it is opened. Nothing it shows is saved.

## Prerequisite

People must be identified in PostHog with an email address. Activity before identify is counted
too, because PostHog merges it into the identified person. One line in your product does it:

```js
posthog.identify(userId, { email: userEmail });
```

The app matches PostHog people to Twenty people by that email. People without it are not shown.

## Install

Requires a Twenty server **2.49 or later**.

- **Twenty UI:** Settings → Applications → Marketplace → **PostHog Activity** → Install. If it
  isn't shown, open the filter and turn on **Show unlisted apps**.
- **CLI:** `npx twenty@latest auth login --url https://<your-workspace>.twenty.com`, then
  `npx twenty@latest app install --universal-identifier 0e6e3bbf-50c2-4af2-bb41-18d8613fa7eb`.

## Setup

1. In PostHog, open Settings → Personal API keys → **Create personal API key**. Give it only the
   `query:read` scope and restrict it to the one project you want in Twenty. Copy the key (it
   starts with `phx_`).
2. Note the project ID, shown in PostHog under Settings → Project.
3. In Twenty, open Settings → Applications → **PostHog Activity** → Settings and fill in:
   - **PostHog host**: PostHog Cloud US, PostHog Cloud EU, or Self-hosted. For Self-hosted, also
     set **Custom PostHog host** to your instance's private API host (not the `*.i.posthog.com`
     ingestion host).
   - **PostHog project ID**.
   - **PostHog personal API key** (stored as a secret, never sent to the browser).
4. Read the health check on the same page. **OK** means the app can query the project and found
   people with an email. A warning or error names what to fix: the setting that is wrong (key,
   project ID, host or region), a missing `query:read` scope, a project with no identified people,
   or PostHog being temporarily busy.

The first sync runs within the hour.

## Privacy

**What leaves the workspace.** Person email addresses, sent to your own PostHog project as query
parameters: up to 500 at a time in the daily recount, and the open person's email when the widget
loads. The hourly sync sends no emails; it asks PostHog for recently active people and matches
the answer inside Twenty. No other record data (names, companies, notes) is sent.

**Where it goes.** Only to the PostHog host you configured: PostHog Cloud US, PostHog Cloud EU, or
your self-hosted instance. The app calls no other service.

**What is stored.** Only the four summary fields on each matched person, inside your workspace,
plus the time of the last sync. Event lists in the widget are shown, not stored.

**Deleting it.** Uninstalling the app removes the four fields and all their values.

When a person is deleted from PostHog (for example after a GDPR request), the daily recount
clears their four fields, but only if PostHog had seen them in the last 31 days. A person last
seen more than 31 days ago keeps the values Twenty already holds; clear them by hand or delete
the person in Twenty.

When a person's email changes in Twenty, their old values stay until PostHog records activity
for the new email.

Data residency: the four fields are stored wherever your Twenty workspace is hosted. A Twenty
Cloud US workspace that reads from PostHog EU copies those values to the US. EU customers who
want their PostHog data to stay in the EU should use PostHog Cloud EU (`eu.posthog.com`) with a
Twenty workspace hosted in the EU.

## Permissions

The app can read and update Person records, and nothing else. It only updates people that already
exist, cannot delete anything, and cannot read Companies, Opportunities, notes or any other object.

## PostHog usage

About 2 queries per hour for the sync, plus 1 per 500 recently active people per day for the
recount, plus 1 each time someone opens the widget. Every query is limited to a time window.
The queries draw on your PostHog project's hourly query read budget, the same one PostHog's own
insights use. If the budget runs out, the sync waits and resumes where it stopped on the next run,
and the widget shows "PostHog is busy, try again in a minute".

## Pricing

Free, and open source under the MIT license. No paid tier and no other paid service; PostHog
usage counts against your own PostHog plan as described above.

## Support

- Email: [support@reportstack.app](mailto:support@reportstack.app)
- Issues: [https://github.com/avisangle/posthog-activity-sync/issues](https://github.com/avisangle/posthog-activity-sync/issues)
- Development setup: [SETUP.md](SETUP.md). Changes: [CHANGELOG.md](CHANGELOG.md).

## Seeding a demo project

`scripts/seed-posthog.sh` sends a fixed set of identified people and events to a PostHog project,
for demos and live testing. It reads `POSTHOG_HOST` and `POSTHOG_PROJECT_API_KEY` (the project's
public capture key) from `.env` and uses the emails in `scripts/seed-people.txt`. Reruns send
identical events. `scripts/seed-posthog.sh --dry-run` prints the batch without the key.
