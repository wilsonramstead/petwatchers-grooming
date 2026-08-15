# PetWatchers — Demo Site

Demo website built by Wilson Innovations for **PetWatchers**, a caring, family-owned dog
grooming salon on Perkin Drive in New Port Richey, FL. Pitch/demo purposes — `noindex` until
it goes live.

- **Live demo:** https://wilsoninnovations.net/petwatchers-grooming/
- **Business:** PetWatchers (GBP display name; see Branding note below)
- **Address:** 5542 Perkin Dr, New Port Richey, FL 34652 (Pasco County)
- **Phone (GBP, used everywhere):** (727) 842-1713
- **Rating shown:** 4.8 stars from 58 Google reviews
- **Owner (referenced factually only, no owner-personality section):** Linda (owner-groomer);
  Grace also referenced factually as a groomer.
- **Hours:** Mon–Sat 9:00 AM – 6:00 PM; Sun 9:00 AM – 2:00 PM (normal hours, shown as-is)

## Branding decision — shipped as "PetWatchers"
The manifest flagged that several reviews call the business "Pet Crafters" / "Petcrafters"
(a likely former name), while the current GBP display name is "PetWatchers." I pulled the
business's own GBP photos and checked the **current storefront signage** (see `storefront.jpg`):
the yard sign reads only **"DOG GROOMING · 727-842-1713"** with a heart + poodle icon — it shows
**no business name at all**, and specifically does **not** show "Pet Crafters." With no signage
contradicting it, I shipped the current authoritative GBP name, **PetWatchers**. The two reviews
that named the old business ("PET CRAFTERS" / "Petcrafters") were lightly normalized to remove the
outdated name (e.g. "groomed at PET CRAFTERS" → "groomed here", "bringing Ruby to Petcrafters" →
"bringing Ruby back") so the demo reads consistently.

## Design
- **Tier 1 — Clean Slate** (bright, caring, family-owned grooming salon).
- **Palette:** warm honey-cream (`#fbf6ea`) + soft moss (`#7a9560` / `#5f7a47`) with a cheerful
  tangerine accent (`#ef8a3c` / `#dd6f1f`) and a honey-gold tertiary (`#e8a94b`). Distinct from all
  grooming siblings — beautifying-the-beast cream/sage/berry-purple (w56), lake-gibson lakeside-blue
  (w56), the-paw-spa sky/pink/gold (w55), and the parallel wave sibling **suds-and-scissors**
  (mint/ivory/bubblegum-pink). Honey/moss/tangerine is used by no grooming sibling.
- **Fonts:** IBM Plex Serif (humanist serif display) + IBM Plex Sans (body), via Google Fonts.
  No grooming sibling uses this pair.

## Photos — ALL business-owned / customer (Google Business Profile)
No stock/Unsplash photos were used, so no Unsplash dedup IDs or phash comparisons apply. All images
are PetWatchers' own GBP photos or customer-submitted GBP photos, each re-encoded with PIL (≤350 KB).
Every image was visually verified against its alt text (I opened and looked at all 10 GBP photos).

| File | Source GBP photo (author) | Use |
|------|---------------------------|-----|
| hero.jpg | PetWatchers | Freshly groomed Pomeranian with red bows (hero + og:image + gallery) |
| groom-salon.jpg | PetWatchers | Groomed brindle terrier standing in the salon (about main + gallery) |
| comfy.jpg | PetWatchers | Beagle relaxing on a little couch in the play/rest area (about float) |
| storefront.jpg | PetWatchers | The storefront + "Dog Grooming" yard sign on Perkin Dr (visit map) |
| shihtzu.jpg | Nicole K. (customer) | Freshly groomed Shih Tzu with a pink bow (gallery) |
| doodle.jpg | Deborah L. (customer/reviewer) | Apricot doodle puppy after its first groom (gallery) |
| cockapoo.jpg | trish D. (customer) | Freshly trimmed white cockapoo on a walk (gallery) |
| terrier.jpg | Debbie T. (customer) | Happy grey terrier mix smiling after a groom (gallery) |

**Excluded photos:** an outdoor Doberman peeking over a fence (author "Blanchette Industries LLC.";
looks stock-like/low-res and is not salon-grounded), and an in-salon "grooming in action" shot with a
person's bare legs + flip-flops and fur clippings on the floor (own photo, but reads unpolished for a
bright Tier-1 salon). No photo contained a painted phone number other than the GBP number
`727-842-1713` (which appears on the storefront yard sign and matches everywhere).

## Content notes
- All five review cards are verbatim Google reviews (light normalization / trimming, plus the
  old-name normalization described above), attributed first name + last initial (the fifth reviewer,
  "Blanchette Industries," is a business account and is shown by that public name). The 4.8★ card is
  an aggregate summary, styled distinctly — not presented as a quoted review.
- Owner Linda and groomer Grace referenced factually (exactly as the reviews describe them); no
  "Why Linda" owner-personality section.
- Services listed are all grooming-backed by the reviews (full bath & groom, nail trims/pedicures,
  anxious/rescue dogs, puppy's first groom). GBP primaryType is `pet_boarding_service` and photos show
  a comfortable rest area, but reviews are 100% grooming, so grooming is kept primary and no boarding
  services/prices were invented.
- No invented facts: no founding year, email, license, or pricing.
- Hours shown exactly as GBP (Mon–Sat 9–6, Sun 9–2), with a soft "call ahead to book" note.
- Phone (727) 842-1713 in all display text, tel:/sms: links, and JSON-LD.

Website by Wilson Innovations.
