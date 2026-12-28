# Metricord

Static public information site and privacy policy for the Metricord Discord bot.

- [Home](index.html)
- [Privacy Policy](privacy.html)
- [Shared stylesheet](styles.css)

## Preview

Open the site through a local static server. For example, run
`python -m http.server 8000 --bind 127.0.0.1` from the repository root and
visit http://127.0.0.1:8000/. No build step, JavaScript or package install is required.

## Deployment

In GitHub Settings, open Pages and select **Deploy from a branch**, **main**
and **/ (root)**. The empty .nojekyll file keeps the files static. Use relative
links so the site works under the project path.

After pushing to main, check the Pages deployment and verify both HTTPS URLs.

- https://jlainee.github.io/metricord-site/
- https://jlainee.github.io/metricord-site/privacy.html

Use the second URL in the Discord Developer Portal. Keep the published policy
and effective date aligned with the reviewed policy when practices change.
Only public content belongs in this repository.
