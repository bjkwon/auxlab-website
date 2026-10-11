# AUXLAB website

Static website for auxlab.org, hosted on Cloudflare Pages.

## Cloudflare Pages settings

- Production branch: `main`
- Framework preset: None
- Build command: `exit 0`
- Build output directory: `public`
- Root directory: leave blank

Connect this repository using Cloudflare Pages Git integration. Test the assigned pages.dev URL before attaching auxlab.org and www.auxlab.org.

## Local preview

```sh
python3 -m http.server 8080 --bind 127.0.0.1 --directory public
```

The Mac installer stays on GitHub Releases. Legacy installer URLs redirect using public/_redirects. Forum and WordPress are retired.

Only website assets belong here. Backups, mail, server settings, audit files, and application source are maintained separately.
