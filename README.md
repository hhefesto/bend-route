# route: an HTTP API as a value (servant)

**What it means.** An API (`rt.Api`) is a description: literal segments,
captures, query parameters, headers, the peer, a JSON or byte body, a method
and the shape it answers, a raw application, choices. It means:

- `rt.In(api)`: the type of what a request gives it (a sum over its routes,
  each the product of what that route reads);
- `rt.go(api, req)`: the request read as that: a hit, a miss (try the next
  alternative: 404, 405, 415, or a capture that does not read) or a final
  error (400), with servant's order of what is checked when;
- `rt.Server(api)`: the type of its server, a function on the description
  (servant's type family): a choice is a pair of servers, a capture a function
  of its value, a method an IO of its reply;
- `rt.serve(api, server, req)`: apply the server to what `go` read, and
  write its reply as JSON.

A choice is left-biased: the first hit, or the first final error, else the
most telling miss. `rt.docs(api)` lists the endpoints from the same value.

**As servant reads a request, where it matters to a client.** A JSON body
may be named by a bend-json `Shape` (`rt.Json{shape, k}`): it is read as
aeson's generic `FromJSON` reads it, the server is given the value
normalized (`J.js.Json`), and a body that does not read is the final 400
with aeson's own words, as servant answers it (`rt.Body` reads by a
`Codec` shape, and says only that the body is not the JSON wanted). A
capture or a parameter may be an Int64 (`rt.TI64{}`): http-api-data's
signed decimal within 64 bits, given to the server as its digits (`rt.TInt`
reads into a Nat, and a Nat past 2^48-1 stops a Bend program: a path such
as `/x/99999999999999999999` would). Written for xpsOasis, whose
comparison against its Haskell backend checks them.

**Laws** (`PROPOSED.bend`, proved in `PROOF.bend`; `bend PROOF.bend
--verdict`: ALL PROOFS CHECK). An API means what serving it does, so each
law is an equation of `rt.serve` on every request and every server:

- `alt_id_left`, `alt_id_right`: `Nothing` is choice's identity, on either
  side (no miss tells less than `Nothing`'s NotFound);
- `alt_assoc`: choice is associative (the servers grouped the same way):
  the first to answer, the first final error, or the most telling miss, as
  misses are ordered (`max_assoc`, the order's 64 cases computed);
- `seg_dist`: a segment distributes over a choice: `/p` before `a | b`
  serves as `/p a | /p b`;
- `text_round`: a text capture reads back what is printed for it.

Mutants (`./mutants.sh`, each caught; the proof that fails first):
nothing-hides-misses (`id_left.res`), second-bad-is-a-miss (`id_left.res`),
second-sees-no-path (`alt_id_left`), unsupported-yields (`id_right.res`),
misses-in-a-ring (`max_assoc`), segment-read-twice (`seg.ps`),
text-trimmed (`text_round`).

Not yet: a number capture's print-then-parse (it needs Nat.show's digits
reasoned about), and a router built from the description proved equal to it.

## This repository

Written for mugen-app (mugen's chat in a browser) as part of its Bend
backend, which replaced a Haskell one: a mention above of `backend/`,
`server/` or `server/test/compare.sh` is that app's. The libraries written
with it: [bend-wire](https://github.com/hhefesto/bend-wire), [bend-json](https://github.com/hhefesto/bend-json), [bend-files](https://github.com/hhefesto/bend-files), [bend-md](https://github.com/hhefesto/bend-md), [bend-sha2](https://github.com/hhefesto/bend-sha2), [bend-radix](https://github.com/hhefesto/bend-radix), [bend-text](https://github.com/hhefesto/bend-text), [bend-time](https://github.com/hhefesto/bend-time), [bend-entropy](https://github.com/hhefesto/bend-entropy), [bend-bcrypt](https://github.com/hhefesto/bend-bcrypt), [bend-bucket](https://github.com/hhefesto/bend-bucket).

**Using it.** Bend imports by path: clone this repository as `bend-route/`
beside your code, with the ones it imports beside it (`bend-json/`, `bend-wire/`),
and import it: `import ../bend-route/Route.bend as X`. In a Nix build, copy the flake's
source (or its `packages.default`) there.

**Checks** (`nix flake check`, with the pinned Bend 2.0.39):
`bend PROOF.bend --verdict` (its laws, rechecked by the BendTT kernel);
`./mutants.sh` (each mistake in `probe/mutants/` caught by the laws);
`bend FILE.bend --check-only` on each module.

**License**: MIT (`LICENSE`).
