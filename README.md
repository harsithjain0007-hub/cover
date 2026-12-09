# Exercise 06 — Book Cover Design

**Date:** 09 December 2026

## AIM

To design a book front cover using HTML and CSS and serve the page from a Django project.

## DESIGN STEPS

1. Create the Django project and the `book_app` application.
2. Add `book_app` to `INSTALLED_APPS` and configure its `static` directory in `bookcover/settings.py`.
3. Create `book_app/static/book.html` and build the cover with a title, subtitle, author name, and decorative landscape.
4. Use CSS gradients and shapes for the sky, sun, and mountain layers, with responsive sizing for smaller screens.
5. Run the Django development server and view the page at `/static/book.html`.
6. Add the program and the rendered cover image to this README.

## PROGRAM

The book cover is implemented in `book_app/static/book.html` with HTML and CSS and served by the Django static files app. The complete source follows:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>The Art of Becoming — Book Cover</title>
<style>
:root{--ink:#172b28;--cream:#f5f0e6;--gold:#d4ae6b}
*{box-sizing:border-box}body{margin:0;min-height:100vh;background:#e8e4da;color:var(--ink);font-family:Georgia,serif;display:grid;place-items:center;padding:34px}
.stage{width:min(100%,980px);display:grid;grid-template-columns:minmax(360px,620px) 1fr;gap:36px;align-items:center}
.cover{position:relative;overflow:hidden;min-height:650px;background:linear-gradient(155deg,#244943 0%,#507361 48%,#b09b72 100%);box-shadow:0 32px 75px #26302c55;color:var(--cream);padding:58px 56px;display:flex;flex-direction:column;justify-content:space-between;isolation:isolate}
.cover:before{content:'';position:absolute;z-index:-1;inset:0;background:radial-gradient(ellipse at 78% 25%,#edc77d77 0 8%,transparent 34%),linear-gradient(130deg,transparent 48%,#152d2b99 49% 51%,transparent 52%)}
.sun{position:absolute;width:170px;height:170px;border-radius:50%;background:#e5bd78;opacity:.83;right:12%;top:15%;z-index:-1}
.ridge{position:absolute;z-index:-1;left:-8%;right:-8%;bottom:0;height:46%;background:linear-gradient(145deg,#263f3b,#172c2b);clip-path:polygon(0 70%,17% 48%,29% 63%,47% 24%,59% 50%,76% 18%,100% 64%,100% 100%,0 100%)}
.kicker,.title,.subtitle,.author{position:relative}.kicker{font:700 11px Arial,sans-serif;letter-spacing:.3em;text-transform:uppercase}.title{font-size:clamp(46px,7vw,72px);line-height:.98;max-width:500px;margin:0;letter-spacing:-.03em}.title em{font-weight:400;color:#f0c992}.subtitle{font:12px Arial,sans-serif;letter-spacing:.15em;text-transform:uppercase;margin-top:20px}.author{font:13px Arial,sans-serif;letter-spacing:.24em;text-transform:uppercase}.ornament{width:60px;height:2px;background:var(--gold);margin:24px 0}
.note{background:#f8f5ee;padding:26px;border:1px solid #d8d0c0;font:15px/1.65 Arial,sans-serif}.note h2{font:600 25px Georgia,serif;margin:0 0 12px}.note code{background:#e7e1d5;padding:2px 5px;border-radius:3px}
@media(max-width:760px){.stage{grid-template-columns:1fr;gap:24px}.cover{min-height:580px;padding:40px}.title{font-size:54px}}
</style>
</head>
<body><main class="stage">
<section class="cover" aria-label="Book cover design">
<div class="sun"></div><div class="ridge"></div>
<div><div class="kicker">A field guide to finding your way</div><div class="ornament"></div></div>
<div><h1 class="title">The Art of <em>Becoming</em></h1><p class="subtitle">Small steps toward a more meaningful life</p></div>
<div class="author">Your Name</div>
</section>
<aside class="note"><h2>Book cover study</h2><p>A responsive cover built with HTML and CSS for the Django exercise. The landscape artwork is drawn in CSS, so the page works without additional image files.</p><p>Replace <code>Your Name</code> and the title in <code>book.html</code> to personalize it. The tutorial’s photo and background images can be added to this folder if you want them included.</p></aside>
</main></body></html>
```

## OUTPUT

![The Art of Becoming book cover](book_app/static/book_cover.svg)

Run the development server and open `http://127.0.0.1:8000/static/book.html` to view the result. The cover artwork is drawn with CSS, so it does not require separate image assets.

## RESULT

A responsive book cover design served from Django.

## RUN

Activate the `env1` environment, change to this repository, and run:

```powershell
..\env1\Scripts\Activate.ps1
python manage.py runserver
```

