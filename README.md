# About Indic Brahmi

[The About page](https://indic-brahmi.github.io/indic-brahmi/) uses the
[editor's About page](https://indic-brahmi.github.io/about.html) as its source.
It embeds `favicon.svg` for offline use and includes `favicon.ico` as a fallback.

## Refresh the homepage

After updating `favicon.svg` or the About page in the [editor repository](https://github.com/indic-brahmi/indic-brahmi.github.io),
run the following from this repository with the two checkouts side by side.

```sh
python3 - <<'PY'
from base64 import b64encode
from pathlib import Path
import re

html = Path('../Indic-Brahmi/about.html').read_text(encoding='utf-8')
icon = b64encode(Path('favicon.svg').read_bytes()).decode('ascii')
html = html.replace('<head>', '<head>\n  <base href="https://indic-brahmi.github.io/indic-brahmi/">')
html, count = re.subn(r'href="favicon\.svg(?:\?v=\d+)?"',
                      f'href="data:image/svg+xml;base64,{icon}"', html)
assert count == 1
Path('index.html').write_text(html, encoding='utf-8')
PY
```

Review and commit `index.html`, then push to `main`. GitHub Pages serves the
root of this branch.
