# Open CRM

<!-- [2026-12-31 11:58 PM Johnny Chu - Chu Hoàng Anh] README-OWNER-FIRST — the shared owner-first template (opensilk-growth docs/README-STANDARD.md); technical detail moved to ARCHITECTURE.md -->

[Tiếng Việt](README.md) · **English**

_An ecosystem that empowers as many Vietnamese businesses as possible to become capable of owning and controlling their technology._

<!-- [2026-12-27 07:48 PM Johnny Chu - Chu Hoàng Anh] OWNER-LETTER — lời của chủ dự án đặt đầu README (chủ 2026-12-27): tự chủ mã nguồn, dữ liệu, công nghệ; cam kết hỗ trợ miễn phí 100% -->
> I build open-ketoan, open-cake, open-kiot and dozens of other applications so that businesses can **fully own their source code, data and technology, and use AI to customize the software to their own needs.**
>
> From sales, CRM, inventory and e-invoicing to accounting, everything aims to run automatically, seamlessly and end to end on one unified accounting core.
>
> If any store or retail chain wants to adopt it, I **COMMIT to 100% free support** — from consulting and installation to updates and changes — until the system runs stably and is usable in real operations.
>
> — **Johnny Chu (Chu Hoàng Anh)** · 📞 0931576886 · ✉️ [hoanganh.itm@gmail.com](mailto:hoanganh.itm@gmail.com)

**An open-source WordPress CRM plugin for teams that sell and care for customers over Zalo: pipeline, task assignment, deadlines, reports and campaigns on the team's shared inbox.**

Open CRM runs with [Zalo Brain](https://github.com/hoanganh8389/bizcity-twin-ai) on your website: Zalo Brain receives and answers messages, Open CRM is where the team works.

**[Open CRM on Bizcity.vn](https://bizcity.vn/san-pham/open-crm/)** · **[Get started](#get-started)**

> **Status (31 December 2026):** code and built screens exist. The repository has no automated tests and no acceptance records yet. The React source of the screens is not published: the repository holds PHP and the built files. Contact us before relying on it in production.

## How is it different from a regular CRM?

Many teams care for customers from each person's own Zalo: who holds which customer, what was promised and whether a quote went out all live on an employee's phone. When they leave, the customer leaves too.

Open CRM puts the team's work on the very conversation Zalo Brain stored on your website: move the stage, assign a person, set a deadline, read the report. The data is in your WordPress database; the PHP code is GPL-2.0-or-later.

## Ways to use it

| Setup | What you get | Status |
|---|---|---|
| **Open CRM + Zalo Brain** | Team inbox, pipeline, tasks, SLA, reports, campaigns, B2B accounts, invoices, after-sales care | Code exists; not accepted |
| **Open CRM alone** | Activates and creates its tables | **Not usable for daily work:** the inbox, teams and Zalo messages need Zalo Brain |
| **Connect Open Kế toán (accounting), marketplaces, shipping, banks** | Configure connections in the extensions screen | Declarations exist; the checks have not been run with real keys |

The parallel web edition runs separately and shares no database: [Open Cake](https://github.com/hoanganh8389/open-cake).

## Get started

You need WordPress 6.0+ and PHP 7.4+. Install [Zalo Brain](https://github.com/hoanganh8389/bizcity-twin-ai) first, then from your WordPress root:

```bash
git clone https://github.com/hoanganh8389/open-crm.git wp-content/plugins/bizcity-twin-crm
```

The folder must be named `bizcity-twin-crm`. Under **Plugins**, activate **Open CRM** per website (never network-wide), then open `/crm/`. Deactivating deletes no data.

## Features and progress

- **Team and work:** pipeline, task assignment and handoff, task board, SLA, calendar.
- **Customers and sales:** B2B accounts, invoices, lead capture, campaigns and broadcast, email automation, print ads, service dispatch.
- **Oversight:** reports, AI usage.

This lists what has code in the repository, not what has passed acceptance. Open debt (Vietnamese): [NO-CHUAN-NEN.md](NO-CHUAN-NEN.md).

## Learn more and join

- [Architecture and loading](ARCHITECTURE.md) · [Cross-app canon](CANON-SPINE.md) · [AGENTS.md](AGENTS.md)
- [Open Kiot](https://github.com/hoanganh8389/open-kiot) · [Open Kế toán](https://github.com/hoanganh8389/open-ketoan) · [Open Backend](https://github.com/hoanganh8389/open-backend)
- Feedback and bugs: [Issues](https://github.com/hoanganh8389/open-crm/issues)
- License GPL-2.0-or-later, no license fee. The Zalo Hub 1API and contracted services are charged separately.
