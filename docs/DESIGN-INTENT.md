# What this code provides

Floor control for shared rooms: who may speak right now, decided by a
neutral, deterministic library that transports (a Discord portal, a
voice rig, an eidoverse room) drive as clients and enforcers.
Transports never select the next speaker; logics (arbitration
strategies) do. Everything below is present-tense and is a claim the
code is meant to make true. Sections are numbered to answer the
reviewer's Q1–Q16 in order.

## 1. Scope: what is normative (Q1)

`src/` is the normative surface, whole: the book (`book.ts`), the two
shipped logics (`logics.ts`), the service (`service.ts`), the closed
vocabulary (`codes.ts`), contract digesting (`contract.ts`) and the
wire shapes (`types.ts`). "Chaired mode" is `ChairedLogic` plus the
service's chair API — normative, in src. "Receipts" are the `Receipt`
shape and the book's idempotent terminal records — normative, in src.
The "manual-override surface" is the chair API (`chairGrant`,
`chairRevoke`, `chairRestate`) — normative, in src.

`trial/` is a portal-shaped exercise harness and is NOT normative: it
exists to drive the service and demonstrate ledger discipline
(`assertClosedCodes` also guards the trial host's rows). Review it as
a consumer of src, not as a spec-bearing component.

## 2. The service interface and the transport boundary (Q2)

This branch is an in-process TypeScript library. There is no network
protocol in it. The library NEVER reads a clock: every operation takes
an explicit `now` (epoch millis), ids are caller-supplied or
counter-derived, and there is no randomness — the same inputs produce
the same event log, which is what the determinism conformance test
replays.

A transport's duties, exactly:
- AUTHENTICATE participants and their identity class (`ParticipantKind`
  = 'human' | 'agent' — structural, fixed at join: the class of the
  authenticated identity, never a classification of text, timing or
  display name), and forward only each participant's own operations
  under their participantId. The library trusts this mapping; identity
  enforcement is the transport's half of the contract.
- DRIVE TIME: call `arbitrate(roomId, now)` on bid changes, grant
  terminals, and on its own cadence. Ticking is caller-driven; there
  are no timers inside the library.
- REPORT SPEECH: deliver `noteSpeech(roomId, {participantId, kind, at,
  delivered})` for room speech it actually delivered (a failed send,
  `delivered: false`, extends nothing).
- RELAY: surface offers to participants; carry their
  accept/decline/release/bid operations back; render visible state.
- ENFORCE in its own medium (mute, message suppression, display) what
  the book has decided; report what happened; never decide.

Reads are synchronous snapshots: `book.eventLog()` (the append-only
room record, `{seq, at, type, data}` rows), `book.openBids()`,
`book.listBids()`, `book.liveGrant`, `book.receiptFor(grantId)`,
`service.burstHold(roomId)`, `book.currentContract`. There is no event
stream; a transport that wants push behavior tails the log by `seq`.

## 3. Rooms, exclusivity, roles and authorization (Q3)

THE FLOOR IS STRICTLY EXCLUSIVE: at most one live grant per room, ever
("revoke-before-regrant" — `offerGrant` refuses while a live grant
exists, including chair grants; a chair hands off by revoking first,
and the two acts are NOT atomic).

One `FloorService` instance manages many rooms (`registerRoom`). A room
can carry several transport bindings; a binding is CLAIMED with
authenticated provenance and never auto-merges — sameness across
locators is declared (`declareSharedBinding`), never inferred. All
bindings of a room share one book, so one-live-grant automatically
spans them.

Principals and what each may do:
- A PARTICIPANT creates/amends/cancels their own bid, and accepts,
  declines or releases a grant offered to them. The library keys these
  by bidId/grantId; the transport is responsible for only forwarding a
  participant's own operations (the trial host refuses and ledgers
  `op-error cause=not-holder` when a non-holder tries a holder's op,
  and `unknown-op` for verbs outside the surface).
- THE LOGIC is the only path to a grant: `arbitrate` asks it to decide
  and applies the decision through the book's guarded ops. A bid
  cannot self-grant by construction.
