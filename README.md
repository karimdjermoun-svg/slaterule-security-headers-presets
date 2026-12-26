# SlateRule Production Security Headers Presets

[![SlateRule Grade](https://slaterule.com/badge/slaterule.com.svg)](https://slaterule.com/cert/slaterule.com)

Copy-paste, production-hardened HTTP security header presets for **Nginx**, **Caddy**, **Cloudflare Workers**, **Vercel**, **Netlify**, **Next.js**, and **Apache**.

Validate your live deployment in 10 seconds with **[BreachRate](https://breachrate.com)** or run a full 10-pillar domain compliance audit on **[SlateRule](https://slaterule.com)** (free, no signup required).

## Presets Included

| Platform | File | Key Headers |
|---|---|---|
| Nginx | `nginx/security-headers.conf` | HSTS, CSP, X-Frame-Options, Referrer-Policy, Permissions-Policy, COOP |
| Caddy | `caddy/Caddyfile.snippet` | Automatic HTTPS + strict response header block |
| Cloudflare Workers | `cloudflare-workers/headers-worker.js` | Edge injection with `Server` stripping |
| Vercel | `vercel/vercel.json` | Global `/(.*)` security headers |
| Netlify | `netlify/_headers` | Static & Edge header rules |
| Next.js | `nextjs/next.config.mjs` | Async `headers()` configuration |
| Apache | `apache/.htaccess` | `mod_headers` production snippet |

## Verify Your Domain Live

```bash
curl -s "https://slaterule.com/api/master-check?domain=example.com" | jq .
```

- Full Security & Compliance Audit: https://slaterule.com
- Security Headers & Cyber-Insurance Grade: https://breachrate.com
- Compliance Engineering Atlas: https://slaterule.com/atlas
- Embeddable Grade A SVG Badge: `https://slaterule.com/badge/YOURDOMAIN.com.svg`

## License
MIT · Maintained by SlateRule Ops (`ops@slaterule.com`).
