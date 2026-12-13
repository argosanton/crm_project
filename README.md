# CRM — business operations for a freelance audiovisual studio

**English** · [Español](README.es.md)

> A private, local-first CRM that takes a freelancer's work from the first quote to the tax summary: clients, shooting days, signed quotes, legally numbered invoices, bank reconciliation and quarterly figures.

Designed, built and used daily by **Argos Anton** (audiovisual technician & developer, Barcelona).

<p align="center">
  <img src="assets/home.jpg" alt="CRM home: work left to invoice, alerts and yearly figures" width="100%">
</p>

> ℹ️ This repository is a **project showcase**. The source code and all business data are kept private. The screenshots come from a demo install with invented data: clients, amounts and documents are fictional. The interface is shown in Spanish.

<table>
  <tr>
    <td width="50%"><img src="assets/clientes.jpg" alt="Client list with billed and pending amounts"><br><sub><b>Clients</b> — what each one has been billed and still owes</sub></td>
    <td width="50%"><img src="assets/cliente.jpg" alt="Client record"><br><sub><b>Client record</b> — tax details, projects, invoices and how long they take to pay</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/proyectos.jpg" alt="Project pipeline"><br><sub><b>Projects</b> — every job from lead to delivered</sub></td>
    <td width="50%"><img src="assets/tarifas.jpg" alt="Rate card"><br><sub><b>Rates</b> — a day rate per client and reusable quote lines</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/jornadas.jpg" alt="Working days tray with clients suggested from the calendar"><br><sub><b>Working days</b> — the calendar proposes the days, and each client is inferred from history</sub></td>
    <td width="50%"><img src="assets/presupuesto.jpg" alt="Signed itemised quote"><br><sub><b>Quote</b> — itemised, signed and locked against changes, ready to invoice</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/presupuesto_publico.jpg" alt="Public quote page"><br><sub><b>Public link</b> — what the client sees, with the breakdown and online signing</sub></td>
    <td width="50%"><img src="assets/facturas.jpg" alt="Invoice list with statuses"><br><sub><b>Invoices</b> — legal numbering on issue and the payment status of each one</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/factura_pdf.jpg" alt="Issued invoice PDF"><br><sub><b>Invoice PDF</b> — generated with embedded fonts, including VAT and withholding</sub></td>
    <td width="50%"><img src="assets/cobros.jpg" alt="Bank deposits matched against invoices"><br><sub><b>Payments</b> — each bank deposit proposes its invoice and explains why</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/gastos.jpg" alt="Yearly expenses list"><br><sub><b>Expenses</b> — net amount, VAT, deductibility and payment status</sub></td>
    <td width="50%"><img src="assets/resumen.jpg" alt="Quarterly tax summary"><br><sub><b>Tax summary</b> — figures per quarter, with their filing deadlines</sub></td>
  </tr>
</table>

---

## The problem

I work as a freelance audiovisual technician, paid by the day, for clients that range from small companies to public bodies. The admin around that work lived in spreadsheets, calendars, PDFs and my inbox.

Generic invoicing software didn't fit. It doesn't know what a working day is, can't tell which client an event in my calendar belongs to, and doesn't speak the Spanish e-invoicing formats that public clients require.

So I built the tool around how the work actually happens.

## From a day's work to the tax return

| Stage | What it does |
|---|---|
| **Working days** | Log days by hand or pull them from subscribed iCal calendars; a review tray confirms or discards what the calendar suggests; days can be repeated, priced per client or marked as unpaid |
| **Clients & rates** | Client records with tax details, payment terms, billing cycle, withholding and per-client rates; a shared rate card; validated Spanish tax IDs |
| **Projects** | A pipeline from lead to quoted, in progress and review, linked to quotes, invoices, days and expenses |
| **Quotes** | Itemised quotes with PDF, duplication and email; each one gets a public link that tracks when it is opened and can be signed online |
| **Invoices** | Drafts created from days or from a signed quote, legal correlative numbering, rectifying invoices in their own series, voiding, withholding, PDF, and service dates that can cover a whole month |
| **E-invoicing** | Facturae 3.2.1 XML for public administrations, with status updates read automatically from e.FACT notification emails |
| **Payments** | Bank statement import, ranked suggestions of which invoice each deposit pays, and undoable confirmation; payment reminders by email |
| **Expenses** | Supplier, net amount, VAT, withholding, deductibility, payment status, project and attached receipt |
| **Tax summary** | Figures per quarter and month, ready to copy into the tax form, with filing deadlines and a CSV export for the accountant |
| **Home** | What has been collected, what is overdue and what is still pending, at a glance |
| **Migration** | Import clients and past invoices from real-world spreadsheets, with a preview before anything is saved |

## How it's built

**Local-first by design.** Clients' tax data never leaves the machine: the database and API listen only on `127.0.0.1`, and the database lives in a Docker volume, away from cloud-synced folders.

Some of the technical work behind it:

- **Tamper-evident invoice log** — each issued invoice is written to an append-only register, chained with SHA-256 to the previous entry; database triggers reject any update or delete.
- **Business rules in Postgres** — numbering, issuing, correcting and totals live in SQL functions, and a single totals view feeds the screens, the PDF and the XML, so they can't disagree.
- **Row-level security everywhere** — the app signs a JWT into a cookie, PostgREST applies it and `auth.uid()` drives the RLS policies, so permissions are enforced by the database rather than the UI.
- **Calendar attribution without AI** — client nicknames in event titles can't be deduced from the text, so the app learns from history and weights each word by how well it separates clients, a classic information-retrieval idea that suits a small, repetitive vocabulary.
- **Hand-written iCal parser** — handles single events and common recurrences (`INTERVAL`, `COUNT`, `UNTIL`, `EXDATE`), and reports what it can't interpret instead of silently dropping it.
- **Tolerant importers** — bank statements and spreadsheets are read by locating the header row and recognising column synonyms across languages, because real files never match a template.
- **Reconciliation that only proposes** — two invoices can share an amount, so the system ranks candidates and explains why, and the person decides.
- **Idempotent reminders** — each reminder is recorded *before* sending, behind a unique index; losing one is better than emailing a client twice.
- **Legally minded quote signing** — requires a name, a valid tax ID and explicit consent, with the IP address stored as evidence.
- **Failure-tolerant email** — a notification that fails never breaks the operation that triggered it.
- **PDF generation** with embedded fonts, using `pdf-lib` and `fontkit`.
- **Multilingual** — the interface follows the user's language, and documents follow the language set for the client-facing workspace.

**Inbox automation.** A scheduled job reads incoming expense invoices over read-only IMAP, files each PDF by quarter and registers the expense only when its amounts are unambiguous. It guards against double-counting and leaves anything unclear for human review.

**Stack:** Next.js 15 · React 19 · TypeScript · PostgreSQL 17 · PostgREST · Docker · `pdf-lib` · ImapFlow · Zod · around 21,000 lines of TypeScript and 40+ SQL files

## How it evolved

It started as a multi-tenant SaaS with workspaces, plans and hosted services. Once I understood what I really needed, I removed the billing and the hosted dependencies and moved it onto my own machine. The tenant isolation stayed, as row-level security. Knowing what to take out was as useful as building it in the first place.

## What it shows about how I work

- I build for problems I hit in my own job, and I use what I build every day.
- I treat data and legal constraints as design input: fiscal correctness, auditability and privacy shaped the architecture.
- I prefer boring, inspectable mechanisms where they do the job, and I keep people in charge of decisions that carry real consequences.

---

<sub>Source code and business data not included.</sub>
