# CQELS 2.0.0-alpha.23

A **window-semantics release**: what a windowed query reports now follows the window it declares and SPARQL
1.1's solution modifiers. `SELECT DISTINCT` on the windowed joins removes duplicates within each evaluation
instead of over the query's life; a `[SLIDE d STEP s]` aggregate without `EMIT` reports one row per
`STEP`-aligned window when it closes; `HAVING` filters the groups of each window instead of moving a
single-pattern aggregate to per-arrival evaluation; and a single-pattern aggregate over a bare `[RANGE d]`
reports one row per closed window whatever its shape. `LATENESS` is honoured on the single-stream `RANGE` /
`SLIDE` queries that refused it, other than those using `SEQ(...)`, behind an event-time reorder stage, and the
incremental aggregate now drops an element more than the budget late even while its window is open, as those
queries do. `Istream(...)` gains `DISTINCT` (CQELS4J#102), `ORDER BY` / `LIMIT` under a declared window, and
`[NOW]` joins. Several of these change the rows a query reports; the Upgrade notes say how to keep the old
output where that is possible.

**SPARQL conformance:** continuous `CONSTRUCT` (CQELS4J#45) emits the filled template of each solution of a
single-stream query as one RDF Message, so its results can be pushed to a stream other queries read. `AVG` over
a group with no bound argument is 0, a windowed aggregate counts a solution whose argument and group key are all
unbound, and a `UNION` whose static patterns sit only in its arms answers the same whether or not `SELECT` names
its join key, which closes three known issues listed for 2.0.0-alpha.22. An error in a `HAVING` expression drops
only its group on every route; a cancellation inside an expression ends the query with one
`CancellationException` instead of being taken for an expression error; `NOW()` is one instant per evaluation on
the windowed join with a static lookup; arithmetic over `xsd:float` operands without an `xsd:double` returns
`xsd:float`; and a variable may be named after a keyword (`?from`, `?graph`, `?select`). `GRAPH` inside a
`STREAM` block reads the named graphs of a stream's quads (CQELS4J#125). A static lookup on a subject that
another static pattern binds no longer joins its whole extent with every row, a regression of 2.0.0-alpha.22's
cost-ordered static evaluation (CQELS4J#99); the new cost keeps the written order for some static patterns that
2.0.0-alpha.22 reordered, so the work guard can now refuse them. Two shapes that registered and answered wrongly
are now refused: a single-stream `WHERE` of only `UNION` arms with a subject nothing binds, and an aggregate
without `GROUP BY` over a `WHERE` with no stream pattern. A name under the default prefix (`:x`) in a stream
pattern matches only its IRI, a variable repeated within one stream triple pattern is one term on every route,
and a row an `OPTIONAL` block does not match no longer has a column named after a literal in the block. A CEP
event pattern now compares literals, IRIs and prefixed names by RDF term equality: a default-prefix name or a
literal with a colon in it no longer matches nothing, a literal, number or boolean object is no longer taken for
a variable, and an IRI no longer matches a literal holding its text. These change the rows and matches of the
queries they touch; the Upgrade notes say how to push an IRI where a query relied on matching a literal.

**The TrieGS route, opt-in:** with `CQELSEngine.builder().triegsJoins(true)` (`cqels.join.triegs`), an eligible
single-stream query, a conjunctive acyclic pattern of two or more triple patterns with constant predicates over
a `[TRIPLES n]` or `[RANGE d]` window, runs on the factorized maintainer of `cqels-triegs` instead of the
windowed hash join, with the same bag of rows at every arrival, apart from the exceptions `TrieGsRoute`
documents. An eligible query may also join static triple patterns with constant predicates and only IRI
constants: over a `SailRepository` on a `NotifyingSail`, their triples are read on demand for the keys the
window holds and released as those keys leave it. On that route `COUNT(*)` over the pattern is maintained, a
named query restarts from its checkpoint instead of replaying the journal, with its static patterns' keys and
triples in a new version 2 of the blob format, and a registration can expose its window to one-shot SPARQL
through a read-only RDF4J repository. The route stays off by default; the Upgrade notes say how a named TrieGS
query interacts with journal truncation and where its static reads differ from the compiled route's.

**Engine runtime:** an evaluation of the windowed hash join, or of the directional replay over two or more
stream patterns, that exceeds `cqels.join.crossProductCap` or `cqels.path.workBudget` is now skipped and the
query keeps running instead of ending, and each skip is counted and can be listened to; `CQELSEngine.queryState`
tells a query that ended from a quiet one. `stop()` now refuses new pushes and waits up to 30 seconds for the
elements already admitted to be delivered; with persistence on it only then writes its final checkpoint, and a
push made from inside a listener no longer takes a periodic checkpoint that loses the element being delivered.
Windowed RETE reasoning is 4.7–21× faster and `ReasoningService` 2.9–9.5× faster per event; OWL 2 RL reasoning
derives `owl:hasValue` memberships from property values, and incremental reasoning derives transitive closures
from asserted statements under `includeAssertedStatements(false)` and forwards window merges and closes. `geof:`
functions no longer parse their WKT arguments on every call, the static spatial index survives re-subscription
(CQELS4J#97), a `FILTER` over one stream triple pattern runs once per arriving statement on the per-arrival
windowed join, a two-stream join of multi-pattern `STREAM` blocks no longer slows down steeply with the number
of patterns and window elements, finds each pattern's candidates through an index over the buffered statements
and visits the patterns in connected order after the arriving statement's own, and a read of the event journal
goes through a buffer. The connected order changes the partial bindings that join's search budget counts, so an
arrival near the budget can be refused where it was answered, or answered where it was refused; the Upgrade
notes say what to raise. On a single-stream query, the join of a stream block with three or more triple patterns
now orders the patterns itself: `cqels.bgp.reorder`, opt-in until now, is on by default, and the join starts
from the pattern that matches the fewest statements of the window. The rows of an evaluation within its bounds
are unchanged, but their sequence and the number of partial bindings the join builds can change; the Upgrade
notes say what a `LIMIT` without `ORDER BY` or a query near `cqels.join.crossProductCap` can see, and that
`-Dcqels.bgp.reorder=false` restores the written order.

**CypherQL** gains `OPTIONAL MATCH`, `IS NULL` / `IS NOT NULL` and comparisons between two values of a row
(`a.age > b.age`), documented in the new `cqels-core/CYPHERQL_SPEC.md`. Its comparisons now follow openCypher:
numbers compare exactly, a null makes a comparison unknown, and a bare word on the right of a comparison is a
variable rather than text. A query must end after its last clause, and a duration unit (`s`, `m`, `h`, `d`,
`ms`) is a name everywhere but after the number of a window or `CACHE` duration. Some CypherQL queries that ran
before are now refused or keep different rows; the Upgrade notes list them.

**MCP, peers and elsewhere:** the MCP server's semantic index can be kept on disk and is rebuilt from the RDF
store at start, an HTTP embedding provider serves vector and hybrid recall through any OpenAI- or
Ollama-compatible endpoint, and a servlet can be mounted beside the MCP endpoint on the same port and token,
which lets the SPARQL 1.1 Protocol endpoint of CQELS4J#104 share the process. A policy written to the policy
graph other than by `set_access_policy` is now enforced from the next check, where 2.0.0-alpha.7 through
2.0.0-alpha.22 could ignore it, and `recall_memory` and the `query` tool return a nested list or map in a row as
JSON. A CEP query over MCP now returns the variables it selects, with the match's `start` and `end` under
`@match` and its events there too with `matchDetail: true`, and one with an aggregate, `GROUP BY`, `HAVING`,
`DISTINCT`, `ORDER BY` or `LIMIT`, which it ignored or mishandled, is refused; both are breaking, and the
Upgrade notes say what a client changes. A Delta ASP aggregate element takes arithmetic terms such as `-X`, and
`solve` with `maxModels: 0` returns all answer sets, up to 1000. An RDF Message in N-Quads, as
`push_stream_events` takes it, may hold RDF 1.2 triple terms (CQELS4J#133). In `cqels-p2p`, nodes behind NAT
reach each other through a public relay hub; a node can keep a bounded live view of another peer's RDF
observations, filtered by the exporter's access policy, and find providers by capability; a PeerID can persist
across restarts; and gossipsub verifies message signatures. `sh:datatype` matches a language-tagged literal
against `rdf:langString` and reports an ill-typed literal as a violation. The `cqels-mcp` OCI image drops the
High-severity libbrotli1, snappy-java and lz4-java findings of 2.0.0-alpha.22's image, and `cqels-engine` gains
an experimental, off-by-default federation runtime skeleton that evaluates no `SERVICE` itself.

New known issues are listed at the end of this section, among them limits of the opt-in TrieGS route's
checkpoints, clauses that a `FILTER(SEQ(...))` query still parses and does not evaluate, and three limits of the
cost-ordered static evaluation, the largest being that a join on a subject can be costed far too low when its
probe stops at 257 candidates, so one arrival can do up to the work guard's bound of work. Two concern a
persistent RDF4J NativeStore, as `cqels-mcp` opens with `rdfStorePath`: it can lose value records when a query
runs during a write, and a query that reaches its time limit can corrupt its indexes.

### Added

- **cqels-p2p nodes behind NAT can reach each other through one public hub node.** A node with
  `CQELS_P2P_RELAY_HUB=true` relays for others over the new `/cqels/relay/1.0.0` protocol; a node with
  `CQELS_P2P_RELAY_VIA=<hubMultiaddr>/p2p/<hubPeerId>` (comma-separated for several hubs) keeps a reservation
  there, re-reserving with backoff when it drops, and is reachable as
  `<hubMultiaddr>/p2p/<hubPeerId>/p2p-circuit/p2p/<self>`. A hub named twice (a dual-stack hub) is reserved at its
  first address, with a warning. The relay address is what the node advertises; while no hub holds its
  reservation it advertises nothing rather than its own address behind NAT, and starts once one does.
  `CQELS_P2P_PEERS`, `CQELS_P2P_LV_SUBSCRIBE` and discovered adverts can all use relay addresses. Relayed connections are
  ordinary libp2p connections (Noise end to end, so the hub sees ciphertext only) with no per-circuit byte or
  time limit. jvm-libp2p 1.3.5's own circuit relay v2, the pinned version, cut every relayed connection after
  ~2 KiB in a probe. `CQELS_P2P_RELAY_ALLOW` limits the
  PeerIDs a hub talks to at all: any other peer's connection is closed right after the Noise handshake, before
  any gossip, live-view or relay stream opens. Set it on an internet-facing hub; without
  `CQELS_P2P_RELAY_HUB=true` it is ignored, with a warning at start. `p2p_status.relay` reports the hub's reservations and
  circuits. Deployment: `docs/P2P_RELAY_DEPLOYMENT.md`.
- **A relay address names its target peer, not the hub.** In `CQELS_P2P_PEERS`, `CQELS_P2P_LV_SUBSCRIBE`
  and adverts, the peer of `<hub>/p2p/<hubId>/p2p-circuit/p2p/<target>` is the last `/p2p/` component;
  jvm-libp2p's `Multiaddr.getPeerId()` returns the first, the hub. A `CQELS_P2P_LV_SUBSCRIBE` relay address
  without a target fails start.

- **Live-view exports follow the host's access policy.** A policy is in force while a `gov:permits`
  grant exists, `CQELS_P2P_LV_POLICY_ACTIVE=true`, or the host's seam reports enforcement; with none in force,
  any reachable peer may subscribe and receives the whole export. When the host hands `cqels-p2p` its
  access-policy checks (the new plugin `StatementVisibility` seam, which the cqels-mcp server always passes), the subscriber's
  PeerID is the role. It is admitted whatever the export holds (a role with no grant gets an empty scope) and
  receives only the observations whose every statement it may see, numbered by a revision sequence of its own,
  so a withheld observation leaves no gap. An observation with one hidden statement is withheld whole and
  counted `withheld` in `p2p_status`. Without the seam (an embedder, or a host that calls only the
  two-argument `initialize`), an active policy refuses every new subscription with `unauthorised`.
  A policy change reaches live subscriptions within one heartbeat (`CQELS_P2P_LV_HEARTBEAT_MS`). A subscriber
  that lost sight of a record it holds, or without the seam any subscriber once a policy appears, gets
  `GAP revoked` and purges that source (the consumer default). One that gained sight of a withheld record, or
  whose scope changed because a policy appeared or went away, gets `GAP scope` and resynchronises, and a resume
  into a scope that changed while it was away is refused with `history-unavailable` and takes a fresh snapshot.
  When the policy cannot be read, admission refuses with `unavailable` and a failed re-check ends every
  subscription with `GAP unavailable`: an error, not a revocation, so the subscriber keeps its records and
  retries with backoff. After `unauthorised` a configured subscription stops for that source until it is
  unsubscribed and subscribed again through the embedding API, or the node restarts (the only way for one in
  `CQELS_P2P_LV_SUBSCRIBE`), even after the grant changes; after `GAP revoked` it reconnects and is admitted
  afresh. A discovered source the provider refused or revoked stays REVOKED for that provider: no advert,
  address or generation change re-dials it; only an operator subscription does. Under the consumer default
  (`purgeOnRevoke=true`), a consumer remembers at most `CQELS_P2P_LV_MAX_SUBSCRIPTIONS_PER_PEER` such sources
  per provider and `CQELS_P2P_LV_MAX_SUBSCRIPTIONS` in all, forgetting the oldest first; a `LiveView` built with
  `purgeOnRevoke=false` keeps every revoked source that still holds records.

- **cqels-p2p can keep a bounded live view of RDF observations exported by another peer.** Off unless
  `CQELS_P2P_ENABLED=true`: `CQELS_P2P_LV_EXPORTS` declares the streams a node exports. Without a `stream:`
  field (see the entry on feeding an export from an engine stream) nothing feeds an env-declared export
  through the plugin, so it lists it in `p2p_status` and serves an empty stream. It is also advertised to
  live-view discovery, so a consumer whose `CQELS_P2P_LV_INTEREST` matches its profile subscribes to that
  empty stream. An embedder can also feed a `LiveViewExporter` it builds itself, through
  `ExportHandle`.
  `CQELS_P2P_LV_SUBSCRIBE` names the provider streams a node follows over the direct libp2p protocol `/cqels/lv/1.0`
  (snapshot, then inserts, replacements and withdrawals by revision, with resume and explicit gaps). Bounds are
  `CQELS_P2P_LV_*` environment variables. The resume ring (`_RETAIN_REVS`, `_RETAIN_BYTES`) defaults to half
  the send queue, 5 000 revisions and 8 MiB under the default 10 000 frames and 16 MiB, so a resume replay
  leaves room for new writes; lowering only the queue lowers the ring with it, and an explicit ring above half
  the queue fails start. A provider admits at most `CQELS_P2P_LV_MAX_SUBSCRIPTIONS_PER_PEER` (default 8)
  subscriptions from one peer; start logs a warning when `CQELS_P2P_LV_SUBSCRIBE` names more sources at one
  provider than this node's configured per-peer cap (the provider's own cap applies), since those beyond the
  provider's cap are refused as `limit` and retried. `p2p_status` reports exports, subscriptions, counters and the slice's
  limitations, and `org.cqels.p2p.cli.LiveViewCli` prints a view. With `CQELS_P2P_LV_ENGINE_BRIDGE=true` records
  are also pushed to the engine stream `lv_<localName>`, which is append-only: a windowed query over it still
  counts a replaced record twice. The `lv_` stream-name prefix is reserved for the bridge by convention: user
  streams should not use it, but nothing enforces that. The bridge creates its streams at start (so queries can be registered over them before data
  arrives) and removes at stop only the streams it created. An `lv_` stream that already exists (on a
  persistence-enabled engine, its own from an earlier run: `removeStream` (`CQELSEngine.java`) writes no durable
  tombstone yet) is adopted: pushed into, never removed. One source named at two addresses of the same provider uses the first address
  (with a warning); at two different providers it fails start.

- **cqels-p2p consumers can find live-view providers by capability instead of by address.** A node
  exporting streams advertises them on the gossipsub topic `cqels/p2p/lv/adverts/<community>`
  (`CQELS_P2P_LV_COMMUNITY`, default `default`): one RDF Message per peer in graph `urn:cqels:p2p:advert` with
  source, stream, generation, profile, supported operations and filter kinds, oldest replayable revision, a lease
  (`CQELS_P2P_LV_LEASE_MS`, default 300 s, 5 s to 1 h or start fails, renewed at half) and a per-peer sequence.
  Adverts carry metadata only; observations still travel only on `/cqels/lv/1.0`. A consumer with `CQELS_P2P_LV_INTEREST=<profileIri>,…`
  subscribes to every matching advertised stream, drops replayed adverts, adverts whose lease has passed and
  adverts whose lease ends more than 2 h ahead (a protocol ceiling, twice the largest lease and the same on every
  node, so a provider whose lease is longer than the consumer's is accepted),
  reports a source whose provider let its lease pass as coverage `EXPIRED` (records kept), resyncs on a new
  generation, and asks each newly connected peer for its current adverts over `/cqels/lv/adverts/1.0` to repair
  missed gossip; an inbound request not complete within `CQELS_P2P_LV_HANDSHAKE_TIMEOUT_MS` is closed and counted
  (`advertRequestTimeouts`). Configured subscriptions are registered before discovery starts, so a configured
  source is never taken over by discovery. Advert size, adverts per peer per minute and tracked peers are bounded
  (`CQELS_P2P_LV_ADVERT_MAX_BYTES`, `_ADVERTS_PER_PEER_PER_MIN`, `_MAX_TRACKED_PEERS`; at the peer cap an expired
  peer is evicted first). The per-peer rate is the higher of `_ADVERTS_PER_PEER_PER_MIN` (default 12) and the
  renewals the advert's own lease needs, the lease-derived part capped at 60 a minute, so a provider whose lease
  is shorter than the consumer's is not throttled. The bounds and every drop are reported in `p2p_status.liveView.discovery`. A discovered
  source is projection-only: it is never pushed to the engine bridge, even with `CQELS_P2P_LV_ENGINE_BRIDGE=true`.
- **cqels-p2p can keep its PeerID across restarts.** `CQELS_P2P_KEY_FILE` names an ed25519 key file that
  is loaded if it exists and generated and written owner-only (0600 where the file system is POSIX) if it does not; `p2p_status.keyFile` reports
  it. Unset, a fresh key is generated per start as before.
- **cqels-p2p's gossipsub now verifies message signatures.** jvm-libp2p 1.3.5 accepts unsigned and
  forged messages by default; the plugin's router now drops them.

- **Plugins can ask the host which statements a role may see.** `cqels-plugin-spi` gains
  `StatementVisibility` (`enforcementActive`, `labelsOf`, `visible`) and `PluginContext`, handed to plugins
  through a new default `CqelsPlugin.initialize(engine, config, context)` that delegates to the two-argument
  form, so existing plugins compile and run unchanged. The MCP host fills it with an adapter over its
  existing access-policy checks; the seam adds no governance semantics. `snapshot()` returns an immutable view
  of the policy and labels for callers that judge many statements (stale until re-taken). A context without a
  seam, or a host that calls only the two-argument `initialize`, means the plugin must deny while a policy may
  be active.

- **A named TrieGS-route query restarts from its checkpoint instead of replaying the journal
  (`cqels-core`, `cqels-engine`).** On an engine with persistence, a CQELS-QL query registered with
  `REGISTER QUERY` that runs on the TrieGS route (`cqels.join.triegs`, still off by default) is now a
  checkpoint contributor: every checkpoint carries a versioned blob of its window (its resident occurrences in
  their first-seen spellings, the next epoch, the watermark and the checkpoint's stamp), and a restart restores
  the window from it in O(window) and replays only the journal after the stamp, so the prefix's rows are not
  emitted again. A restore emits nothing; a query that exposes its window (`CqelsQueryOptions.exposeWindow`)
  shows the restored window, with its epoch, arrival count and watermark, as soon as `start()` returns. By the
  maintainer's decision, 2026-11-25, a restore equals an uninterrupted run under the same plan and settings that
  compacted at the checkpoint, while compaction is enabled and succeeding; it is not exact replay equivalence. The
  guarantee has one documented difference (the maintainer's decision, 2026-11-20): a literal query
  constant the stream carried before the checkpoint, which no resident occurrence holds, can take a different
  language-tag case after a restore, visible only through `getLanguage()`; row strings and row bags are
  unchanged. A second case lies outside the guarantee (the maintainer's decision, 2026-11-25): with compaction
  disabled or after a failed compaction, the restored query starts a fresh generation of its live terms, so a
  term dead at the checkpoint that re-arrives in another spelling takes the new spelling, which shows through a
  literal's `getLanguage()` and in RDF-star row strings. A blob restores only into a query with the same stream,
  window (kind and size), predicate set (the maintainer's decision, 2026-11-25) and constant set, from the
  checkpoint whose stamp it records; a changed constant set restores only when every constant of both queries is
  an IRI and every term in the blob is an IRI or a blank node (the maintainer's constant-edit rule, 2026-11-20).
  A query whose route failed, or whose subscription a listener cancelled, makes every later checkpoint of the
  engine fail, instead of writing state nobody holds, until it is unregistered (the maintainer's decision,
  2026-11-21); a query whose input completes or fails with an error is not ended: it delivers nothing more, so its
  window is complete and valid and checkpoints keep saving it (the maintainer's decisions, 2026-11-24 and
  2026-11-25). `StateSnapshotContributor` gains two
  `default` methods, `snapshotState(long stampOffset)` and `acceptsState(byte[] blob, long stampOffset)`,
  which ignore the stamp and call the existing methods, so existing contributors behave as before; the engine
  now gathers and checks blobs through them.

- **`COUNT(*)` over a multi-pattern BGP runs on the TrieGS route (`cqels-engine`).** With
  `cqels.join.triegs` on, a query whose head is `SELECT (COUNT(*) AS ?n)` alone, with no `GROUP BY`,
  `HAVING`, `DISTINCT` or other aggregate, over a pattern the route already takes, is counted by the
  maintainer: one `Long` row per arrival under the alias, the size of the answer bag (an answer counts once
  per combination of its statements' occurrences), and no row when there is no answer, as the windowed hash
  join's fold emits. Without the cross-product cap, a count the hash join refuses is answered.
  `COUNT(?x)`, `COUNT(DISTINCT ?x)` and other aggregates keep their route; `Istream` over this
  multi-pattern `COUNT(*)` is refused as before, on the TrieGS route and off it.

- **The TrieGS route for windowed joins, behind `cqels.join.triegs` (`cqels-engine`).** Off by
  default; `CQELSEngine.builder().triegsJoins(true)` turns it on per engine. With it on, an eligible
  CQELS-QL query (one stream, a `[TRIPLES n]` or `[RANGE d]` window, a conjunctive acyclic pattern of two
  or more triple patterns with constant predicates, every variable in the head, the full answer or
  `Istream(...)`) runs on a factorized TrieGS maintainer instead of the windowed hash join, with the same
  window and the same bag of rows at every arrival; the order of the rows within one arrival is
  unspecified. Every other query keeps its route; with the flag on, each registration logs which route it
  took.
  Differences: the route has no `cqels.join.crossProductCap` (a query that trips it on the hash join is
  answered, one row per answer); equal terms spelled differently are emitted in their first-seen
  spelling, and because a quoted triple's row value is its string, its rows and `Istream` output can then
  differ from the hash join's; the route keeps every term it has seen; and a statement term of none of
  RDF4J's four kinds fails the query, where the hash join lifts it to a string. See `TrieGsRoute`.
- **`TrieGsStatementAdapter` encodes RDF-star quoted triples (`cqels-triegs`).** A quoted triple
  gets a `|`-prefixed id built from its length-prefixed components, nested triples included, with one id
  exactly when `Value.equals` holds. The adapter now refuses only a `Value` of none of RDF4J's four kinds.

- **One-shot SPARQL over a TrieGS query's window, opt-in per registration (`cqels-engine`).**
  Register with `CqelsQueryOptions.defaults().exposeWindow()` (or `exposeWindow(Duration)` for the pin
  bound, 60 s by default) and `CQELSEngine.windowRepository(id)` returns a read-only RDF4J repository over
  the query's window, kept as two incrementally maintained tries and exposed as the named graph
  `urn:cqels:query:<id>` (`WindowSnapshot.graphOf`) beside the engine's static repository. A plain pattern
  reads the static default graph, never the window; `GRAPH <urn:cqels:query:<id>>` reads the window;
  `GRAPH <g>` and `GRAPH ?g` read the static graphs that the query's `FROM` / `FROM NAMED` clauses allow,
  and `GRAPH ?g` the window too, so one query can join window triples with static data. Each connection
  reads one epoch of the window, pinned when it opens (`WindowSnapshot.of(connection).epoch()`). Once a
  connection has been open longer than the bound, or
  its query is unregistered or the engine stops, the engine invalidates it and releases its pin; every
  later read through it, or through a result or iterator obtained from it, fails at the next `hasNext()`
  or `next()` that reaches the window repository. An element an RDF4J wrapper above the repository has
  already buffered (a `CONSTRUCT` result, `enableDuplicateFilter()`) may still be returned; the window
  data it came from is released regardless. A release closes nothing the caller owns: the caller's own
  RDF4J results (static iterations, a query's evaluation such as an `ORDER BY`'s sorted rows) are closed
  at its next read that observes the invalidation, or by its `close()`; a result it never touches again
  stays with it until it closes it. Preparing a query on an invalidated connection still succeeds;
  evaluating it fails. The connection's static connection belongs to the caller: the engine never closes
  it, the caller's `close()` does, and until then the window connection's `isOpen()` stays true. A
  window connection the caller never closes keeps a static connection open: an engine-owned static
  repository's shutdown at engine close waits RDF4J's connection timeout as a grace period, then
  interrupts the owner thread and force-closes it (not an overall shutdown deadline: RDF4J then joins each
  such owner for up to one second, and never interrupts the shutdown thread itself); a caller-supplied
  repository is left open by engine close. A release makes no RDF4J call and runs no caller code; how
  long it takes depends on the window's retirement backlog, not on any reader.
  The window graph is the set of distinct triples
  of the window's statements whose predicate a triple pattern of the registered continuous query uses;
  the route drops every other statement at arrival, so the window repository does not show it,
  and a reader cannot ask the window about predicates the query never uses. Keeping every statement would
  need separate indexing and eviction bookkeeping for off-query triples, and would restore the encoding
  and retention cost that filter removed for exposed registrations. The window index follows the route's
  dictionary compaction: at each compaction it is rebuilt as a new generation of tries and term table for
  the route's remapped ids; a connection pins one generation, and an old generation is reclaimed with its
  last pin. A failing rebuild invalidates the window index (open
  connections fail at their next read, new ones are refused, both naming the compaction) while the route
  keeps compacting. Refused: the option on a query that runs
  on the compiled route (it needs `cqels.join.triegs` and an eligible query), `FROM` or `FROM NAMED`
  naming the window graph, a constant `GRAPH <g>` naming a static graph the query's clauses do not
  declare (a graph variable bound to one matches nothing), and quoted-triple (`<< s p o >>`) patterns.
  A static context named like the window graph is hidden from that query's window connections and logged
  once. Without the option nothing changes.

- **`LATENESS` is honoured on the single-stream `RANGE` / `SLIDE` queries that refused it
  (`cqels-core`).** A plain windowed `SELECT` (also with a variable predicate, `DISTINCT`, `ORDER BY` / `LIMIT`
  or `Istream(...)`), a join of several stream patterns, a static graph pattern and
  an aggregate the incremental aggregate route does not fold refused `LATENESS` when the query was registered; each,
  when it does not use `SEQ(...)`, now runs behind an event-time reorder stage of its own. Write `m` for the largest event time seen. Under `LATENESS d` with
  `d > 0` an element at or below `m − d − 1` is dropped and reported against that mark, and the others reach
  the query in event-time order (equal event times in arrival order), so each evaluation is the one the same
  query without `LATENESS` makes over the admitted elements in event-time order; a window evaluated once per
  closed window, `[a, a + w)`, closes when `m ≥ a + w + d + 1`, as on the incremental route. Under
  `LATENESS 0s` an element earlier than `m` is dropped and reported against `m`, and no element is held back. The
  drops are counted by `lateDropCount` and reported to an `onLateDrop` listener. As before, `LATENESS` is
  refused on a query with an explicit `operators.temporalJoin` hint, on a single-stream query that uses
  `SEQ(...)` and is not folded by the incremental aggregate route (no such route evaluates the `SEQ`
  ordering), on a CEP query over a legacy window, and in CypherQL. The incremental aggregate keeps its own
  watermark, without the stage, and directional windows and the two-stream join keep their own rules
  (`CQELS-QL_SPEC.md`, *Late elements per route*).

- **`Istream(DISTINCT ...)` reports only new distinct rows.** It is `Istream` over each
  evaluation's `DISTINCT` rows: a row is reported when it is in the current evaluation's distinct
  set and not in the previous one's. Over `[RANGE 2s]` with `?v` = 10 @0, 10 @500, 20 @1000,
  30 @1500, 10 @3600, 40 @3700 (one car per element), the one-block join
  `?c ex:speed ?v . ?c ex:angle ?a` reports `10 20 30 40` under `Istream(DISTINCT ?v ?a)`, where
  `Istream(?v ?a)` reports `10 10 20 30 40`. The two-pattern join of CQELS4J#102 (angle 10, then
  speeds 50, 60 and 70 in a `[RANGE 5s]` window) reports 50, 60 and 70 once each. Accepted on the
  windowed hash join and the composed windowed lookup, and on the same joins under `[NOW]`.
  `SELECT DISTINCT` without the wrapper keeps reporting each evaluation's distinct rows.
- **`Istream(...)` on `[NOW]` joins.** A join under `[NOW]` (several stream patterns or a
  variable predicate, with or without a static graph pattern) evaluates each arrival by itself, and
  `Istream(...)` diffs it against the previous arrival's evaluation; an arrival with no solution is
  an empty evaluation. The input above reports `10 20 30 10 40`: 10 @500 equals the arrival before
  it. `ORDER BY` / `LIMIT` stay refused there, because `[NOW]` ranks as one continuous top-K
  across arrivals.
- **`Istream(...)` with `ORDER BY` / `LIMIT`.** Under a declared `[RANGE]`,
  `[SLIDE]` or `[TRIPLES n]` window, `Istream(...)` reports the rows new to each evaluation's
  top-K, on joins and on a single fixed-predicate pattern with `ORDER BY` or `LIMIT` (which
  ranks each evaluation of the window). Over 30 @0, 10 @1000, 20 @3500 with
  `ORDER BY DESC(?v) LIMIT 1` and `[RANGE 2s]`, the report is `30 20`. A single fixed-predicate
  pattern without `ORDER BY` or `LIMIT` stays refused.
- **Refusals lifted.** `Istream(...)` with `DISTINCT`, `ORDER BY` or `LIMIT` on a join,
  `Istream(...)` with `ORDER BY` or `LIMIT` on a single fixed-predicate pattern under a declared
  window, and `Istream(...)` on a `[NOW]` join, used to be refused when the query ran.
  Still refused, each with a message naming the construct: `Istream(...)` over an aggregate off
  the incremental route, with `GROUP BY`, `HAVING` or `FILTER(SEQ(...))`, on a single
  fixed-predicate pattern without `ORDER BY` or `LIMIT` (its default already reports each
  arriving solution), on a two-stream join, on a directional window, and
  with `ORDER BY` / `LIMIT` under `[NOW]`; `Istream(DISTINCT ...)` over an aggregate. Without
  `DISTINCT`, `ORDER BY` and `LIMIT`, `Istream(...)` reports what it did before.

- **The MCP server's semantic index can be kept on disk, and is rebuilt from the RDF store at start.** `semanticIndexPath` (`CQELS_MCP_SEMANTIC_INDEX_PATH` / `cqels.mcp.semanticIndexPath`) opens a durable Lucene index and requires `rdfStorePath`; `CQELS_MCP_VECTOR_SEARCH` / `cqels.mcp.vectorSearch` (`true`/`false`) enables vector and hybrid recall from the environment. At start, an empty index, or one whose last rebuild did not finish, is rebuilt from the long-term and user graphs and the saved procedures' labels and descriptions. A tool write whose indexing fails marks a durable index for a rebuild at the next start. A durable index built with another embedding configuration fails startup with a message naming its directory. `recall_memory` JSON hits carry `passage`, `language` and `datatype` when present.

- **HTTP embedding provider for vector and hybrid recall.**
  `HttpEmbeddingProvider` embeds through any OpenAI/Ollama-compatible
  `/v1/embeddings` endpoint. Set `CQELS_S2_EMBEDDING_URL`, `_MODEL` and
  `_DIMENSION` (or the `cqels.s2.embedding.*` system properties) with
  `enableVectorSearch`. The API key is read from `CQELS_S2_EMBEDDING_API_KEY`;
  `_API_KEY_ENV` names a different variable. The dimension is capped at
  1024, Lucene's vector limit; `_REQUEST_DIMENSIONS=true` asks a model with
  larger native output (OpenAI `text-embedding-3-*`) for that length. An I/O error, 429 or 5xx is retried
  once. If the embedder is still unreachable, facts are indexed for text recall
  without vectors, and hybrid recall returns lexical results. A rejected request
  (other 4xx) or a malformed response throws instead: `store_memory` keeps the
  RDF write, logs the index failure as a server WARN, and indexes none of that
  call's remaining statements.
  `EmbeddingProvider` gains `embedAll` for batched embedding.

- **`CqelsMcpServerConfig.Builder.httpServlet(pathSpec, factory)` mounts another servlet on the HTTP transport,
  beside the MCP endpoint, on the same port, token and engine.** The factory receives the server's
  `CQELSEngine` at start, so a downstream servlet can serve `engine.getRepository()`; this is what lets the
  SPARQL 1.1 Protocol endpoint of CQELS4J#104 share one process with MCP clients. The bearer token (shared or
  per client), the Origin/Host allow-lists and `httpMaxRequestBytes` apply to a mounted servlet; MCP sessions
  and the client SPARQL time limit do not. A path that equals, contains or is nested under the MCP endpoint, an
  enabled health, startup, readiness or metrics path, or another mounted servlet's path is refused at
  `build()`. The stdio transport ignores mounted servlets.

- **CypherQL `OPTIONAL MATCH`.** One or more `OPTIONAL MATCH` clauses may follow the
  `MATCH`, each with its own `WHERE`. Each extends every `MATCH` row as openCypher's left outer
  join, over the same statements the `MATCH` read: a row with no optional match is kept, and the
  clause's new variables are null, which a CypherQL row represents as an absent key. `WHERE`
  treats null as unknown, `COUNT(x)`, `SUM`, `AVG`, `MIN`, `MAX` and `COLLECT` skip it, and
  `COUNT()` counts the row. It works on the single-stream routes (matched per element, with the
  extended rows folded per window for aggregates, or over the whole window for a variable-length
  path) and with `FROM STATIC` / `FROM GRAPH` enrichment. Refused at registration: an
  `OPTIONAL MATCH` on a cross-stream join, with a variable-length relationship inside it, reusing
  a relationship or path variable of an earlier clause, using a variable as a different kind
  (node, relationship) than an earlier clause does, or with aggregates over a static lookup, and a
  `WHERE` comparison whose left side reads a variable only a later `OPTIONAL MATCH` binds. A
  `STREAM` / `WINDOW` / `GRAPH` source block inside an `OPTIONAL MATCH` is refused when the query
  is parsed. `OPTIONAL` is reserved nowhere: any name may still be spelled `optional`. As before,
  `ORDER BY` sorts null first ascending and last descending, the reverse of openCypher. The new `cqels-core/CYPHERQL_SPEC.md`
  documents CypherQL.

- **CypherQL `IS NULL` / `IS NOT NULL`.** A `WHERE` of the `MATCH` or of an
  `OPTIONAL MATCH` may test a variable or a property, alone or combined with `AND`, `OR`, `NOT`
  and parentheses. Null is an absent key in the row, so `x IS NULL` is true for an unmatched
  `OPTIONAL MATCH` variable or a property the node does not have in the statements the route
  matched. The test is never unknown, so `NOT x IS NULL` is `x IS NOT NULL`. It works on the
  single-stream, aggregate, variable-length path, cross-stream join and `FROM STATIC` /
  `FROM GRAPH` routes. An `OPTIONAL MATCH`'s own `WHERE f IS NULL` filters that clause's
  matches, as in openCypher, so it removes no row. The anti-join still needs `WITH`.
  Refused when the query is parsed: a null test anywhere but a `WHERE` condition, and an operand
  that is not a variable or a property. Refused at registration: a variable no matched pattern
  binds, a property of a relationship, a property test with aggregates over a static lookup, and,
  on a static lookup without aggregates, a test in the `MATCH`'s `WHERE` (which reads the
  `RETURN` columns there) whose operand is not returned under its own name. `is` is reserved
  nowhere.

- **CypherQL WHERE compares two values of a row.** A comparison may have a variable or a
  property on the right: `a.age > b.age`, `n.name = m.name`, `a = b`, and `f.age > p.age` in an
  `OPTIONAL MATCH`'s `WHERE`. Both sides are read from the row, on every route. A null on either
  side makes the comparison unknown; values of different types are unequal and unordered;
  `CONTAINS` / `STARTS WITH` / `ENDS WITH` need two strings; two nodes compare by identity with
  `=` and `<>`. A literal on the left, `26 <= p.age`, is mirrored. Refused at registration: a
  name on the right that no pattern binds, a relationship or path variable, a node compared with
  a property, an order between nodes, a variable or property on the right of `HAVING`, a
  property with aggregates over a static lookup, and, on a static lookup without aggregates, a
  `MATCH` `WHERE` comparison whose two sides are not both returned under their own names.

- **`CqelsMcpServerConfig.Builder.httpServletOutsideAccessPolicy(pathSpec, factory)` mounts a servlet that stays
  readable while an access policy is enforced.** It is for a servlet that reads nothing governed, or that
  enforces the policy itself: whatever such a servlet reads from `engine.getRepository()`, statements of every
  access label and the policy and annotations graphs included, it can return to every caller the transport
  admits. Path rules, bearer auth, the Origin/Host allow-lists and the request-body cap are those of
  `httpServlet`.

- **An experimental, off-by-default federation runtime skeleton in `cqels-engine` that never evaluates a `SERVICE`
  itself.** `CQELSEngine.Builder.federation(FederationSettings)` switches it on; without it an engine
  installs nothing and behaves as before. What it can install, and so what is refused, depends on the engine's
  repository, which `engine.federation().status()` reports as a `FederationStatus` (`OFF`, `RUNTIME`,
  `REFUSING_FACTORY`, `REFUSING_RESOLVER_ONLY` or `NONE`); the enum states each case. `status()` reads the
  repository's state at the time of the call, so it can be checked again after anything that may have changed the
  repository (another engine built or failing on it, the embedder setting a factory or a resolver); it is a
  point-in-time read, not a lock. `statusAtBuild()` and `reason()` give the state the build reached and why, also
  logged at build. With the runtime or a refusing factory on the store, a query or update containing `SERVICE`,
  evaluated on `engine.getRepository()` through a connection opened after the engine was built, is refused,
  `SERVICE SILENT` included. The engine's own query routes (CQELS-QL, CypherQL, CEP, ASP) evaluate no SPARQL on the
  repository: they read it through statement lookups only, and a CQELS-QL text containing `SERVICE` is a syntax
  error at registration. `SPARQLExecutor` is not covered: it evaluates each window's query on a `MemoryStore` of
  its own, where a `SERVICE` is evaluated by RDF4J as before. With only the refusing resolver installed, RDF4J can
  silence the refusal under `SILENT` and never asks for a `SERVICE` an optimizer removed. In `NONE` on a repository
  nothing is installed and the repository evaluates `SERVICE` as before, so the option is not a guarantee: an
  embedder that needs the refusal must check `status()`. An engine built without a repository reports `NONE` too,
  with nothing to refuse and nothing that evaluates a `SERVICE`; its `reason()` is
  `FederationRuntime.NO_REPOSITORY`. A refusal fails with a `FederationRefusedException`, as the exception thrown
  or in its cause chain: under `RUNTIME` and `REFUSING_FACTORY` a tuple or graph query throws it unwrapped from the
  first `hasNext()` and a boolean query from `evaluate()`; an update throws an `UpdateExecutionException`, and a
  query under `REFUSING_RESOLVER_ONLY` a `QueryEvaluationException` (from `evaluate()` or the first `hasNext()`,
  depending on where the `SERVICE` sits), with the refusal in its cause chain. Queries without `SERVICE` are
  unchanged. `engine.federation().enter(FederationContext)` opens the scope that binds an evaluation to its
  context. An injected repository gets the runtime only if it is handed over uninitialised with its store's default
  strategy factory; the engine then initialises it at build, so a failure of its `init()` fails the build, after
  the engine has put back the strategy factory it replaced, and the resolver too if it could read it before
  installing. An embedder's own strategy factory is never replaced (except that a plain
  `DefaultEvaluationStrategyFactory` or `StrictEvaluationStrategyFactory`, exact class, counts as the store's
  default and gets the runtime in its place, its readable settings carried over): it is wrapped by one that refuses
  queries containing `SERVICE` and leaves every other query to it. The store's `getEvaluationStrategyFactory()`
  then returns that wrapper, a `java.lang.reflect.Proxy`, so the embedder's factory is kept in behaviour, not in
  identity: code that casts what the store returns to its own class fails.

- **A cqels-p2p live-view export can be fed from an engine stream.** A `CQELS_P2P_LV_EXPORTS` entry takes an optional fourth and fifth field, `<source>|<stream>|<profile>|stream:<engineStream>[|<retainMs>]`: an element pushed to that engine stream while the feed is attached is exported as one observation at its own event time, unless it is dropped on overflow or rejected (both counted in `p2p_status`), so a consumer that subscribes with `CQELS_P2P_LV_ENGINE_BRIDGE=true` can run continuous queries over its `lv_<name>` copy. The feed keeps a sliding window under the export's record and byte caps (and `retainMs`, by event time: a record more than `retainMs` behind the newest exported event time is withdrawn wherever it sits; an element the exporter refuses changes nothing; these withdrawals reach the consumer's view, while its `lv_<name>` stream is append-only, so a query over it bounds what it reads with its own window), never blocks a push (a full `CQELS_P2P_LV_FEED_QUEUE`, default 10 000, drops whole elements and tells subscribers `GAP feed-overflow`), and reports `"feed":{…}` per export in `p2p_status`. The feed attaches only after the engine has started: on the stdio transport a tool call can add an element to the stream earlier, and such an element reaches the provider's own queries but is not exported. After the fed stream is removed and created again, the feed re-attaches within about a second, and an element pushed in between is neither exported nor counted. Under an active access policy a fed record, which carries no access labels, is withheld from every subscriber except one whose PeerID the policy grants the wildcard `*`. See `docs/P2P_RELAY_DEPLOYMENT.md`, "Sharing a stream".
- **`CqelsPlugin.onEngineStarted()`.** A plugin hook that the MCP server calls right after `engine.start()`, for work that needs a running engine, such as subscribing to an engine stream.

- **The engine reports the state of a registered query.** `CQELSEngine.queryState(queryId)` and,
  for a CEP registration, `CQELSEngine.cepQueryState(cepQueryId)` return `RUNNING`, `FAILED` or
  `COMPLETED` (`QueryState`), and empty for an id that is not registered or that `stop()` or `close()` has
  retired; a `start()` that fails retires nothing. The state is set before the
  listener's `onError` or `onComplete` runs. A query that ended keeps its registration until it is
  unregistered, so `registeredQueryCount()` still counts it. `QueryResultListener.onError` is documented
  as terminal.
- **Skipped evaluations are counted and can be listened to.** `CQELSEngine.skippedEvaluationCount`,
  `CqelsQueryOptions.onSkippedEvaluation`, `SkippedEvaluation`, `EvaluationBound` and
  `CompiledQuery.setSkippedEvaluationObserver`; see the Changed entry on a windowed query whose evaluation
  exceeds `cqels.join.crossProductCap` or `cqels.path.workBudget`.

- **`GRAPH` inside a `STREAM` block reads the named graphs of a stream's quads (CQELS4J#125).**
  `STREAM S { GRAPH ?g { ?s ex:p ?o } }`, or `GRAPH <iri>` or `GRAPH ex:g`, matches triples in that named graph;
  a variable ranges over the named graphs, never the default graph, and joins like any other. It is evaluated in
  the `STREAM` block or blocks of a single-stream query over a `NOW`, `RANGE`, `SLIDE` or `TRIPLES` window, with no
  static graph pattern and no property path; every other shape is refused when the query is parsed or
  registered. A pattern outside `GRAPH` still matches a triple in any graph, as it did.

- **Stream-static joins can run on the TrieGS route, pulling static triples on demand (`cqels-engine`).**
  With `cqels.join.triegs` on, a query whose static triple patterns each have a constant predicate,
  only IRI constants and a variable carried by the stream or by another such pattern can run on the
  TrieGS route when it is otherwise eligible for that route and its body stays acyclic. It needs at
  least two stream patterns, or one with `SELECT (COUNT(*) AS ?n)`. Each pattern's triples are read
  from the repository for the keys the stream patterns bring into the window, and released as those
  keys leave it; a static pattern that hangs off another static pattern takes its keys from the
  triples that pattern holds. A static commit shows at the next arrival. This needs a `SailRepository` over a `NotifyingSail`; `FROM`, `FROM NAMED` and
  static `GRAPH` keep the compiled route. New public `CqelsQueryCompiler.staticCandidateLimit` (`cqels-core`) gives
  the compiled route's fetch limit, which this route reads. The route is opt-in.

- **RDF Messages in N-Quads may hold RDF 1.2 triple terms (CQELS4J#133).** `RdfMessageCodec.parseNQuads`, and so
  `push_stream_events` with an `nquads` body, reads `<<( s p o )>>` as an object, nested at most 4 deep, and
  `RdfMessageCodec.writeNQuads` writes it back. In the engine the term is an RDF4J `Triple`, so a query can join
  a reifier with it (`?r rdf:reifies ?t`); a row's value for it is its string. CQELS-QL has no pattern that looks
  inside a triple term. Turtle and TriG are read as before, RDF-star included.

- **A named TrieGS-route query with static patterns restarts from its checkpoint (`cqels-engine`).**
  With `cqels.join.triegs` on and persistence enabled, a named query whose static patterns are pulled on
  demand now contributes to checkpoints: its blob, in a new version 2 of the format, also holds
  the keys each static pattern holds and their triples. A restore reads no static data; the first arrival
  after it reads every held key again, so it emits what the store changed since the checkpoint. Version-1
  blobs stay readable, and a query without static patterns still writes version 1.

- **`matchDetail` on `register_stream_query` returns the events of a CEP match (`cqels-mcp`).**
  With `cep: true` and `matchDetail: true`, the row's `@match` also has `events` (the matched events in
  order), `named` (each `SEQ` argument's first event) and `run` (every event of each argument, with its
  timestamp and arrival position). An event with a literal object has its `datatype` and, when it has
  one, its `language`, so the integer `132` and the string `"132"` no longer read the same.
- **`CepProjection` gives the row a CEP query selects from a match (`cqels-engine`).**
  `CQELSEngine.registerCepQuery` still delivers a `PatternMatch`, whatever the `SELECT` list says.
  `CepProjection.of(query).row(match)` binds the variables of the match, evaluates `BIND` and applies
  the `SELECT` list.

- **Continuous `CONSTRUCT` (CQELS4J#45).** `CONSTRUCT { <template> } FROM STREAM … WHERE { … }`, registered with
  `CQELSEngine.registerConstructQuery`, emits one `GraphStreamElement` per solution: the template filled as in
  SPARQL 1.1, at the event time of the arrival whose evaluation produced the solution. The element is one RDF
  Message, and `stream::push` as the listener makes the result a stream other queries read.
  `CONSTRUCT Istream { … }` emits the new solutions of each evaluation only, by the variables of the stream patterns
  and of the template. It is evaluated over the stream patterns of a single-stream query with a `NOW`, `RANGE`,
  `SLIDE` or `TRIPLES` window, with `FILTER` and `BIND`, and with `GRAPH` or a property path in a block where a
  `SELECT` takes one; every other shape is refused when the query is parsed or registered.
  `registerCqelsQuery`, `registerCepQuery` and the MCP
  `register_stream_query` refuse a `CONSTRUCT`.

### Fixed

- **A live-view consumer behind a relay hub finds providers within seconds on a reachable hub, not at their next advert renewal.**
  A consumer that joined after a provider's advert asked only the remote it connected to for current adverts. Behind a
  hub that remote is the hub, which exports nothing, so the consumer waited for the provider's renewal: up to half
  of `CQELS_P2P_LV_LEASE_MS`, 150 s by default. Now every node joins the gossip topic
  `cqels/p2p/lv/solicit/<community>`. A consumer with a standing interest publishes a solicit 2 s after each new
  connection, and every provider that receives one re-advertises with a fresh advert. That advert is still
  gossip-signed by the provider; a hub never vouches for another node. A provider answers at most one solicit per
  10 s, and a node relays at most one solicit per sender per 10 s. A solicit whose payload is not the node's own
  community is neither relayed nor answered, and is scored as ignored rather than invalid. `p2p_status` lists the topic and counts
  `solicitsSent`, `solicitFailed`, `solicitsAnswered` and `solicitsDropped`.

- **A malformed `CQELS_P2P_RELAY_ALLOW` no longer fails start on a node that is not a hub.** Without
  `CQELS_P2P_RELAY_HUB=true` the allowlist is ignored with a warning, as documented, and its entries are no
  longer parsed. On a hub, an entry that is not a PeerID still fails start.

- **`stop()` no longer writes a final checkpoint that loses or doubly applies an element that was being
  delivered when it was called, for queries that apply their state while the element is delivered to
  them (`cqels-engine`).** The engine's own CQELS-QL queries apply their state inside the
  delivery; work they schedule for later (window timers, scheduled CEP steps) is outside this and
  unverified. A checkpointing query that applies its state later, behind its own scheduler, is outside
  it too. With persistence on, a
  stop that landed while a push or an `ingestBatch` was between its journal append and its delivery to
  every query stamped the final checkpoint past what some queries had applied, so after a restart a
  checkpointing query could miss that element or apply it twice. `stop()` now refuses new pushes
  first, waits up to 30 seconds for the pushes, batches and query registrations already admitted to
  finish and for every element already handed to a query's subscription to be delivered (including the
  history a query registered late is still receiving, and elements of a stream `removeStream` is
  removing), and only then writes the final checkpoint, before it disposes the queries. An admitted batch completes as
  a whole unless the wait times out. When the wait times out, when a query or state
  contributor is registered or a stream subscribed after `stop()` has begun (other than from inside an
  already-admitted unit: a push, batch, registration or subscription admitted before it), or when an
  element queued for a subscription was discarded while the engine was stopping, no final checkpoint is
  written, and a
  restart resumes from the previous checkpoint and replays the journal after it.
- **`stop()` or `close()` called from a query result listener that runs on the pushing thread no
  longer tears the engine down in the middle of the delivery (`cqels-engine`).** The call
  returns at once and the engine is no longer running. When that call is the one that stops the
  engine, the teardown runs when the push returns, after the queries registered later have seen the
  element; this holds inside a nested push and inside an `ingestBatch`, whose remaining elements are
  delivered. When another thread is already stopping the engine, or the engine is still starting, that
  thread's teardown waits for the push, up to the same 30 seconds. `close()` detaches from the
  repository and shuts down a repository it owns only once the engine's shutdown has completed: when
  it returns before that (from a listener, or because its wait for the shutdown ran out), the thread
  that completes the shutdown does it, and the repository stays open until then. Another thread's
  `stop()` waits for the shutdown as before, not for that cleanup.

- **A push or batch made from inside a listener no longer takes a periodic checkpoint that loses the element
  being delivered.** A listener runs inside the delivery of a stream element: during a push or a batch,
  or while a query registered after `start()` receives the history the stream replays to it (a CEP query gets
  none of that history). A push or batch it made was journaled after that element, so its periodic checkpoint
  was stamped over the element while a checkpoint contributor later in the delivery had not applied it yet:
  that contributor's blob lacked the element, the checkpoint still covered, and a restart replayed only after
  the stamp, so the element was lost for it (for good once the journal was truncated). The gap was found with a
  TrieGS contributor and is closed in the engine's delivery path, for every contributor. For deliveries through an engine stream's sink, a periodic checkpoint is now taken only when the thread
  is in no delivery of a stream element; the next push or batch outside one takes it instead. Forced
  checkpoints, the final one of `stop()` included, are unchanged. A subscriber whose own request delivers
  queued elements is outside the synchronous-application boundary of quiescent stop: a push it makes from
  inside that delivery takes no nested checkpoint, but a checkpoint taken at the top level can still tear
  such a subscriber.

- **The `cqels-triegs` javadoc and README name 2.0.0-alpha.22 as the start of the API freeze
  (`cqels-triegs`).** The text shipped in the 2.0.0-alpha.22 jar says the shipped packages are frozen for
  alpha.23; the freeze started at alpha.22, as that release's notes say.

- **A RETE `RuleSet` with two rules of the same id is now rejected.** `RuleSet.of` and
  `RuleSet.Builder.build` throw `IllegalArgumentException`. The beta network keyed rules by id, so the second
  rule's join chain used to receive the first rule's facts, giving wrong inferences or an
  `IndexOutOfBoundsException`.
- **RETE window eviction can be turned off.** `ReasoningConfig.Builder.defaultWindow(null)` used to throw,
  so every network evicted facts (after 5 minutes by default), and a schema triple streamed once stopped
  supporting inferences after one window. `null` now keeps every fact and inferred-fact dedup entry until it is
  retracted or the network is cleared, so memory grows with the distinct facts seen. The default is unchanged.

- **Incremental reasoning now derives transitive closures from asserted statements when
  `includeAssertedStatements(false)`.** `ReasoningService.applyIncremental` used to leave asserted
  statements out of the closure, so `(a p b)` and `(b p c)` in one window, `p` transitive, gave no `(a p c)`.
  Asserted statements now feed the closure and are still not emitted.
- **Incremental reasoning now forwards window merges and closes and evicts their state.**
  `ReasoningService.applyIncremental` used to drop every `WINDOW_MERGED` update and every `WINDOW_CLOSED` update that
  retracted nothing. It never evicted the state of merged-away windows, nor of a closed window whose removals did not
  cover it.
  - A merge rebuilds the survivor from the operator's post-merge snapshot and is forwarded with no added or removed
    elements. Its `getMergedSurvivorContents()` holds everything the survivor contributes to the reasoned output
    (inferred statements, asserted ones when `includeAssertedStatements` is on, and non-RDF elements), with REPLACE
    semantics. A merge without a snapshot replaces the survivor with nothing.
  - `maxTransitiveDerivedStatementsPerDelta` counts, on a merge, the closure rows that no merged window had
    materialized before the merge, including rows inside a source window that never fired.
  - A close retracts every statement the window materialized, plus its own non-RDF removals, drops its state and is
    always forwarded, so `applySlidingWindowIncremental` now also emits empty `WINDOW_CLOSED` updates. Non-RDF
    elements are not tracked per window: one added earlier stays downstream unless the close lists it, although a
    merge's snapshot does carry non-RDF elements.

- **`HAVING` no longer changes an aggregate's window.** `HAVING` filters the groups of each
  window after aggregation; the query now reports exactly the rows of the same query without
  `HAVING`, filtered by the condition. Before, `HAVING` moved a single-pattern aggregate off the
  on-close route, so `SUM(?v)` over `[RANGE 2s]` with `HAVING (SUM(?v) > 50)` reported per-arrival
  sums of the last 2 s (`55 75 90 105` over the spec's example) instead of the tumbling windows
  filtered (`55 65`), and `HAVING` under `EMIT ON_CLOSE` was refused. `HAVING` now runs per closed
  window on the incremental path (one `COUNT` / `SUM` / `AVG` / `MIN` / `MAX` over one stream
  triple pattern), over the SELECTed aggregate and `GROUP BY` keys, on `[RANGE d]` and
  `[SLIDE d STEP s]`, where `LATENESS` is honoured with it, and on `[TRIPLES n] EMIT ON_CLOSE`.
  A `HAVING` over an aggregate the SELECT list does not compute, or over a `GROUP BY` key it does not project, keeps the window too
  (each window is evaluated once when it closes; under a bare `[RANGE d]` that holds whatever the
  aggregate's shape), and so does `SELECT DISTINCT` with `HAVING`: `DISTINCT` then
  de-duplicates within each closed window, so a row equal to an earlier window's is reported again.
  With `Istream(...)` those `HAVING` queries are refused at registration, naming `HAVING` and
  what to change; with `LATENESS` they run behind the event-time reorder stage. The
  refusal names the remedy of its reason (or says that no single change keeps the construct). An
  aggregate that appears only in `HAVING` makes the query an
  aggregate query (SPARQL 1.1 §18.2.4.1): `SELECT ?c … GROUP BY ?c HAVING (COUNT(*) > 1)` takes the
  aggregate defaults below — on close under a default `[SLIDE d STEP s]` and under a bare
  `[RANGE d]`.
- **The default emission of `[SLIDE d STEP s]` (and `[RANGE d STEP s]`) honours `STEP`.** A
  single-stream aggregate over a sliding window without `EMIT` now folds one window of `d` every
  `s`, at its close — the same rows as `EMIT ON_CLOSE` — instead of re-evaluating the last `d` on
  every arrival, where `STEP` was read nowhere. `LATENESS` and `Istream(...)` are accepted on it as
  under `EMIT ON_CLOSE` when it is one `COUNT` / `SUM` / `AVG` / `MIN` / `MAX` over one stream triple
  pattern. `EMIT ON_CLOSE` on a single-pattern aggregate the incremental path declines
  (more than one aggregate, `UNION` / `OPTIONAL` / `FILTER NOT EXISTS`, the incremental path switched
  off) is now evaluated once per closed window on the windowed hash join, on the same windows,
  instead of being refused, and so is such a shape under a bare `[RANGE d]`. Non-aggregate
  queries, multi-stream joins and `[TRIPLES n]` without `EMIT` are unchanged.

- **`sh:datatype` handles language-tagged and ill-typed literals.** A language-tagged literal now matches
  `sh:datatype rdf:langString`; it used to be reported as a violation, and the repair search then failed with an
  `IllegalArgumentException`. A literal whose lexical form is invalid for its datatype, such as `"abc"^^xsd:integer`,
  now violates `sh:datatype xsd:integer` instead of conforming. Datatypes RDF4J does not know are not checked
  lexically.
- **Repair candidates for a missing typed value are well-formed.** The synthetic value is now valid for its
  datatype, for example `"0"^^xsd:integer` or `"cqels_repair"@und`, instead of `"cqels_repair"^^<datatype>`.

- **With `rdfStorePath` set, `recall_memory` text search finds long-term and user-graph facts stored before a restart.** Previously the in-memory index only held facts stored since the server started. Vector and hybrid recall use the same rebuilt index, but no test covers them across a restart. The cqels-mcp README no longer claims that text recall falls back to SPARQL when the index fails to initialize.

- **A `UNION` whose only static patterns sit in its arms answers the same whether or not `SELECT`
  names the arms' join key.** With
  `STREAM Likes { ?liker snb:likes ?post . } { ?liker snb:firstName ?name } UNION { ?liker snb:nickname ?name }`
  and `SELECT ?post ?name`, the query routes stream-only (there is no top-level static pattern),
  and those routes carried the `OPTIONAL` and `FILTER [NOT] EXISTS` join keys into the row but not
  the `UNION` arm variables, so each arm probed without its key and the `UNION` dropped every row.
  An arm with the key as its subject matched nothing; an arm holding the key in its object position
  (`{ snb:fanClub snb:member ?liker }`) matched every member instead, as if the key were unbound.
  The same held for a key that a prefix `BIND` assigns, as in
  `BIND(?c AS ?cc) { ?cc ex:kind ?k } UNION { ?cc ex:alt ?k }`. Projecting the key (or, on a
  windowed query with a key the `STREAM` block binds, an aggregate or solution-modifier tail) was
  the workaround. The per-arrival stream-only route and the stream-only windowed hash join now
  carry both kinds of key, a variable the `STREAM` block binds and a prefix `BIND` target a `UNION`
  arm reads, and strip them at the tail, so the answer no longer depends on the projection.

- **`AVG` over a group none of whose solutions binds the argument is 0, as SPARQL 1.1 §18.5.1
  defines it.** It reported the alias with a null value. For example
  `SELECT ?s (AVG(?x) AS ?n) … WHERE { STREAM S { ?s ex:speed ?v . } BIND(1 / 0 AS ?x) } GROUP BY ?s`
  now reports `n = 0` (an `xsd:integer`) for each group, and so does a global `AVG` over a window
  whose solutions leave the argument unbound. This holds on every route that folds an aggregate:
  the incremental route, the windowed hash join per arrival and per closed window, the windowed
  join with a static graph pattern, `[NOW]` `GROUP BY` aggregates with and without a static
  pattern, and directional windows; `HAVING (AVG(?x) = 0)` keeps those groups. A group whose bound
  values all fail CQELS's numeric conversion still reports `AVG` unbound, since its multiset is not
  empty.
  CypherQL's `AVG` over no value stays null, as openCypher defines it. This fixes the known issue
  listed for 2.0.0-alpha.22. The spec now records, as an existing deviation from SPARQL 1.1 §18.5
  (which makes the aggregate an error for a value that is not a numeric literal), how `SUM` and
  `AVG` convert values: a string that reads as a number is coerced (`"2"^^xsd:string` alone gives
  `SUM` 2 and `AVG` 2), and a value that fails the conversion is skipped, so `SUM` over only such
  values is 0, `AVG` over only such values is unbound, and a mixed group folds the converted values
  only. That behaviour is unchanged; it is tracked.

- **A windowed aggregate counts a solution whose aggregate argument and group key are all unbound.**
  The windowed hash join dropped such a solution before aggregating it, because it
  projected no bound variable. This happened on per-arrival evaluation (`[RANGE d]`, `EMIT ON_UPDATE`,
  or an aggregate the incremental route does not take, such as two aggregates) and on closed-window
  evaluation (`EMIT ON_CLOSE` on `RANGE`, `SLIDE` and `TRIPLES`), on the same evaluations of a
  query that also joins a static graph pattern, and on a `[NOW]` `GROUP BY` aggregate that joins a
  static graph pattern. Each solution now reaches the
  aggregate as SPARQL 1.1 §18.5 defines: `COUNT(?x)` skips it, `COUNT(*)` counts it, it keeps its
  group (a group key that is unbound in every solution is one group whose key is unbound), and a
  global aggregate over a window that holds solutions reports its row, with `COUNT` 0 when no
  solution binds the argument. Before, `SELECT (COUNT(*) AS ?c) (COUNT(?x) AS ?n)` over `[RANGE 2s]`
  with `BIND(IF(?v > 2, ?v, 1 / 0) AS ?x)` reported `c = 1` where three solutions were in the window.
  A global `COUNT(?x)` over windows where no solution binds `?x` reported no rows, and so did
  `HAVING (COUNT(?x) = 0)` without `GROUP BY` and `GROUP BY ?k` with `?k` unbound in every
  solution. The incremental aggregate route followed the hash join on `RANGE`, `SLIDE` / `TRIPLES`
  `EMIT ON_CLOSE` and `LATENESS` windows and reported no global row for such a window; it now
  reports it. Per-arrival and closed-window evaluation, including their static-pattern variants;
  stream-only incremental evaluation and directional replay; and `[NOW]` `GROUP BY` aggregates,
  stream-only or with a static pattern, now keep these solutions. This fixes the known issue
  listed for 2.0.0-alpha.22. A query without an aggregate keeps dropping a row that binds none of
  its projected variables.

- **CEP and windowed-query refusal messages no longer end with internal design labels.**
  Seven CEP registration refusals (too many pattern arguments, two arguments with one name, `next`
  directly after `notFollowedBy`, a negation with no mandatory argument before it, a trailing
  `notFollowedBy` without `within(...)`) and the two refusals of `ORDER BY` without `LIMIT` and
  `LIMIT` without `ORDER BY` on an unbounded stream ended with a reference such as `ADR-0004 M6`
  that a user cannot resolve. Each message
  already stated its rule in words, so the reference is dropped and the text is otherwise
  unchanged.

- **An error while evaluating a `HAVING` expression drops that group, and only it, on every route.**
  SPARQL makes `HAVING` a filter over the groups, and a filter eliminates a group whose
  condition raises an error. A built-in's error (a type error, a division by zero, an unbound
  variable) always did that. An exception thrown by a registered extension function instead
  terminated the query with that exception on three shapes: a query with `ORDER BY` or `LIMIT`,
  including a `GROUP BY` without an aggregate; a `[NOW]` `GROUP BY` aggregate, with or without
  `SELECT DISTINCT` or a static graph pattern; and an aggregate over several
  stream triple patterns under a directional window (`[PAST … FUTURE …]`). Those queries now drop
  the group and keep reporting the others, as every other shape already did. The first such
  exception of a query is logged at WARN with the query name and the exception's class only; each
  one is logged at DEBUG with the exception, whose message may contain row values. The unreleased
  routing changes for `HAVING` and `SELECT DISTINCT` briefly made more shapes fail
  this way; they drop the group too.

- **A CypherQL `WHERE` comparing a variable itself now reads it.** `WHERE f = '<iri>'` looked
  up a key the row never has, so it matched nothing and the `MATCH` lost every row. It now
  compares the variable's own value, in a `MATCH` and an `OPTIONAL MATCH` alike.

- **CypherQL comparisons compare numbers exactly.** A `WHERE` comparison and an inline
  property map (`{ts: 9007199254740993}`) compared numbers as doubles, so two integers above 2^53
  that differ by one, such as nanosecond timestamps, compared equal. `NaN` equalled itself and
  ordered above every number; it now equals nothing and has no order against another number, as
  in openCypher. `-0.0` now equals `0`: it ordered below it.
- **CypherQL `GROUP BY` and `RETURN DISTINCT` key numbers as `=` compares them.** Two
  numbers are one group or one distinct row exactly when `=` holds between them, NaN excepted
  (every NaN is one group, as in openCypher). Integers were already keyed exactly; what changes is
  a whole double: a large whole double and the same integer are now one group, and a double and
  a nearby integer it only rounds to are now two.

- **A cancellation thrown by an extension function, or while a `FILTER`, `BIND`, `HAVING`,
  `OPTIONAL`, `COALESCE`, `SELECT`-expression or CEP filter expression is evaluated, ends the
  query with one `CancellationException`.** A cancellation is a `CancellationException`,
  an `InterruptedException` (which an extension function may throw without declaring it) or
  Reactor's cancel signal, found in the exception thrown or in its causes: the exception itself
  and up to 63 causes are read. Such a cancellation used to be taken for an expression error
  wherever an exception is turned into a SPARQL error: in `HAVING`, `FILTER` (including an
  `OPTIONAL` block's and a CEP pattern's), `BIND`, a `COALESCE` argument or a registered `geof:`
  function. There it dropped the group or row, left the variable unbound or moved `COALESCE` to
  its next argument, and lost the interrupt flag. In a `SELECT` expression, Reactor's cancel
  signal ended no query at all: it was thrown at the thread that pushed the input and the query
  never terminated. Now the query terminates with `onError(CancellationException)`: the
  exception thrown when that is a `CancellationException`, otherwise a new one whose cause is
  what was thrown. An interrupt among the causes read sets the evaluating thread's interrupt flag
  again. Not covered: a cancellation raised later by a value a function returned (for example a
  custom literal whose numeric value throws when a built-in reads it, which stays a type error),
  and one carried inside a `java.lang.Error`. Any other exception is still an expression error,
  as before; for `HAVING` it drops only its group.

- **`geof:` relations called by lower-cased name no longer scan the RDF4J function registry on every call, and `GeoSpatialIndex.queryMatches` no longer holds the index lock during exact checks.**
  The query evaluator passes names such as `geof:sfwithin`, which miss RDF4J's case-sensitive registry, so
  `GeoSparqlFunctions.evaluateFunction` compared every registry key on each call (several µs per call); the key it finds
  is now cached. `queryMatches` collects its candidates under the lock and evaluates them after releasing it, so
  concurrent queries on one index (for example from `SpatialZoneTagger`) run in parallel instead of one at a time. A
  query's candidates are those indexed when it collects them; a `put` or `remove` during its exact checks does not
  change them.

- **OWL 2 RL reasoning now derives `owl:hasValue` memberships from property values (cls-hv2), and transitive-closure statements now go through the rules.**
  A statement `x P V` makes `x` a member of every `owl:hasValue` restriction on `P` with value `V`, and of every named
  class `owl:equivalentClass` to one; before, only the forward direction (`x rdf:type C` gives `x P V`) was derived. A
  class that is only a subclass of the restriction gains no members, as OWL specifies. The output can therefore now
  contain `rdf:type` statements whose object is a blank node of the schema, the restriction itself: correct under
  cls-hv2, and new, since `SubClassTypeInferenceRule` never emits a blank-node class. In `applyIncremental`, a
  statement the transitive closure derives now brings its own consequences (super-properties, inverses, domain and
  range types, and so on), which are present while it is and retracted with it; before, `a ancestor c` from the
  closure was emitted without, for example, its super-property statement. The consequences derived when a closure
  statement appears are recorded with it and the same ones are retracted when it goes, so a custom rule that mints a
  fresh blank node per call leaves none behind for a closure statement. A statement asserted directly still has its
  consequences re-derived on removal, as before. These consequences never feed a closure back, so `maxTransitiveInferenceHops` still bounds
  a closure's reach. `ReasoningContext` gains a default `getHasValueClasses(property, value)` that returns an empty
  set.

- **`-Dcqels.join.crossProductCap` now raises the directional replay's pre-flight cap too.** A
  multi-pattern query over a `FUTURE`/directional window whose worst-case join estimate exceeded the
  fixed 100,000 failed with no way through, because the property sized the other join bounds but not this
  one. A value above 100,000 now raises this cap as well, and the refusal names the flag. A value below
  100,000 does not lower it: the pre-flight compares a worst-case estimate, which can be far above the
  real join size, so no query that ran before is refused. A single-pattern query is still not bounded by
  it.

- **A CQELS-QL variable may be named after a keyword, as in SPARQL 1.1.** `?from`, `?graph`,
  `?order`, `?filter`, `$where` and the 29 other keywords that were refused after `?` or `$`, such as
  `?select`, `?stream` and `?optional`, now parse as ordinary variables in lower and upper case too
  (mixed case such as `?From` already parsed). They used to be a syntax error at the name whose
  message listed the keywords or terms the grammar expected there and did not say the name was the
  problem. Three
  keywords stay reserved in their keyword spellings `true`/`TRUE`, `false`/`FALSE` and `as`/`AS`,
  because after a bare `?` the grammar reads them another way. Right after a predicate,
  `?x :p ?true` is the property path `:p?` with the literal `true`, and compiling or registering the
  query refuses that path. `SEQ(?a; ?b ?AS e)` is the optional quantifier and an alias. Anywhere else
  a variable may stand, such a name is a syntax error, and the message now ends "`?true` is a
  reserved word in CQELS-QL; rename the variable".
- **`?True`, `?False` and other mixed-case spellings of `true`/`false` behave as variables.**
  They already parsed as variables, but the stream and static-graph matchers read them as the
  boolean constants, so a query that used one as a triple-pattern term could return no rows: on the
  per-arrival route, the static lookup, the windowed join and a grouped aggregate, and the TrieGS
  route took such a query for one with a boolean constant and left it on the compiled route. Only
  `true`/`TRUE` and `false`/`FALSE`, the spellings the grammar reads as the literal, are boolean
  constants now.

- **A static lookup on a subject that another static pattern binds no longer joins its whole extent with every row
  (`cqels-core`).** 2.0.0-alpha.22 regressed this with the cost-ordered evaluation of static graph
  patterns (CQELS4J#99). It ranked every anchored pattern by its extent alone, each counted up to 257 candidates,
  so a lookup such as `?src ex:access_rule ?a1` whose extent was below that of the pattern binding `?src` ran
  first, with `?src` unbound, and read every `ex:access_rule` statement for every row. Two such lookups, as in
  `?src ex:access_rule ?a1 . ?dst ex:access_rule ?a2`, crossed their extents: a `[NOW]` query with 16 matching
  pairs and 203 rules made about 660,000 bindings and 6,535 repository reads per arrival for 16 rows, and the
  issue measured about 3 s per event where the same join as a SPARQL query took 18 ms. The order now costs a
  pattern that joins the patterns placed before it by its fan-out on the joined variable, estimated from the
  candidates its probe reads (at most 257), and one that joins none of them by its extent, as before. The
  estimate is exact when the probe reads the whole extent. When it stops at the limit, a join on the subject
  costs the most statements one subject had among the candidates read, and a join on the predicate or object
  costs the extent, as before. In the reported shape an arrival reads the repository about 87 times again (82
  before the cost-ordered evaluation existed), whatever the number of rules. The order is used by the static
  lookups of the per-arrival `[NOW]` route, the windowed route with a static pattern and the two-stream temporal
  join, when the static graph pattern has two or more triples, each has something resolved (a constant, or a
  variable the stream or an earlier triple binds) when its turn comes in the written order, and the lookup is
  read at fire time (no `CACHE`).
- **An IRI constant object of a static pattern no longer matches a literal spelling the same text when the
  cost order keeps the written order (`cqels-core`).** The cost-ordered evaluation, which matches such
  a constant by RDF term, was skipped when it chose the written order, and the written order matched a
  statement the lookup view holds by its lexical form: `?f ex:homepage <http://a/page>` matched a homepage given
  as the literal `"http://a/page"`. Under the conditions of the entry above, a cost order equal to the written
  one is now evaluated once, matching the constant by RDF term, charged to the work guard as before and refused
  with the same error; the cost-ordered evaluation's own allowance is left to the solutions whose order differs.
  The constant is still matched by lexical form against the statements the lookup view holds outside those
  conditions (a static graph pattern of one triple, a triple with nothing resolved at its turn, a lookup with
  `CACHE`, the other routes) and after a cost-ordered evaluation is refused (below).

- **A static WKT literal with a NaN coordinate, such as `"POINT(NaN NaN)"^^geo:wktLiteral`, no longer makes the spatial index miss real matches or fail to build.**
  `GeoSpatialIndex.put` indexed such a geometry, and its NaN envelope made the STRtree's sort inconsistent: a tree
  node whose first entry was the NaN geometry got NaN bounds, its parent left them out, and the node's other entries
  dropped out of every query, so the static-side spatial lookup silently lost join rows (from about ten points); with
  more than about a hundred entries the build could throw `IllegalArgumentException: Comparison method violates its
  general contract!`, which also reached the `FILTER` spatial pushdown. `put` now refuses a geometry with a non-finite
  x or y (it returns `false`). An infinite coordinate did not corrupt the index, but has no planar envelope to prune
  with, so it is refused too. A refused value is checked exactly by both callers, like an unparseable one, so their
  results equal the full scan. A polygon whose ring endpoint is NaN, which JTS cannot build, is treated as
  unparseable instead of throwing out of `put` and the spatial queries. `SpatialZoneTagger` logs a zone polygon with
  such a coordinate as not indexed; its `geof:sfWithin` type-errors on that polygon, so the zone never matched
  before either.

- **A servlet mounted with `httpServlet` no longer reads the store while an access policy is enforced.** It
  answers 403 and is not entered, on every dispatch: a request, an async redispatch, a forward, an include, an
  error dispatch, a dispatch by servlet name. An include and an already committed response cannot take the status
  and are stopped without it. The bearer 401, the Origin 403 and the Host 421 still come first. The check reads the
  policy graph itself, so a grant is seen as soon as it is committed, by whatever path; when it finds one it also
  turns enforcement on for the tools. A dispatch admitted before the grant was committed runs to its end, however
  long the servlet and its client make it (a slow upload, async work, a streamed response): set the policy before
  exposing the port if it must hold for every response. The mount point is in no published release, so none
  shipped the gap.

- **A policy written to the policy graph other than by `set_access_policy` is now enforced from the next check.**
  This affects 2.0.0-alpha.7 through 2.0.0-alpha.22. The server remembered its first "no policy" answer,
  so a policy that embedder code later wrote to the policy graph directly could be ignored: `recall_memory` with a
  role returned every statement, the tools that are denied under a policy kept answering, and a stream query
  registered before the policy kept delivering results. Only an active policy is remembered now; while there is
  none, each check reads the store. When the store cannot be read, a tool check or a stream or reasoning result
  check answers as if a policy were active (the result is dropped) rather than failing.

- **A `FILTER` with a pushed-down GeoSPARQL relation no longer fails the whole query on a row that binds a polygon JTS cannot build, such as the unclosed `"POLYGON((0 0,1 1,2 2))"^^geo:wktLiteral`.**
  `GeoSpatialIndex` treated only a `ParseException` as an unparseable literal, but JTS reports a ring that does not
  close with an `IllegalArgumentException`, which escaped `put`, `queryCandidates`, `envelopeOf` and, for a relation
  other than a disjoint one or `geof:relate`, `queryMatches`.
  The `FILTER` spatial pushdown calls `put` and `queryCandidates` without a guard, so such a row, as the indexed or the
  query geometry, errored the query instead of being dropped as it is without the pushdown. The index now treats that
  exception like a parse error, the same change that fixes the NaN-endpoint ring, so the pushdown drops such a
  row as the plain `FILTER` does.

- **`NOW()` is one instant per evaluation on the windowed join with a static lookup.** On a query with a
  `[RANGE]`, `[SLIDE]` or `[TRIPLES]` window that joins stream patterns across arrivals (or aggregates) and has a static
  graph pattern, every row read the clock on its own and each later BIND or FILTER stage of the row read it again. The
  rows of one arrival carried different `BIND(NOW() AS ?at)` values, `GROUP BY ?at` and `SELECT DISTINCT` over `?at`
  kept one group or row per input row, and `BIND(NOW() AS ?at) FILTER(STR(?at) = STR(NOW()))` or a `HAVING` comparing
  `?at` with `NOW()` dropped every row. One evaluation, an arrival's rows over the window or one closed window under
  `EMIT ON_CLOSE`, now reads the clock once, as on the flat static-lookup and stream-only routes, and the next
  evaluation reads it again.

- **Arithmetic on `xsd:float` operands returns `xsd:float`, not `xsd:double` (`cqels-core`).**
  `+`, `-`, `*` and `/` with an `xsd:float` operand whose other operand is `xsd:float`, `xsd:decimal`
  or of an XSD integer type now return `xsd:float`, as SPARQL 1.1 §17.3 and XPath numeric type
  promotion define, so `DATATYPE(xsd:float(?a1) - xsd:float(?a2))` is `xsd:float`; unary `-` keeps
  `xsd:float` and `xsd:decimal` (an `xsd:decimal` operand gave `xsd:double`; one whose lexical form
  the exact decimal reader rejects, such as `"  3.5 "` or `"INF"`, still does). An `xsd:double` operand
  still gives `xsd:double`, and integer arithmetic and the other decimal arithmetic are unchanged.
  A comparison of an `xsd:float` operand with an `xsd:float`, `xsd:decimal` or integer operand now
  reads both as single-precision values, as the arithmetic does; with an `xsd:double` operand the
  comparison is unchanged. A float result of arithmetic, `ABS`, `CEIL`, `FLOOR` or `ROUND` reaches a
  result row, and a comparison with an `xsd:double` operand, as the double its decimal form denotes
  (`xsd:float("0.1") + xsd:float("0.2")` reaches the row as `0.3`). On a
  join of two streams, `DATATYPE` of a variable that an earlier `BIND` bound to such a float still
  reads `xsd:double`; `DATATYPE` of the expression itself reads `xsd:float`.

- **`recall_memory` and the `query` tool return a nested list or map of a row as JSON (`cqels-mcp`).**
  They wrote one in Java's `toString()` form, such as `"events": "[{timestamp=1000, subject=…}]"`, which
  no JSON parser reads; that made the events of a CEP match unreadable from `recall_memory`, while the
  `cqels://queries/{queryId}/results` resource returned them as JSON. Both now return the same row. The
  `natural` and `turtle` formats still print a nested value as text.

- **A two-stream join whose `STREAM` blocks hold several triple patterns no longer slows down steeply with
  the number of patterns and window elements.** Each arriving statement is now bound at its own
  pattern first, instead of the patterns being visited in written order with the join key unbound until the
  arriving statement's pattern is reached. Two star blocks of 3 and 10
  patterns on the join key, over 100 elements per stream, now cost about 2.8 million candidate tests in all
  when each step tests every buffered statement, and 5,852 once candidates are read from an index and
  searches are skipped when some pattern has no statement that could fill it; the previous
  search passed 4 million within its first 15 elements and grows with the cube of the element count.
  Solutions, their order, their bindings and their timestamps are unchanged.

- **A base direction is refused instead of misread.** `RdfMessageCodec` read `"x"@ar--rtl` as a literal with the
  language tag `ar--rtl`; it is now a parse error, and a literal with such a tag is not written (CQELS4J#133).
- **A deeply nested triple in an RDF Message is refused.** RDF4J's IRI encoding of a triple
  (`urn:rdf4j:triple:<base64>`) was read at any depth: one 10 deep or more could be written into a checkpoint
  that cannot be restored, and one 20,000 deep overflowed the stack of the reader. A malformed encoding is now an
  `RDFParseException`.
- **A line of an RDF Message cut short inside a term is an `RDFParseException`.** `<u:s> <u:p> _:` was an
  `ArrayIndexOutOfBoundsException`.
- **Two blank nodes of an RDF Message are never written as one.** `RdfMessageCodec.writeNQuads` gave blank nodes whose
  ids differ only as `a-b` and `a2db` do the same label, so a reader saw one node.

- **A variable repeated within one stream triple pattern is one term on every route.**
  `STREAM S { ?s ex:p ?s }` over an element holding one statement bound `?s` to the object, whatever
  the subject was, under every window but a directional one; it now matches only a statement whose
  subject is its object. Also fixed: `?s ?s ?o` over a one-statement element where each
  arrival is matched on its own (as under `[NOW]`), `?s ?p ?p` there and in the parallel join (from
  four distinct subjects), and all three in the event patterns of a CEP query.

- **A CEP event pattern reads a constant by the spec's "Constant matching" rule.** A name
  under the default prefix (`PREFIX :`, as in `?e1 :p :o`) was never expanded, so the pattern matched
  nothing. A literal, number or boolean object without a colon was taken for a variable:
  `?e1 ex:p "x"`, `"x"@en`, `1` and `true` matched an event with any object. A literal with a colon
  in it (`"x"^^ex:d`, `"a:b"`) matched nothing. An IRI constant also matched a literal holding the
  same text. Literals, IRIs and prefixed names are now compared by RDF term equality, and bare
  numbers and booleans by lexical form (a boolean in either case), in single- and multi-pattern
  events, negated events and events with FILTERs.

- **A name under the default prefix matches only its IRI in a stream pattern.** Under
  `PREFIX : <http://e/>`, the constant in `?s ex:p :x` also matched a literal or a blank node whose
  text is `http://e/x`, and a subject `:x` a blank node with that label, on every single-stream,
  windowed-join and two-stream route. It is now compared by RDF term equality, as `ex:x` and
  `<http://e/x>` already were. With no `PREFIX :`, `:x` is left as written and no longer matches the
  literal `":x"`. On the TrieGS route (`cqels.join.triegs`, off by default) such a constant no longer
  makes a query ineligible.

- **A row an `OPTIONAL` block does not match no longer has a column named after a literal in the block.**
  With `OPTIONAL { ?s ex:k "x" . ?s ex:l ?l }`, `SELECT ?v` gave `{v=v}` for a matched row and
  `{"x"=null, v=v}` for an unmatched one, under every window. The same held for `'x'` and `"x"@en`. All
  other columns are unchanged. Two outputs that compare whole rows can give fewer rows: `Istream` no longer
  reports a row as new when only this column told it from one of the previous evaluation, and `ORDER BY ... LIMIT`
  under `[NOW]` no longer emits a top-K again when only this column changed. The top-K change holds for a number or boolean in the
  block too (`1`, `true`), whose column the projection dropped from the rows. A query definition built in code
  with no SELECT list showed that column (`1=null`) and no longer does.

- **A CEP match over a directional window carries its anchor and window (`cqels-mcp`).** Over
  `[FUTURE …]` or `[PAST … FUTURE …]` with a `STEP` shorter than the window, a match that lies in several
  windows is reported once per window, and the copies were identical rows. `@match` now has `anchor`,
  `windowStart` (inclusive) and `windowEnd` (exclusive), in epoch milliseconds: a window anchored at `a`
  holds the events with `a − past < t ≤ a + future`, so `[FUTURE 10s]` anchored at 0 reads `windowStart` 1
  and `windowEnd` 10001. A match over a `[RANGE]` window has none of the three.

- **A Delta ASP aggregate element takes `-X` and other arithmetic terms (`cqels-asp`).**
  `S = #sum{-X : a(X)}` and `#sum{X : a(X); -X,b : a(X)}` were parse errors (`mismatched input 'X'
  expecting NUMBER`), although `p(-X)` and `Y = -X` parsed. The grammar took an aggregate element's terms
  from ASP-Core-2.01c's basic terms (a constant, a string, a variable or a signed number), so `-` was
  accepted before a number only. An element's terms are now ordinary terms, as in ASP-Core-2.03c and gringo:
  `-X`, `X+1` and `f(X)` there mean what they mean in an atom, so `#sum{-X : a(X)}` over `a(1). a(2).` is
  `-3`. The terms an element took before parse to the same terms as before. An interval in an element term,
  such as `#sum{X..3 : a(X)}`, is refused with an `UnsupportedOperationException`, because it is not expanded
  into one tuple per value.

- **`solve` with `maxModels: 0` returns all answer sets, up to a cap of 1000 (`cqels-mcp`).**
  `maxModels` went straight to `Stream.limit`, so `0` returned `{"answerSets": [], "count": 0}` for a
  satisfiable program, which reads as unsatisfiable, and `-1` failed with the bare message `solve error: -1`.
  `0` now means all answer sets, as `-n 0` in the Delta CLI, up to a server cap of 1000. When the cap stops the
  enumeration, the JSON result adds `"truncated": true` and `"cap": 1000`, and the `natural` format says so in
  its first line. A negative `maxModels` is refused with `maxModels must be >= 0`. An omitted `maxModels` still
  returns one answer set, and an explicit positive value is not capped. The schema and the README say so.

- **CypherQL accepts `s`, `m`, `h`, `d` and `ms` as names.** A duration
  unit was lexed as a unit token everywhere, so `RETURN COUNT(x) AS d`, a node
  variable `(d)`, a stream `FROM STREAM s [NOW]`, a label, relationship type or
  property key spelled like a unit failed with "expecting {OPTIONAL, IS,
  IDENTIFIER}", although CQELS-QL accepts the same stream. A unit is now a unit
  only after the number of a window or `CACHE` duration (`[RANGE 10s]`,
  `[SLIDE 10s STEP 5s]`, `CACHE 5m`) and an ordinary name elsewhere. The other
  keywords, including the stream ones (`STREAM`, `WINDOW`, `GRAPH`, `RANGE`,
  `STEP`, `NOW`, `DEPTH`, ...), stay reserved.

### Changed

- **A checkpoint contributor can refuse its blob at recovery, and an unregistered query's contributor
  leaves the engine (`cqels-core`, `cqels-engine`).** `StateSnapshotContributor` gains a
  `default` method, `acceptsState(byte[] blob)`, which returns `true`, so existing contributors behave
  as before. Recovery asks each registered contributor that has a blob in the loaded checkpoint about
  that blob before it restores any. A refused blob, or an `acceptsState` that throws a `RuntimeException`, counts as a missing blob:
  the checkpoint does not cover that contributor, so recovery replays the journal from its start, or
  fails closed when the journal prefix was truncated, and no contributor is restored. With replay
  disabled, the accepted blobs are restored and a refused one is not. Blobs are restored only into the
  contributor instances registered when recovery began; a contributor registered during recovery under
  the same id gets none. `unregisterQuery`, and a registration whose `execute()` throws, now remove the
  query's contributor, so later checkpoints carry no blob for it; `stop()` still keeps every
  registered contributor's blob in its final checkpoint.

- **A push made after `stop()` has begun is refused (`cqels-engine`).** `DataStream.tryPush`
  and `advanceTo` return `false` and `push` drops the element; nothing is journaled. `tryPush` and
  `advanceTo` used to return `true` for an element the stopping engine dropped. A push or an
  `ingestBatch` made from inside a push, batch or query registration that was admitted before `stop()`
  began is part of it and is not refused.
- **`stop()` can take up to 30 seconds, and can skip its final checkpoint, while a subscriber holds
  undelivered elements (`cqels-engine`).** Before the final checkpoint `stop()` waits for every
  element already handed to a subscription of a stream or of a query's results, whether or not that
  subscriber keeps checkpointed state. A subscriber that has stopped requesting (paused or bounded
  demand) never drains its queue, so each `stop()` of that engine waits the full 30 seconds and writes no
  final checkpoint; the previous checkpoint stays valid and the next start replays from it. A subscriber
  that cancels with undelivered elements while the stop waits also makes it skip the final checkpoint.
  This concerns code that subscribes through `ReactiveStreamEngine` with limited demand; the listeners
  `CQELSEngine` registers request without limit.

- **Dictionary compaction inside the TrieGS route (`cqels-engine`).** Before an arrival's
  eviction, the route rebuilds its dictionary and maintainer from resident records and pinned query
  constants when dead terms reach `max(live + windowRecords, compactMinTerms)`. Surviving terms keep
  their lifted row values; a term removed by a successful compaction takes a new first-seen spelling
  when re-interned, observable in RDF-star row strings. `cqels.join.triegs.compact` defaults to `true`;
  `cqels.join.triegs.compactMinTerms` defaults to 4096 (positive integers only). Both are read per
  registration. A failed rebuild logs one WARN and disables compaction for that query while the arrival
  continues on the old state. The TrieGS route stays off by default.

- **The TrieGS route's `Istream` skips netting where no two answers can share a row
  (`cqels-engine`).** With `cqels.join.triegs` on, an `Istream(...)` query's new answers whose values
  are all IRIs or blank nodes are emitted straight from the epoch's delta, and its lost answers build no
  rows: the maintainer reports each changed answer once, and such answers convert to distinct rows.
  Answers with a literal or RDF-star value, whose row values can coincide (`"1"` and `"01"` as
  `xsd:integer`), are still netted per converted row, now under a key with an ordered hash. The rows are the
  same bags as before this change, so they keep the compiled-route parity and the documented exceptions in
  `TrieGsRoute`; their order within one evaluation, which was already unspecified, can differ from before.
  The route stays off by default.

- **The TrieGS route's predicate filter (`cqels-engine`).** Off-query statements are dropped at
  arrival before their terms are encoded or lifted; every element still occupies its window slot, even
  when none of its statements are retained.
  The first-seen spelling of a term is now its first retained (on-query-predicate) spelling; an unsupported
  term carried only by a dropped statement no longer fails the query. The retained vocabulary (dictionary
  and lifted values) no longer grows with off-query statements. The route stays off by default.

- **The TrieGS route's per-arrival work (`cqels-engine`, `cqels-core`).** With `cqels.join.triegs`
  on, an eligible query's rows are read by one pass over the maintained answers (or, for `Istream`, the
  epoch's delta) instead of a decoded and sorted copy. Each term is lifted to its row value once and kept by
  id. A row is a compact unmodifiable `Map`. Each arrival is read and encoded once, when it arrives, and its
  encoding stays with that occurrence in the window, so its eviction re-encodes nothing and the window is not
  copied. The rows are bag-equal to the compiled route's with the documented exceptions in `TrieGsRoute`.
  One of them is now documented and made consistent: the route reads each arrival's payload (and timestamp)
  once, when it arrives, while the compiled route re-reads resident payloads at every evaluation, so an
  element whose payload changes while it is in the window differs. Before, the route read the payload at
  arrival and again at eviction; now an eviction deletes exactly what its arrival inserted. The order of
  the rows within one evaluation, which was already unspecified, can differ from before.
  `WindowEviction.evictExpiredElements` gains an overload that reports each element it evicts; the existing
  method is unchanged. The route stays off by default.

- **`SELECT DISTINCT` de-duplicates each evaluation.** `DISTINCT` now follows SPARQL 1.1
  §15.3: it removes duplicate solutions from one evaluation's solution sequence, and the route's
  output operator decides what is reported. These routes change when the query has no
  `ORDER BY` / `LIMIT`: the windowed hash join (a variable-predicate pattern, a single
  property-path pattern such as `?x ex:p+ ?y`, a one-stream multi-pattern or self join), its
  aggregates evaluated on every arrival (for example under `EMIT ON_UPDATE`, or over a join under a
  bare `[RANGE d]`) and the composed windowed lookup (a
  join beside a static graph pattern). Through 2.0.0-alpha.22 they de-duplicated over the query's
  whole life: a row was never reported again, even after it had left the window and recurred, and
  the seen-set grew without bound. (An aggregate evaluated once per closed window de-duplicates
  each closed window; that change is the `HAVING` / `[SLIDE]` entry's, not this one's.) Each evaluation now reports its own distinct
  rows, so `SELECT DISTINCT ?v` over `[RANGE 2s]` with
  `10 @0, 10 @500, 20 @1000, 30 @1500, 10 @3600, 40 @3700` reports
  `[10] [10] [10,20] [10,20,30] [10] [10,40]` per arrival instead of `10, 20, 30, 40`. On those
  routes `UNION` / `OPTIONAL` / `FILTER NOT EXISTS` now run inside the evaluation ahead of
  `DISTINCT`, as they already did with `ORDER BY` / `LIMIT`; a `SELECT DISTINCT` with a `UNION` on
  the windowed hash join used to report nothing at all, and now reports each evaluation's rows. A
  `DISTINCT` query whose `WHERE` has no stream pattern (`BIND`- or `OPTIONAL`-only) also changes,
  under `[NOW]` and under a window: it de-duplicated over its whole life, and now takes the
  per-arrival scope below, so `SELECT DISTINCT ?v … [NOW] WHERE { BIND(1 AS ?v) }` reports `1` on
  every arrival instead of once. (A `UNION`-only `WHERE` with an arm nothing anchors is refused
  when it is parsed, with or without `DISTINCT`.)
- **Two cases keep a wider scope than one arrival's evaluation.** The per-arrival windowed
  routes (a fixed-predicate single pattern, with or without a static lookup, under `[RANGE]`,
  `[SLIDE]` or `[TRIPLES n]`) report each arriving solution, the `Istream` of the window, so
  `DISTINCT` there is `Istream(DISTINCT(W))`: a row is reported when it enters the window and not
  again until every occurrence of it has left, as before (`10, 20, 30, 10, 40` above). Whether
  those routes' default output changes is tracked separately. The `[NOW]`
  `DISTINCT … ORDER BY … LIMIT` query keeps its continuous top-K across arrivals and re-emits it
  only when it changes. Also unchanged: every other `[NOW]` query whose `WHERE` has a stream pattern, `[NOW]` `GROUP BY` folds, queries
  that already carried `ORDER BY` / `LIMIT`, the routes that refuse `DISTINCT`, and CypherQL
  `RETURN DISTINCT`.

- **The `Istream(...)` refusals name the fixed remedy of their reason.** They no longer compile and assemble up to 128 rewritten copies of the
  refused query to pick remedies, which cost several milliseconds per refused registration or
  validation. The remedy follows the reason the message gives: remove `SELECT DISTINCT`; make `HAVING`
  read only the SELECTed aggregate and projected `GROUP BY` variables, or remove it; project the
  `GROUP BY` variable an `ORDER BY` reads; do not set `cqels.aggregates.incremental` to `false`. For a
  composed pattern or another aggregate shape the
  message says that the construct cannot be kept by one change, and offers removing it. A query with a
  `UNION` over a `STREAM` arm is no longer told to remove the refused construct, which does not make it
  run. (The `LATENESS` refusal these remedies also served is gone: `LATENESS` runs behind the
  event-time reorder stage.) The wording of these messages changed.

- **Embedding-provider discovery skips unconfigured providers.** A
  provider whose `isEnabled()` is false is passed over with an INFO line, so
  the bundled HTTP provider without a URL leaves the hashing fallback in
  place. A provider jar built against the SPI before `id()` was added is
  skipped as unloadable instead of failing startup.

- **Windowed RETE reasoning is 4.7–21× faster, and its per-element cost no longer grows with the window.**
  A beta-memory bucket copied itself on every insert and again on every eviction, and the RDFS instance patterns
  put the whole window in one bucket. On `OntologyStreamReasoningBenchmark`, 5× the window now costs about 1.2–1.4×
  throughput instead of about 4×, and allocation per arrival dropped from up to 12 MB to about 100 KB.

- **A single-pattern aggregate over a bare `[RANGE d]` reports one row per closed window, whatever
  its shape.** The `[RANGE d]` default is on close: one row per tumbling window of `d` (one
  per group with `GROUP BY`), when the window closes. That held only for the shapes the incremental
  aggregate route takes. A shape it declines ran on the windowed hash join and re-evaluated the last
  `d` on every arrival: more than one aggregate, a function other than `COUNT` / `SUM` / `AVG` /
  `MIN` / `MAX`, an aggregate only in `HAVING`, an argument no solution can bind, an `ORDER BY` over
  an unprojected variable, `OPTIONAL` / `FILTER NOT EXISTS`, or
  `-Dcqels.aggregates.incremental=false`. Each of them now runs once per closed window on the
  windowed hash join and reports exactly what the same query with `EMIT ON_CLOSE` reports; `HAVING`,
  `ORDER BY` / `LIMIT` and `SELECT DISTINCT` apply within each window. Over arrivals 1 @0, 2 @500,
  3 @1500, 4 @2600 and 5 @5000 ms, `SELECT (COUNT(*) AS ?c) (SUM(?v) AS ?t)` over `[RANGE 2s]`
  reports `3/6 1/4 1/5` (the last window once the source completes or a later punctuation closes
  it), where it reported `1/1 2/3 3/6 2/7 1/5`. `SELECT DISTINCT` over a
  single-pattern aggregate under a bare `[RANGE d]`, refused before when the incremental route took
  the shape, is now evaluated the same way. An aggregate over several stream triple patterns or
  beside a static graph pattern keeps its per-arrival default under `[RANGE d]`, and so does
  `[TRIPLES n]`.

- **`ReasoningService` reasoning is 2.9–9.5× faster per event and 1.8–5.7× faster over sliding windows.**
  Each statement's rule consequences are kept as a template over the terms the built-in rules cannot tell apart
  (terms outside the schema and the RDF, RDFS, OWL and XSD vocabularies), so a statement shaped like an earlier one
  is filled from its template instead of re-running the rule fixpoint. Output, its order and its multiplicity are
  unchanged. Templates stay off when custom rules are configured.

- **Breaking: a single-stream query whose `WHERE` has only `UNION` arms with a subject nothing binds is
  refused when it is parsed (`cqels-core`).** A `UNION` arm is evaluated by looking each of its
  triple patterns up by subject, so each subject must be a constant or a variable bound by a `BIND` above
  the `UNION`, by an `OPTIONAL` with a triple pattern or a `UNION` arm above it that is itself anchored,
  or by another pattern of the arm; an `OPTIONAL` with no triple pattern, such as
  `OPTIONAL { BIND(ex:s1 AS ?c) }`, binds nothing here. In a `WHERE` with no stream pattern and no plain
  triple pattern outside its `UNION` arms (triples inside an `OPTIONAL` or a `FILTER [NOT] EXISTS` do not
  count), over one `FROM STREAM`, with a `FROM` graph or none, an arm with a pattern whose subject nothing
  binds matched nothing whatever the stream or the repository held, and none of its triples was matched
  against the stream. `WHERE { { ?c ex:speed ?v . } UNION { ?c ex:angle ?v . } }` registered and answered
  nothing, on every window, with or without `DISTINCT`; it is now refused. One such arm refuses the query
  even when another arm answers: `OPTIONAL { ?c ex:angle ?a . } { ?c ex:speed ?v . } UNION
  { ex:s2 ex:angle ?v . }` reported the second arm's rows and is now refused.

- **A `FILTER NOT EXISTS` keyed on a prefix `BIND` target that a `UNION` arm reads now registers
  with the key left out of `SELECT`.** `STREAM S { ?c ex:speed ?v . } BIND(?c AS ?cc)
  { ?cc ex:kind ?k . } UNION { ?cc ex:alt ?k . } FILTER NOT EXISTS { ?cc ex:banned true }` with
  `SELECT ?v` was refused at registration, because no route put `?cc` in the row; the row now
  carries it, so the query is accepted and answers the rows of its `SELECT ?v ?cc` twin less
  `?cc`.

- **The `cqels-mcp` OCI image drops the High-severity libbrotli1, snappy-java and lz4-java findings that
  2.0.0-alpha.22's image carried.** The base moves to the current `eclipse-temurin:17-jre`
  (17.0.21_9-jre, Ubuntu 26.04), which ships libbrotli1 1.2.0-3ubuntu0.1 and zlib1g 1:1.3.dfsg+really1.3.1-1ubuntu3.2.
  snappy-java moves from 1.1.10.5 to 1.1.10.9 and lz4-java from 1.10.1 to 1.11.4. The root pom now manages
  both. The published Maven jars never contained the base-OS packages.

- **A CypherQL query must end after its last clause.** Text after `RETURN` / `ORDER BY` /
  `LIMIT` used to be ignored silently, so an unsupported `SKIP` or `UNION`, or an `OPTIONAL MATCH`
  written after `RETURN`, ran as if it were absent. It is now a syntax error. One trailing `;`
  is still accepted.
- **The MCP server no longer calls Cypher "MATCH/RETURN only" or "not openCypher".** The
  server instructions and the bundled syntax cheatsheet describe CypherQL as a dialect that
  follows openCypher where it implements a clause and list what it supports; the
  `register_stream_query` descriptions call it openCypher-like.

- **A CypherQL comparison no longer compares with the text of its right side.**
  `a.age > b.age` compared `a.age` with the text "b.age", and `p.status = active` with the text
  "active". A bare name on the right is now a variable, refused when no pattern binds it; quote
  text (`'active'`). A parameter, function call, arithmetic, parenthesised expression, list or
  map on the right, and `IN` without a list literal, are refused when the query is parsed.
  `x = null` and `x <> null` are now unknown, as in openCypher, and keep no row: they compared
  with the text "null". Write `x IS NULL`. An `IN` list element that is not a literal
  (`b.name IN [a.name]`, `[active]`) is refused instead of compared as text, and a `null` element
  makes a non-matching `IN` unknown.
- **CypherQL `CONTAINS` / `STARTS WITH` / `ENDS WITH` need two strings.** On a number or
  boolean they are now unknown, as in openCypher: `n.age CONTAINS '3'` used to match the number's
  text.

- **Breaking: an aggregate without `GROUP BY` over a `WHERE` with no stream pattern is refused at
  registration (`cqels-core`).** Over one `FROM STREAM` with a `[RANGE ...]`, `[SLIDE ...]` or
  `[TRIPLES n]` window, or a past-only `[PAST ...]` or `[TRIPLES PAST n]` window, a `WHERE` with no triple pattern matched against the stream and no static graph
  pattern (only `UNION` arms, `OPTIONAL`, `BIND` or `FILTER` blocks) is evaluated once per arrival, and an
  aggregate without `GROUP BY` was never computed over it: `SELECT (COUNT(*) AS ?n) ... WHERE
  { { ex:s1 ex:speed ?v . } UNION { ex:s2 ex:angle ?v . } }` registered and reported, for each solution of
  the `WHERE` (none when it has no solution), an empty row without `?n` (one empty row under `SELECT DISTINCT`,
  and no row under a `HAVING` on the aggregate), with every aggregate function. It is now refused, as its `EMIT ON_CLOSE` and `EMIT ON_UPDATE` forms
  already were.

- **The static-side spatial lookup keeps its index across subscriptions, and a rebuild parses only the geometries a commit added.**
  A compiled query's index over its static `geof:` geometries (cqels/CQELS4J#97) used to be rebuilt, with every
  geometry parsed again, on each subscription of the query's result flux, because the lookup could not see commits
  made between subscriptions. Commits are now counted per store from the moment the lookup is planned, by one
  listener per `NotifyingSail` that is never detached and holds nothing but its counter. A re-subscription with no
  commit since the last build reuses the index, and a commit made while nothing is subscribed is still seen at the
  next probe. A rebuild after a commit still rescans the indexed predicate, but parses only the statements added
  since the last build. Measured with the GeoSPARQL query benchmark at 100,000 static geometries, with a
  cold result flux re-subscribed every 50 arrivals:
  - `geof:distance` over points: about 3,900 elements/s instead of 250, the rate of a registered query;
  - `geof:sfWithin` over squares: about 3,400 instead of 135;
  - with one commit before every 50 arrivals: about 350 instead of 250 (points) and 290 instead of 130 (squares).

  `CompiledQuery.getStaticSpatialLookupStats()` also reports `parsedGeometries`.

- **The per-arrival windowed join runs a FILTER over one stream triple pattern once per arriving
  statement.** When a `[RANGE]`, `[SLIDE]` or `[TRIPLES]` window is joined per arrival, a
  top-level FILTER conjunct (an operand of `&&`, or a whole FILTER) that reads only the variables of
  one stream triple pattern is now evaluated on each statement as it arrives, instead of on every
  joined row of every evaluation, and a statement it rejects joins nothing through that pattern. The
  statement still holds its slot in the window, and every evaluation's rows and their order are
  unchanged. A geo FILTER's calls no longer grow with the window: on the per-arrival geo join
  benchmark at a 1k window, 2,000 elements take 0.51 s instead of 6.1 s with
  `geof:sfWithin` and 0.50 s instead of 2.8 s with `geof:distance`. Not applied to a query with a
  static graph pattern, an OPTIONAL or UNION block, a property path, or a call to `NOW()`,
  `RAND()`, `BNODE()`, `UUID()`, `STRUUID()` or an extension function (an XSD cast included) in
  any expression, nor to a conjunct that reads a BIND target or a variable another pattern has as
  its object. `-Dcqels.join.arrivalFilters=false` turns it off.
- **The windowed join's cross-product cap counts the join those FILTERs leave.** Its result
  cap and search budget counted the join before every FILTER. A query that failed with "windowed
  hash join produced more than N intermediate bindings" only because of rows such a FILTER removes
  now answers, and the message names the FILTER conditions that run first.

- **`geof:` functions no longer parse and validate the WKT of their arguments on every call.** A label is
  now read once and kept together with what it reads to, type errors included (`GeoValue`). A query's constant
  `geof:` arguments are read when the call is first evaluated and stay with the call
  (`GeoSparqlFunctions.CallSite`); other labels go into a bounded cache. A plain `POINT(x y)` is read without a WKT
  parser. The Simple Features relations (`geof:sfEquals` … `geof:sfOverlaps`) apply RDF4J's own DE-9IM tests to the
  kept geometries, and decide two cases without a full relate: a pair whose envelopes do not meet, and a point against
  a valid area. Results and type errors are unchanged. That was checked against RDF4J's path on boundary points,
  holes, touching and invalid multipolygons, collections and antimeridian inputs; antimeridian inputs stay on
  RDF4J's path. `sfWithin` of stream points against a constant 64-vertex zone went from about 123 k to 1.49 M
  elements/s, and allocation per element from 34 KB to 2.5 KB.

- **The docs now say that a directional window is not flushed at source completion, and how to close it.**
  On a finite stream a `[PAST d FUTURE f STEP s]` / `[FUTURE ...]` window on the SPARQL routes whose end the
  watermark has not passed never closes, so its close-time rows are not emitted (with the default on-close
  emission that is the window's whole output; with `EMIT EARLY_AND_FINAL` only the final row; with
  `EMIT ON_UPDATE` nothing). A legacy on-close `[RANGE d]`, `[RANGE d STEP s]` or `[SLIDE d STEP s]` aggregate
  flushes its open windows when the source completes. The behaviour is unchanged and deliberate.
  `DataStream.advanceTo(t)` closes them without an element, and a later "closer" element works too.
  `CQELS-QL_FUTURE_WINDOWS.md` states it in its end-of-stream section, and the syntax cheat sheet where
  directional windows are introduced.

- **A JSON query definition refuses a bare `True`, `False` or other mixed-case spelling of
  `true`/`false` as a triple-pattern term.** A bare word is a variable in a JSON definition,
  but such a term used to match the boolean literal on the per-arrival route, the static lookup and the
  windowed join, and was a variable on the temporal join. Parsing the definition now fails with
  `ambiguous term "True" in a triple pattern: write true for the boolean constant, or ?True for a
  variable`. `true`/`TRUE` and `false`/`FALSE` stay boolean constants and `?True` is a variable on
  those four routes. A `CqelsQueryDefinition` built in code has no such check: its bare `True` is now
  read as a variable, so write `true` or `false` for the boolean constant.
- **A prefixed name whose prefix is a keyword no longer follows a path modifier without a space.**
  `?x ex:p?graph:y` and `?x ex:p ?graph:y`, with `graph:` (or `from:`, `order:`, `select:`,
  `filter:` or another newly admitted keyword) declared as a prefix, used to parse as the path `ex:p?`
  to the prefixed name `graph:y`, because `?graph` was refused as a variable. `?graph` is now the
  variable and the leftover `:y` is a syntax error, as it has been for every other prefix (`?foo:y`)
  since a variable became one token. Write `?x ex:p? graph:y` with a space after the modifier
  for the path.

- **Point tests against a shared area take no lock.** The point-in-area test added earlier in this same
  release used JTS's `IndexedPointInAreaLocator`, whose index takes a monitor on every query, so threads testing
  points against one prepared area, such as a zone literal that several threads, queries or engines share, waited on
  each other. A lock-free index of the area's segments now gives the same locations. A pre-parsed `sfWithin` of a
  point against a 64-vertex zone costs about 17 ns per call at 10 threads, against 454 ns with JTS's locator.

- **Evaluating a FILTER, BIND or HAVING expression no longer allocates for a level of the expression that has a single operand, and no longer re-reads the text of its variables and literals, on every row.**
  `ExpressionEvaluator` walked seven precedence levels per expression and asked each for its operands through
  parser accessors that build a list per call; a variable read rebuilt its name, and a literal its value, from the
  query text every time. A level with one operand now reads it directly, and an evaluator keeps each variable's name
  and each literal's value for as long as it lives: one query on most routes, one batch on the routes that create
  an evaluator per batch. Results, evaluation order and type errors are unchanged; a literal now evaluates to the
  same `Literal` instance on every row an evaluator sees instead of an equal new one. Levels with an operator,
  function calls and IRI terms still walk the parse tree on every row, and levels with two or more arithmetic
  operands still build a list of their operators. In a JDK 17 microbenchmark on one ARM machine,
  evaluating `?g` went from 136 ns and 936 B to 32 ns and no allocation, and `?sp > 10` from 348 ns and 1.7 KB to
  97 ns and 111 B; on ten threads the two went from 2.0x and 1.7x the one-thread throughput to 10x and 9.4x.

- **A windowed aggregate or a per-arrival windowed join with a FILTER or BIND no longer sets up its expression evaluator again for every element.**
  The single-pattern windowed aggregate and the per-arrival `[RANGE]` / `[TRIPLES]` join evaluated BIND and FILTER
  with a new `ExpressionEvaluator` per element or per arrival, so what the evaluator keeps per expression node was
  rebuilt each time: variable names, literal values and, above all, the parsed constant geometry of a `geof:` call.
  The route now creates one evaluator when the query is executed. Results are unchanged, and `NOW()` is still one
  clock read per batch. `SELECT (COUNT(?v) AS ?n) ... [RANGE 1s STEP 1s]` over one position pattern with
  `FILTER(geof:sfWithin(?g, <64-vertex polygon>))` went from 3.3 to 1.2 µs and from 8.3 to 3.4 KB per element; the
  same query with `?v != ex:none` gained 7 %. The per-arrival join saves about 1.2 µs per arrival with that polygon:
  16 % on a ten-element window, within measurement noise from a hundred elements up.

- **`Istream` and aggregates under `[NOW]`, and the windowed join with a static graph pattern, no longer set up an expression evaluator for every stage of every arrival.**
  Some routes assemble their BIND, FILTER, `OPTIONAL` and `FILTER NOT EXISTS` stages over each arrival's rows:
  `Istream` and aggregates under `[NOW]`, the windowed join with a static graph pattern under `Istream`, an aggregate
  or ORDER BY / LIMIT / DISTINCT, and a stream-only windowed join whose `OPTIONAL`, `UNION` or `FILTER NOT EXISTS` runs
  in the batch. Each stage created a new `ExpressionEvaluator` per arrival, so what the evaluator keeps per expression
  node was rebuilt each time: variable names, literal values and the parsed constant geometry of a `geof:` call. These
  routes now create one evaluator when the query is executed, as the in-batch BIND and FILTER already do, and the
  per-arrival `[NOW]` fold uses it for its SELECT expressions and one more for HAVING. Results are unchanged, and
  `NOW()` is still read once per arrival. `SELECT Istream(?v ?t) ... [NOW]` over two stream patterns and a static
  pattern with `FILTER(geof:sfWithin(?pt, <64-vertex polygon>))` went from 6.0 to 5.35 µs and from 17.2 to 15.7 KB per
  element (+12 %); the same query without `Istream`, which assembles its FILTER once, did not move. A `[NOW]`
  `GROUP BY` with a SELECT expression and a HAVING went from 2.50 to 2.15 µs and from 7.6 to 5.7 KB per element
  (+16 %). Aggregates that fold a window keep one evaluator per evaluation for their SELECT expressions and HAVING:
  reusing it there measured within 1 %.

- **The cqels-s2 README and the root module blurb describe the module as it is.** They had still
  described a lexical-only, in-memory index. They now cover the lexical, vector and hybrid modes and their
  score scales, the durable index and its identity stamp (checked on reopen, with the delete-and-rebuild
  remedy), statement-key upsert and delete, the `EmbeddingProvider` SPI with the hashing and HTTP providers
  and every `CQELS_S2_EMBEDDING_*` setting, and the real scope of `SparqlSemanticSearchBridge`. Documentation
  only; no behaviour change.

- **Breaking: under `LATENESS d`, `d > 0`, the incremental aggregate drops an element more than `d` late even
  while its window is open (`cqels-core`).** This is the single-stream aggregate the incremental route
  folds on close: one `COUNT` / `SUM` / `AVG` / `MIN` / `MAX` over one stream triple pattern, over `[RANGE w]` or
  `[SLIDE w STEP s]` without `EMIT ON_UPDATE`. It used to admit a late element into every one of its windows
  that was still open; an element that lies in a window was reported only when all of its windows had already
  closed when it arrived, and never when it was admitted into an open one (for an element in no window, see
  *Upgrade notes*). Write `m` for the largest event time the
  stream has shown before the element (elements and `advanceTo`). The element is now admitted iff its event time is
  above `m − d − 1`; any other element is dropped from all of its windows, open or closed, and reported once
  against `m − d − 1`, the rule the single-stream queries behind the event-time reorder stage follow under the same
  budget. Windows close where they did, at `m ≥ a + w + d + 1` for `[a, a + w)`. Example:
  `SELECT (SUM(?v) AS ?s) … [RANGE 2s LATENESS 1s]` over `10@0`, `30@1500`, `5@100`, `40@4500` gave the rows
  `45`, `40`; now `5@100` is dropped and reported against `499`, and the rows are `40`, `40`. The rules per route
  are the table *Late elements per route* in `CQELS-QL_SPEC.md`.

- **A windowed query whose evaluation exceeds `cqels.join.crossProductCap` or `cqels.path.workBudget` keeps
  running.** That evaluation is skipped: it emits no row, never part of its answer, and the query
  answers again once the oversized content has left its window. Until now the error reached
  `QueryResultListener.onError` and ended the query for good, also for later elements far under the bound.
  This applies to the windowed hash join (per arrival and once per closed window, with or without a static
  graph pattern) and to the directional replay over two or more stream patterns. For a query registered
  with `registerCqelsQuery`, each skip is counted by `CQELSEngine.skippedEvaluationCount(queryId)` and
  reported to a listener set with `CqelsQueryOptions.onSkippedEvaluation` (a `SkippedEvaluation` with the
  query id, the bound as an `EvaluationBound`, the evaluation's event time and the message); for a compiled
  query registered with `registerQuery`, only an observer set with
  `CompiledQuery.setSkippedEvaluationObserver` is told. Skips are logged at WARN the first time for a query
  (the per-arrival routes' two bounds each once), then at DEBUG. The elements the per-arrival routes drop
  over their bounds are now counted and reported the same way. Still ending the query: the static pattern's
  work bound on the composed windowed lookup, the static patterns of `OPTIONAL`, `UNION` arms and
  `FILTER EXISTS` / `FILTER NOT EXISTS`, the multi-stream temporal join's bounds, and CypherQL's bounds.

- **The docs now say that `AspWritebackPolicy` can deny the first writeback after JVM start.** On a slow
  or loaded host the first solve can exceed the default 500 ms budget, and the writeback is denied and not
  retried. The behaviour is unchanged and deliberate. Where the first writeback matters, pass a larger budget
  to the 4-arg or 5-arg constructor. `CQELS_ASP_STREAMING.md` states it with the fail-closed rules.

- **BREAKING: a CEP query over MCP returns the variables it selects (`cqels-mcp`).** The row of
  a query registered with `cep: true` was the whole match, `{start, end, events, named, run}`, whatever
  the `SELECT` list said, and a `BIND` was not evaluated. The row is now the `SELECT` variables in list
  order, plus one key, `@match`, with the match's `start` and `end`:
  `{"s1": 132, "s2": "…#Braking", "@match": {"start": 1000, "end": 2000}}`. A variable binds from the
  first event its `SEQ` argument consumed (with `?e1+`, the first `?e1` event); when that event holds
  several candidates and a `FILTER` over two arguments is checked at that argument, from the candidate
  the `FILTER` accepted. The arguments bind in `SEQ` order, so a variable of two arguments has the later
  one's value. A negated argument and a skipped optional argument bind nothing: their variables are
  `null` unless another argument binds them. `BIND` is evaluated over the variables of the match, and one
  whose target is a variable of a `SEQ` argument's patterns or of an earlier `BIND` is refused, as in every
  other query; a
  value has the form it has in every other continuous query's row (a numeric literal is a JSON number).
- **BREAKING: a `cep: true` query with an aggregate, `GROUP BY`, `HAVING`, `DISTINCT`, `ORDER BY` or
  `LIMIT` is refused (`cqels-mcp`).** Each of these was parsed and ignored in such a query. So was
  an aggregate in a `BIND`; an aggregate in a `FILTER` over a matched event's variables rejected every match,
  and was ignored elsewhere. `register_stream_query`
  now refuses the query and names the clause. A procedure of kind `cep` saved with `save_procedure` registers
  through the same path: `run_procedure` refuses the same queries, and the rows drained for it have the
  new shape.
- **The CEP syntax reference describes what a CEP query returns.** It said that a
  `BIND(?e1 AS ?v)` is needed to project from a CEP query, while no entry point evaluated the `SELECT`
  list or a `BIND`. It now gives the binding rules above and what each entry point returns.

- **A two-stream join whose `STREAM` blocks hold several triple patterns now finds each pattern's candidates
  through an index over the buffered statements instead of testing every buffered statement.** A
  buffered statement is held under its terms at the positions where a later search step finds that pattern's
  variables already bound, so a step tests only the statements that agree with what is bound. With each
  element's statements arriving in written order, a 10-pattern star on the join key over 100 window elements
  now tests 5,355 candidates, with 5,355 index lookups, instead of 2,706,000; over 1,000 elements, 53,955
  tests and 53,955 lookups. For every arriving statement the solutions, their order, their bindings and
  their timestamps are unchanged. The index holds one entry per
  buffered statement for each index of each pattern the statement satisfies on its own, and an evicted
  statement leaves all of them. A pattern of an `n`-pattern block has at most `min(n - 1, 8)` indexes. On
  the 10-pattern star every pattern is read keyed on the join variable alone and each statement satisfies
  one pattern, so each statement holds one entry; the 4-pattern block
  `?a ?b ?c . ?d ?e ?f . ?a ?d ?g . ?b ?e ?g`, whose patterns every statement satisfies, holds 8 per
  statement. A key held by one statement in an
  index costs no collection of its own; `cqels.join.intervalBufferCap` counts statements, not this heap.

- **A read of the event journal goes through a buffer.** `readFrom` on a file-backed journal read
  each record's offset, length, payload and checksum with a separate file read. It now reads ahead through a
  buffer of up to 64 KiB. On a journal of 10,000 records, a read from the last offset (which returns nothing)
  took about 21 ms with 64-byte payloads and takes about 2.5 ms; with 4 KiB payloads it took about 34 ms and
  takes about 17 ms. Every record before the requested offset is still read, checksummed and decoded on each
  call, so the cost still grows with the retained journal. The read-ahead stays inside the committed length
  the read started with. One thing differs: a read that is paused by its subscriber holds up to 64 KiB it
  has already read, so damage done to those bytes on disk while it is paused is reported by the next read,
  not by this one.

- **A two-stream join whose `STREAM` block holds several triple patterns now visits them in connected order
  after the arriving statement's own pattern.** The next pattern visited is the first one written
  that shares a variable with the patterns already visited, and the first remaining one only when none
  does, so a pattern that shares no variable with the arriving statement's own pattern is read through its
  index keyed on what a linking pattern bound, instead of being tested whole. Solutions, their order, their
  bindings and their timestamps are unchanged. An arrival is not searched at all at a pattern it satisfies
  when some other pattern has no buffered statement satisfying it on its own and the arrival cannot fill it
  either, since no solution can then complete. With each element's statements arriving in written order and
  the window covering every element, an 8-pattern chain over 200 elements now tests 6,972 candidates, with
  6,972 index lookups and 5,579 partial bindings; the block `?a :p1 ?b . ?c :p2 ?d . ?a :p3 ?c` over 200
  elements matches 400 partial bindings where the written-order search matches 40,400. A pattern that is not
  connected to the arriving statement's pattern is visited after every pattern that is connected to it, so an
  arrival can match more partial bindings than before when that pattern has statements but none that can
  share a window with the others: in a block of such a pattern written first and a three-pattern star on
  `?s`, with N statements on each of two star patterns and one on the first pattern outside their window,
  an arrival on the third star pattern matches N + N² partial bindings where it matched none. With that one
  statement inside the window it matches N + 2N² where it matched 1 + N + N², for the same N² solutions.

- **A single-stream query's join orders the stream block's triple patterns itself.**
  `cqels.bgp.reorder`, opt-in since alpha.3, is now on by default: with three or more patterns the join
  starts from the pattern that matches the fewest statements of the window and continues with the
  connected pattern expected to extend a partial binding the least. Its measure now counts a pattern's
  constant subject or object (`?a ex:property ex:Angle` is the angle statements, not every `ex:property`
  statement), the graph of a pattern inside `GRAPH`, and, for a variable an earlier pattern binds, the
  predicate's statements per distinct subject or object. A pattern that no statement of the window
  matches is taken first. Until now every pattern of one predicate measured the same and the written
  order decided between them. The measure is an average over the window, not a guarantee. The CQELS-QL
  specification describes the rule and what depends on the order in §5.1.
- **On a `FUTURE` or centred window, the estimate that admits a closed window counts a constant object.**
  When every pattern of the stream block has the same subject variable and that variable is
  in no predicate or object position, a pattern with a constant object is charged the statements that
  match it, where it was charged every statement of its predicate (of the window, for a variable
  predicate). A window the estimate refused before can now be evaluated. In any other block a pattern
  is charged as before.

- **`cqels.bgp.reorder` restores the written order only for `false`.**
  `-Dcqels.bgp.reorder=false`, in any letter case, keeps a stream block's patterns in their written
  order (a property path still last). Any other value, an empty or a mistyped one included, leaves
  the reorder on.

### Upgrade notes

- **Faster provider discovery behind a relay hub needs the new build on every node, the hub included.** A
  node without it neither relays nor answers
  solicits, and the consumer falls back to waiting for the renewal, as before. A new consumer behind an old hub
  also counts up to 5 `solicitFailed` per connection, since nothing on the hub takes the solicit topic.

- **An exporter hosted by the cqels-mcp server accepts smaller records.** The server always passes the
  `StatementVisibility` seam, and with the seam `insert` and `replace` check a record's body with the longer
  role-scope blank-node IRIs, policy in force or not. The effective `CQELS_P2P_LV_MAX_BODY_BYTES` is therefore
  lower by up to 35 bytes per blank-node occurrence in the record. A record with blank nodes that was accepted
  before may now be refused; raise the limit on provider and consumer alike if it is.

- **The `lv_` stream-name prefix is now reserved for the bridge, by convention only.** The engine does not
  stop a user creating an `lv_` stream. With
  `CQELS_P2P_LV_ENGINE_BRIDGE=true`, an existing user stream named `lv_<localName>` of a subscribed stream IRI
  receives the bridge's records (it is adopted, and left in place at stop); rename such streams before
  enabling the bridge.
- **`P2pConfig` gains components.** The public record `P2pConfig` now carries the live-view settings
  after `enabled`, `listenAddr` and `staticPeers`. The 3-argument constructor is kept and fills them with the
  `fromEnv` defaults (no exports or subscriptions, policy flag and engine bridge off, default limits); code
  that deconstructs the record or calls its canonical constructor must handle the new components.

- **A query unregistered and later registered again is no longer restored from a checkpoint written
  while it was unregistered.**
  Before this change, `unregisterQuery` left the query's contributor in the engine, so every checkpoint
  written while the query was unregistered still carried its frozen blob, and a restart silently restored
  a re-registered query of that name from it. Now a checkpoint gathered while the query is unregistered
  carries no blob for it. With replay enabled, a restart from such a checkpoint with the query
  registered fails closed with `UnrecoverablePrefixException` when the journal prefix was truncated (by the
  automatic truncation of `truncateJournalAfterCheckpoint(true)`, or by an explicit `truncateJournalBefore`),
  and replays the journal from its start otherwise; with replay
  disabled, the query starts without a blob. A checkpoint whose state was gathered before the unregister still holds the old blob, even when it
  commits after it, and a contributor that keeps the default `acceptsState` accepts it; only a checkpoint
  gathered after the unregister and before the re-registration is guaranteed to lack it. Such an extra blob
  does not make the checkpoint stop covering the queries still registered.

- **With `truncateJournalAfterCheckpoint(true)`, a change to one named TrieGS query can fail the whole
  engine's restart closed.** Once the journal was truncated, the restart throws
  `UnrecoverablePrefixException` for every query on the engine when: (1) a query with no blob in the last
  checkpoint is registered before `start()`: a new named TrieGS query (register it after `start()` instead;
  it then receives the bounded replay cache, not the historical window, and has its own blob from the next
  checkpoint on), or a query that contributes nothing, such as an anonymous TrieGS query or a compiled one (a
  late registration only postpones the failure to the next restart); (2) a named query's blob is refused:
  its stream, window or predicate set changed, its constants changed outside the constant-edit rule, or the
  blob comes from a format the release does not know; (3) the same named query moves to the compiled route,
  because the flag was turned off or an edit (a `FILTER` added, say) leaves eligibility. With the journal
  intact, each of these restarts replays the journal from its start instead. Keep truncation off across such
  a change while the journal still holds the prefix. There is no per-query flag to start a query empty after
  a refused or missing blob, and a blob is not trimmed when the window narrows: the maintainer deferred both
  (2026-11-19), so a missing or refused blob keeps failing the restart closed after truncation.
- **An ended named TrieGS query fails every checkpoint of its engine until it is unregistered.** A query
  whose route failed, or whose subscription a listener cancelled, is ended: every periodic checkpoint of the
  engine fails (and is metered), so the journal is no longer truncated, and `stop()` writes no final checkpoint
  and throws `IllegalStateException` after its teardown. `unregisterQuery` is the way out: afterwards the periodic
  checkpoints succeed again and `stop()` does not throw. A query whose input completes or fails with an error is
  not ended.
- **An anonymous TrieGS query contributes nothing.** Its registration sets the engine's stateless
  flag, so every later checkpoint of that engine covers nothing and truncates nothing, even after the
  query is unregistered.
- **The first restart after upgrading replays from zero.** Checkpoints written by an earlier release
  hold no TrieGS blob, so they do not cover a named TrieGS query: the restart replays the journal from its
  start when the prefix is intact, and fails closed when an earlier checkpoint of other contributors, or an
  explicit `truncateJournalBefore`, already truncated it.

- **Rows of a `LATENESS d` query behind the reorder stage wait for event time.** With `d > 0` the
  stage releases an element only once a later element or `DataStream.advanceTo` brings event time `d + 1` ms
  past it, or when the stream completes. A per-arrival query emits the element's row when it is released; a
  query evaluated once per closed window emits a window's row when the window closes, at `m ≥ a + w + d + 1`.
  On a quiet stream call `advanceTo`: under `[RANGE 2s LATENESS 1s]` an element at `0` is released by
  `advanceTo(1001)`, where a per-arrival query emits its row, and a closed-window query emits `[0, 2000)` at
  `advanceTo(3001)`. The stage only releases elements; everything the query does — reading a static graph pattern, `FILTER` / `BIND`, `DISTINCT`, `ORDER BY` / `LIMIT` — happens when the query evaluates: at release on a per-arrival query, when the window closes on a query evaluated once per closed window, never when the element was pushed. `LATENESS 0s` holds
  nothing back. No query that registered before changes: these shapes refused
  `LATENESS` until now.

- **`SELECT DISTINCT` on a windowed join no longer means "only rows never seen before".**
  A query on the changed routes that used `DISTINCT` to report each row once now receives every
  evaluation's distinct rows: a row inside the window is reported again on each arrival, and a row
  that recurs after leaving the window is reported again. Long-running `DISTINCT` joins no longer
  grow memory with the number of distinct rows seen. What to use instead depends on the shape:
  - A non-aggregate query on the windowed hash join or the composed windowed lookup, without
    `GROUP BY` or `HAVING`: `Istream(...)` without `DISTINCT` is accepted. It
    reports each evaluation's rows minus the previous evaluation's, as a multiset: a row is reported
    whenever an evaluation holds more copies of it than the one before, so a second copy entering
    the window is reported, and a row that left and recurs is reported only when an evaluation in
    between held none of it. It is not "each distinct row once"; for that, de-duplicate in the
    consumer.
  - An aggregate, `GROUP BY` or `HAVING` query: `Istream(...)` is refused, so de-duplicate in the
    consumer.
  - `Istream(DISTINCT ...)` reports the rows new to each evaluation's distinct set.
- **`SELECT DISTINCT` over a `WHERE` with no stream pattern reports its rows again.** A
  `BIND`-only or `OPTIONAL`-only `WHERE` is evaluated per arrival (an `OPTIONAL` block can match
  several repository rows in one evaluation). With `DISTINCT` each projected row used to be
  reported once for the query's life. Now `DISTINCT` de-duplicates the projected rows within each
  arrival's evaluation under `[NOW]`, and under `[RANGE]`, `[SLIDE]` or `[TRIPLES n]` a projected
  row is reported again once every earlier occurrence of it has left the window (`BIND(1 AS ?v)`
  over `[RANGE 2s]` with arrivals at 0, 500, 1000, 1500, 3600 and 3700 ms: `1` at 0 and again at
  3600). To report a row once, de-duplicate in the consumer.

- `ShaclRuleCompiler` uses a `sh:TripleRule`'s IRI local name as its rule id. When two rules in one model share a
  local name across namespaces, it now keeps one of them, skips the others with a warning, and keeps every other
  rule. Which of the clashing rules is kept follows the `Model`'s iteration order and is not guaranteed. Before,
  the clashing rules silently corrupted each other's joins. Give such rules distinct local names.

- **`applyIncremental` can now throw where it did not; raise `maxTransitiveDerivedStatementsPerDelta` if a stream
  that passed before now fails.** Both fixes put more rows under that cap, whose `IllegalStateException` ends
  the stream:
  - with `includeAssertedStatements(false)` and a transitive property in the schema, ordinary window updates now
    emit closure rows they did not emit before, so a plain delta can exceed the cap;
  - merges used to be dropped, so a stream that opts into merge markers can now exceed the cap on a merge.

- **Breaking: a `[SLIDE d STEP s]` / `[RANGE d STEP s]` aggregate without `EMIT` emits one row per
  `STEP`-aligned window when it closes, not one per arrival.** Add `EMIT ON_UPDATE` to the
  window to keep the old per-arrival output. Such a query now also drops an element older than one
  already seen (reported to the late-data listener) instead of keeping it. To admit bounded disorder
  on close, declare `LATENESS`: on one `COUNT` / `SUM` / `AVG` / `MIN` / `MAX` over one stream
  triple pattern the incremental path holds its watermark back by it, and on any other aggregate (two
  aggregates, several stream patterns or a static graph pattern, `UNION` / `OPTIONAL` /
  `FILTER NOT EXISTS`, the incremental path switched off, a `HAVING` over an aggregate the SELECT list
  does not compute) the event-time reorder stage honours it. `EMIT ON_UPDATE` without
  `LATENESS` keeps accepting disordered input as it arrives. `SELECT DISTINCT` without `HAVING` over such a
  single-pattern aggregate, or over one under a stated `EMIT ON_CLOSE`, is evaluated once per closed
  window like `SELECT DISTINCT` with `HAVING`: `DISTINCT` de-duplicates within each window,
  `Istream(...)` is refused on it, and `LATENESS` is honoured on it behind the event-time reorder
  stage. Under a bare `[RANGE d]` it is evaluated the same
  way.
- **Breaking: a single-pattern `HAVING` aggregate over a bare `[RANGE d]` reports one row per window
  (per group), filtered, where it reported a filtered per-arrival evaluation** — whatever
  the shape of the same query without its `HAVING`. This holds with `SELECT DISTINCT` too, which now
  de-duplicates each window's rows. Add `EMIT ON_UPDATE` to keep the per-arrival
  output. Late elements are dropped and reported as for the same query without `HAVING`.
- **Breaking: `SELECT DISTINCT` over an aggregate evaluated once per closed window de-duplicates
  within each window, not over the query's life.** This includes an aggregate over several
  stream patterns, a property path or a static graph pattern under a stated `EMIT ON_CLOSE` on
  `[RANGE d]`, `[SLIDE d STEP s]` or `[TRIPLES n]`, without `HAVING`, `ORDER BY` or `LIMIT`. A row equal
  to one an earlier window reported is now reported again (for windows that each sum to `10`:
  `10 10 10`, where it reported `10` once and then nothing). The new closed-window evaluations
  (default `[SLIDE]`, `HAVING`) behave the same way.
- **The hidden aggregate a `HAVING` clause adds is now named `?__having!N`.** A `HAVING` that reads an
  aggregate the `SELECT` list does not compute adds a hidden aggregate; its alias, which
  `CqelsQueryDefinition.getAggregates()` lists, was `?__havingN` with `N` chosen to avoid the
  query's variables, and is now `?__having!N` numbered in order. The `!` is outside the variable
  grammar, so no query variable can have that name. It never appears in result rows.

- `BetaNode` is no longer thread-safe. A RETE network was already single-threaded; code that drives one `BetaNode`
  from several threads must now synchronize itself.

- **Breaking: a single-pattern aggregate over a bare `[RANGE d]` that the incremental route declines
  emits one row per closed window, not one per arrival.** Add `EMIT ON_UPDATE` to the window
  to keep the per-arrival output. Such a query now also drops an element older than one already
  seen (reported to the late-data listener) instead of keeping it. `Istream(...)` is still refused
  on it, now with a message that says the query is evaluated once per closed window and why (a
  `SELECT DISTINCT` query was refused for its `DISTINCT` before); `LATENESS` runs on it behind the
  event-time reorder stage. `EMIT ON_UPDATE`
  keeps accepting disordered input. Under a bare `[RANGE d]` an aggregate whose query has a
  `SEQ(...)` anywhere (a CEP `FILTER(SEQ(...))`, for example) keeps the default it had; under a bare
  `[SLIDE d STEP s]` (or `[RANGE d STEP s]`) a CEP aggregate was already on close, unchanged here.

- **Some queries that registered before are now refused.** The refusal names the remedies. To
  match alternatives over the stream, write one pattern with a variable predicate and a `FILTER`:
  `STREAM S { ?s ?p ?o . } FILTER(?p = ex:a || ?p = ex:b)`. To match static data, give each arm
  pattern's subject a constant, or a variable a `BIND` above the `UNION` binds, or remove the dead arm.
  The refusal leaves these as they were: arms whose subjects are anchored
  (`{ ex:s1 ex:speed ?v . } UNION { ex:s2 ex:angle ?v . }`, `BIND(ex:s1 AS ?c)` above variable-subject
  arms, a subject bound by an anchored `OPTIONAL` above or by another pattern of the arm), a query with
  a `FROM NAMED` graph and no `FROM` graph (its default graph is empty), a query with two or more
  `FROM STREAM` sources or a `FROM NAMED WINDOW`, and a query with a stream pattern or a plain triple
  pattern outside the `UNION`. A query with `MINUS`, a property path anywhere, or a `BIND` below the
  `UNION` targeting an arm variable keeps its own refusal at registration. Accepted does not mean the
  query answers: anchored means potentially bound, so a `BIND` above whose value is unbound
  (`BIND(1/0 AS ?c)`) or an anchored `OPTIONAL` that binds nothing on the data still leaves that arm
  matching nothing, where SPARQL would leave `?c` unbound and the arm unrestricted.

- **`AVG` reports 0 where it reported null for a group with no bound argument.** A
  consumer that tested the `AVG` value for null to find such groups should test `COUNT(?x) = 0`
  instead.

- **A windowed aggregate can report more rows, and `COUNT(*)` can report larger values.** A
  window whose solutions leave every aggregate argument unbound now reports its global row
  (`COUNT(?x)` 0, `SUM` 0, `AVG` 0, `MIN` / `MAX` with the alias present and null), and
  a group whose key is unbound in every solution reports its row with the key unbound. `COUNT(*)` beside an
  aggregate whose argument can be unbound now counts every solution of the window, which can raise
  the values it reported before. A `HAVING` without `GROUP BY` that tests for an empty count
  (`HAVING (COUNT(?x) = 0)`) now reports those windows. A consumer that relied on the missing rows,
  for example to detect windows with a bound value, should test the aggregate's value instead.

- The published `cqels-storage-iotdb-tsfile` pom now declares snappy-java 1.1.10.9 and lz4-java 1.11.4
  (`at.yawk.lz4`), up from 1.1.10.5 and 1.10.1. A project that manages either artifact itself keeps its own
  version; raise it to at least these.

- **A `HAVING` whose extension function throws no longer fails the query.** On a query
  with `ORDER BY` or `LIMIT`, a `[NOW]` `GROUP BY` aggregate (with or without a static graph
  pattern), or a directional aggregate over
  several stream triple patterns, such an exception used to terminate the query; it now drops the
  group and is logged, as on every other shape.

- A CypherQL query that ran on the previous release may now be refused, or keep different rows.
  It is checked when it is registered, so a query registered again after the upgrade, such as one
  held by a saved MCP procedure, meets the same rules:
  - A comparison with a variable or property on the right (`a.age > b.age`) now compares the two
    values, where it compared with the text "b.age", and a literal on the left (`26 <= p.age`) now
    filters, where it read a row key named `26` and kept no row.
  - The shapes refused under Added now fail registration: a relationship or path variable in a
    comparison with a variable or property, two nodes ordered, a node against a property, a
    reference in `HAVING`, and the static-lookup cases. So do an expression on the left of a
    reference (`toUpper(a.name) = b.name`) and a literal left of `CONTAINS` / `STARTS WITH` /
    `ENDS WITH` (`'Al' CONTAINS a.name`), when the query is parsed.
  - An unquoted word on the right of a comparison (`WHERE n.kind = sensor`) is refused. Quote the
    text: `WHERE n.kind = 'sensor'`.
  - A parameter, function call, arithmetic, parenthesised expression, list or map on the right of
    a comparison, `IN` without a list literal, and an `IN` list element that is not a literal are
    refused when the query is parsed.
  - `x <> null` and `NOT x = null` now keep no row: they compared with the text "null", so they
    kept nearly every row. Write `x IS NOT NULL`. `x = null` keeps no row either; write
    `x IS NULL`.
  - `CONTAINS` / `STARTS WITH` / `ENDS WITH` on a number or a boolean now keep no row.
  - An `IN` list with a `null` element is unknown when no other element matches:
    `NOT x IN [1, null]` now keeps no row, where it compared with the text "null".
  - Numbers compare exactly: `p.ts = 9007199254740992` no longer matches `9007199254740993`.
  - A `-0.0` value now equals `0`: `p.v = 0` keeps it and `p.v < 0` no longer does.
  - A `NaN` value has no order: `p.v > x` and `p.v >= x` no longer keep a row whose `p.v` is
    NaN (it ordered above every number), and `NOT p.v > x` now keeps it.
  - `GROUP BY` and `RETURN DISTINCT` over large whole doubles may merge or split groups
    differently (see Fixed).

- **Some queries that registered before are now refused.** To aggregate the stream's elements over
  the window, add a pattern they match, e.g. `STREAM S { ?s ?p ?o . }`. A grouped aggregate (`GROUP BY`)
  over the same `WHERE` is not affected and is still computed once per arrival, and so is a global
  aggregate whose `WHERE` has a stream pattern. A query under `[NOW]`, a `FUTURE` window, `EMIT`,
  `Istream(...)` or `ORDER BY` with `LIMIT`, or with two `FROM STREAM` sources, keeps the refusal it had.

- **`StaticSpatialLookup.Stats` has a new component, `parsedGeometries`, after `indexBuilds`.** Code that
  constructs a `Stats` or deconstructs it with a record pattern must add it; the accessors are unchanged.

- Only code built against `main` since the mount point was added is affected: a record pattern on the two
  components of `CqelsMcpServerConfig.HttpServletMount` no longer compiles, as the record has a third,
  `outsideAccessPolicy` (the two-argument constructor remains and gives a mount the policy applies to); and a mount
  the policy applies to is held by Jetty behind a wrapper, so the holder's default name is the wrapper's.

- **An incremental aggregate with `LATENESS d`, `d > 0`, over input more than `d` out of order can fold fewer
  elements than before — lower counts, different sums and other aggregates — and can report late drops it did
  not report before.** On such an aggregate, an element more than `d` behind the newest event time no
  longer counts in a window that is still open; `lateDropCount` counts it and an `onLateDrop`
  listener receives it. To keep such elements, raise `d` to the disorder of the input. That also raises the event
  time at which a window closes: `[a, a + w)` closes when `m ≥ a + w + d + 1`, `m` being the newest event time, or
  when the stream completes. On a `[SLIDE]` whose `STEP` exceeds its size, an element within the budget that falls between two windows could
  be reported as late; it is now counted in no window and not reported.
  Window operators with a per-window allowed lateness decide differently: Apache Flink's DataStream windows, for
  example, keep a late element as long as the watermark has not passed the end of its window plus the allowed
  lateness. Directional (`FUTURE` / centered) windows also decide per window. On a single-stream legacy
  `[RANGE]` / `[SLIDE]` window with `LATENESS d`, CQELS-QL instead drops an element more than `d` behind the
  newest event time even when its window is still open, so on those windows a budget admits the same elements on
  every route that accepts `LATENESS`.

- **The datatype of an arithmetic expression over `xsd:float` operands without an `xsd:double`
  operand is now `xsd:float`, and its value is computed in single precision.** For example
  `xsd:float("0.1") + xsd:float("0.2")` was `0.30000000000000004` as `xsd:double` and is now `0.3`
  as `xsd:float`, and an integer operand is converted to the nearest float first. A divisor whose
  single-precision value is zero (`"1E-46"^^xsd:float`) is now an error, like a zero divisor.
- **A comparison between an `xsd:float` and an `xsd:float`, `xsd:decimal` or integer operand now
  compares single-precision values.** A result can change only when an operand is not exactly
  representable in single precision (such as `0.1`, `20.123456789` or `16777217`):
  `"16777217"^^xsd:float = 16777216` and `"20.123456789"^^xsd:float = "20.1234568"^^xsd:float` were
  false and are now true.
- **Unary `-` of an `xsd:float` returns `xsd:float`, and of an `xsd:decimal` returns `xsd:decimal`,
  instead of `xsd:double`.** A decimal lexical form the exact decimal reader rejects
  (`"  3.5 "`, `"INF"`) still gives `xsd:double`.
- **`ABS` of an `xsd:float` reads as the double its decimal form denotes.** Its datatype is
  `xsd:float` as before, but where the result is read as a double it no longer carries the widened
  binary value: `ABS("-0.3"^^xsd:float) <= 0.3` was false (the result read `0.30000001192092896`)
  and is now true.

- Code that relied on `onError` to learn that a windowed evaluation exceeded `cqels.join.crossProductCap`
  or `cqels.path.workBudget` receives no error there now: register with
  `CqelsQueryOptions.onSkippedEvaluation(...)`, or read `CQELSEngine.skippedEvaluationCount(queryId)`. The
  messages of the windowed join's cap and search budget, the directional replay's cap and the path
  pre-flight say that the evaluation is skipped instead of "Failing loudly", and the message of
  `PathBudgetExceededException` raised during a path's evaluation says that the evaluation is refused; code
  that matches that text must follow.
- To tell a quiet query from one that ended, read `CQELSEngine.queryState(queryId)`.

- **A client that parsed the string form of a nested list or map in a row must read JSON instead.**
  This applies to rows from `recall_memory` and from the `query` tool with `language`
  `cqelsql` or `cypher`. The `natural` and `turtle` formats are unchanged.

- **A static graph pattern whose written-order enumeration is over the work guard's bound can be refused where
  2.0.0-alpha.22 answered it (`cqels-core`).** The cost-ordered evaluation of static graph
  patterns now costs a pattern that joins the earlier ones by its fan-out on the joined variable, not by its
  extent. For some calls that alpha.22's extent cost evaluated in another order, on the cost-ordered
  evaluation's own allowance, the new cost keeps the written order; those calls are now charged to the work
  guard, as the written order always was. The guard's bound is `cqels.join.crossProductCap` times the number
  of static patterns. Such a call is refused with the work guard's error, which names
  `cqels.join.crossProductCap`. For the query's required static pattern, the per-arrival route drops the
  arrival (the first drop of a query at WARN, later ones at DEBUG), and the composed windowed route and the
  two-stream temporal join fail the query. A refused static block inside `OPTIONAL`, `UNION` or
  `FILTER [NOT] EXISTS` fails the query on every route. The refusal is never a silently wrong answer. Raise
  `-Dcqels.join.crossProductCap=<n>` where the enumeration is legitimate.

- On the TrieGS route's stream-static joins, a static read over the compiled route's fetch limit, or a
  failed repository read, ends the query. On the compiled route a read over its limit drops the arrival (its
  per-arrival lookup route) or fails the query (its other routes); what differs here is the limit's scope, per
  key on this route against a work bound per arrival there. The route probes every key the stream pattern brings
  into the window, including one that joins nothing there, so a key over the limit can end a query that the
  compiled route answers. On the compiled route a failed repository read is not fatal: the route joins what it
  read, reporting it with a warning (`staticCandidates`) or a line on stderr (`performLookup`).
- On that route, an IRI constant in a static pattern matches that IRI only. The compiled route's
  declaration-order matcher compares the constant's lexical form, so it also matches a literal spelling the same
  text (static `ex:k ex:r "http://ex/c"` joins `?y ex:r <http://ex/c>` there and not here); its selective order,
  which it can take only with more than one static pattern, matches the IRI alone.
- On that route, a static commit shows at the next arrival only if the store raises its change event
  after the commit is readable by another connection. `MemoryStore`, `NativeStore` and `LmdbStore` were read to
  do so in the RDF4J 4.3.8 sources, not tested (only `MemoryStore` is exercised by tests); a custom
  `NotifyingSail` must do the same, or it loses that change until the next commit.
- The three notes above on the TrieGS route's stream-static joins apply only with `cqels.join.triegs` on, which
  is off by default.

- `RdfMessageCodec.writeNQuads` writes a triple in the object position as `<<( s p o )>>`, where it wrote RDF4J's
  IRI encoding. A statement with a triple as a subject, its own or one nested in its object, is still written
  encoded in both positions; both forms are read. A reader of these documents other than this codec needs N-Quads
  1.2. A triple nested more than 4 deep is refused on both sides.
- `RdfMessageCodec.writeNQuads` throws an `IllegalArgumentException` for what `parseNQuads` refuses and it used to
  write: a triple nested too deep or as a graph name, a language tag with `--`, and inside a triple a tag that is
  not a language tag.
- A blank node inside a triple is the message's blank node of that label, also in RDF4J's IRI encoding, where its
  label was kept as the node's id. The encoded text holds no line break.

- A query whose stream or CEP pattern repeats a variable within one triple pattern stops answering
  the rows in which the repeated positions differ. What such a row or event displaced can now appear:
  under `ORDER BY ... LIMIT` the rows behind it, and in a CEP query a match in which a later event takes
  its step of the sequence, or which it blocked as a negated event.

- A CEP query with a literal, number or boolean object stops matching the events whose object differs,
  and one with an IRI object stops matching a literal that holds the IRI as text. Such a literal is what
  `DataStream.push(String, String, String)` creates, and the MCP ingest tools when `objectType` is left
  at its default: push an IRI with `pushTriple`, or with `objectType` set to `uri`. The query can
  also answer matches it did not before: those events no longer take a step of the sequence, which a
  later event then can, and no longer block a negated one. A query that names a term under the default
  prefix, or a literal containing a colon, starts matching it, and one that repeats a literal within a
  multi-pattern event (`?e1 ex:p 1 . ?e1 ex:q 1`) no longer requires the two objects to be the same term.
  An event that matches only now can also take a step a later event took before, and it blocks the match
  where it is negated.

- A query with a default-prefix object stops matching literals that hold the IRI as text. Such
  a literal is what `DataStream.push(String, String, String)` creates, and the MCP ingest tools when
  `objectType` is left at its default: push an IRI with `pushTriple`, or with `objectType` set to `uri`.
  With no `PREFIX :`, a query stops matching the literal `":x"`: declare the prefix, or write the literal.

- The checkpoint blob of a named TrieGS-route query with static patterns restores only into a query with
  the same static patterns, in the same order and with the same constants, whose restored window and held
  triples drive exactly the keys the blob holds; a changed constant of a static pattern refuses the blob.
- After a restart of a named TrieGS-route query with static patterns, the store is read as it is at each
  arrival, journal arrivals replayed at `start()` included, not as it was when they first arrived: an empty or
  partly loaded store deletes the static triples it does not hold, and their answers come back as new `Istream`
  rows at the first arrival after the data is committed. Load static data before `start()`.
- With the window of a named TrieGS-route query with static patterns exposed, a term the query met in
  two spellings (a language tag in another case, say), one of them through a static probe, can show in a
  restored query's window repository in the probe's spelling, where an uninterrupted run shows the window's
  first spelling; rows are the same.
- For a named TrieGS-route query with static patterns, a changed constant of a stream pattern restores
  only if every term in the blob is an IRI or a blank node, and the blob's terms include the held static
  triples', so held static data with a literal refuses an edit that the same query without static patterns would
  accept.
- The first arrival after a restart of a named TrieGS-route query with static patterns probes every held
  key again: if the store now holds more triples for a held key than the fetch limit, that arrival ends the
  query, replayed arrivals at `start()` included.

- **A client that reads `start`, `end`, `events`, `named` or `run` from the top level of a `cep: true`
  row, or of a row drained for a procedure of kind `cep` (`run_procedure`), must read them under `@match`.**
  `start` and `end` are always there; register the query
  with `matchDetail: true` to get `events`, `named` and `run`. A client that only needs values of the
  matched events can select the variables instead.
- **Remove an aggregate (wherever it is written), `GROUP BY`, `HAVING`, `DISTINCT`, `ORDER BY` or
  `LIMIT` from a query registered with `cep: true` or saved as a procedure of kind `cep`.** It had
  no effect there, except that an aggregate in a `FILTER` over a matched event's variables rejected every
  match, and the registration is now refused.

- **A `solve` call with `maxModels: 0` now enumerates answer sets instead of returning none.** A client
  that passed `0` to get an empty result, or relied on its being cheap, must pass a positive value or skip the
  call.

- **The two-stream join's search budget now counts the partial bindings of the connected order.**
  The budget is `cqels.join.crossProductCap` times the number of patterns in the `STREAM` block, counted per
  arriving statement. An arrival whose search is near it can be refused where it was answered, or answered
  where it was refused, with the same error message. Raise `-Dcqels.join.crossProductCap=<n>` where the
  search is legitimate.

- On a single-stream query, the join of a stream block with three or more triple patterns no longer
  follows their written order (a block with a property path, or with a variable written twice in one
  pattern, still does, the path evaluated last as before). `-Dcqels.bgp.reorder=false` restores the
  written order for the whole JVM; there is no switch per query. Which rows an evaluation within its
  bounds has is unchanged. What can change:
  - the sequence of the rows, and so which rows a `LIMIT` keeps without `ORDER BY` or among rows that tie
    under `ORDER BY`, and the order of the values in `GROUP_CONCAT`;
  - the number of partial bindings the join builds, by large factors in either direction: a query far
    under `cqels.join.crossProductCap` in its written order can go over it, and the reverse. On the
    per-arrival routes an arriving element over the bound is dropped (a warning is logged once per query),
    so an element that answered before can now be dropped. On a `FUTURE` or centred window the estimate
    that admits a closed window is computed in the chosen order, so a window that was evaluated before
    can now be skipped and reported;
  - the term of a variable that two patterns bind to equal terms written differently (language tags
    that differ only in case): the row carries the term of the pattern evaluated last.

- On a `FUTURE` or centred window, the reorder can also admit a closed window that the written
  order's estimate refuses. In a stream block the join reorders, of the patterns that match no
  statement of the window it takes the first written one first, and the estimate is 0 where it
  charges that pattern no statement: always in a block whose patterns all have the same subject
  variable (in no predicate or object position); in any other block only when the window has no
  statement of that pattern's predicate (a pattern with a variable predicate is charged every
  statement of the window). A window that the written order's estimate refuses is then evaluated and
  has no row, and no skip is reported for it; with `-Dcqels.bgp.reorder=false` it is skipped and
  reported.

### Known issues / follow-ups

- **Relayed traffic all flows through the hub.** There is no hole punching (jvm-libp2p has no DCUtR),
  and the hub's splice applies no backpressure: it keeps reading a circuit's sender whatever the receiver
  drains, so a fast sender to a slow receiver grows the hub's buffers without bound (a per-circuit cap is a
  follow-up). Give the hub a persisted identity
  (`CQELS_P2P_KEY_FILE`), or its address changes on every restart.

- **PeerID-as-role extends the topic-as-role rule.** Granting a remote PeerID labels is not yet
  backed by a cross-peer-trust decision, so do not grant non-admitted peers. Access labels are read when a
  record is written; a label added later takes effect on the record's next write.
- **Live-view governance limits.** A role with no grant is admitted to an empty export (it then receives
  only what it may see). Revocation takes effect within one heartbeat and cannot recall data already delivered;
  a replace that hides a record reaches the role as a withdrawal. The exporter's policy read is not
  time-bounded, a new role scope is built under the exporter lock in time linear in the export, and a write may
  take a policy snapshot on the writer's thread. The reference checker does not model withheld or revoked
  records.
- **With the seam, a record's body limit is lower.** A role scope's provider-minted blank-node IRIs name
  the scope and a revision of up to 19 digits, so each blank-node occurrence may be up to 35 bytes longer than
  in the unrestricted scope. Whenever the host passes the seam, policy in force or not, `insert` and `replace`
  refuse a record that would exceed `CQELS_P2P_LV_MAX_BODY_BYTES` with those longer IRIs: a record written while
  no policy is enforced must still fit every role scope built once one is.

- **A subscription stops on a refusal it cannot retry.** A configured subscription refused with
  `unknown-stream`, `unsupported-filter` or any reason it does not recognise stops for that source until it is
  unsubscribed and subscribed again through the embedding API, or the node restarts (the only way for one
  configured in `CQELS_P2P_LV_SUBSCRIBE`). A discovered source refused that way is dialed again only when its
  provider's lease expires and it is advertised again, or its capability leaves the advert and comes back, not
  while an unchanged advert keeps renewing. A provider shutting down refuses new subscriptions as `unavailable`,
  which the subscriber retries with backoff. Who may subscribe, and the access-control refusals (`unauthorised`,
  `GAP revoked`, `unavailable` when the policy cannot be read), are described under the live-view access policy
  entry. Skew rejection is a later slice.
- **Provider and consumer must run the same body and statement limits.** `CQELS_P2P_LV_MAX_BODY_BYTES`
  and `CQELS_P2P_LV_MAX_STATEMENTS` are not negotiated: a provider with larger limits sends records the
  consumer refuses as oversized: the consumer reconnects in a backoff loop (re-snapshotting if the record is
  in the snapshot, resuming otherwise) and cannot get past that record while it is current or still in the
  provider's resume ring. Snapshot bounds are not negotiated either: the provider refuses a snapshot larger
  than its `CQELS_P2P_LV_MAX_SNAPSHOT_*` or the bounds the subscriber requested with `limit`, which the
  consumer retries with backoff and cannot tell apart from the per-peer cap; a consumer of several sources whose
  `CQELS_P2P_LV_MAX_VIEW_RECORDS` cannot hold another source's snapshot fetches that snapshot again at every
  backoff step. Source and stream IRIs must be
  printable-ASCII header tokens that fit the 1 KiB frame header; others fail start, `subscribe` and `export`.
  Observation ids are header tokens too: `insert`, `replace` and `withdraw` refuse one with a character at or
  below 0x20 or above 0x7E (so a non-ASCII IRI), and `insert` and `replace` one whose frame header would not fit
  at a 19-digit revision, so its later withdrawal can always be sent.
  Records in a `cqels://` graph are refused by the exporter's write on every export and by the receiver when
  it parses a frame. Records carrying provider-minted blank-node IRIs (`urn:cqels:p2p:bnode:`) cannot be
  re-exported; multi-hop is not supported.

- **Discovery is not authorisation.** An advert only makes its signer a dial candidate; the subscription
  still goes through the provider's admission and its access policy (see the live-view access policy entry). A second peer advertising a stream
  already owned is ignored until the owner's lease passes, and ownership goes to whoever advertised first for as
  long as it keeps renewing: a peer can hold a `(source, stream)` it does not serve, and consumers dial it instead
  of the real provider.
- **No history persistence.** A provider restart always starts a new generation, so consumers take a fresh
  snapshot; consumer checkpoints are an in-process restore API (`LiveView.restore`), not a file.
- **Discovery reaches only peers on the gossip mesh of static peers.** No mDNS, rendezvous or DHT; an
  advertised address must be dialable (a wildcard listen address is advertised as is).
- **Discovered sources cannot feed the engine.** Bridging them, with the engine-stream collision check
  configured subscriptions get, is a later slice.
- **Further discovery bounds are follow-ups.** A gossiped advert is parsed on the event loop before the
  per-peer rate check; repair streams per peer are not capped (each is closed after 10 s); the discovery thread's
  task queue is unbounded.

- **A resident RDF-star term nested deeper than 64 levels fails every checkpoint of the engine.** While a
  resident occurrence of a named TrieGS query holds such a term, the checkpoint blob cannot be written
  (`TrieGsCheckpointBlob`, `MAX_NESTING`), so every checkpoint of the engine fails until the occurrence leaves the
  window. The behaviour is unchanged.
- **A named query that exposes its window keeps its first-seen terms twice.** The route's decode
  table and the window index's term table are separate; unifying them is left to a follow-up.
- **A subscriber of a stream's shared processed flux can still tear a periodic checkpoint.** Such a
  subscriber (a CEP pattern's listener, for example) that calls `ingestBatch` into the stream it reads is
  outside the engine stream's sink, so a periodic checkpoint can still be taken before the contributors hold
  that batch's element.

- **A property path inside `GRAPH ?g` over a window repository loses answers that differ only in `?g`.**
  The same path through two static graphs, or through a static graph and the window, gives
  one answer, as RDF4J 4.3.8 itself does over a plain repository.

- **No `reindex_memory` tool; raw-SPARQL deletes leave the index stale.** After a raw-SPARQL `forget_memory` update, a durable index stays stale until the server is stopped, the index directory deleted and the server restarted; an in-memory index stays stale until the next restart. Two servers cannot share one index directory: the second fails to start. A rebuild does not restore facts stored in graphs other than the long-term and `cqels://memory/user/…` graphs, and the durable index is not tied to the store's contents: delete it too when the store directory is deleted, replaced or restored, or after running the server on that store without the index.

- Facts stored while the embedder is unreachable stay lexical-only until they
  are stored again or the index is rebuilt.
- Embedding requests are batched per statement only, not across the
  statements of one `store_memory` call.

- The `cqels-mcp` OCI image still carries apt and libapt-pkg7.0 3.2.0 (CVE-2026-109518, High), which the server never runs.
  The fix reached Ubuntu 26.04 security updates on 2026-11-04, after the current Temurin base was built; the next
  base re-pin picks it up.

- **A superclass stated on a blank-node `owl:hasValue` restriction itself is not derived.** With
  `_:r owl:onProperty p; owl:hasValue v; rdfs:subClassOf ex:Super` and `a p v`, the output has `a rdf:type _:r` but
  not `a rdf:type ex:Super`, because the schema index ignores an `rdfs:subClassOf` whose subject is a blank node.
  Named classes reached through `owl:equivalentClass` are derived.

- **A join on a subject can be costed far too low when its probe stops at 257 candidates
  (`cqels-core`).** The cost is the most statements one subject had among those candidates, and how well they
  show a subject depends on the order the store returns them in: in insertion order (MemoryStore) a subject
  whose statements come later is missed; ordered by object, as RDF4J's NativeStore returns a predicate's
  statements, they can show about one statement per subject whatever the true count, when many subjects share
  the same objects. Such a join can then go ahead
  of a smaller filter. The rows are right, but an arrival can do up to the work guard's bound of work,
  `cqels.join.crossProductCap` (100,000 by default) times the number of static patterns: measured with an owner
  of 290,000 links, 290,004 repository reads for one arrival where 2.0.0-alpha.22 reads 6. Past the bound the
  cost-ordered evaluation is refused and the written order answers, on every such arrival.
- **The cost-ordered evaluation does not count reads (`cqels-core`).** A joined pattern it places early
  reads the store once per row where reading an unjoined pattern first reads it once: measured, 58 reads for one
  arrival where 2.0.0-alpha.22 reads 5, for the same work.
- **A refused cost-ordered evaluation still matches an IRI constant by lexical form (`cqels-core`).**
  When it exceeds its allowance, including one that earlier solutions of the same arrival with a different cost
  order spent, the written order answers, and it matches a literal spelling the IRI on a statement the lookup
  view holds, as 2.0.0-alpha.22 did.

- **`OPTIONAL`, `UNION` and a `FILTER` that reads no variable of a matched event are still parsed and not
  evaluated in a query with `FILTER(SEQ(...))`.** Such a query is not refused: it matches as if
  the clause were absent. Two more cases of the same kind: a condition written beside `SEQ(...)` in one
  `FILTER` (`FILTER(SEQ(?a; ?b) && ?x > 1)`) is dropped, and a `FILTER` that reads a `BIND` variable
  together with a variable of a matched event is checked with the `BIND` variable unbound.

- **A bound on a `#sum` or `#count` over guessed atoms that no assignment reaches is refuted by
  enumerating the assignments.** `:- #sum{1,I : y(I)} < 11.` over ten guessed atoms takes
  11-15 s and about 2.3 times longer per further guess (`#count`: 0.6 s, about 1.6 times). The lazy
  grounder learns that the sum cannot reach the bound only once every guess is assigned, and what the
  solver learns from the conflict it then finds rules out little more than that one assignment. `docs/CQELS_ASP_STREAMING.md` states the cost.

- **A NativeStore can lose value records when a query runs during a write.** This is a defect of
  RDF4J 4.3.8, the version this release builds against; it is fixed upstream in RDF4J 5.2.1. Nothing fails
  at the moment of the loss. A statement that references a lost record reads until the value cache evicts
  it or the process restarts; after that a read that decodes it fails with
  `ArrayIndexOutOfBoundsException` in `ValueStore.data2value`. Exposed: `cqels-mcp` with `rdfStorePath`,
  and an embedder's NativeStore that is queried while it is written.

- **A query that reaches its time limit on a NativeStore can corrupt the store's indexes.**
  RDF4J closes the query's iterators from a timer thread while the query is still reading them.
  `cqels-mcp` sets a 30-second limit on every client query and update (`clientQueryTimeoutSeconds`), so a
  client query that runs that long on a store opened with `rdfStorePath` can trigger it. Reproduced on
  RDF4J 5.3.2 against the store alone; not run on 4.3.8 and not reproduced through `cqels-mcp`.


## Using this release

Artifacts resolve anonymously — no token, no `settings.xml`:

```xml
<repositories>
  <repository>
    <id>cqels</id>
    <name>CQELS Releases</name>
    <url>https://maven.cqels.org/releases</url>
  </repository>
</repositories>

<dependency>
  <groupId>org.cqels</groupId>
  <artifactId>cqels-engine</artifactId>
  <version>2.0.0-alpha.23</version>
</dependency>
```

## Verifying this release

The signed manifest and its signature are served from the artifact repository;
the public key is served from a different origin, so verifying with it is not
circular. Take the key from the commit pinned below.

```bash
set -euo pipefail
BASE=https://maven.cqels.org/releases/supply-chain/2.0.0-alpha.23

curl -fsSLO https://raw.githubusercontent.com/cqels/CQELS4J/94413b79cd9fe753860236b9e98725eefbc91e1f/cosign.pub
echo "36dd8daa9988f23eb40c4f3550fa7bdfa3796e5e58cce8d23b9cc6a99f47f30b  cosign.pub" | sha256sum --check --strict - || exit 1

curl -fsSLO "$BASE/SHA256SUMS" -O "$BASE/SHA256SUMS.bundle"
cosign verify-blob --key cosign.pub --bundle SHA256SUMS.bundle \
  --new-bundle-format=false --insecure-ignore-tlog SHA256SUMS
```

The URL is pinned to a commit rather than to `master`, so it keeps working
after a key rotation. `--insecure-ignore-tlog` is expected: these signatures
carry no transparency-log entry, which is precisely why the key's origin
matters. Full walkthrough: https://github.com/cqels/CQELS4J/blob/master/SUPPLY_CHAIN.md
