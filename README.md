# ufb.cz

Static copy of the LEFT OVERS / Ultimate frisbee Brno website, exported from WordPress on 2026-12-23. No build step: edit the HTML and push.

- Each page is `<path>/index.html`. The header, menu and footer are repeated in every page, so a menu change must be made in all of them.
- `assets/` holds the theme (HashOne 1.4.1, GPL), scripts, fonts and `site.css` for our own styles.
- `wp-content/uploads/` holds images and PDFs at their original addresses.
- Internal links are relative, so the site works at `user.github.io/<repo>/` and at its own domain.

## Preview

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

## Publish on GitHub Pages

1. Push to GitHub, then Settings → Pages → Deploy from a branch → `main`, `/ (root)`.
2. Check the site at the `github.io` address.
3. When ready to replace WordPress, set the custom domain to `ufb.cz` in Settings → Pages, then change the DNS records of `ufb.cz` and `www` as described in the
   [GitHub documentation](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site). Leave the MX records alone: they carry the email.
4. Once the certificate is issued, turn on Enforce HTTPS.

Don't add the custom domain before step 3: the `github.io` address would redirect to the old site.
