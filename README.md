# SMA.Releases

Static copy of `releases.supermemo.wiki`, served by Cloudflare Pages (project `supermemo-releases` in the Cloudflare account "Test Account - incogito.org"; DNS: `releases` CNAME `supermemo-releases.pages.dev.` at Namecheap).

- `sma/core/RELEASES` and `sma/core/packages/`: the SuperMemo Assistant update feed read by Squirrel.
- `sma/plugins/index.json`: the plugin list read by SuperMemo Assistant.
- `404.html`: without it Cloudflare Pages answers a missing path with the root page and status 200.

Files are byte-identical to the former server copy; `.gitattributes` disables line-ending conversion. Every file must stay under Cloudflare Pages' 25 MiB limit per file.

SuperMemo Assistant requests the directory URL `https://releases.supermemo.wiki/sma/plugins/` and parses the body as JSON. The old nginx server answered that URL with `index.json`; a static host answers a directory URL only with `index.html`, so `sma/plugins/index.html` is a byte copy of `sma/plugins/index.json`. Edit both together.

## Deploy

Copy everything except `.git`, `.gitattributes` and `README.md` to an empty folder, then:

```
CLOUDFLARE_ACCOUNT_ID=f0227ff4adae92d34b02abf025b83993 npx wrangler pages deploy <folder> --project-name supermemo-releases --branch main
```

GitHub Pages served this site from 2026-12-08 to 2026-12-10 but never issued its HTTPS certificate, hence the move.
