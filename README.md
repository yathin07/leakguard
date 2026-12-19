# LeakGuard — 100% Offline Secret, `.env` & AI Vibe-Code Security Scanner

Catch leaked API keys, payment secrets, and AI-generated misconfigurations **before you deploy** — strictly inside your browser. Zero uploads, zero GitHub OAuth, zero telemetry.

## Why Builders Use LeakGuard
- **32+ high-signal detection rules:** Razorpay, Stripe, PayPal, Cashfree, OpenAI, Anthropic Claude, Google/Gemini, Groq, Replicate, Hugging Face, AWS, GCP Service Accounts, Supabase `service_role`, GitHub/GitLab PATs, Slack, SendGrid, Resend, Telegram, Twilio, MongoDB/Postgres/Redis URIs, private RSA/SSH/EC keys.
- **AI vibe-code misconfig checks:** Flags `NEXT_PUBLIC_`/`VITE_` exposed secrets, wildcard CORS (`*`), weak hardcoded JWT secrets, `DEBUG=true`, TLS bypass (`rejectUnauthorized: false`), and hardcoded passwords.
- **Shannon entropy detector:** Catches unknown high-randomness tokens (`>= 20` chars, entropy `>= 4.15` bits/char).
- **Client-ready audit reports:** Risk Score (0–100), masked secret previews, exact line numbers, blast radius, copy-paste `.gitignore` + key rotation script, Markdown export (`.md`), and printable white-label PDF report.

## Deploy Live in 60 Seconds (Free on GitHub Pages)
1. Create a new GitHub repository named `leakguard`.
2. Upload all files from this folder (`index.html`, `README.md`, `LICENSE`, `.gitignore`).
3. Go to **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**.
4. Your live URL will be ready at `https://yathin07.github.io/leakguard/`.

## Connect Your Payment Gateway
Open `index.html`, find `PAYMENT_CONFIG`, and paste your real checkout links (Razorpay Payment Links, Stripe Payment Links, Gumroad, or Lemon Squeezy):

```js
const PAYMENT_CONFIG = {
  proPaymentUrl: 'https://rzp.io/l/your-pro-link',
  agencyPaymentUrl: 'https://rzp.io/l/your-agency-link',
  proPriceLabel: '₹499 / $9',
  agencyPriceLabel: '₹1,999 / $29',
  contactEmail: 'yathin7348@gmail.com',
};
```

## Pricing
- **Free Preview (₹0 / \$0):** Risk Score (0–100), severity counts, first 2 findings unlocked.
- **Pro Builder Pass (₹499 / \$9 once):** Unlimited findings, remediation script, `.md` & PDF report.
- **Agency & Freelancer Pack (₹1,999 / \$29 once):** Commercial client-audit rights + white-label printable PDF reports.

## Author
Built by **Yathin Reddy T** (`yathin7348@gmail.com`) — B.E. CSE (Cyber Security).