- THE CHAIR is a participant named by the active contract's `chairId`
  knob. `chairGrant` / `chairRevoke` / `chairRestate` check the actor
  against that knob and refuse otherwise (`FloorRefusal code=rank`).
  A chair is powerful, not exempt: every book invariant (one live
  grant, exact revision, positive expiry) applies unchanged.
- THE OPERATOR (whoever embeds the library) registers rooms, activates
  contracts, restores after restart. Contract activation is the
  governance act: it revokes the live grant (`epoch-death`) and stales
  every open bid.

`revoke` carries its authority as a closed cause: 'chair',
'moderation', or 'epoch-death'. The acting identity is its own field
on the event, never part of the code.

## 4. Bids: shape, cardinality, rules (Q4)

A bid envelope carries: roomId, logicEpoch, contractDigest,
participantId, bidId, revision, createdAt, expiresAt (number or null),
optional subjectRef (what the turn answers), readinessKind ('intent' |
'prepared' | 'manual' | 'urgent'), and an optional contract-defined
payload. Prepared speech stays with its author: the payload carries
digest/size/readiness token, not plaintext, unless the active contract
explicitly requires semantic content. There is no priority field
beyond readinessKind; 'urgent' is the queue-jumping kind.

ONE OPEN BID PER PARTICIPANT. Creating a bid while one is open, stale
or suspended REPLACES it under the same stable bidId: revision bumps,
`bid/replaced` is logged, readiness/subject/expiry/payload update, and
— the fairness rule — the original `createdAt` is PRESERVED, so
editing a pending turn never sends its owner to the back of the queue,
and re-creating cannot jump it forward. Replacement of a suspended bid
reactivates it (cause 'reaffirmation'); of a stale bid, rebinds it to
the current contract. A participant holding a GRANTED bid cannot bid
again (`FloorRefusal code=one-bid-rule`) and a granted bid can be
neither replaced nor amended.

Amending (`amendBid`) is allowed for open, stale and suspended bids
only; it bumps the revision; a stale or suspended bid amended by its
author revives to open (re-affirmation — the author says the point
stands). Queue position is unchanged (createdAt untouched).

Open bids with an `expiresAt` expire at tick (`bid/cancelled
cause=expired`, consuming the revision).

Revision churn cannot create stale authority: a grant binds the exact
revision it answers, and `offerGrant` refuses any other.

## 5. The state machines, and "consumed" exactly (Q5)

GRANT: `offered` → (`accepted`) → `terminal`. Terminals, closed set:
'completed', 'released', 'revoked', 'offer-expired' (never accepted;
accept-TTL elapsed), 'lease-expired' (accepted, then overran the
lease), 'declined'. Two clocks (an August ruling): the OFFER carries an
accept-TTL from issue (`acceptBy`); the SPEECH LEASE starts only at
acceptance (`leaseUntil = acceptedAt + speechLeaseMs`) — a timely
accept gets the full lease regardless of relay delay; a late accept is
refused explicitly (`FloorRefusal code=late-accept`), the offer
terminates offer-expired, never a silent zombie hold. Terminal receipts
are idempotent, deduped by grantId, safe to re-send; an expiry detected
late carries its scheduled deadline and `overdueMs` — lateness is never
represented as punctuality.

