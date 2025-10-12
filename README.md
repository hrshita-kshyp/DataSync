# 🚀 DataSync - Embeddable Data Maintenance SaaS

> **Building in Public** | Follow the journey on [Twitter/X](https://x.com/hrshita_kshyp)

## What is this?

An embeddable widget that automatically keeps user databases fresh for ANY business.

Started as an alumni portal. Pivoting to solve data maintenance for everyone.

## The Problem

Every business faces stale data:
- 40% of database records outdated within 6 months
- Manual "please update your info" emails = ignored
- Hours wasted on data verification
- Lost opportunities from bad contact info

## The Solution

Drop-in widget that automates periodic data updates:

```html
<script src="https://mysaas.com/sdk.js"></script>
<script>
  DataSync.init({
    apiKey: 'your_api_key',
    containerId: 'data-portal'
  });
</script>
<div id="data-portal"></div>
```

Users get automated reminders → update their own data → database stays fresh. <br>
(yet to decide the name..hehe)

## Use Cases

- 🎓 **Alumni Networks** - Keep graduate contact info current
- 🏥 **Healthcare** - Annual patient record verification
- 💼 **SaaS** - Customer profile maintenance
- 🏢 **HR** - Employee directory updates
- 🤝 **Associations** - Member database freshness
- 🎯 **Communities** - User profile accuracy

## Current Status

**Phase:** MVP → Multi-tenant SaaS Transformation

### ✅ What Works Today
- Basic authentication (Supabase Auth)
- Data update forms
- Email reminders (basic)
- Single organization setup

### 🚧 Building Now (Week 1-2)
- [ ] Multi-tenant database architecture
- [ ] Organization management
- [ ] API key generation
- [ ] Row Level Security (RLS) policies

### 📋 Coming Next (Week 3-8)
- [ ] Embeddable SDK
- [ ] Custom field configuration
- [ ] White-label branding
- [ ] Email automation engine
- [ ] Analytics dashboard
- [ ] API access
- [ ] Admin dashboard

## Tech Stack

- **Framework:** Next.js 14 (App Router)
- **Database:** Supabase (Postgres + Auth)
- **Styling:** Tailwind CSS
- **Deployment:** Vercel
- **Email:** (TBD - SendGrid/Resend)

## Building in Public

Follow daily progress:
- [Twitter/X Updates](https://x.com/hrshita_kshyp)
- [Project Roadmap](#roadmap)
- [Changelog](#changelog)

## Roadmap

### October 2025
- Week 1-2: Multi-tenant infrastructure
- Week 3-4: Embeddable SDK + custom fields

### November 2025
- Week 5-6: White-labeling + email automation
- Week 7: Beta testing (10 customers)

### December 2025
- Week 8: Public launch 🚀

## Changelog

### Oct 12, 2025
- 🎉 Started building in public
- 📝 Pivoting from single-tenant to multi-tenant SaaS
- 🏗️ Planning multi-tenant database architecture

### [Previous Work]
- Built MVP alumni portal
- Implemented basic auth & data forms
- Set up Supabase backend

## Development

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Open http://localhost:3000
```

## Environment Variables

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

## Contributing

Currently in active development. Not accepting contributions yet, but feedback is welcome!

Open an issue or DM on [Twitter](https://x.com/hrshita_kshyp)

## License

MIT (TBD)

---

## Follow the Journey

Building this in public! Daily updates on:
- Twitter/X: [@hrshita_kshyp](https://x.com/hrshita_kshyp)
- Progress: Check commit history
- Questions? Open an issue!

**Last Updated:** October 12, 2025

---

*From a single alumni portal to a universal data maintenance SaaS. Let's build something useful.* 🚀
