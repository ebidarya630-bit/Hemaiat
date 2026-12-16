# HEMAYAT

A Persian static support-campaign website deployed with GitHub Pages.

## Deploy
The workflow in `.github/workflows/pages.yml` deploys the repository root to GitHub Pages whenever a commit is pushed to `main`.

After the first workflow run, check **Settings → Pages** and ensure the publishing source is **GitHub Actions**.

## Static-only limitations
- There is no backend, database, or payment gateway.
- The admin file check validates the exact filename and SHA-256 digest in the browser. This is a convenience gate, not secure authentication: the expected digest is visible in the public JavaScript and the file can be copied.
- Admin-edited campaign amounts are saved in localStorage on that browser only. They are not synchronized to other visitors.
- Receipt sharing uses the device's native share sheet. Files are not uploaded or stored by this site.

## Campaign defaults
- Goal: 200,000,000 toman
- Collected: 0 toman
- Card number is displayed as supplied by the campaign owner.