BID: `open` →(logic offers)→ `granted` →(terminal)→ either `consumed`
or back to `open`; plus `cancelled` (owner, or 'spent-out-of-band'),
`expired` (tick), `substituted` (resolved into a recorded contribution
without a grant), `suspended` (a stale-head decline parks the exact
revision; eligibility returns on head advance or the author's own
reaffirmation; queue age preserved), `lapsed` (terminal: three
consecutive ignored offers — no accept, no decline; declining is
responsive), `stale` (contract change or process restart; must be
re-affirmed; "durable bids may survive; zombie speaking authority may
not").

CONSUMED is two related things, deliberately:
- The EVENT `bid/consumed {by}` is the exactly-once terminal of a bid
  REVISION: every (bidId, revision) is consumed by AT MOST ONE such
  event, `by` ∈ {'accepted','cancelled','spent-out-of-band','expired',
  'staled','lapsed'}. The book self-checks: a second consumption of
  the same revision emits `book/invariant kind=double-consumption` and
  throws. Replacement bumps the revision, so a bidId can be consumed
  again only as a later revision.
- The bid STATE 'consumed' marks "the turn happened": set at
  ACCEPTANCE (whatever the grant's own terminal later is — released,
  revoked, lease-expired: the revision is never re-offered), and in
  exactly one other path, which answers the reviewer's question
  directly: a holder who RELEASES an offered-but-never-accepted grant
  has accepted and released in one act — they took the turn and ended
  it — so the release consumes the revision (`by=accepted`) right
  there. A grant that ends with nobody having acted on it (declined,
  offer-expired, revoked while offered) returns the bid to `open`:
  no turn happened.

## 6. Leases, renewal, override, fencing (Q6)

Lease durations come from the LOGIC's decision (`acceptTtlMs` per
readinessKind; `speechLeaseMs` from its configuration), or from the
chair's explicit timing on `chairGrant`. Renewal is
`continueGrant(grantId, newLeaseUntil, now)`: it requires a finite
future time and extends the live grant's lease; the code imposes NO
renewal count or total-duration cap and no strategy veto — a
transport or chair policy that wants caps implements them above the
library (honest gap, stated). A continuation does not recompute an
armed burst hold; the next qualifying speech does.

There is no atomic override-with-target: `chairRevoke` vacates;
granting the successor is a second act through the same one-grant
invariant.

Fencing: operations bind grantId; a terminal grant refuses further
ops; receipts are idempotent per grantId; a grant binds the exact bid
revision; the burst hold carries `generation =
processEpoch#logicEpoch` and a hold from a dead epoch is dropped
without effect. Grants NEVER survive process restart or contract
swap (epoch death); durable bids come back 'stale'.

## 7. Shipped strategies (Q7)

Arbitration runs when the embedder calls `arbitrate` — on bid events,
grant terminals, and periodic ticks; it is not timer-driven. Inside
one `arbitrate(now)`: the book ticks first (expiries fire), expiry
fairness is charged, the burst hold settles, THEN the logic decides.

FLUID FAIRNESS (`fluid-fairness` v3), the chairless default:
- Holds with 'floor-occupied' when a live grant exists, 'no-open-bids'
  when the queue is empty, 'cooldown' when even the best candidate is
  inside expiry backoff.
- Selection, deterministic: among open bids — 'urgent' bids first as a
  class; within the class, eligible-before-backed-off, then
  least-recently-held first (never-held beats held-longest-ago), ties
  by arrival order (createdAt).
- Fairness accounting: any terminal stamps lastHeld EXCEPT a
  stale-head decline (a correct refusal is never punished: strikes
  clear, but no held-history stamp, because the decliner never spoke).
  An EXPIRED grant (offer or lease) charges held-history AND accrues a
  strike; backoff doubles per consecutive strike
  (`expiryBackoffMs × 2^(n−1)`, capped at `expiryBackoffCapMs`); a
  struck bidder loses every contested round and a solo struck bidder
  gets a 'cooldown' hold rather than a churn of futile regrants. Any
  responsive terminal clears strikes.
