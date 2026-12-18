# Optima CRM product site, V4 (the building, messy desks and people stories)

The fourth design for the Optima CRM site in the UAE and the GCC. This folder is its own project, with its own git repository and Docker setup. It sits next to `optimaventures_v2` (the company site, which still holds the older designs V1 to V3) and `athleo-website`.

V3 (`optimaventures_v2/optima-crm-site-v3/`) brought in the real photos. V4 keeps those photos and tells each part its own story with illustrated people:

- **The menu** sits inside the photo at the top of each page and turns solid once you scroll.
- **The home page:**
  - In the hero, "Brokerages", "Property managers", "Developers" and "Lead Management" are links to their pages.
  - Below it are four tall photos, one per part. The one you point at opens to show its problem, what changes and a link to its page. They take turns on their own until you point at one.
  - The cutaway building of the first V4 is no longer on the page; `src/tools/building.py` only supplies the headlines now.
- **Each part page** opens on its photo, then:
  1. **Sound familiar?** Today's messy desk. Drag the handle and the same desk is calm with Optima CRM (drawn, not a screenshot).
  2. **Hand to hand.** People pass the work along in five steps (owner, office, tenant and technician, for example). Press a step to jump to it.
- **Ola R Abbas's video** from the current site is on the home, Lead Management and Brokerage pages.
- **No screens or interface anywhere (Ali, 16 Dec 2026):** competitors copy what they can see. Heroes show the part's moments as cards on a photo; the desk after-state is drawn; the home panels and app cards are words only.
- **What each part does for you:** six main features per part, each with its benefit and what it includes, from `src/tools/benefits.py`. Property Management also has Project Inventory described in four cards, and Ask Optima, the AI assistant, is the main selling point (Ali, 17 Dec 2026): the home hero is about it ("Just ask. Optima CRM does the work."; no voice claim until voice input is confirmed live, with Ask Optima's work across the four parts on the photo) and no longer repeats the four kinds of business, which the doors further down show. On home and every part page the AI section comes straight after the hero, part page heroes link to it and lead with its card, and the menu has "AI". Each part has its own AI jobs ("Ask it to do the work" and "Ask it for the report") and an example conversation; the home page is generic, not platform based (Ali, 17 Dec 2026): generic hero cards, generic AI jobs and example, generic questions (`HOME_FAQ`), and the four doors are short signposts to the platform pages, where the detail is. Words in `src/tools/benefits.py` (AI_PART, AI_HOME, AI_POINTS, AI_FAQ). Brokerage jobs are Ali's own list; the other parts follow the same idea from their live features, for Ali to confirm. It always asks before it changes anything, works inside Optima CRM and does not send messages to clients, so the site does not say it does.
- **Social preview images** (`src/assets/og/`) are taken from the pages themselves, so they show no screens either.

## Pages

| Address | Page |
|---|---|
| `/` | Home: the building, Ola's video, clients, apps, setup, questions |
| `/lead-management/` | Lead Management |
| `/brokerage-platform/` | Brokerage Platform |
| `/property-management/` | Property Management |
| `/developer-platform/` | Developer Platform |
| `/marketing/` | Marketing: WhatsApp campaigns, email campaigns through Mailchimp and Meta lead ads, and how each platform uses them |
| `/mobile-apps/` | Agent, owner and tenant apps |
| `/book-a-demo/` | Demo form, and how pricing works (`#pricing`) |
| `/privacy-policy/` | Privacy Policy |
| `/terms/` | Terms and Conditions |
| `/delete-account/` | How to delete an Optima CRM account, and what is kept (the address the app stores ask for) |
| `404.html` | Page not found, shown by the server for any address that does not exist |

## Where things are

- `src/tools/people.py`: the illustrated people. They are drawn here, without faces, and each arm, leg and head can move.
- `src/tools/building.py`: headlines for the four parts (the building drawing itself is no longer used).
- `src/tools/desks.py`: the four messy desks and the "Today / With Optima CRM" lines.
- `src/tools/scenes.py`: the four hand to hand stories, five steps each.
  - The names, units and dates in them are examples, and each picture says so.
- `src/tools/v4pages.py`: puts the pages together, including the Marketing page and the marketing band on each platform page.
- Marketing words: `MK` and `MK_FAQ` in `src/tools/benefits.py`, from the live CRM's Marketing Campaigns (read 17 Dec 2026). Added on 18 Dec 2026 because Ali pointed out the feature was missing from the site. The redesigned Meta Ad Campaigns screens and the Conversions API are still R&D, so they are not described.
- `src/tools/v4.js`: plays the stories, moves the desk handle and the building camera, and blends the menu into the photo.
  - With "reduce motion" turned on, everything shows without movement.
- `src/css/v4.css`: the V4 styles.
- `src/assets/video/`: Ola's video (from me.optima-crm.com) and its still.

- `src/legal.py`: the words of the Privacy, Terms, Delete account and 404 pages. The same file is in `optimaventures_v2/legal/legal.py` and `athleo-website/src/legal.py`. When you change one, copy it to the other two so the three sites stay in step.

The product words come from the company site's approved Optima CRM page, through `src/tools/source.py`. A copy of the two company site files it reads (`30_crm.html` and `10_home.html` from `optimaventures_v2/src/parts/`) is kept in `src/approved/`, so this folder builds on its own. If those pages change on the company site, copy them into `src/approved/` again, or build once with `COMPANY_PARTS` pointing at them:

```bash
COMPANY_PARTS=../../../optimaventures_v2/src/parts python3 make_parts.py
```

## Build

```bash
cd src/tools
python3 make_parts.py
cd .. && python3 build.py      # writes ../dist (the live site) and ../preview/index.html
```

## Demo requests

The same mechanism as optimaventures.ae. Both demo forms (the Book a demo page and the side panel behind every "Book a demo" button) post to `/api/lead` on our own server (`server/server.js`). The server adds the Optima CRM user, which never reaches the browser, and sends the lead to Optima CRM as a Quick Lead:

- **Source:** `optima-crm-website` (optimaventures.ae uses `ov-website`). Set by `CRM_SOURCE`.
- **Questions:** the same five as our Facebook lead forms, so website leads are scored the same way. From a platform page (Brokerage, Property Management, Developer, Lead Management) the form asks that platform's campaign questions and sets the module; from anywhere else it asks the general questions.
- **Lead text:** for example "Demo of Optima CRM (Brokerage Platform)", then one line per answer, the company and the message. `e_meta` carries source, form, interest, module, page, lead_form, business, size, role, start and company.
- **Safeguards:** only requests from `ALLOWED_ORIGINS`, 5 per visitor every 10 minutes, the hidden `website` field drops bots, and a name plus an email or phone is required.
- **If sending fails:** the visitor gets a WhatsApp button that carries their request.
- **The preview never sends anything.**

## Search engines

What the build and the server already do:
- Every page has its own title, description, canonical address, social preview (Open Graph and Twitter) and structured data (organisation, website and product, plus the questions on pages that have them). The page not found is marked noindex.
- `sitemap.xml` lists every page with the date it last changed. `src/lastmod.json` remembers those dates, so a page's date only moves when that page changes: commit it with the site.
- `robots.txt` lets every search engine in and points to the sitemap.
- Every photo carries its width and height, and has alt text or is marked as decoration.
- The server sends pages, styles and scripts compressed, sends `www.me.optima-crm.com` to `me.optima-crm.com` with a permanent redirect, and adds the missing slash to page addresses. When this site replaces the old me.optima-crm.com, the old addresses (`/en/`, `/en/about`, `/en/faq`, `/en/real-estate-software`, `/en/privacy`, `/en/terms`, `/en/terms.html`) move to the nearest new page, so what Google knows about them is kept.

Once the site is live:
1. Add it to Google Search Console and verify it. Use a URL prefix property for `https://me.optima-crm.com/` with the HTML file method: the DNS of optima-crm.com belongs to OptimaSys, so a Domain property is not possible without them.
2. In Search Console, submit `https://me.optima-crm.com/sitemap.xml`.
3. In Bing Webmaster Tools, import the site from Search Console.

Files that must sit at the site's root as they are (a Google or Bing verification file) go in `src/root/`. The build copies them into `dist/`.

## Going live

The site runs in its own small container: `server/server.js` serves `dist/` and sends demo requests to Optima CRM. It also sends files in parts when asked (a "Range" request), which iPhones need to play the video.

**First time, on the server:**
```bash
git clone <this repository> optima-crm-website
cd optima-crm-website
cp server/.env.example server/.env    # fill in CRM_USER and CRM_URL (the same values as optimaventures_v2/server/.env)
docker compose up -d --build
```
The container listens on `127.0.0.1:3110`. The company site's `crm-web` service (the older V1 design) keeps port 3108, so both can run side by side while you check this one. When you are ready, point Nginx for me.optima-crm.com at `127.0.0.1:3110` (`server/nginx.conf.example` is ready to copy), then stop `crm-web` in `optimaventures_v2`.

**Each update:** on your computer, rebuild (see Build), then `git add . && git commit && git push`. On the server: `git pull && docker compose up -d --build`.

**Settings** (in a `.env` file next to `docker-compose.yml`, only if a default is wrong):
- `SITE_ORIGINS` (default `https://me.optima-crm.com`): the addresses the form may be sent from.
- `CRM_SOURCE` (default `optima-crm-website`): how the demo requests are marked in Optima CRM.
- `WEB_PORT` (default `3110`): the port Nginx talks to.

**Never committed:** `server/.env` (it holds the Optima CRM user). `.gitignore` keeps it out.
