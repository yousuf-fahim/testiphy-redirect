# testiphy.com: shutdown notice and redirect

Testiphy is shut down. This site is served on `testiphy.com`. It tells visitors that Testiphy has closed and sends them to **https://biologyhaters.com/**.

## Structure

```
public/index.html        the whole page (HTML, CSS and JS in one file)
public/images/           the Testiphy and Biology Haters logos
vercel.json              sends every path to index.html, sets the output folder and adds headers
```

There is no framework or build step. Vercel serves `public/` as static files.

## Decisions

| Decision | Why |
|---|---|
| A single static HTML file, with no Next.js | It is one page that will stay the same. With no dependencies there is nothing to update or break, and it loads quickly. |
| Every path on testiphy.com shows the notice | Old bookmarks such as `testiphy.com/exam/123` still reach this page instead of a 404 page. |
| The page shows a notice and also redirects automatically after **10 seconds** | Visitors get enough time to read why the site changed. Anyone who reads nothing still ends up on the new site. A "থামাও" (stop) link cancels the redirect. |
| The redirect uses JavaScript, with no meta refresh or server 301 | A 301 skips the explanation and can confuse institutions, and browsers cache it permanently. With JavaScript the redirect can be cancelled, and without JavaScript the button still works. |
| Copy: written for Biology Haters students in plain spoken Bengali | Testiphy was Biology Haters' own exam platform, so visitors are students coming to take an exam. The copy says what changed and what to do next, without em dashes or filler. The button reads "Biology Haters-এ চলো" ("let's go to Biology Haters") and never wraps. |
| No card and no status chip; the old address is struck through next to the new one | The struck-through `testiphy.com → biologyhaters.com` line explains the move at a glance, better than a "no longer running" badge. |
| A hand-drawn SVG underline under the brand name, with no highlighter box | The old highlight broke when the headline wrapped and looked cheap. The brand name never breaks across lines now. |
| Slow, quiet motion: elements fade up one after another, the old address gets struck through, the underline draws itself in, a dot travels between the logos, the new logo floats gently, the background glow drifts, and the button gets an occasional shine | The page feels alive without being busy. Everything is switched off under `prefers-reduced-motion`. |
| Bengali text uses the Hind Siliguri font and countdown digits are written in Bengali | Bengali script renders well and the page reads consistently. |
| The Testiphy logo fades back and the BH logo stays in front, in BH yellow (`#fcc419`) | Visitors see the move from one brand to the other at a glance. |
| The layout is mobile first: measurements set with `clamp()`, a full-width button 56px tall, and support for safe-area insets | Most visitors are students on their phones. |
| The page has `noindex` and a canonical link to biologyhaters.com | Search engines drop testiphy.com from results and do not treat the page as duplicate content. |

## Changing the destination

Edit `TARGET` and both `href="https://biologyhaters.com/"` values in `public/index.html`.

## Deploy

The repo is linked to a Vercel project. Each push to `main` deploys to production automatically.
