# spa-web

A starting point for a single-page site. Home, About and Contact live in one HTML file, and a fixed navigation bar scrolls to each section, so a new page can start from working layout and navigation instead of a blank file.

- **Three sections.** Home, About and Contact, each a `<section>` with its own id.
- **Fixed navigation.** A pill-shaped bar stays at the top and links to each section.
- **Smooth scrolling.** Clicking a link scrolls to its section.
- **No build step.** One `index.html` and a stylesheet inside it, with no dependencies.

## Run it

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## License

See [LICENSE](LICENSE).
