# Data Representation and Processing Boundary

Campaign C changed how data is represented and transported through the
AISMixer processing path without changing the established observable
behaviour of routing, assembly, metadata ownership, deduplication, or
forwarding.

The Python implementation remains the behavioural reference.

## Scope

Campaign C established a stable internal representation boundary between
ingress producers and the existing processing lifecycle. It made byte
ownership, text provenance, scanner results, and parsed metadata explicit.

It did not introduce:

- native code or C/C++ bindings;
- a processor API or ABI;
- CMake or another native build system;
- multiprocessing or a worker architecture; or
- throughput, latency, memory, or other performance claims.

The normative observable semantics remain in the
[behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md).
This page explains how the representation boundary implements those semantics.

## Production pipeline

```text
UDP / UDPSEC producer
        |
        v
immutable IngressFrame
        |
        v
representation-agnostic mixer queue
        |
        v
direct frame or one legacy IngressEvent adapter
        |
        v
one routing snapshot; source_id match when a table is active
        |
        v
bytes-native scanner -> immutable half-open spans
        |
        v
ParsedSentence -> parse-once fragment and TAG metadata
        |
        v
feed_parsed_outcome()
        |
        v
existing metadata lifecycle, deduplication, routing result, and forwarding
```

The UDP and UDPSEC producers own normalization and frame construction.
`mixer_loop()` only moves queue items; it does not convert, validate, route, or
parse them. The forwarding consumer establishes one accepted-frame boundary,
captures routing once, scans the payload, parses each match, and enters the
existing assembler and forwarding lifecycle.

## `IngressFrame`

`IngressFrame` is the immutable ingress representation. Conceptually it
contains:

- the byte payload;
- ingress kind;
- internal routing `source_id`;
- a candidate alias for emitted TAG `s`;
- remote IP when the producer has one;
- assembler source key; and
- explicit payload text mode.

The text mode is one of:

```text
UTF8_IGNORE
UTF8_SURROGATEPASS
```

Direct bytes-native frames use `UTF8_IGNORE` by default. Legacy text and secure
text frames use `UTF8_SURROGATEPASS`, so lone surrogate code points survive the
text-to-bytes-to-text compatibility path. Text provenance is carried by the
frame rather than guessed later from its payload.

