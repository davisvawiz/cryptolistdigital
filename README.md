# CryptoList Digital — GitHub Pages

A responsive, static information and documentation page for CryptoList Digital.

## Publish with GitHub Pages

1. Create a public GitHub repository, for example `cryptolist-digital.github.io` (for a user/organization site) or `cryptolist-digital-guide` (for a project site).
2. Upload `index.html` to the repository root.
3. In GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. Wait for GitHub Pages to publish the site. GitHub will show the published URL in the Pages settings.

## Optional custom domain

If you want a branded address such as `guide.cryptolist.digital`, add that domain in **Settings → Pages → Custom domain**. Then create the DNS record GitHub specifies at your DNS provider. Do not add a `CNAME` file or change DNS until you have selected the repository and confirmed the exact GitHub Pages hostname.

## Updating the page

Edit `index.html` and commit the changes. The page is plain HTML and CSS; no build tools or paid hosting are required.

## Important

Review all policy wording and links before publishing. Keep prices and feature descriptions on the live CryptoList Digital platform as the source of truth. This guide intentionally avoids displaying any personal dashboard greeting or account-specific information.


## Logo

The header and footer use the official rectangular CryptoList Digital logo from:
`https://cryptolist.digital/oc-content/uploads/setting/0/28.png`

The image is loaded from your main website, so keep that image URL publicly accessible. If you later move the logo, update the `img src` in `index.html`.

## GitHub URL, custom subdomain, or directory

The same page can be published at a GitHub Pages URL (for example, `YOUR-USERNAME.github.io/cryptolist-digital-guide`) or connected to a custom subdomain such as `guide.cryptolist.digital`. A path such as `cryptolist.digital/guide` is different: it normally requires your main site's hosting/server to serve the GitHub Pages content or a configured reverse proxy; GitHub Pages does not directly host a folder inside your existing website's domain.
