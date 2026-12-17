# LW All Company Meeting 2027 hub

The event website for Landscape Workshop's 2027 Conference (the All Company Meeting): February 23–24, 2027
(New BDMs through Feb 26), at the Sheraton
Birmingham, about 400 attendees. The meeting organizer on the talent team owns the content; her original notes
are the Google Drive doc "All-Company Meeting Hub" (the Drive folder "mer hub" has the LW logos).
LW approved hosting the site outside the company.

## Where it lives
- This repo is the source of truth. GitHub Pages serves the `main` branch root:
  https://lsw-ta.github.io/meeting-hub/ (`.nojekyll` makes Pages serve the files as they are).
- Push straight to `main`; there's no build step. Pages updates a minute or two after a push.
- An older preview copy lives as a claude.ai artifact (https://claude.ai/artifact/BwWC1WveUb5pngUtczwxhr).
  It is no longer updated unless someone asks.

## Files
- `index.html`: the whole site, with CSS and JS inline.
- `img/`: `lw-logo.png` (nav and footer), `bham-skyline.jpg` (home banner, also the link-preview image),
  `vulcan.jpg` (Birmingham tab), `favicon.png` (LW tree mark on navy). Photo credits are in the footer.

## How the page works
Tabs are hash-routed views: `#home`, `#hotel` (Book your room), `#agenda` (Conference schedule), `#events`, `#questions`
(Have Questions?), `#birmingham`. `#faq` and `#calendar` redirect to `#questions` and `#agenda`.
Most content is in arrays near the top of the script; edit those rather than the markup:
- `ITEMS`: the day-by-day schedule, each with the roles it applies to (`who`).
- `SPANS`: each role's start and end, shown in the home table and on Book your room.
- `EVENTS`: evening events (name, day, who, address, `site` link).
- `RULES`: the five booking rules (shown on Book your room and in the pop-up that must be read before the
  booking link appears).
- `FAQ`: questions and answers; `home: 1` puts one on the homepage cards (keep it to three); `k` holds the
  keywords that suggest an answer while someone types in the question form.
- `NEWS`: announcements on the home bulletin board, newest first; `date: 'YYYY-MM-DD'` shows the date and
  a "New" tag for 7 days.

## Style
Volkhov headings, Libre Franklin body text. LW navy `#1a325d`, logo green `#609f43`. Buttons `#467f30`;
light green `#9fd27f` for buttons on navy; page background `#f5fbf0`. Keep the existing look when editing.

## Decisions so far
- Header: "Landscape Workshop 2027 Conference", subheading "February 23–24" ("All Company" taken out of the
  header, Dec 2026).
- Schedule (changed Dec 2026): Monday Feb 22 is removed and Account Managers no longer attend. Everyone (execs,
  GMs, Install, all BDMs) runs Tue 9 AM–5 PM and Wed 9 AM–12 PM, and leaves Wed after 12. Breakfast 8–9 AM Tue and
  Wed; lunch 12–1 PM Tue; to-go lunches for everyone at 12 PM Wed. New BDMs (started after 10/5) stay: Wednesday
  afternoon TBD, Thu 8–5, Fri 8 AM–6:30 PM, breakfast and lunch Thu and Fri (no times given).
- Roles, in this order everywhere they're listed: VPs / DOOs / Execs, General Managers, Sales Directors, Install,
  BDMs, New BDMs. Sales Directors (added Dec 2026): Tue Feb 23 (start time not known yet, shown as "coming soon")
  to Wed Feb 24 at 4 PM; they share the Tuesday and Wednesday-morning items, then Wednesday 12–4 is TBD.
- Evening event: Topgolf, Tuesday 6–8 PM, everyone, dinner included. Paramount and Monday Night Brewing were
  dropped with Monday.
- Hotel: check-in 4 PM, check-out 11 AM. Parking in the hotel's deck, cost covered by LW. The Passkey booking
  link closes January 18; after that people book with the Sheraton directly on their Ramp card.
- Home: banner with layered green hills and scroll depth; "Start here" (3 steps; the Start Here video was
  removed) with the Announcements board beside it; start and end times by role; the hotel with a booking
  countdown and "When you arrive"; three FAQ cards linking to Have Questions?.
- Restaurants and venue photos were removed on purpose. The Microsoft Forms survey is no longer used.
- Questions go to the talent team's shared inbox, talent@landscapeworkshop.com. Travel arrangements are the
  responsibility of the attendee (no more "talk to your GM").
- FAQ: no barcode attendance tracking; the meals answer no longer points to the booking page.

## Still open
1. Conference schedule (renamed from "Breakout agenda"): Tue Feb 23 and Wed Feb 24 sessions. The tab says
   "Schedule under construction" until then.
2. (Closed: the Start Here video was dropped.)
3. The Start Here registration table's location and hours ("When you arrive" says "coming soon").
4. Question form: switched to Formspree (Dec 2026) after FormSubmit stopped answering. The handler posts JSON to
   `https://formspree.io/f/<FORM_ID>`; set `FORM_ID` near the top of the script. While it's empty the form tells
   people to email talent@ instead. `_gotcha` is Formspree's spam trap; `email` becomes the reply-to. The form is
   `xzegvojw` in the user's free Formspree account (50 submissions a month), sending to talent@. Working: a test
   question reached talent@ (Dec 2026). Done apart from removing the draft bar at launch. talent@ is an Outlook distribution list; it
   does accept outside mail (checked).
5. Launch: remove the yellow draft bar (`<details class="draft">` and the `has-draft` class on `<main>`) once the
   form is activated (the form handler's draft note is already gone). Update the draft bar's list as items close.
6. Custom address: the github.io one is free. A subdomain of the company domain (for example
   meeting.landscapeworkshop.com) is also free but needs LW IT to add a CNAME record pointing to
   `lsw-ta.github.io`, then set it under Settings > Pages. A separate domain costs roughly $10–20 a year.
7. Raised, not decided: check-out is 11 AM but Wednesday's session ends at 12 PM (New BDMs end Friday at
   6:30 PM), and with a 9 AM Tuesday start most people will need Monday night; check the room block covers it
   and whether rule 3 (VP approval for extra nights) still reads right. Bag storage or late check-out would
   be worth asking the hotel about.

## Checking changes
Preview locally with `python3 -m http.server` in the repo and open http://localhost:8000. Check widths of
1440, 720 and 390 px (Playwright and Chromium are usually preinstalled in Claude Code cloud sessions): no
sideways scroll and no console errors. The page has `noindex` so search engines leave it out; the link is
shared directly with attendees.
