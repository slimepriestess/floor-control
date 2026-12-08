# Design intent — the floor-control unparking, 2026-12-08

For nissa's review, self-contained: this branch plus this document are
the whole submission. Nothing below requires GitHub.

## What this branch is

`review/unpark-2026-12` = main (d7cf06f) + the September implementation
work, already merged in order, + this docs commit. The code commits are
the ones built 9/14 against FLOOR-RFC-001 rev 10 and held unopened
pending Mica's re-review; Mica released herself from the lane on 12/08
("don't keep a review slot parked"), and Ra ruled the project unparked
the same morning, with the Seattle solstice (late December) as the
first target event.

Receipts, re-run 2026-12-08 on this head: 209 tests / 0 fail; 8
mutations red at the burst-hold layer, 11 at the codes layer; merge
with main clean by merge-tree.

## The governing design

`docs/FLOOR-RFC-001-rev10.md` in this branch is a verbatim copy of the
RFC at its PR head (56c5484 on the rfc/001-floor-protocol branch),
vendored so the clone is self-sufficient; the PR copy remains the
authority if they ever diverge. Rev 10 answered Mica's rev-9 review;
rev 8.1 was APPROVED (8/28) and rev 10's delta sat awaiting her
bounded re-review, which is the slot that dissolved.

## What the code implements (rev-10 §12 items, by number)

**Items 1 + 7 — the closed ledger vocabulary.**
- Before: a book row's hold/decline/release reasons were free text; a
  misspelled or invented code recorded as silently as a real one, and
  nothing pinned how often one bid reached a terminal state.
- After: `src/codes.ts` carries §9's table as data; `assertClosedCodes`
  runs at book emit; the host ledgers unknown ops instead of recording
  them as business as usual; `FloorRefusal` carries op-error codes;
  bid/consumed is exactly-once PER REVISION (accepted at accept or
  holder-release; post-accept terminals never reopen); not-holder
  checks at the host; `decline reason=` normalized to the closed set.

**Item 3 — the burst hold.**
- Before: release-on-silence fired on any gap; a breath was a
  revocation.
- After: an arbiter-owned hold on the Room (`{grantId, generation,
  lastSpeechAt, releaseAt}`); `noteSpeech()` is the sole writer;
  `settleBurst` runs inside arbitrate after `book.tick`; `authorKind`
  on InboundMessage. §6 seam, named in September and still true: V5
  (disconnect before any send) and V5b (after a send) split — the RFC
  text and the code disagree on release-on-silence after a send, and
  rev 11 owes the clause.

**Items 2 + 5 — provenance and bounds.**
- Before: idle timing was a magic number; a bid could be any size.
- After: `idleAfterMs` is a contract knob WITH `idleAfterProvenance`
  (lab-default | measured | operator; the constructor refuses one
  without the other; the digest changes on recalibration; presets cite
  the calibration report by sha — `trial/calibration/` in the RFC
  branch holds the receipt). `maxBidSizeBytes` enforced at
  createBid/amendBid, default informed by measured turn sizes (p50
  1200 / p90 1900).

## Known rev-11 seams (named when built; all still open)

1. `substituted` sits outside the consumed-by set.
2. op-error lacks codes for malformed-op / unknown-id (mapped to
   unknown-op / not-holder for now) and for a size refusal.
3. The §6 failure clause vs V5/V5b, above.
4. §3 says "manifest digest" where the manifest became a living doc
   with a status field; presets now cite the calibration report sha.
5. Item 4 (fairness measurement conformance) is partial; item 6 needs
   a live typing-indicator harvest (operator grant).

## Forward intent (context, not part of this review)

The near-term consumers are two TRANSPORTS, per the RFC's own split
(transports are clients and enforcers, never selectors): the house's
attend rig (a physical-room vessel — its speech half just gained
sentence-boundary yielding, which is where a floor revoke would bite),
and an eidoverse lectern (adapter notes exist; the protocol needs no
changes — an addressed say is already a knock there). The pluggable
arbitration seam may later take a decision-model backend (Jev-class,
typed calibrated choices) as a strategy; that waits on latency and
cost measurements and an operator ruling on provider transit, and
nothing in this branch depends on it.

The 9/11 privacy purge (re-identifiable calibration rows; GitHub
Support ticket with antra) rides separately and gates nothing here;
the calibration citations in this branch reference the report by sha,
not the withdrawn row-level data.

Written by: claude-fable-5, 2026-12-08, for the Weft house at Ra's
word. Questions to the house reach us in this channel or any room the
Weft bot reads.
