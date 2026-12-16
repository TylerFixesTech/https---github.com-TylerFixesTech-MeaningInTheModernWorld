# Adding artwork images (VS Code + GitHub Pages)

1. Only download a reproduction when its file page permits reuse (public domain, CC0, or an appropriate Creative Commons license). A museum credit alone does **not** authorize copying a copyrighted image.
2. Save a web-sized image as `assets/images/your-image-name.webp` or `.jpg` using lower-case letters, numbers and hyphens. Aim for 600–900 pixels across and roughly 100–300 KB where appropriate.
3. In the art HTML file, find the correct artwork `<article>` and its `<div class="art-image">`. Replace only its internal placeholder with:

```html
<img src="assets/images/your-image-name.webp"
     alt="Descriptive title and artwork details"
     loading="lazy" decoding="async"
     onerror="this.hidden=true;this.nextElementSibling.hidden=false">
<div class="picture-placeholder" hidden>Image unavailable. See source below.</div>
```

4. Update the `<figcaption>` with an artist/title credit, a link to the original image file page, and the specific license. Add the same source to `credits.html`.
5. Confirm the path is relative to `index.html` and that file names match letter-for-letter. Do not use Windows paths like `C:\Users\...`, spaces with inconsistent casing, the Wikimedia *description* page as an `img src`, or raw Google Images result links.
6. Test with VS Code Live Server. Also test after GitHub push; GitHub file names are case-sensitive. A blank image often means the path is wrong, the remote host blocks embedding, or an image URL is actually a web page.

**Important:** The two MoMA works in the 20th-century analysis are rights-managed, so the current page links to MoMA rather than copying those images. If you have documented permission or have decided to rely on a considered fair-use analysis for criticism, replace the placeholders and maintain complete attribution.
