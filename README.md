# Gig board for musicians and venues

**Case study.** A free, two-way gig board: hosts post dates with the pay always shown, and acts post when they are free. No commission. In development on a hidden preview with made-up data; working name withheld. The code is private.

## Who it is for

Working musicians and acts, and the venues and event hosts who book them, across the US.

## What is built

- **Gig posts with required pay,** a shareable apply link, and a shortlist for the host.
- **Availability as a booking page:** an act shares one link where hosts can ask for a date.
- **Messages,** a booking sheet for each confirmed gig, flagging, and messages held for review.
- **Board search and saved alerts.**
- **Venue pages and a directory,** city pages, and claims by the real venue, checked before they are granted.
- **Pay reports** (in progress): acts report what a venue actually paid, with optional proof that earns a Verified mark. A report publishes 14 days after it is filed and shows only the month. A venue's pay figures appear only once it has three or more published reports, and the act's name is never shown, to the public or to the venue.

Two earlier music products were merged into it: venue pay reports with a booking tracker, and a network for substitute players.

## Testing

- 5,350 checks across 46 areas.
- A 180-route permission table.
- Signed-in live test on every deploy: 53 of 53 passing.
- Gates 1 and 2 and the venue-claims gate passed, judged by an adversarial reviewer.

## Built with

PHP 8 and MySQL 8.0, plain HTML, CSS and JavaScript, GitHub Actions. The photos are my own music photography.

---

More of my work: [github.com/jlsimm1](https://github.com/jlsimm1)
