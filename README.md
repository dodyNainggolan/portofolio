# Portfolio Hub — Dody Nainggolan

Static portfolio hub showcasing my backend engineering projects, live interactive demos, and technical API documentation. Built with clean HTML, CSS, and vanilla JavaScript, deployed on Cloudflare Pages.

🌐 **Live Site:** [dodynainggolan.pages.dev](https://dodynainggolan.pages.dev)

---

## Live Demos & Features

- **E-Commerce Mini-Store (`ecommerce-demo.html`):** Interactive web interface connected to the live E-Commerce REST API (JWT login/register, one-click demo account, and full CRUD product management).
  - **Live Demo:** [dodynainggolan.pages.dev/ecommerce-demo.html](https://dodynainggolan.pages.dev/ecommerce-demo.html)
  - **API Docs (Swagger):** [ecommerce-api-nine-sooty.vercel.app/docs](https://ecommerce-api-nine-sooty.vercel.app/docs)
  - **Source Repo:** [github.com/dodyNainggolan/ecommerce-api](https://github.com/dodyNainggolan/ecommerce-api)
- **URL Shortener Live Demo (`index.html`):** Directly shorten URLs with optional custom aliases from the landing page.
  - **API Docs (Swagger):** [url-shortener-api-bay.vercel.app/docs](https://url-shortener-api-bay.vercel.app/docs)
  - **Source Repo:** [github.com/dodyNainggolan/url-shortener-api](https://github.com/dodyNainggolan/url-shortener-api)
- **UI/UX Features:**
  - Dark / Light mode toggle synced via `localStorage` across pages.
  - Real-time API health indicator with auto-retry for serverless cold starts.
  - Visitor-friendly 3-step explanations for non-technical readers alongside technical documentation links.

---

## Repository Structure

```text
.
├── index.html            # Main portfolio hub & URL Shortener live demo
├── ecommerce-demo.html   # Interactive Mini-Store connected to E-Commerce API
├── cv-dody.pdf           # Resume / CV (PDF)
└── .gitignore
```
