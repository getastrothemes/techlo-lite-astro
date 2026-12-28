> ⭐️ Love this theme? Star it to support our work!

# 🚀 Techlo Lite Astro — Free IT Solutions & Services Astro Theme

**Techlo Lite** is a lightweight, free version of the premium [Techlo Astro Theme](https://getastrothemes.com/astro-themes/techlo/), designed for fast, SEO-friendly IT solutions, technology, and services websites.

> ⚡ Built with Astro, Tailwind CSS 4, and Markdown — optimized for performance, SEO, and simplicity.

[![Open in StackBlitz](https://developer.stackblitz.com/img/open_in_stackblitz.svg)](https://stackblitz.com/github/getastrothemes/techlo-lite-astro) [![Open with CodeSandbox](https://assets.codesandbox.io/github/button-edit-lime.svg)](https://codesandbox.io/p/sandbox/github/getastrothemes/techlo-lite-astro) [![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/getastrothemes/techlo-lite-astro)

![Techlo Lite Banner](/public/images/og-image.jpg)

## ✨ Features at a Glance

- ✅ IT solutions & services homepage layout
- ✅ Blog, Services, and Team pages included
- ✅ Built with Astro + Tailwind CSS 4
- ✅ Fully multilingual (i18n) support
- ✅ Fully responsive and accessible
- ✅ 99/100 Lighthouse performance score
- ✅ SEO-ready: meta tags, Open Graph, JSON-LD schema
- ✅ Minimal but tasteful built-in animations
- ✅ Easily deploy to Vercel, Netlify, or Cloudflare Pages
- ✅ Edit all content using Markdown
- ✅ Contact form integration support (Formspree, Formsubmit, Netlify)

## 🔄 Lite vs. Pro — Feature Comparison

| Feature                                                       | Techlo Lite | Techlo Pro 💎 |
| ------------------------------------------------------------- | ----------- | ------------- |
| IT Solutions & Services Homepage                              | ✅          | ✅            |
| Multiple Homepage Variants                                    | ❌          | ✅            |
| Fully Multilingual (i18n) Support                             | ✅          | ✅            |
| SEO Optimized (Meta + OpenGraph + JSON-LD)                    | ✅          | ✅            |
| 100/100 Lighthouse Score                                      | ✅          | ✅            |
| Deployment Ready (Vercel, Netlify, Cloudflare)                | ✅          | ✅            |
| Accessible & Responsive Design                                | ✅          | ✅            |
| Minimal Animations                                            | ✅          | ✅            |
| Premium Scroll & Hover Animations                             | ❌          | ✅            |
| Markdown Content Support                                      | ✅          | ✅            |
| Built-in Contact Form Support                                 | ✅          | ✅            |
| Blog System (with Markdown & Schema)                          | ✅          | ✅            |
| Services & Team Pages                                         | ✅          | ✅            |
| Projects/Portfolio Section                                    | ❌          | ✅            |
| Pre-built Pages: About, FAQ, Pricing, Testimonials, etc.      | ❌          | ✅            |
| Creative UI Components (Tabs, Accordions, Testimonials, etc.) | ❌          | ✅            |
| Mega Menu Navigation                                          | ❌          | ✅            |
| Terms & Privacy Pages (Auto-generated)                        | ❌          | ✅            |

> 🎯 **Need more pages and flexibility?**
> Upgrade to [Techlo Pro →](https://getastrothemes.com/astro-themes/techlo/) for the full business-ready toolkit.

## ⚡ Quick Start

```bash
git clone https://github.com/getastrothemes/techlo-lite-astro.git
cd techlo-lite-astro
npm install
npm run dev
```

## 📬 Contact Form Setup

Before you deploy, point the contact form at your own inbox. Open `src/config/config.toml` and set these two values under `[settings]`:

| Provider      | `contactFormProvider` | `contactFormAction`                             |
| ------------- | --------------------- | ----------------------------------------------- |
| FormSubmit    | `"formsubmit.co"`     | `"https://formsubmit.co/your_email@example.com"` |
| Formspree     | `"formspree"`         | `"https://formspree.io/f/your_form_id"`         |
| Netlify Forms | `"netlify"`           | `"/"`                                           |

- **FormSubmit**: the first submission sends a confirmation email to that address. Click the link in it to activate the form.
- **Formspree**: create a form at [formspree.io](https://formspree.io/) and paste its endpoint.
- **Netlify Forms**: deploy on Netlify with form detection turned on. See the [Netlify Forms docs](https://docs.netlify.com/forms/setup/).

The theme ships with the placeholder `your_email@example.com`, so the form will not deliver messages until you change it.

## 🚀 Project Structure

Inside of your Astro project, you'll see the following folders and files:

```text
.
├── .vscode/
├── public/
├── scripts/
├── src/
│ ├── assets/
│ ├── config/
│ ├── content/
│ ├── i18n/
│ ├── layouts/
│ ├── lib/
│ ├── pages/
│ ├── styles/
│ ├── types/
│ ├── content.config.ts
│ └── env.d.ts
├── .editorconfig
├── .gitignore
├── .markdownlint.json
├── .prettierrc
├── astro.config.mjs
├── netlify.toml
├── vercel.json
├── vercel.sh
├── wrangler.toml
└── tsconfig.json
```

Astro looks for `.astro` or `.md` files in the `src/pages/` directory. Each page is exposed as a route based on its file name.

There's nothing special about `src/components/`, but that's where we like to put any Astro/React/Vue/Svelte/Preact components.

The `src/content/` directory contains "collections" of related Markdown and MDX documents. Use `getCollectionCTM()` to retrieve posts from `src/content/blog/`, and type-check your frontmatter using an optional schema. See [Astro's Content Collections docs](https://docs.astro.build/en/guides/content-collections/) to learn more.

Any static assets, like images, can be placed in the `public/` directory.

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Get help using the Astro CLI                     |

## 🚀 One-Click Deployment

Deploy the Techlo Lite Astro theme instantly to your favorite platform:

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/getastrothemes/techlo-lite-astro) [![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/getastrothemes/techlo-lite-astro)

## 👀 Want to learn more?

Full usage, customization, and deployment guide:

[Theme Documentation](https://docs.getastrothemes.com/techlo/) · [Astro Documentation](https://docs.astro.build) · [Astro Discord server](https://astro.build/chat)

Moving a site you already have? Our guides cover [WordPress](https://getastrothemes.com/blog/wordpress-to-astro-migration/), [Webflow](https://getastrothemes.com/blog/migrate-webflow-to-astro/), [Squarespace](https://getastrothemes.com/blog/migrate-squarespace-to-astro/), [Wix](https://getastrothemes.com/blog/migrate-wix-to-astro/) and [plain HTML](https://getastrothemes.com/blog/html-template-to-astro/).

## 📄 License

Techlo Lite is free and open source under the [MIT License](LICENSE.md).

No visible website attribution is required. The copyright and MIT permission notices must remain in copies or substantial portions of the software.

## 💬 Feedback & Suggestions

If you enjoy using Techlo Lite or have ideas to improve it:

📣 [Give Feedback](https://getastrothemes.com/contact/)

## 🛠 Credits

Made with ❤️ by [Getastrothemes](https://getastrothemes.com/)

Techlo Lite is inspired by the premium [Techlo Pro Theme](https://getastrothemes.com/astro-themes/techlo/)
