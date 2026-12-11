# Boiler firewood log

A phone-first progressive web app for recording daily firewood, green leaf, and made tea and reviewing efficiency reports.

## Local and offline storage

- Records and settings are stored on the phone in IndexedDB. They are not sent to an account, server, or cloud service.
- The app shell is cached by the service worker. After opening the app once while online and allowing it to finish loading, the installed app can be used without an internet connection.
- Existing records in the previous `boilerlog.v1` browser storage are migrated to IndexedDB the first time the updated app opens.
- Browsers without IndexedDB use local browser storage as a fallback. Use the built-in backup regularly; uninstalling the app or clearing browser/site data can erase local records.
- Restore merges records into the phone. Dates in the backup replace matching dates after confirmation.
- Records that existed only in the previous cloud-connected hosting environment cannot be fetched by this offline version. Before replacing that version, open it while online and download a backup, then restore that file on the phone.

## Running locally

Serve this directory over HTTPS, or use `http://localhost` for local development. Service workers and install prompts require a secure context; opening `index.html` directly as a file does not enable offline app-shell caching.

There is no build step or external runtime dependency.

GitHub Pages deploys the app files from `main` on each push using `.github/workflows/pages.yml`. In the repository's Pages settings, select **GitHub Actions** as the deployment source.

## Backups and exports

Use **Settings → Backup → Download backup** to save a JSON copy, or share it to another safe location. The period report can also export an Excel workbook or share records as CSV. Keep backups private because they contain operational records and attendant names.