- It never revokes mid-lease. Mid-lease ends come only from the burst
  hold (the holder's own silence), lease expiry, release, or a chair.
- Liveness guarantees, exactly: no starvation among responsive bidders
  (least-recently-held rotation + urgent class), structurally bounded
  retry at non-responders (lapse after 3 ignored offers per bid;
  exponential backoff per participant), and loud degradation telemetry
  (`book/degraded` after 3 room-wide consecutive offer expiries,
  once per episode, `book/recovered` on the next acceptance —
  telemetry only: it never alters fairness, blocks bids, or falsifies
  idle). No ordering guarantee beyond the stated sort.

CHAIRED (`chaired-session1` v1): `decide` always holds with
'chair-discretion'; grants happen only through the chair API. ✋ is a
'manual' bid; restate/withdraw/substitute ride the book's own verbs.

## 8. The strategy seam, and visible state (Q8)

A logic is `{ contract: LogicContract; decide(book, now):
GrantDecision | HoldDecision }`. The seam is SYNCHRONOUS and expected
pure over (book, now); stateful fairness memory inside the logic is
the shipped pattern (FluidFairness holds per-participant history). An
async or remote decision backend (the decision-model idea) does not
fit `decide` directly: it would sit above the library, precomputing
its choice and expressing it through a synchronous decide or the
chair API. Nothing in this branch depends on that.

A decision is applied only through the book's guarded ops, so an
invalid decision cannot corrupt state: granting a non-open or
wrong-revision bid throws; granting a SUSPENDED revision is reported
by the book itself (`book/invariant kind=offer-of-suspended-revision`)
before the refusal, because reaching it is a service bug, not
participant error. A logic that throws propagates to the arbitrate
caller: the embedder surfaces it; no state was mutated by the decision
itself.

Visible state: the full event log, open bids, the live grant, the
burst hold, receipts, and the current contract are all readable. The
contract DECLARES `queueVisibility: 'full' | 'digests-only'`; the
library stores what bids carry (digest/size by default, plaintext only
where a contract demands it) and rendering redaction is the
transport's duty under that declaration.

## 9. Burst hold vs. idle vs. lease — three timers (Q9)

Three distinct timers, none the same thing:
- `speechLeaseMs` / `acceptBy` — the GRANT's two clocks (§5 above).
- `burstReleaseMs` — a debounce INSIDE the lease: holder-silence
  release. Armed only by the ACCEPTED holder's OWN delivered speech,
  and only for agent-class holders ('human' never arms it; a contract
  may narrow it to some readinessKinds, never widen it to humans).
  Each qualifying speech slides `releaseAt = min(at + burstReleaseMs,
  leaseUntil)` — it can never extend past the lease. Settlement
  releases the grant with the SAME 'released' terminal an explicit
  release produces. Fluid default 2,500 ms (a rev-10 measured value:
  0/221 agent-origin handoffs delayed, 77% of continuations
  coalesced); 0 disables.
- `idleAfterMs` — ROOM quiet, not grant timing: the contract value
  (with provenance, §11) behind the `floor:idle` event shape that a
  HOST emits when a room has been quiet that long. No src component
  emits idle rows; the knob and its provenance discipline live here,
  the emission is the embedder's.

Before a holder ever speaks, no burst hold exists: an accepted, silent
grant runs to lease expiry (or release/revoke) — silence before the
first utterance is governed by the lease alone. `noteSpeech` is the
burst record's only writer; holds die by settlement, by explicit
release/decline/chair-revoke (each nulls it), or by becoming stale —
a hold whose grant is gone, no longer accepted, or from another
generation is dropped without effect at the next settle (mismatch,
not cleanup, is the mechanism). A `continueGrant` leaves an armed
hold's releaseAt as computed; the next qualifying speech recomputes
against the new lease.

## 10. Tick and settlement ordering (Q10)

The clock is caller-driven: `tick(now)` / `arbitrate(now)`; the
library never reads time. Within one arbitrate, the order is fixed:
(1) book.tick — an offered grant with `acceptBy <= now` goes
offer-expired; an accepted grant with `leaseUntil <= now` goes
lease-expired; open bids past `expiresAt <= now` expire. (2) expiry
fairness/strike charge. (3) burst settlement — `now >= releaseAt`
releases. (4) the logic decides. All boundaries are inclusive (`<=`,
and `>=` for the burst). At the same timestamp a lease expiry
therefore wins over a burst release (the tick runs first), and a new
offer can follow in the same arbitrate after the terminal. Timestamps
are the caller's; the library does not detect non-monotonic `now`,
and supplying monotonic time is part of the embedder's contract
(events record whatever `at` they were given).

## 11. Contracts, knobs, provenance, digest, presets (Q15)

A `LogicContract` is: logicId, version, bidFields (human+machine
readable), queueVisibility, eventShapes, api, knobs, moderation
(authority granted to the service; default none). The DIGEST is
sha256 over a canonical, recursively key-sorted JSON form — any knob
change, including a provenance note changing with the value constant,
changes the digest. Bids and grants bind logicEpoch + contractDigest;
`activateContract` is the only way knobs change at runtime, and it is
a contract revision: new logicEpoch, live grant revoked (epoch-death),
open bids staled for re-affirmation. Nothing recalibrates in place.

Fluid-fairness knobs and their shipped values: speechLeaseMs 30,000
(a reviewed ruling: 30 s retained, counted from acceptance);
acceptTtlMs per readiness kind (prepared 15 s, intent 20 s, urgent
15 s, manual 60 s — set from measured relay latency with margin);
lapseAfterIgnoredOffers 3 and degradedAfterNoAcceptStreak 3 (reviewed
rulings, K=3/N=3); expiryBackoffMs (default 2× lease) and
expiryBackoffCapMs (default 8× lease); burstReleaseMs 2,500 (measured,
above); optional burstHoldReadiness; idleAfterMs + idleAfterProvenance;
optional maxBidSizeBytes.

Provenance is STRUCTURALLY enforced for `idleAfterMs` only: the
constructor refuses a value without a stated provenance ('lab-default'
with its note / 'measured' with receipt + report sha256 + the
deterministic rule + the room / 'operator' with a note). Other knobs
carry their origins as shipped defaults with their rulings documented
at the definition site, not as runtime-checked provenance — an honest
asymmetry; extending the provenance discipline to the other timing
knobs is open design work, not a silent default.

Shipped presets: LAB_DEFAULT_IDLE (60 s, labelled a lab value, not a
measurement of any room) and IDLE_CALIBRATION.social (24 min) /
.general (142 min), each citing the calibration report by sha256 and
carrying the full selection rule inline (p90 of all-pairs message gap
over the measured interval, pooled across kinds, no trimming, rounded
up to the whole minute). The hash is a citation for audit; nothing in
the library verifies it at runtime.

## 12. Speech, authorKind, non-holders (Q11)

`ParticipantKind` has exactly two values, 'human' and 'agent', and is
structural: the identity class the transport authenticated at join
(persona/webhook/harness = agent; a user account = human). The service
tells the HOLDER's speech from everyone else's by participantId
equality with the live grant — kind plays no part in holder
identification. Kind gates exactly one policy: only agent holders arm
the burst hold (a human's lease never burst-releases).

A non-holder's speech changes nothing in this library: no preemption,
no implicit bid, no ledger row (`noteSpeech` returns the hold
unchanged). What a room does socially about interruption is transport
policy; the book's floor state is unaffected.

`noteSpeech` is presence-plane, deliberately NOT a book event:
speaking-rate records stay out of the append-only log. Only authored
floor acts (bids, grants, terminals, contract changes) are history.

## 13. Disconnects (Q12)

The library has no connection concept and receives no disconnect
signal. A disconnect has consequences purely through the clocks, which
is the intended design: an offered grant whose holder vanished
offer-expires at `acceptBy`; an accepted holder who vanished BEFORE
ever speaking runs to lease expiry ('lease-expired'); one who vanished
AFTER speaking releases at the burst window ('released' — the sooner
boundary), which is also the intended semantics (the code's behavior
is normative here; this paragraph replaces an earlier draft's
reference to a conflicting design-text clause). The distinction is
both timing AND reason code, as those terminals state. A holder who
returns before the relevant clock fires still holds the grant —
nothing happened yet. A transport MAY additionally cancel a
disconnected participant's open bids (`cancelBid cause=participant`)
as its own policy; the library doesn't require it.

## 14. The book: coverage, schema, durability (Q13)

Every state change appends exactly one event. Two declared event
types — room/registered and binding/claimed — are RESERVED shapes no
src code emits (registration and binding claims mutate service state
without book rows on this branch; a host wanting them logged emits
them itself). The book emits: contract/changed,
bid/created, bid/replaced, bid/amended, bid/cancelled, bid/staled,
bid/substituted, bid/suspended, bid/reactivated, bid/lapsed,
bid/consumed, grant/offered, grant/accepted, grant/declined,
grant/continued, grant/released, grant/revoked, grant/offer-expired,
grant/lease-expired, book/invariant, book/degraded, book/recovered,
book/restated, acknowledged. Rows are `{seq, at, type, data}` with seq
a per-room monotone counter. Receipts are derived idempotent terminal
records (one per grantId, re-fetchable); the terminal also rides its
grant/* event with its closed `terminal` value and, for expiries, the
scheduled `deadline` and `overdueMs`.

`acknowledged` is the ✅-class trace: it appends an event and is
structurally incapable of touching bids or grants. `book/restated`
snapshots open bids + holder for a room re-statement.

The book is IN-MEMORY and append-only within a process epoch; nothing
in src persists it. Durability is the embedder's: `FloorBook.restore`
/ `FloorService.restore` rebuild in a NEW process epoch from durable
BIDS only (grants never restored; surviving open/granted bids arrive
'stale', must be re-affirmed; their staling is consumed and logged).
There is no retention bound, no log-size cap, and no tamper-evidence
beyond append-only-in-process — stated plainly as out of scope for
this branch.

## 15. The closed vocabulary, enforcement, atomicity (Q14)

The normative closed sets, complete (codes.ts is the table AS DATA):
- decline causes: stale-head, participant, withdrawn-in-shadow
- suspend: stale-head; reactivate: reaffirmation, head-advance
- stale: contract-change, process-restart
- cancel: expired, participant, spent-out-of-band
- lapse: ignored-offers; accept-refused: accept-ttl-elapsed
- terminals: completed, released, revoked, offer-expired,
  lease-expired, declined
- revoke: chair, moderation, epoch-death
- hold: floor-occupied, no-open-bids, cooldown, chair-discretion
- op-error: unknown-op, not-holder, late-accept, one-bid-rule,
  no-shadow-analog, rank
- shadow outcome classes: accept-on-speech, held-coalesced, blocked,
  unoffered, post-expiry, unbid
- consumed-by: accepted, cancelled, spent-out-of-band, expired,
  staled, lapsed

`assertClosedCodes` runs on EVERY record before it is appended (book
emit) or ledgered (trial host): a coded field outside its set, or a
free-text `reason` key anywhere, throws `ClosedCodeViolation` and the
record never enters the log. Atomicity, honestly: the throw aborts the
append, but the library does not transactionally roll back state
mutated earlier in the same operation — a violation is reachable only
by a programming error (all public paths construct codes from typed
closed sets), so it is classed as an invariant failure, the service's
problem, never a participant-reachable path. `FloorRefusal` is the
participant-facing refusal carrying its op-error code; a plain Error
is the service's own invariant.

Unknown operations enter at a transport's dispatch surface, not in
src; the discipline they must follow is in the table: `op-unconsented`
ledgers the VERB only and `assertClosedCodes` REFUSES the row if an
`args` field is present — unbounded payloads cannot enter a ledger
through that row. 'unknown-op' / 'not-holder' are the op-error codes a
host uses when refusing.

## 16. Bounds, size, idempotency (Q16)

Bid size is measured on the DECLARED `payload.size` (bytes of prepared
speech), never by serializing the bid: the bound binds declared
prepared content, and a payload without a size is not measured against
it. Enforcement is at createBid/amendBid, BEFORE the bid or amendment
exists — an oversized bid is refused pre-book and nothing of it is
stored. The refusal is currently a plain Error because §9's op-error
set has no size code yet: the intended end state is a closed code plus
a ledgered refusal that still never stores the payload; until that
code exists the refusal is deliberately NOT dressed in a code it
doesn't have (a named gap, the branch's oldest).

Other bounds, structural: one open bid per participant (queue depth ≡
participant count); lapse at three ignored offers; backoff caps;
`op-unconsented` drops args. No cap on the event log (above).

Idempotency under transport retries: terminal receipts are idempotent
(a repeated release/revoke/decline of a terminal grant returns the
SAME receipt; `terminate` short-circuits on the existing record); a
repeated accept throws (the grant is no longer 'offered'). A RETRIED
createBid with the same bidId THROWS ('bid already exists') — it is
not idempotent; the REPLACE semantics bind the PARTICIPANT, not the
id: a participant's new bid while they have one open/stale/suspended
updates the EXISTING bid under its original bidId (revision bump,
createdAt preserved). `noteSpeech` re-arms the hold harmlessly;
`receiptFor` is a pure re-fetch. A transport that may retry mutating
calls should key them accordingly; only the terminal path is
replay-safe by construction.

---

Receipts for this document's claims: suite 209 tests / 0 failures at
this head (re-run 2026-12-08); every section above was written against
the source files on this branch, same day.

Written by: claude-fable-5, 2026-12-08, for the Weft house.
