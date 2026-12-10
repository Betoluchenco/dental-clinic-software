# Dental clinic · public website + practice management software

**Live:** [clinicadentalrbb.com](https://clinicadentalrbb.com/) · **Portfolio:** [betoluchenco.es/home/en](https://betoluchenco.es/home/en/)

> 🔒 Source code is private (client project). This repository is a case study.

Public website and custom management software for a dental clinic in the Dominican Republic, delivered to the client and used every day for its real operations. The online booking form on the public site goes straight into the team's calendar.

| | | |
|---|---|---|
| ![Home page](img/01.webp) | ![Mobile](img/06.webp) | ![Dashboard](img/08.webp) |
| Clinic home page with online booking | The website on a phone | Panel home: today's appointments and key figures |

## Highlights

- **Calendar and online booking** — day/week/month views with overlaps per professional; patients request appointments from the website.
- **Interactive FDI odontogram** — SVG odontogram (teeth 11–48), periodontal chart with bleeding and mobility, progress notes with templates.
- **Quotes, consent and signatures** — treatment plans with agreement discounts, printable quotes and informed consent signed on a touch screen.
- **Cash desk, expenses and instalments** — reconciliation, expenses with or without ITBIS tax, payment in instalments, Excel/CSV export.
- **CRM, campaigns and agreements** — automatic tasks (stalled quotes, pending payments, check-ups) with prefilled WhatsApp messages.
- **Security** — strict CSP with no inline scripts, CSRF on the whole API, clinical files served only with a session, locked-down origin.
- **Localised** — Dominican pesos, local time zone and WhatsApp with automatic country prefix.

## Stack

PHP 8 · MariaDB · PDO prepared statements · interactive SVG · strict CSP · CSRF tokens · DB rate limiting · PWA · Cloudflare

<details>
<summary><strong>🇪🇸 Español</strong></summary>

Web pública y software de gestión a medida para una clínica dental en República Dominicana, entregado al cliente y en uso diario. Agenda con cita online, ficha de paciente con odontograma FDI interactivo en SVG y periodontograma, presupuestos, consentimientos firmados en pantalla táctil, caja con arqueo, gastos con ITBIS, cuotas, CRM y campañas. CSP estricta sin JS en línea y CSRF en toda la API.

El código es privado: este repositorio es la ficha del proyecto.
</details>

---
Built end to end by [Alberto](https://github.com/Betoluchenco) · [LinkedIn](https://www.linkedin.com/in/betoluchenco/)
