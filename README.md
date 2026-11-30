# Simple Hugo Theme

## Homepage hero image

The homepage banner is optional. Configure a site-relative path to an image in
the site's `static` directory, and provide alt text:

```toml
[params.homepageHero]
  image = "img/hero.webp"
  alt = "Describe the image"
```

Omit `image` to show the homepage content without a banner. Use `alt = ""` when
the image is purely decorative.
