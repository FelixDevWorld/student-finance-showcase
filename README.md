# Student Finance Management System — Product Showcase

A role-based campus finance & exam clearance portal built for **Ghanaian schools, colleges, and universities**. Replaces manual receipt checking with live fee tracking, automated exam clearance evaluation, offline QR verification, and reversible audit ledgers.

> *Note: This repository is a **product showcase** only. Source code is kept private for commercial licensing and school deployments.*

## Three Role-Based Portals

- **Student Portal:** Live fee breakdown, scholarship deductions, 60% clearance progress bar, flexible payment checkout (Mobile Money & Card), payment history, and printable offline QR receipts.
- **Finance Office:** Campus-wide KPI dashboard (gross billing, verified collections, arrears, clearance rate), student ledgers, manual cash/bank slip recording, non-destructive `REVERSED` audit trail, and term policy settings.
- **Exam Coordinator:** Fast, read-only exam clearance check before hall entry.

## Tech Stack

- HTML5, CSS3, Vanilla JavaScript
- Procedural PHP (`mysqli` prepared statements)
- MySQL / MariaDB (`student_finance_db`, 11 normalized tables)

## UI Preview

*(After uploading your screenshots to `screenshots/`, click any image on GitHub or paste them into the editor to display them right here.)*

## Upcoming v2 Features

- Multi-school support (SHS & University) with School ID lookup and cascading track/program dropdowns
- Responsive mobile & tablet design
- Live **Paystack** checkout (MTN MoMo, Telecel Cash, AT Money, Visa/Mastercard) with webhook verification, confirmation emails, and API refunds on reversed online payments

## Interested in Deploying for Your School?

Available for **Basic/JHS, SHS, and College/University** setups with custom branding, student import, bursar training, and Paystack/MoMo integration.

## Contact & School Deployments

Interested in deploying this system for your school or department?

- **Email:** felicienyhawxhap@gmail.com
- **Subject Line:** `School Deployment Inquiry — [School Name]`

*Built by FelixDevWorld.*
