# Plandalf for Nikola

Add a Buy button, an inline Checkout or a Deadline timer to articles and pages. Sellers need a [Plandalf account](https://plandalf.com). Free for your first $2k in sales.

Setup guide with screenshots: https://plandalf.com/docs/frameworks/nikola

Tested Nikola 8.3.3 on Python 3.13.12. For Markdown enable the Markdown compiler and install Markdown. Install the release wheel in the site environment.

```sh
python -m pip install https://github.com/plandalf/nikola-plandalf/releases/download/v1.0.0/nikola_plandalf-1.0.0-py3-none-any.whl
```

Add to conf.py, preserving other plugin directories. Skip the first two lines if installed through the Nikola plugin index instead.

```python
from importlib.metadata import distribution
EXTRA_PLUGINS_DIRS = [str(distribution("nikola-plandalf").locate_file("plandalf"))]
PLANDALF_HOST = "admin.plandalf.dev"
PLANDALF_MODE = "live"
PLANDALF_LOAD_ON_EVERY_PAGE = False
```

Give each shortcode its own paragraph with blank lines around it in Markdown or reStructuredText. Use the same syntax in posts and pages.

```text
{{% plandalf-buy course label="Buy now" frame=modal size=standard align=center css="btn btn-primary" timer=spring %}}

{{% plandalf-checkout https://shop.plandalf.dev/o/course mode=test %}}

{{% plandalf-timer spring frame=inline %}}
```

Remove any duplicate SDK tag. Run `nikola build -a` after installation or changing settings. Controls appear on individual HTML pages and posts. The index and RSS feed omit them. Run `python -m unittest discover -s tests` in the source repository.

- Buy button opens a Checkout. Inline Checkout displays it in the page. Checkout link accepts a slug or the final path segment of a pasted HTTP or HTTPS link.
- Deadline timer shows the time remaining. Use the Timer slug after plandalf-timer or in the button's optional timer setting. Deadline timers need your shop's own host ending in .plandalf.dev. Enter the hostname alone.
- Button text (label) defaults to Buy now. CSS class (css) defaults to plandalf-button. Alignment (align) accepts left, center or right.
- Opens as (frame on a button) accepts modal (Centred box), slideout (Panel from the side), bottom (Sheet from the bottom) or fullscreen (Full screen).
- Checkout size (size) accepts standard, compact, wide or fullscreen.
- Shows as (frame on a timer) accepts inline (In the page), bar (Floating bar) or banner (Strip at the top of the page).
- Mode (mode) accepts live or test. Leave out for the site default. For Test, add your site's address in Plandalf under Settings > Advanced > Test domains and connect a Stripe test account; without both the checkout is live even when you choose Test.

The browser loads Plandalf's script at https://<host>/js/plandalf-sdk.js asynchronously once per HTML page with an element or on every HTML page if enabled. It can request Checkout and timer data from Plandalf. No API key or build-time Plandalf requests. See [content security policy](https://plandalf.com/docs/help/troubleshooting#csp).

MIT licence. Remove the elements and plugin configuration before uninstalling and rebuilding.

The button and the inline Checkout were opened in Chrome on 23 December 2026, at 1280 and 390 pixels wide. No test payment was made.
