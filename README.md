# Digi-tähtikuvaajat – static site

Plain HTML + CSS, no build step. Upload the folder contents (`index.html`, `style.css`, `images/`) to any static host.

## Contact form (Web3Forms)

The form posts to [Web3Forms](https://web3forms.com), a free service (250 submissions/month) that emails each submission to you. No backend is needed and it works on any host.

1. Go to https://web3forms.com, enter the email address that should receive messages, and you'll get an **access key** by email.
2. In `index.html`, replace `YOUR_WEB3FORMS_ACCESS_KEY` with that key.

The access key is meant to be public; it only lets people send mail *to* you. A hidden `botcheck` honeypot field filters simple spam bots.

## Hosting (free options)

- **GitHub Pages**: push this repo to GitHub → Settings → Pages → deploy from `main` branch, root folder.
- **Netlify** / **Cloudflare Pages**: drag-and-drop the folder in their dashboard, or connect the repo (no build command, publish directory `/`).

## Local preview

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Updating for the next event

Edit the event number, dates, program and prices in `index.html`.
