# MØDE V2 / redesign from scratch

User rejected abstract visuals; portfolio with real human photos required. Design OS: DESIGN.md, workflow, originality, typography, voice, mobile, scroll director and QA. Prior reading retained; this revision rechecked the S04 registry. Seven directions:

## A / Fashion folio
Cover → Point of view → Editorial sequence → About → Credits

Oversized fashion masthead, mixed serif and readable sans. People first; portraits and architecture. Sticky photograph exchange, normal page scroll. Selected for human-led storytelling and full-size imagery.

## B / Model book
Portrait → Contact sheet → Profile → Credits

Sparse labels and image-first reading. Grid of portraits. Native image viewer. Would suggest the stock model is the actual portfolio owner.

## C / Photographic essay
Opening frame → Sequence → Credits

Essay captions and narrow prose. Full-width frames. Linear vertical scroll. Less explicit professional identity.

## D / Personal CV dossier
Profile → Experience → Work → Credits

Document hierarchy and dense body text. Portrait and work thumbnails. Anchor navigation. No verified CV supplied.

## E / Lookbook spread
Cover → Three spreads → About

Magazine double-column hierarchy. Paired fashion images. Native horizontal scroll. Reuses the previous rejected gallery logic.

## F / Editorial archive
Index → Category filters → Work → About

Compact index typography. Thumbnail collection. Filter selection. Too few works and a commerce-like browsing feel.

## G / Portrait theatre
Portrait → Statement → Selected images → About

Large cinematic headline with minimal body. Full-screen portrait. Mask reveal. May hide focal content and prioritizes spectacle over portfolio.

Selected A: magazine cover, human focus, burgundy/ivory and three photographic chapters. One dominant mechanism, S04 sticky evidence exchange, adapted to actual image captions. No wheel capture or hidden essential prose. All photo credits visible. Native dialog for image viewing; no fabricated bio, credentials or contact. Validators and manual screenshot review pending.

## Revisi palet dan bahasa — 4 Desember 2026
Sesuai arahan pengguna, pertahankan struktur, foto, interaksi dan scroll. Ganti palet hangat dengan Periwinkle #E8EFFC, Ultramarine #2444C5, Ink Blue #14203D dan Acid Lime #D9F64C. Lime terbatas pada aksen di blok biru/gelap, bukan teks kecil di latar terang. Bahasa Indonesia editorial natural diterapkan menyeluruh. Pemeriksaan kontras statis: body 13.95:1; secondary 6.46:1; link 6.71:1; statement 6.71:1; statement highlight 6.36:1; footer 12.03:1; about secondary 5.56:1. Belum merupakan audit aksesibilitas browser.


## Visual polish — 2026-12-17
Tighten masthead and move the fashion image closer to the opening fold; improve visual editorial rhythm.
Retain the established palette, font families, source attribution, content and all existing interaction logic. This is a scoped composition revision, not a catalogue identity change.

### Source delivery — 2026-12-17
Owner explicitly requested direct main source commit on 2026-12-17 after being informed of incomplete predeployment QA; not a release-ready certification. Automatic deployment may follow.

- Scoped core geometry and interaction passed at 320, 390, 1440 and 844x390; mobile reverse, text resize, spacing and reduced-motion checks passed.
- Formal predeployment gate incomplete; no independent visual verification or full release sign-off.
- User explicitly instructed direct main source commit despite disclosed gaps.
- Rollback baseline: `3bd77c96f1b4e4cc72378ef440e3a879781f35c9`. Revert the polish commit rather than force-push.