See
[`core/ingress_frame.py`](https://github.com/iliyan85/aismixer/blob/main/core/ingress_frame.py)
for the implementation.

## Producer boundaries

### UDP

Plain UDP deliberately preserves its historical full-datagram normalization
order:

```python
data.decode("utf-8", errors="ignore").strip()
```

The normalized text is then encoded back to UTF-8 and stored in an
`IngressFrame`. Consequences include:

- invalid UTF-8 input bytes are ignored;
- Python Unicode whitespace stripping remains compatibility behaviour;
- a datagram that normalizes to empty still produces an accepted empty frame;
  and
- decode, strip, and re-encode mean this producer path is not zero-copy.

An accepted empty frame still reaches the frame-level routing boundary and
then produces no sentence output.

### UDPSEC

After authenticated decryption and secure message validation, an NMEA payload
must be a string. Secure text is not stripped. It is converted with built-in
`str.encode(..., errors="surrogatepass")` semantics and stored in an
`IngressFrame`.

If the NMEA payload is not a string, no frame is enqueued. The already
established secure ordering remains unchanged: nonce acceptance and session
activity processing occur before frame construction rejects that value. The
packet does not terminate the listener, and later valid packets continue
normally.

Cryptographic packet, replay, session, nonce, and trust details belong on
[Secure UDP and nmea_sproxy](Secure-UDP-and-nmea-sproxy) and
[UDPSEC Security and State](Security-Model).

## Compatibility adapter

The legacy boundary is:

```text
IngressEvent -> frame_from_ingress_event() -> IngressFrame
```

`IngressEvent` remains a supported compatibility surface. A valid string
`raw_line`, including a string subclass, is adapted once with explicit legacy
text provenance. A non-string payload produces no frame. Unsupported queue
items, including bare strings and bytes, are also ignored.

A direct `IngressFrame` passes through coercion by object identity. After a
direct frame is accepted or a compatibility event is adapted, both use the
same routing, scanning, parsing, assembly, metadata, deduplication, and
forwarding pipeline.

## Bytes-native scanning

Scanning operates against `frame.payload` as bytes. Each immutable result
contains half-open byte spans:

```text
[start, end)
```

The spans point into the original payload. The scanner itself does not decode
or copy sentence or associated TAG text. Sentence-family acceptance and
checksum-field syntax remain governed by the
[behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md).

This is bytes-native scanning, not a claim that the complete data plane is
zero-copy or bytes-native. See
[`core/nmea_scanner.py`](https://github.com/iliyan85/aismixer/blob/main/core/nmea_scanner.py).

## Parse-once metadata

Each immutable `ParsedSentence` retains:

- its original `IngressFrame`;
- the scanner match and its spans;
- parsed NMEA fragment metadata; and
- parsed associated TAG metadata.

Only required slices are materialized as text using the frame's explicit text
mode. Parsed fragment fields include declared total, ordinal, sequential ID,
and channel. Relevant TAG fields include:

- TAG `s`, where absence and an explicit empty `s:` remain distinct;
- TAG `c` as both exact `c_text` and an independently parsed integer candidate;
  and
- TAG `g` as structural part, total, and group-ID text, with a separate
  preservable group-ID candidate.

The structural recognition of TAG `g` is therefore distinct from deciding
whether its group ID is eligible for preservation.

A digit-like malformed timestamp such as `c:²` remains visible as exact text,
but has no integer timestamp candidate because Python cannot convert it with
`int()`. It cannot terminate the forwarding consumer. Exact TAG edge cases
remain in the [TAG Handling](TAG-Handling) page and the
[behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md).

See
[`core/parsed_sentence.py`](https://github.com/iliyan85/aismixer/blob/main/core/parsed_sentence.py).

## Routing scope

Each accepted direct or successfully adapted frame receives:

- one immutable routing snapshot; and
- when that snapshot has an active table, one route match based on
  `frame.source_id`.

Every accepted sentence scanned from that frame reuses the same table and
match. A frame with no accepted sentences still crosses this boundary. An
invalid compatibility event or unsupported queue item stops before it and
therefore receives no snapshot or match.

A concurrent routing replacement affects a later accepted frame, not the frame
already being processed. For multipart input spanning several frames, the
frame that carries the completing fragment supplies the routing result used
for completed output.

## Parsed assembler boundary

Production assembly enters through `feed_parsed_outcome()`. The assembler uses
the fragment total, ordinal, sequential ID, and channel already retained by
`ParsedSentence`; it does not split or reparse those fields.

The parsed API and legacy string APIs `feed()` and `feed_outcome()` converge on
one lifecycle implementation. Campaign A ordering, duplicate, conflict,
completion, and timeout semantics remain unchanged. Campaign B limits, expiry,
reset, cleanup, discarded-key, and statistics semantics also remain unchanged.

The current Python compatibility assembler still materializes the exact
matched sentence span as text and stores pending and completed sentences as
strings. It is not a bytes-native assembler. See
[`assembler.py`](https://github.com/iliyan85/aismixer/blob/main/assembler.py).

## Deduplication and output

Campaign C did not change:

- logical deduplication identity;
- global versus per-target deduplication scope;
- group-atomic multipart decisions;
- outbound TAG format and ownership;
- CRLF output;
- forwarder APIs;
- metadata cleanup; or
- sequential, non-transactional delivery behaviour.

The logical key remains:

- the exact extracted sentence string for a single sentence; or
- the ordinally ordered tuple of exact extracted sentence strings for a
  multipart group.

Ingress TAG metadata is not part of either key. Output remains string-based
NMEA/TAG data passed through the existing forwarder APIs.

## Compatibility and deferred work

| Implemented now | Deferred |
|---|---|
| Immutable ingress frames | Stable processor contract |
| Bytes-native scanning | Differential processor conformance surface |
| Immutable half-open spans | Native implementation or bindings |
| Parse-once fragment and TAG metadata | Bytes-native assembler and output state |
| Parsed assembler production path | Benchmarks and profiling |
| Legacy `IngressEvent` compatibility adapter | Multiprocessing and process ownership |
| Direct UDP and UDPSEC producer frames | Broader ingress and egress adapter architecture |

These deferred items are design work, not implied functionality or a schedule.
See the [Roadmap](Roadmap).

## Campaign C closure

The Campaign C closure snapshot is dated 2026-07-25. This Wiki audit used
source branch `main` at commit
[`120ce1d81ef4eb291f73dfe646e26a2452d5fa32`](https://github.com/iliyan85/aismixer/commit/120ce1d81ef4eb291f73dfe646e26a2452d5fa32)
(`Document Campaign C closure`). The normative behavioural contract records
Campaign C implementation snapshot
[`8f3e608611bfc9e6c4f0dc92e5087618917a354d`](https://github.com/iliyan85/aismixer/commit/8f3e608611bfc9e6c4f0dc92e5087618917a354d)
and its final full-suite baseline: 1,164 passed, 18 skipped, and 0 failed
(1,182 collected). That historical count is not a promise that the suite will
remain fixed.

Authoritative and implementation sources:

- [README](https://github.com/iliyan85/aismixer/blob/main/README.md)
- [Behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md)
- [Roadmap](https://github.com/iliyan85/aismixer/blob/main/ROADMAP.md)
- [`core/ingress_frame.py`](https://github.com/iliyan85/aismixer/blob/main/core/ingress_frame.py)
- [`core/nmea_scanner.py`](https://github.com/iliyan85/aismixer/blob/main/core/nmea_scanner.py)
- [`core/parsed_sentence.py`](https://github.com/iliyan85/aismixer/blob/main/core/parsed_sentence.py)
- [`assembler.py`](https://github.com/iliyan85/aismixer/blob/main/assembler.py)
- [`aismixer.py`](https://github.com/iliyan85/aismixer/blob/main/aismixer.py)
- [`aismixer_secure.py`](https://github.com/iliyan85/aismixer/blob/main/aismixer_secure.py)
