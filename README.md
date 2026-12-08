# SuperMemo.Wiki.Releases

Static copy of `releases.supermemo.wiki`, served by GitHub Pages.

- `sma/core/RELEASES` and `sma/core/packages/`: the SuperMemo Assistant update feed read by Squirrel.
- `sma/plugins/index.json`: the plugin list read by SuperMemo Assistant.

Files are byte-identical to the former server copy; `.gitattributes` disables line-ending conversion.

SuperMemo Assistant requests the directory URL `https://releases.supermemo.wiki/sma/plugins/` and parses the body as JSON. The old nginx server answered that URL with `index.json`; GitHub Pages answers a directory URL only with `index.html`, so `sma/plugins/index.html` is a byte copy of `sma/plugins/index.json`. Edit both together.
