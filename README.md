# Ifario website

Responsive website prototype for Ifario, focused on global NRI investing, portfolio portability, stocks, ETFs, mutual funds, options and planned event-market access.

## Run locally

Requires Node.js 18 or newer. No dependency installation is needed.

```sh
npm start
```

Open http://localhost:3000. The server binds to port 3000.

```sh
npm test
```

This command checks JavaScript syntax. It is not a full browser test suite.

## Files

- `index.html`: page content and SEO metadata
- `style.css`: responsive styles
- `app.js`: product tabs, FAQs, scenarios and educational hedge calculator
- `server.js`: local preview server
- `content/`: copy drafts and internal substantiation notes

## Hosting

The frontend is static HTML, CSS and JavaScript. Publish `index.html`, `style.css` and `app.js` on a static host. The Node server is intended for local previews. Google Fonts requires an internet connection; fallback fonts are provided.

This is a marketing prototype, not a brokerage or trading system. Account onboarding, trading, custody integrations, advisory and tax reporting are not implemented. Financial examples are illustrative. Partner arrangements, product access, country coverage and regulatory claims need verification before public launch.
