# 65GROSS

Website for 65GROSS, Colline Ajidra's golf, business and lifestyle platform.

A single static page (`index.html` + `img/`), no build step.

## Deploy on Vercel
1. In Vercel choose **Add New → Project**, import this GitHub repo.
2. Framework preset: **Other**. Leave build command and output directory empty, then **Deploy**.
3. Every push to `main` redeploys automatically.

## Contact form
Vercel has no built-in form inbox. Create a free form at formspree.io, then paste its endpoint into
`FORM_ENDPOINT` near the bottom of `index.html`. The form shows its thank-you message only after
the message is delivered.

## Still to add before launch
- The Formspree endpoint for the contact form (see above)
- Colline's approved biography and quote (marked `data-slot="bio"` and `data-slot="quote"` in `index.html`)
- A clean, licensed copy of the Business photo (the current one carries a photographer watermark)

## Image credits
- Hero course photo: Unsplash (Unsplash licence)
- All other photos: supplied by 65GROSS
