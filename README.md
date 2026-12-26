# occupysaas.com
Reclaiming the software ecosystem, one open-source project at a time.

The public site for **OccupySaaS** — clean-room, open-source, drop-in replacements for the SaaS giants.

Plain static HTML/CSS/JS, no build step.

```
index.html            the page
assets/css/site.css   styles (black / white / protest red)
assets/js/site.js     mobile nav, GitHub star counts + scroll reveal
assets/img/           logo, crowd silhouette, favicon, social card
```

## Preview locally

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Publish on GitHub Pages

A push to `main` of `occupysaas/website` publishes the site with
`.github/workflows/pages.yml`. In Settings → Pages, the source is *GitHub Actions*
and the custom domain is `occupysaas.com`. Only one repository can hold the domain,
and with this source the `CNAME` file does not set it.

If a deploy fails, start a new run (Actions → *Run workflow*) instead of re-running
the failed one.

DNS at the registrar:

| Type  | Host  | Value                  |
|-------|-------|------------------------|
| A     | `@`   | `185.199.108.153`      |
| A     | `@`   | `185.199.109.153`      |
| A     | `@`   | `185.199.110.153`      |
| A     | `@`   | `185.199.111.153`      |
| AAAA  | `@`   | `2606:50c0:8000::153`  |
| AAAA  | `@`   | `2606:50c0:8001::153`  |
| AAAA  | `@`   | `2606:50c0:8002::153`  |
| AAAA  | `@`   | `2606:50c0:8003::153`  |
| CNAME | `www` | `occupysaas.github.io` |
