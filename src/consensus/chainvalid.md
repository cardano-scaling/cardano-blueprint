# Chain validity

A chain of blocks has to be valid in order to be considered for adoption. In
particular the mainnet chain _is_ valid.

Validity is defined by induction on the length of the chain as:

- The first block on the chain fragment is valid,
- The tail of the chain fragment is valid.

For a block to be considered valid it has to be valid in three directions:

- The [envelope](#the-envelope-of-a-header) of the header must be valid,
  validity in this dimension is a Consensus responsibility.
- The header must be valid, validity in this dimension is defined by the
  [Consensus Protocol](./#the-consensus-protocol-in-cardano) in effect.
- The body must be valid, validity in this dimension is defined by the [Ledger
  era](https://github.com/cardano-foundation/CIPs/blob/master/CIP-0059/feature-table.md)
  in effect. This check belongs to the Ledger layer so we will omit its details
  in the rest of the document.

From the description below, we omit the Ouroboros Classic case as such protocol
has been effectively retired once (P)BFT were implemented. On the original
implementation of Ouroboros Classic, the concept of Epoch Boundary Blocks (EBBs)
was introduced, blocks which were made redundant by Ouroboros BFT. Such blocks
had the peculiarity of sharing the slot number with the parent block and the
block number with the subsequent block.

> [!WARNING]
>
> TODO: this whole page could probably benefit of formal specs.

<!-- toc -->

## The Envelope of a header

The Envelope of a header consists of the ledger-independent data of a block,
such as block number, slot, hash, shape of the block, size, ... These checks are
independent of the actual Consensus Protocol in effect and are used as a first
sanity check on received blocks.

An envelope is valid if:

- The block number is greater or equal (if the previous one was an EBB) to the
  previous one,
- The slot number is greater or equal (if it is an EBB) to the previous one,
- The hash of the previous block is the expected one,
- If the block is a known checkpoint, check that it matches the information of
  such known checkpoint,
- The era of the header matches the era of the body,
- In Byron, the block is not an EBB when none was expected,
- In Shelley:
  - The protocol version in the block is not greater than the maximum version
    understood by the node (note that this check depends on each node's version,
    so this check might pass in up-to-date nodes and fail in out-of-date nodes
    for the same block).
  - The header is no larger than the maximum header size allowed by the protocol
    parameters,
  - The body is no larger than the maximum body size allowed by the protocol
    parameters.

## Ouroboros BFT

In Ouroboros BFT, a block is a tuple $B_i = (h, d, sl, \sigma_{sl},
\sigma_{\text{block}})$ where

- $h$ is the hash of the previous block,
- $d$ is a set of transactions,
- $sl$ is a (slot) time-stamp,
- $\sigma_{sl}$ is a signature of the slot number, and
- $\sigma_{\text{block}}$ is a signature of the entire block.

We can reorganize the contents of a block in _header_ and _body_ following the
[Header|body split](./#headerbody-split). The _body_ would contain
the list of transactions $d$, and the _header_ would contain all the rest of the
data.

A block is said to be _valid_ if:

- The header is valid:
  - Signatures are correct, both for the slot and for the entire block,
    - The issuer of the block was delegated in the Genesis block,
    - The issuer has not signed more than the allowed number of blocks recently
      (TODO: where does this come from? the signature scheme? It doesn't seem to
      appear in the paper)
  - The slot of the block is greater than the last signed slot in the chain,
  - $h$ is indeed the hash of the previous block,
- The body, $d$, is a valid sequence of transactions to be applied on top of the
  Ledger State resulted from applying all previous blocks since the Genesis
  block. Notice the validity of these transactions is defined in the Ledger
  layer.

See Figure 1 in the [paper][bft].

## Ouroboros PBFT

Ouroboros PBFT has two separate rules for validity of blocks, depending on
whether they are Epoch Boundary Blocks or Regular Blocks:

- An Epoch Boundary Block is _valid_ if its header is valid.

- A Regular Block is _valid_ if it is valid for Ouroboros BFT.

## Ouroboros Praos

Ouroboros Praos is the protocol of the Babbage and Conway eras (see the
[table of eras](./#the-consensus-protocol-in-cardano)). On top of a valid
[envelope](#the-envelope-of-a-header), a header is valid for Praos if it passes
the eight checks below. In the formal specification they are the premises of
two rules: `OCERT`, which checks the operational certificate, and `PRTCL`,
which checks the VRF values. The rules do not order the checks, so two
implementations may name a different first failure for a header that fails
more than one. The Haskell node runs checks 1, 2, 3 and 8, then 4 to 7, and
stops at the first one that fails.

The checks read these fields of the `header_body`: `slot`; `issuer_vkey`, the
cold key of the stake pool; `vrf_vkey`; `vrf_result`, a VRF output and its
proof; and `operational_cert`, which holds `hot_vkey`, `sequence_number`,
`kes_period` and `sigma`. They also read the `body_signature` that follows the
`header_body`.

Three constants of the chain are used: `SlotsPerKESPeriod`, `MaxKESEvo` and
the active slot coefficient `f`.

### Checks that need only the header

1. **The certificate is in its validity window.** Let `kp` be `slot` divided
   by `SlotsPerKESPeriod`, rounded down, and `c0 = kes_period`. Then
   `c0 <= kp` and `kp < c0 + MaxKESEvo`.
1. **The cold key signed the certificate.** `sigma` is a valid Ed25519
   signature under `issuer_vkey` over 48 bytes: `hot_vkey`, then
   `sequence_number` and `kes_period`, each as 8 bytes, big-endian.
1. **The hot key signed the header body.** `body_signature` is a valid KES
   signature under `hot_vkey` over the `header_body`, for the evolution
   `t = kp - c0`. `t` is defined only if `c0 <= kp`. The KES scheme is the sum
   composition of Malkin, Micciancio and Miner over Ed25519 and Blake2b-256,
   six levels deep. A key therefore has 64 evolutions. `MaxKESEvo` is lower,
   62 in the Shelley specification, so check 1 keeps `t` below it. A signature
   is 448 bytes: the Ed25519 signature of the leaf, then for each level, from
   the lowest to the highest, the two verification keys of that level. The key
   of a level is the Blake2b-256 hash of its two child keys.

### Checks that need the state of the chain

These checks need three values that depend on the chain the header extends:
the stake distribution by pool that the ledger provides for `slot`; the epoch
nonce `eta0`, which changes only at the start of an epoch; and the map `cs`
from pools to the last certificate issue number seen on this chain.

4. **The pool is known.** Let `hk` be the Blake2b-224 hash of `issuer_vkey`.
   The stake distribution has an entry for `hk`. The entry gives the pool's
   relative stake `s` and the hash of its registered VRF key.
1. **The VRF key is the registered one.** The Blake2b-256 hash of `vrf_vkey`
   equals the registered hash.
1. **The VRF proof is valid.** The proof in `vrf_result` verifies under
   `vrf_vkey` for the input given here, and the output in `vrf_result` is the
   64-byte output that the proof certifies. The input is the Blake2b-256 hash
   of 40 bytes: `slot` as 8 bytes, big-endian, then `eta0`. If `eta0` is the
   neutral nonce, which has no bytes, the Haskell node hashes the 8 bytes of
   the slot alone. The VRF is ECVRF-ED25519-SHA512-Elligator2 with 80-byte
   proofs, as in version 03 of the IETF draft.
1. **The pool is entitled to lead the slot.** Let `l` be the Blake2b-256 hash
   of the byte `0x4c` (the letter L) followed by the VRF output, read as a
   big-endian number, and `p = l / 2^256`. Then `p < 1 - (1 - f)^s`. If
   `f = 1`, the check passes. The Haskell node evaluates the inequality in
   fixed-point arithmetic with 34 decimal digits, so an implementation that
   evaluates it exactly can differ from the node for a leader value at the
   boundary. See [Leadership check in Ouroboros
   Praos](./forging.md#leadership-check-in-ouroboros-praos).
1. **The certificate issue number moves by at most one.** Let
   `n = sequence_number`, and let `m` be `cs[hk]` if the map has an entry, or
   `0` if it has none and the pool has an entry in the stake distribution.
   Then `n = m` or `n = m + 1`. If neither has an entry, the header is
   invalid.

A valid header changes the state: `cs[hk]` becomes `n`, and a nonce derived
from the VRF output enters the evolving nonce. The evolution of the nonces is
not described here.

> [!WARNING]
>
> The formal specifications differ from this text in some byte-level points.
> This text follows the CDDL and the Haskell node.
>
> - VRF input: the Babbage and the consensus specification write `XOR` where
>   the node hashes the concatenation.
> - Leader value: the consensus specification divides by `2^512`, the range
>   of the 64-byte value that Shelley used. Since Babbage the value is a
>   32-byte hash, so the range is `2^256`.
> - The Shelley specification allows `2^7` KES evolutions, cites version 06
>   of the VRF draft and names BLAKE2b-224 for all verification keys. The
>   CDDL has a 448-byte KES signature, which is six levels, and a 32-byte
>   hash of the VRF key. The VRF proofs of the node verify as version 03.

## Ouroboros TPraos

TODO

## Skipping the validation checks on trusted data

Blocks can be applied much more quickly if they are known to have been
previously validated, as the outcome will be exact same, since they can only
validly extend a single chain.

This can be leveraged to skip such checks when replaying a chain that has
already been validated, for example when restarting a node and having to replay
the chain from scratch.

[bft]: https://iohk.io/en/research/library/papers/ouroboros-bft-a-simple-byzantine-fault-tolerant-consensus-protocol/
