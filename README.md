# UdeKlar website

The static Danish MVP website for UdeKlar — a skills and adventure school for families and adults.

## Current state

- Thirteen public pages: front page, family and adult paths, method, course overview, five course-detail pages, about, practical information and contact
- The course catalogue includes 2027 weekend dates, public prices and email-based booking requests
- Booking requests open the visitor’s email app with the selected course and date pre-filled; a place is only reserved after a manual confirmation email
- Meeting location is intentionally announced after booking
- No payment processor, analytics, availability counter or automated booking confirmation is configured

## Editing and local preview

The website is generated from `build_site.py` so shared navigation, course status and wording stay consistent.

```bash
python3 build_site.py
python3 -m http.server 4173
```

Then open `http://127.0.0.1:4173/`.

- Shared visual design: `assets/site.css`
- Navigation and course filtering: `assets/site.js`
- Website copy, course data, dates, pricing and booking-email links: `build_site.py`

## Project direction

UdeKlar helps families and adults build practical outdoor skills, sound judgement and confidence for independent adventures. The public site must remain Danish, factual and clear about the limits of its booking flow.
