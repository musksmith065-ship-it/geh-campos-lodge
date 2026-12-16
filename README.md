<div align="center">

<img src="assets/logo.jpg" alt="Geh Campos Lodge logo" width="120">

# Geh Campos Lodge

**Find. Stay. Study. Thrive.**

A student-run web portal that connects students at every university and college in Freetown, Sierra Leone, with physically verified landlords and private hostel owners, so that nobody has to risk a rental scam to find a room.

[![Live site](https://img.shields.io/badge/Live%20site-Vercel-000000?logo=vercel&logoColor=white)](https://geh-campos-lodge.vercel.app/)
[![Backup](https://img.shields.io/badge/Backup-Netlify-00C7B7?logo=netlify&logoColor=white)](https://geh-campos-lodge.netlify.app/)
[![Backup](https://img.shields.io/badge/Backup-GitHub%20Pages-181717?logo=github&logoColor=white)](https://musksmith065-ship-it.github.io/geh-campos-lodge/)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)
![No dependencies](https://img.shields.io/badge/dependencies-none-2E9A3B)

</div>

---

## Table of contents

1. [Project overview](#1-project-overview)
2. [The problem and our solution](#2-the-problem-and-our-solution)
3. [Live website](#3-live-website)
4. [Key features](#4-key-features)
5. [Pages](#5-pages)
6. [Technologies used](#6-technologies-used)
7. [Project structure](#7-project-structure)
8. [How the code works](#8-how-the-code-works)
9. [Getting started](#9-getting-started)
10. [Configuration](#10-configuration)
11. [Adding a verified listing](#11-adding-a-verified-listing)
12. [Deployment](#12-deployment)
13. [Testing](#13-testing)
14. [Accessibility and performance](#14-accessibility-and-performance)
15. [Security notes and known limitations](#15-security-notes-and-known-limitations)
16. [Future improvements](#16-future-improvements)
17. [The team](#17-the-team)
18. [Academic context](#18-academic-context)
19. [Contact](#19-contact)
20. [Acknowledgements](#20-acknowledgements)

---

## 1. Project overview

**Geh Campos Lodge** is a responsive, single-page website built as the final project for **DCOMP 204 Web Design** at Limkokwing University of Creative Technology, Sierra Leone. It was designed, built, tested and deployed by **DIT1102 Group 5**.

Students can search and filter rooms, apartments and hostels by institution, area, price and property type, save favourites, view photo galleries and send enquiries. Landlords and hostel owners can register and request a listing. A property is published **only after a member of our team has visited it in person**.

## 2. The problem and our solution

| Problem | Our solution |
|---|---|
| Students walk from street to street looking for "To Let" signs. | Search and filter from a phone, by institution, area, budget and room type. |
| Rental scams: deposits paid for rooms that do not exist or are not the seller's to rent. | Every published listing is physically verified. Scam red flags and a reporting channel are built into the site. |
| Unclear prices. | Rent is shown upfront in Leones. |
| Landlords have no trusted way to reach responsible student tenants. | A registration and listing-request process that ends in an in-person visit. |

**Target users:** students at all Freetown universities and colleges, and landlords and private hostel owners near them.

## 3. Live website

| Role | URL |
|---|---|
| **Main (canonical)** | https://geh-campos-lodge.vercel.app/ |
| Backup | https://geh-campos-lodge.netlify.app/ |
| Backup | https://musksmith065-ship-it.github.io/geh-campos-lodge/ |

The site is also verified in Google Search Console. The A3 portfolio includes QR codes for all three hosts.

## 4. Key features

- **Search, filter and sort** listings instantly by text, institution, area, property type and maximum rent, with "verified only" and "saved only" switches and price sorting.
- **Room details pop-up** with a four-photo gallery, a full-screen lightbox with keyboard control, amenities and an enquiry form.
- **Saved listings:** a heart button saves a room and updates the counter in the header.
- **Light and dark themes**, remembered between visits and applied before the page paints, so there is no white flash.
- **Validated forms:** contact, enquiry, login, register and team forms, with inline error messages, a live character counter and a password-strength meter.
- **Contact form that emails the team** (no backend to maintain), with retry, a backup relay and WhatsApp / email fallback buttons.
- **Landlord pathway:** register, send a listing request, then track progress on the account page.
- **Team Portal** for the three authorised members to prepare verified listings.
- **Open-now indicator** showing whether the team is available (10:00am to 5:30pm, Monday to Sunday, Freetown time).
- **Hash-based routing** with six views and a Back button, so pages change without reloading.
- **Mobile menu, FAQ accordion, toast notifications** and a built-in self-test.

## 5. Pages

| # | Page | Route | Purpose |
|---|---|---|---|
| 1 | Home | `#/` | Value proposition, quick search, popular places, institutions served |
| 2 | About | `#/about` | Story, verification promise, team |
| 3 | How It Works | `#/services` | Services, steps for students and landlords, scam red flags, FAQs |
| 4 | Find a Room | `#/rooms` | Main feature: search, filter, details pop-up (`#/room/<id>`) |
| 5 | Contact | `#/contact` | Validated message form, WhatsApp and email details |
| 6 | Account | `#/account` | Login, Register and Team Portal |

## 6. Technologies used

| Area | Technology |
|---|---|
| Structure | HTML5 (semantic elements, labelled forms, ARIA attributes) |
| Styling | CSS3: custom properties, Grid, Flexbox, media queries, mobile-first |
| Behaviour | Vanilla JavaScript (ES6+), no frameworks or libraries |
| Typography | [Khand](https://fonts.google.com/specimen/Khand) from Google Fonts |
| Storage | `localStorage` and `sessionStorage` |
| Email | [FormSubmit](https://formsubmit.co/) with a [Web3Forms](https://web3forms.com/) backup |
| Design | Figma (desktop and mobile wireframes, UI design) |
| Version control | Git and GitHub |
| Hosting | Vercel (main), Netlify and GitHub Pages (backups) |

## 7. Project structure

```text
geh-campos-lodge/
├── index.html          # The whole site: HTML, CSS and JavaScript in one file
├── assets/
│   ├── logo.jpg        # Project logo
│   ├── favicon.png     # Browser icon
│   ├── hero.jpg        # Home page hero background
│   ├── about.jpg       # About page photo
│   ├── team/           # Team photos (<name-slug>.jpg)
│   ├── institutions/   # Institution logos (<institution-id>.jpg)
│   └── listings/       # Listing photos: <ID>/1.jpg to 4.jpg
├── docs/               # Project documentation
├── robots.txt          # Search engine rules
├── sitemap.xml         # Sitemap for search engines
├── vercel.json         # Vercel hosting settings
└── README.md
```

> Image files may be `.jpg`, `.jpeg`, `.png` or `.webp`. The script tries each in turn, and shows a placeholder if none exists.

## 8. How the code works

`index.html` has three layers: the `<head>` and CSS, the HTML for all six views, and one JavaScript block at the bottom.

| Concern | Where to look (search for the name) |
|---|---|
| Styling and colours | `:root` and `[data-theme="dark"]` CSS variables at the top |
| Data (team, institutions, areas, FAQ, listings) | `TEAM`, `INSTITUTIONS`, `AREAS`, `TYPES`, `FAQ`, `SAMPLE`, `LIVE` |
| Page switching | `route()`, `parseHash()`, `VIEWS` |
| Listing cards | `card()` |
| Search and filter | `applyFilters()`, `initRooms()` |
| Form validation | `R` (rules), `MSG` (messages), `check()`, `bindForm()` |
| Email sending | `sendMail()`, `postJSON()` |
| Details pop-up and gallery | `openDetail()`, `showSlide()` |
| Theme | `setTheme()` |
| Saved listings | `toggleSave()`, `getSaved()` |
| Accounts and Team Portal | `renderUser()`, `renderPortal()`, `initAccount()` |
| Self-test | `selfTest()` |

**Design decisions**

- **One file, no build step.** The site is easy to deploy, fast to load and simple for any group member to edit.
- **Hash routing** (`#/rooms`) works on any static host with no server rules.
- **Data-driven interface.** Dropdowns, cards, FAQ and team grid are generated from arrays, so editing an array updates the page.
- **Output escaping.** All user and data text passes through `esc()` before it is placed in the page.
- **Declarative validation.** Rules are written in HTML (`data-rules="required email"`) and run by one shared engine.

## 9. Getting started

No installation is needed.

```bash
# 1. Clone the repository
git clone https://github.com/musksmith065-ship-it/geh-campos-lodge.git
cd geh-campos-lodge

# 2. Open it
#    Option A: double-click index.html
#    Option B: serve it locally (recommended)
python -m http.server 8000
# then visit http://localhost:8000
```

To check the site is healthy, open the browser console and run:

```js
GCL.selfTest()
```

This runs 14 automated checks (page count, font, filters, details pop-up, validators, theme toggle and more) and prints a results table.

## 10. Configuration

| Setting | Location | Notes |
|---|---|---|
| Contact email and WhatsApp numbers | `CONTACT`, `MAIL_TO` in the script | Also in the footer and Contact page HTML |
| Active hours | `HOURS` | Minutes after midnight, UTC (Freetown is UTC+0) |
| Email relay | `MAIL_ENDPOINT` | FormSubmit AJAX endpoint |
| Backup email relay | `WEB3FORMS_KEY` | Web3Forms access keys are public by design and intended for client-side code |
| Institutions, areas, property types | `INSTITUTIONS`, `AREAS`, `TYPES` | Add an item and every dropdown updates |

> **FormSubmit activation:** the first message sent through FormSubmit must be confirmed by clicking the activation link emailed to the inbox. Do this once after changing the address.

## 11. Adding a verified listing

A listing goes live for everyone only after a physical visit, in this order:

1. The owner registers on the **Account** page and sends a listing request on the **Contact** page. The team receives both emails.
2. An authorised member visits the property, meets the owner, checks proof of ownership and takes the photos on site.
3. The member signs in to the **Team Portal**, completes the seven-point confirmation checklist and generates the **listing code**.
4. Add the photos as `assets/listings/<ID>/1.jpg` to `4.jpg`.
5. Paste the code into the `LIVE` array in `index.html` and commit.

```js
{ id: 'L14', title: 'Self-contained room near FBC', area: 'Mount Aureol',
  near: ['fbc'], type: 'Self-contained', price: 1200, beds: 1,
  distance: '5 min walk', amenities: ['Water supply', 'Own bathroom'],
  desc: 'Quiet room with a private bathroom.',
  postedBy: 'Name (Role)', visitDate: '2026-12-01' },
```

Only the Founder, the Project Leader and Web Admin, and the Operations and Student Outreach lead may publish listings. Owner contact details are never placed in the public code.

> Until real listings are added, the site shows 13 clearly labelled **sample listings** with illustrative photos.

## 12. Deployment

The site is static, so any static host works. No build command and no environment variables are needed.

| Host | Setup |
|---|---|
| **Vercel** (main) | Import the GitHub repository. Framework preset: *Other*. Leave build and output settings empty. Every push to `main` redeploys automatically. |
| **Netlify** | Import the repository. Leave the build command empty and set the publish directory to the repository root. |
| **GitHub Pages** | Settings → Pages → Deploy from branch `main`, folder `/ (root)`. |

After deploying, check these URLs load: `/`, `/robots.txt` and `/sitemap.xml`.

## 13. Testing

| Test | Result |
|---|---|
| Navigation (all views, menu, Back button) | Pass (Android Chrome) |
| Login and Register | Pass (Android Chrome) |
| Contact form sends and email arrives | Pass (Android Chrome, Windows Chrome) |
| Contact form validation | Pass (built-in self-test, 14/14) |
| Form fallback when email fails | Pass (seen during a real email-service timeout on 15 December 2026) |
| Images load | Pass (automated) |
| Mobile layout | Pass (Android Chrome) |
| Desktop layout and responsiveness | Pass (Windows Chrome) |
| Dark theme | Pass (Android and Windows Chrome) |
| QR codes open the correct site | Pass (Android camera, all three hosts) |
| Deployment on all three hosts | Pass |
| Microsoft Edge, Firefox, Safari on iPhone | **Not yet tested** |

The full test table, with screenshots from a real phone, is in the A3 portfolio.

## 14. Accessibility and performance

**Accessibility:** skip-to-content link, labelled form controls, `aria-expanded`, `aria-live` and `aria-invalid` attributes, visible keyboard focus, keyboard control of the gallery and lightbox, support for `prefers-reduced-motion`, and a dark theme.

**Known contrast limits:** the accent green used for small labels on white (about 3.6:1) and white text on the WhatsApp green (about 3.1:1) are below the WCAG 2.1 AA ratio of 4.5:1 for normal text. Both are planned improvements.

**Performance:** one HTML file of roughly 110 KB, no JavaScript libraries, lazy-loaded images, compressed assets and a global CDN on Vercel.

## 15. Security notes and known limitations

This is a front-end project with no server or database. Please read these limits before relying on it.

- **Accounts are a demonstration.** Passwords are salted and hashed with SHA-256 and stored in the visitor's own browser (`localStorage`). Anyone can edit browser storage, and accounts do not sync across devices. A production version needs server-side authentication.
- **The Team Portal is client-side.** It checks hashed access codes in the browser and locks for 60 seconds after five wrong attempts. It prepares listings for a human to publish through GitHub. It is not a substitute for server-side access control.
- **Access codes are never stored in this repository.** Only their hashes appear in the source. Share codes privately with each authorised member.
- **Listings** are defined in the source file, so publishing needs a commit by the Web Admin.
- **Contact form protection:** a hidden honeypot field, a 15-second wait between messages, and input escaping before display.
- **Email depends on third-party relays.** If both fail, the page shows WhatsApp and email buttons so the visitor can still reach the team.

## 16. Future improvements

- Move listings and accounts to a database (for example Supabase) with secure authentication and an admin panel.
- Add more real verified listings with owner-consented photos, and a map with walking distance to campus.
- Automatic confirmation emails and WhatsApp notifications.
- Student reviews and a "report a scam" form.
- A second survey round and usability testing with five students.
- Test on Edge, Firefox and Safari (iPhone), and fix the two contrast issues.
- A custom domain and more pages for search visibility.

## 17. The team

**DIT1102 Group 5**

| Name | Student No. | Role |
|---|---|---|
| Haja Amie Sombie | 905006438 | Founder |
| Alfred Vandi | 905006339 | Project Leader, Tech Support and Web Admin |
| Mohamed Sheriff Kabia | 905006315 | Operations and Student Outreach |
| Ensah Junior Kallay | 905006355 | Housing and Verification Officer |
| Alexander S.J Thorpe | 905006253 | Quality Assurance and Documentation Lead |

## 18. Academic context

| | |
|---|---|
| **Institution** | Limkokwing University of Creative Technology, Sierra Leone |
| **Module** | DCOMP 204 Web Design: Final Project |
| **Weighting** | 35% (100 marks) |
| **Examiner** | Amadu Kamara |
| **Semester** | Semester 03, September 2026 |
| **Deliverables** | Responsive website, validated form, at least four JavaScript features, testing, online deployment, A3 Web Design Portfolio |

## 19. Contact

- **Email:** musksmith065@gmail.com
- **WhatsApp:** +232 72 453619 | +232 73 570802 | +232 79 151473
- **Active hours:** Monday to Sunday, 10:00am to 5:30pm (Freetown time)
- **Coverage:** all universities and colleges in Freetown, Sierra Leone

Landlords and hostel owners: register on the website, then send a listing request from the Contact page.

## 20. Acknowledgements

- Our examiner, Amadu Kamara, and the Limkokwing University of Creative Technology, Sierra Leone, faculty.
- The students who answered our pilot housing survey.
- [Google Fonts](https://fonts.google.com/) (Khand), [FormSubmit](https://formsubmit.co/), [Web3Forms](https://web3forms.com/), [Vercel](https://vercel.com/), [Netlify](https://www.netlify.com/) and [GitHub Pages](https://pages.github.com/).

---

<div align="center">

© 2026 Geh Campos Lodge, DIT1102 Group 5. Built as a Web Design final project at Limkokwing University of Creative Technology, Sierra Leone.

This is licensed under the MIT license, which allows others to use, modify, merge, publish, distribute, sublicense and sell copies of the software, provided that the original copyright notice and permission notice are included. 
</div>
