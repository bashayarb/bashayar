# BASHAYAR

Website for Bashayar — counsellor, psychology researcher, author, entrepreneur and creative director. Design spec: [`DESIGN.md`](DESIGN.md). Admin OS + Supabase setup: [`ADMIN.md`](ADMIN.md).

## Pages
```
index.html     Home
about.html     About, profile and philosophy
cv.html        Conventional CV (summary)
work.html      Portfolio — full descriptions, filterable by category
book.html      Selfhood Series: Inner Turmoil — all buy/read links
writing.html   Poetry, short stories & writing (admin-published posts appear here)
contact.html   PAUSED — "coming soon"; the previous form/email markup is kept hidden in the file
post.html      Template for a single published post (?slug=…)
events.html    Not linked in the menu; powered by the admin Events section
404.html
styles.css  main.js  live.js  server.js  admin/  supabase/
assets/bashayar-logo.png   original logo (unmodified; shown through a CSS crop window)
assets/bashayar-star.png   original star mark (unmodified)
favicon.png                favicon (the star mark, resized)
```
Portfolio, CV, Book and About content is plain HTML — edit it directly. Delete `assets/star.svg`, `assets/og-image.jpg` and `favicon.svg` from the repo (old generated assets, no longer used).
