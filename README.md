# RYERSON

The official website for RYERSON, a melodic punk band from Denver, Colorado. It is a static, single-page site built with HTML, vanilla CSS, and [Vite](https://vite.dev/); no client-side JavaScript is needed.

## Local development

Install Node.js **20.19 or later in the 20.x series**, or **22.12 or later**, and npm. Then run:

```sh
git clone https://github.com/BenjaminPitts/ryersonband.git
cd ryersonband
npm install
npm run dev
```

Open the local address printed by Vite. To build and preview the production site:

```sh
npm run build
npm run preview
```

## Project structure

- `index.html` — content, metadata, and structured data.
- `src/style.css` — responsive styles.
- `public/images/logo/` — official logo.
- `public/images/photos/` — band and gallery photographs.
- `public/images/flyers/` — show flyers.
- `public/images/` — other artwork, such as the social sharing image.
- `public/robots.txt` and `public/sitemap.xml` — search engine indexing.
- `netlify.toml` — static build settings.
- `dist/` — generated production site; not checked into Git.

Content is in `index.html` so it remains available without JavaScript. After making changes, run the production build and check the page at desktop and mobile widths.

## Updating content

### Biography

Edit the paragraphs in the `about` section of `index.html`. If the band members, location, or other identifying details change, also update the description and MusicGroup JSON-LD in the document head.

### Shows

Each show is an `<article class="show">` inside `.show-list`. Duplicate an article to add a show, edit it to update a show, or delete it to remove one. Update both the readable date and the `datetime` value (in `YYYY-MM-DD` format). Keep shows in the order you want them displayed.

To add an optional flyer or event link, put the flyer in `public/images/flyers/` and add the relevant lines inside the show's `.show-details`, replacing the example URL only when an actual event page exists:

```html
<img class="show-flyer" src="/images/flyers/show-flyer.webp" alt="Describe the flyer and any important show details" loading="lazy" decoding="async" />
<a class="show-link" href="https://example.com/event" target="_blank" rel="noopener noreferrer">Event details (opens in a new tab)</a>
```

Use the flyer's actual description for its alt text and add its `width` and `height` in pixels when known. Remove the image or link markup when it no longer applies.

### Images

The supplied logo, promo photo, and January 29 flyer are included. Add new files to the appropriate directory under `public/images/`; filenames are case-sensitive. Adding a file alone does not publish it: update its markup in `index.html` as described below.

- **Logo:** The original is `public/images/logo/ryerson-banner.png`. To replace it, update the header image path in `index.html`. Keep the descriptive text in the heading and use the new image's actual `width` and `height` attributes.
- **Band photo:** The current image is `public/images/photos/ryerson-promo.webp`. To replace it, update the image path, alt text, and pixel dimensions in `index.html`. It is displayed in grayscale without cropping; its size is controlled by `.band-photo` and the responsive biography layout in `src/style.css`.
- **Show flyer:** The current flyer is `public/images/flyers/1-29-27.webp`, an optimized copy of the supplied artwork. For additional shows, use a distinct filename and follow the show instructions above.
- **Social preview:** `public/images/social-preview.jpg` is a JPEG copy of the promo photo. When replacing it, update the Open Graph and Twitter image URLs and alt text, Open Graph dimensions, and MusicGroup `image` URL in the document head. A landscape 1200 × 630 pixel JPEG is a good option for a future `summary_large_image` card.
- **Favicon:** The supplied square icon is `public/images/logo/favicon.png`. When replacing it, update the icon link's path, MIME type, and `sizes` in the document head as needed.

To publish a gallery, add images to `public/images/photos/` and replace the gallery comment in `index.html` with a section like this:

```html
<section class="photos" id="photos" aria-labelledby="photos-title">
  <h2 id="photos-title">Photos</h2>
  <div class="gallery">
    <img src="/images/photos/live-photo.webp" alt="Describe the photograph" width="1200" height="800" loading="lazy" decoding="async" />
  </div>
</section>
```

Replace the example filename, alt text, and dimensions with the actual image details. Duplicate the `img` line for each photo; portrait and landscape proportions are preserved. Remove an image's line to remove it from the gallery; remove the section if the gallery becomes empty. To replace an existing asset, update its file or its `src` and dimensions in the markup.

### Social links

Edit the links in the `contact` section of `index.html`. Keep `target="_blank" rel="noopener noreferrer"` and the new-tab notice on external links. Update the `sameAs` URLs in the MusicGroup JSON-LD when official social profiles change. The email link also appears in the footer.

### SEO and future sections

The title, description, canonical URL, sharing metadata, and MusicGroup JSON-LD are in the head of `index.html`. Keep them consistent with the visible content and official URLs. `public/robots.txt` and `public/sitemap.xml` are copied into the production build. Add future music, video, merchandise, or press content as semantic HTML sections in `main`; the site does not require JavaScript to display content.

## Deployment

Netlify uses the latest Node.js 22 release, runs `npm run build`, and publishes `dist`, as configured in `netlify.toml`. Connect the GitHub repository to Netlify and configure `main` as the production branch; subsequent pushes to `main` will deploy automatically once configured. Configure the custom domain `ryersonband.com` in Netlify separately.

After the site and domain are live, add `ryersonband.com` as a domain property in [Google Search Console](https://search.google.com/search-console/), verify ownership using the DNS record Google provides, and submit `https://ryersonband.com/sitemap.xml` under Sitemaps. Use URL Inspection to check indexing; submission does not guarantee inclusion.
