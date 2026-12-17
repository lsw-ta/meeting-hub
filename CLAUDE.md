# LW All Company Meeting 2027 hub

The event website for Landscape Workshop's All Company Meeting: February 22–26, 2027, at the Sheraton
Birmingham, about 400 attendees. The meeting organizer on the talent team owns the content; her original notes
are the Google Drive doc "All-Company Meeting Hub" (the Drive folder "mer hub" has the LW logos).
LW approved hosting the site outside the company.

## Where it lives
- This repo is the source of truth. GitHub Pages serves the `main` branch root:
  https://lsw-ta.github.io/lw-meeting-hub/ (`.nojekyll` makes Pages serve the files as they are).
- Push straight to `main`; there's no build step. Pages updates a minute or two after a push.
- An older preview copy lives as a claude.ai artifact (https://claude.ai/artifact/BwWC1WveUb5pngUtczwxhr).
  It is no longer updated unless someone asks.

## Files
- `index.html`: the whole site, with CSS and JS inline.
- `img/`: `lw-logo.png` (nav and footer), `bham-skyline.jpg` (home banner, also the link-preview image),
  `vulcan.jpg` (Birmingham tab), `favicon.png` (LW tree mark on navy). Photo credits are in the footer.

## How the page works
Tabs are hash-routed views: `#home`, `#hotel` (Book your room), `#agenda`, `#events`, `#questions`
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
- Schedule: Execs start Mon 9 AM. GMs and all BDMs start Mon 12 PM; BDMs' Tuesday meetings begin at 8 AM
  (their arrival stays Monday at 12, so booking info doesn't change). Account Managers and Install start
  Tue 12 PM, with lunch served before. Everyone ends Wed 12 PM except New BDMs (started after 10/5):
  Wednesday afternoon TBD, Thu 8–5, Fri 8–4:30, breakfast and lunch Thu and Fri. Meal times aren't shown.
- Evening events, all 6–8 PM with dinner included: Paramount Monday (GMs, VPs, DOOs, execs), Monday Night
  Brewing Monday (all BDMs), Topgolf Tuesday (everyone).
- Hotel: check-in 4 PM, check-out 11 AM. Parking in the hotel's deck, cost covered by LW. The Passkey booking
  link closes January 18; after that people book with the Sheraton directly on their Ramp card.
- Home: banner with layered green hills and scroll depth; "Start here" (4 steps, the video is step 3, before
  booking) with the Announcements board beside it; start and end times by role; the hotel with a booking
  countdown and "When you arrive"; three FAQ cards linking to Have Questions?.
- Restaurants and venue photos were removed on purpose. The Microsoft Forms survey is no longer used.
- Questions go to the talent team's shared inbox, talent@landscapeworkshop.com. Travel questions go to GMs.

## Still open
1. Breakout agenda: the All Company day is Tuesday, Feb 23, with some breakouts usually Wednesday.
   The tab says "Agenda under construction" until then.
2. The Start Here video (step 3 on home has a placeholder).
3. The Start Here registration table's location and hours ("When you arrive" says "coming soon").
4. Sending the question form to talent@. GitHub Pages can't receive form posts, so this needs a form service
   (for example Formspree, Web3Forms or FormSubmit); wire it into the form's submit handler, which today only
   validates and shows a "review draft, nothing was sent" note.
5. Launch: remove the yellow draft bar (`<details class="draft">` and the `has-draft` class on `<main>`) and the
   draft note in the form handler once the form works. Update the draft bar's list as items close.
6. Custom address: the github.io one is free. A subdomain of the company domain (for example
   meeting.landscapeworkshop.com) is also free but needs LW IT to add a CNAME record pointing to
   `lsw-ta.github.io`, then set it under Settings > Pages. A separate domain costs roughly $10–20 a year.
7. Raised, not decided: check-out is 11 AM but Wednesday's session ends at 12 PM (New BDMs end Friday at
   4:30), and GMs and BDMs arrive at noon Monday, before 4 PM check-in. Bag storage or late check-out would
   be worth asking the hotel about.

## Checking changes
Preview locally with `python3 -m http.server` in the repo and open http://localhost:8000. Check widths of
1440, 720 and 390 px (Playwright and Chromium are usually preinstalled in Claude Code cloud sessions): no
sideways scroll and no console errors. The page has `noindex` so search engines leave it out; the link is
shared directly with attendees.
