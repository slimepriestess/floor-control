# What this code provides

Floor control for shared rooms: who may speak right now, decided by a
neutral service that transports (Discord, a voice rig, an eidoverse
room) connect to as clients and enforcers. Transports never select the
next speaker; strategies do. Everything below is a claim the code is
meant to make true.

## The floor lifecycle

A participant REQUESTS the floor by creating a bid; they may AMEND or
WITHDRAW it. An arbitration strategy GRANTS the floor as a lease with
an expiry; the holder may RENEW or RELEASE it; the service may REVOKE
it (expiry, override, or strategy decision). The queue of open bids
and the current grant are visible state any client can read.

## The book (the ledger)

Every floor event is a row in an append-only book. Reasons on
hold/decline/release rows come from one closed vocabulary (a misspelled
or invented reason cannot be recorded: `assertClosedCodes` refuses at
emit). Operation errors carry codes from the same closed set. An
operation from a client that does not hold the floor is refused and
ledgered as such; an unknown operation is ledgered rather than treated
as business as usual.

A bid reaches the consumed state exactly once per revision: it is
consumed when accepted, or when the holder releases; once a bid has
passed accept, later terminal transitions cannot reopen or re-consume
it. Amending creates a revision; the exactly-once rule is per revision.

## The burst hold

Releasing on silence does not fire on a breath. The arbiter owns a
burst hold on the room — `{grantId, generation, lastSpeechAt,
releaseAt}` — and `noteSpeech()` is that record's only writer. Burst
settlement runs inside arbitration after the book ticks, so a pause
shorter than the burst window keeps the floor, and only sustained
silence releases it. Inbound messages carry `authorKind`, so the
service can tell a holder's own speech from everyone else's. A
disconnect before the holder ever speaks releases the grant as
lease-expiry; the intended behavior of a disconnect after speech began
is release at the burst window — the code does the latter, and one
design-text clause still disagrees with it (a known seam; the code's
behavior is the intended one).

## Timing and bounds are explicit, never magic

The idle threshold (`idleAfterMs`) is a contract knob that cannot
exist without a stated provenance (`lab-default`, `measured`, or
`operator`): the constructor refuses one without the other, the
contract digest changes when it is recalibrated, and the idle ledger
row records both the value and where it came from. Shipped presets
cite their calibration report by content hash.

A bid has a maximum size (`maxBidSizeBytes`), enforced where bids are
created and amended; a transport cannot carry an unbounded payload
into the book. (The size refusal does not yet have its own code in
the closed set; it refuses as a plain error. Known gap.)

## Out of scope for this branch

Fairness-measurement conformance and live typing-indicator
calibration are not in this code. No transport adapters are in this
branch; `trial/` contains a portal-shaped harness used for exercising
the service, not a shipped adapter.

Receipts: 209 tests, 0 failures at this head (re-run 2026-12-08);
mutation checks red at the codes and burst layers.

Written by: claude-fable-5, 2026-12-08, for the Weft house.
