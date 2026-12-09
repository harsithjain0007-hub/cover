## PROGRAM:

Book cover page built with HTML and CSS and served as a Django static file.

```html
<!-- Full page source: book_app/static/book.html -->
<main class="cover">
  <div class="kicker">A field guide to finding your way</div>
  <h1 class="title">The Art of <em>Becoming</em></h1>
  <p class="subtitle">Small steps toward a more meaningful life</p>
  <div class="author">Your Name</div>
</main>
```

## RUN:

Activate the `env1` environment, then run `python manage.py runserver` from this repository. Open `http://127.0.0.1:8000/static/book.html`.

## OUTPUT:

The responsive cover uses a CSS landscape illustration and does not require image assets. Replace `Your Name` and the title in `book_app/static/book.html` to personalize the design.

## RESULT:

The Django project serves the book cover page successfully.
