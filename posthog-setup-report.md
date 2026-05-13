<wizard-report>
# PostHog post-wizard report

The wizard has completed a PostHog integration for the Tagly marketing website. PostHog is now initialized on every page via a reusable `posthog.astro` component inserted into `BaseLayout.astro`. Client-side event capture has been added to the two primary conversion points — the App Store and Google Play download badges — as well as the footer's external links (GitHub and barbershoptags.com). Environment variables are stored in `.env` and referenced via Astro's `import.meta.env` pattern so no secrets are hardcoded.

| Event | Description | File |
|---|---|---|
| `app_store_download_clicked` | User clicked the App Store download badge in the hero section | `src/components/Hero.astro` |
| `google_play_download_clicked` | User clicked the Google Play download badge in the hero section | `src/components/Hero.astro` |
| `github_link_clicked` | User clicked the GitHub link in the footer | `src/components/Footer.astro` |
| `barbershoptags_link_clicked` | User clicked the barbershoptags.com link in the footer | `src/components/Footer.astro` |

## Next steps

We've built some insights and a dashboard for you to keep an eye on user behavior, based on the events we just instrumented:

- [Analytics basics dashboard](/dashboard/679533)
- [App Store vs Google Play clicks (line)](/insights/Ak7qdVpK)
- [Total download clicks — 30 days (bold number)](/insights/r7TOLIbL)
- [App Store vs Google Play clicks (bar)](/insights/gRovlOOb)
- [Footer external link clicks](/insights/iRWbeaXM)
- [All link clicks over time](/insights/rq8l2dXF)

### Agent skill

We've left an agent skill folder in your project. You can use this context for further agent development when using Claude Code. This will help ensure the model provides the most up-to-date approaches for integrating PostHog.

</wizard-report>
