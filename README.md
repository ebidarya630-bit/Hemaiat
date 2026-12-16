# HEMAYAT

A Persian static support-campaign website deployed with GitHub Pages.

## Deploy
The workflow in `.github/workflows/pages.yml` deploys the repository root to GitHub Pages whenever a commit is pushed to `main`.

After the first workflow run, check **Settings → Pages** and ensure the publishing source is **GitHub Actions**.

## Public campaign progress
- Public values are stored in the repository's `progress.json` file and are readable by every visitor.
- The website reads `progress.json` when it loads.
- An admin can publish changes from the browser using a GitHub fine-grained personal access token.
- Create the token for **only** `ebidarya630-bit/Hemaiat`, grant **Contents: Read and write**, and choose a short expiration.
- The token is entered only when publishing and is not written to localStorage or committed to the repository. Browser-based tokens can still be exposed to browser extensions, compromised devices, or developer tools. Revoke the token after use.
- Never paste a token into chat, source code, or a public file.
- If you do not want to use a browser token, edit `progress.json` directly in GitHub instead.

## Static-only limitations
- There is no backend, database, or payment gateway.
- The admin file check validates the exact filename and SHA-256 digest in the browser. This is a convenience gate, not secure authentication: the expected digest is visible in the public JavaScript and the file can be copied.
- Local-only admin changes are saved in localStorage on that browser only. Use **Publish for everyone** to update the public `progress.json` file.
- Receipt sharing uses the device's native share sheet. Files are not uploaded or stored by this site.

## Campaign defaults
- Goal: 200,000,000 toman
- Collected: 0 toman
- Card number is displayed as supplied by the campaign owner.
