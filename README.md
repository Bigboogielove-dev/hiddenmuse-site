# Hidden Muse Advisory website

Static site, no build step. Plain HTML and CSS, fonts self-hosted, no cookies, no tracking, no third party requests (matches the privacy policy).

## Pages

| URL | File | Use |
|---|---|---|
| `/` | `index.html` | Home |
| `/privacy/` | `privacy/index.html` | Privacy policy URL for App Store Connect |
| `/terms/` | `terms/index.html` | Terms of use |
| `/support/` | `support/index.html` | Support URL for App Store Connect |

## Details used

- Domain: hiddenmuse.co (set in `CNAME`)
- Email: hello@hiddenmuse.co
- Registered office FDBC0855, Compass Building, Al Shohada Road, Al Hamra Industrial Zone-FZ, Ras Al Khaimah, UAE

## Deploy on GitHub Pages

1. Create a repo and push these files to the `main` branch, at the root.
2. Repo Settings, Pages: Source "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Custom domain: the `CNAME` file already says hiddenmuse.co; confirm it in the same screen.
4. At your domain registrar, point the apex domain hiddenmuse.co at GitHub Pages with A records
   `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`,
   and a `www` CNAME to `<your-github-username>.github.io`.
5. Once DNS resolves, tick "Enforce HTTPS".

The site uses root paths (`/privacy/`, `/assets/...`), so it needs a custom domain or a `<username>.github.io` repo, not a project subpath.

## Email

Every address on the site, policies and letterheads is hello@hiddenmuse.co. Forward it to a private inbox with a forwarding service, for example Cloudflare Email Routing (free) or your registrar's forwarding. If you want to send from these addresses too, use Google Workspace or Microsoft 365 instead.

## Licences

Inter Tight is under the SIL Open Font License, included at `assets/fonts/OFL-LICENSE.txt`.
