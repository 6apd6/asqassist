# ASQ Assist — Website

Marketing site for **ASQ Assist**, a marketing, creative, and BPO services agency based in Trece Martires City, Cavite, Philippines. Founded March 22, 2018.

🔗 Live at: `https://<yourusername>.github.io/asq-assist-website/` (via GitHub Pages — no custom domain needed)

## What's in this repo

- `index.html` — the full one-page site (self-contained: HTML, CSS, and JS in one file, images embedded). No build step, no dependencies — just open it or deploy it as-is.

## Sections

- Hero
- About Us (founder & CEO)
- Services — Graphics Design, Video Editing, Lead Generation, Sales Training, Social Media Marketing, Website Development & Management, BPO Outsourcing
- How It Starts (process overview)
- Testimonials *(placeholder quotes — replace with real client testimonials before launch)*
- Book a Call (calendar embed placeholder + contact form)
- Footer with contact details

## Deploying with GitHub Pages

1. Go to **Settings → Pages** in this repo
2. Under "Build and deployment," set Source to **Deploy from a branch**
3. Branch: `main`, folder: `/ (root)` → **Save**
4. Your site will be live at `https://<username>.github.io/<repo-name>/` within a minute or two

## Still to connect

- **Calendar:** connected — the "Book a Call" section embeds https://calendly.com/xflaporado10/new-meeting. Bookings will notify whatever email address is set as the host email in that Calendly account. If you rename or delete this event type in Calendly again, the embed link in `index.html` will need to be updated to match.
- **WhatsApp booking alerts:** requires a small automation (e.g., Zapier or Make.com) linking Calendly to WhatsApp Business API/Twilio — not something a static site can do on its own.
