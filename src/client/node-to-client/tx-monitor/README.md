# LocalTxMonitor

**Mini-protocol number: 9**

> Protocol version: since NodeToClientV_12. `MsgGetMeasures` and
> `MsgReplyGetMeasures` since NodeToClientV_20.

`LocalTxMonitor` lets a local client, such as a wallet, an explorer or a dApp
backend, look at the transactions in its node's mempool. The client takes a
*snapshot* of the mempool, then walks through its transactions one at a time,
checks whether a given transaction is in it, or asks how full the mempool is.

The protocol gives no guarantee that the client sees every transaction that
passes through the mempool. A transaction can enter and leave the mempool between
two snapshots, for instance when a block includes it. This is no worse than what
can happen anyway: a node can miss a transaction before it reaches its mempool.

## State machine

```mermaid
graph LR
   classDef client color:black,fill:PaleGreen,stroke:DarkGreen;
   classDef server color:black,fill:PowderBlue,stroke:DarkBlue;

   StDone(((StDone)))

   i(( )) --> StIdle
   StIdle --MsgDone--> StDone
   StIdle --MsgAcquire--> StAcquiring
   StAcquiring --MsgAcquired--> StAcquired
   StAcquired --MsgAwaitAcquire--> StAcquiring
   StAcquired --MsgRelease--> StIdle
   StAcquired -- MsgNextTx --> StBusyNextTx("StBusy NextTx")
   StBusyNextTx -- MsgReplyNextTx --> StAcquired
   StAcquired -- MsgHasTx --> StBusyHasTx("StBusy HasTx")
   StBusyHasTx -- MsgReplyHasTx --> StAcquired
   StAcquired --MsgGetSizes--> StBusyGetSizes("StBusy GetSizes")
   StBusyGetSizes --MsgReplyGetSizes--> StAcquired
   StAcquired --MsgGetMeasures--> StBusyGetMeasures("StBusy GetMeasures")
   StBusyGetMeasures --MsgReplyGetMeasures--> StAcquired

   class StIdle,StAcquired client
   class StAcquiring,StBusyNextTx,StBusyHasTx,StBusyGetSizes,StBusyGetMeasures server
```

### State agencies

| State              | Agency                                          |
| :----------------- | :---------------------------------------------- |
| StIdle             | <span class="agency-initiator">Initiator</span> |
| StAcquiring        | <span class="agency-responder">Responder</span> |
| StAcquired         | <span class="agency-initiator">Initiator</span> |
| StBusy NextTx      | <span class="agency-responder">Responder</span> |
| StBusy HasTx       | <span class="agency-responder">Responder</span> |
| StBusy GetSizes    | <span class="agency-responder">Responder</span> |
| StBusy GetMeasures | <span class="agency-responder">Responder</span> |

### State transitions

| From state         | Message             | Parameters                       | To state           |
| :----------------- | :------------------ | :------------------------------- | :----------------- |
| StIdle             | MsgAcquire          |                                  | StAcquiring        |
| StIdle             | MsgDone             |                                  | End                |
| StAcquiring        | MsgAcquired         | `slot`                           | StAcquired         |
| StAcquired         | MsgAwaitAcquire     |                                  | StAcquiring        |
| StAcquired         | MsgRelease          |                                  | StIdle             |
| StAcquired         | MsgNextTx           |                                  | StBusy NextTx      |
| StBusy NextTx      | MsgReplyNextTx      | `tx` or nothing                  | StAcquired         |
| StAcquired         | MsgHasTx            | `txId`                           | StBusy HasTx       |
| StBusy HasTx       | MsgReplyHasTx       | `bool`                           | StAcquired         |
| StAcquired         | MsgGetSizes         |                                  | StBusy GetSizes    |
| StBusy GetSizes    | MsgReplyGetSizes    | `capacity`, `size`, `count`      | StAcquired         |
| StAcquired         | MsgGetMeasures      |                                  | StBusy GetMeasures |
| StBusy GetMeasures | MsgReplyGetMeasures | `count`, `{name => (size, cap)}` | StAcquired         |

## Snapshots

`MsgAcquire` takes a snapshot of the mempool as it is when the server receives
the message. `MsgAcquired` returns the slot of the block the mempool is
currently validating its transactions against, that is the slot after the tip of
the node's selected chain. Every request in `StAcquired` is answered from that
snapshot, so the client gets a consistent view even while the mempool changes.

`MsgAwaitAcquire` replaces the snapshot with a new one, and blocks until the
mempool differs from the snapshot held: some transaction was added or removed,
or the slot changed. A client that follows the mempool therefore loops on
`MsgAwaitAcquire` rather than polling with `MsgRelease` and `MsgAcquire`.

## Requests on a snapshot

- `MsgNextTx` returns the next transaction of the snapshot that the server has
  not returned yet, in the order the transactions entered the mempool.
  `MsgReplyNextTx` without a transaction means the client has seen all of
  them.
- `MsgHasTx` tells whether the snapshot holds the transaction with the given
  identifier.
- `MsgGetSizes` returns, in this order, the mempool capacity in bytes, the
  total size in bytes of the snapshot's transactions, and their number.
- `MsgGetMeasures` returns, for each resource the mempool limits, the amount
  used and the capacity: `transaction_bytes`, `ex_units_memory`,
  `ex_units_steps` and `reference_scripts_bytes` in `cardano-node`. Unlike
  `MsgGetSizes`, the amounts and the transaction count only cover the
  transactions that `MsgNextTx` has not returned yet.

A typical client loop:

```
MsgAcquire          →
                    ← MsgAcquired 1234
MsgNextTx           →
                    ← MsgReplyNextTx tx1
MsgNextTx           →
                    ← MsgReplyNextTx
MsgAwaitAcquire     →
                      (blocks until a new transaction enters the mempool)
                    ← MsgAcquired 1234
MsgNextTx           →
                    ← MsgReplyNextTx tx1
MsgNextTx           →
                    ← MsgReplyNextTx tx2
MsgNextTx           →
                    ...
```

## Codecs

```cddl
;; messages.cddl
{{#include messages.cddl}}
```

The transaction identifier is the one used by `TxSubmission2`, tagged with the
era:

```cddl
;; txid.cddl
{{#include ../../../network/node-to-node/txsubmission2/txid.cddl}}
```

A transaction is tagged with its era. From Shelley on it is wrapped in
CBOR-in-CBOR, so that a client can keep its original bytes, for instance to
compute its identifier:

```cddl
;; localtxmonitortx.cddl
{{#include localtxmonitortx.cddl}}
```

Up to Conway, these are the same bytes as a transaction submitted with
`LocalTxSubmission` or relayed by `TxSubmission2`. The `bool` in
`conway.transaction` is the `is_valid` flag as the node computed it: since
Alonzo, a node admits into its mempool a transaction from a peer whose scripts
fail, with that flag set to `false`.

<div class="leios">

### From the Dijkstra era on

The era tag of each transaction selects its encoding: Byron to Conway
transactions keep the encodings above, and a Dijkstra transaction (era index 7)
takes the form below.

[CIP-0167] removes the `is_valid` flag from the transaction its author submits
(`dijkstra.mempool_transaction`) and adds it at the end of the transaction a
block carries (`dijkstra.block_transaction`). `LocalTxMonitor` serves the
latter, with that flag as the node computed it:

```cddl
{{#include ../../../ledger/eras/dijkstra.cddl:5:24}}
```

</div>

## Further reading

- [Network specification](https://ouroboros-network.cardano.intersectmbo.org/pdfs/network-spec/network-spec.pdf),
  section on the local transaction monitor mini-protocol.
- [ouroboros-network `LocalTxMonitor` type](https://github.com/IntersectMBO/ouroboros-network/blob/main/ouroboros-network/protocols/lib/Ouroboros/Network/Protocol/LocalTxMonitor/Type.hs)
  and [consensus server](https://github.com/IntersectMBO/ouroboros-consensus/blob/main/ouroboros-consensus/src/ouroboros-consensus/Ouroboros/Consensus/MiniProtocol/LocalTxMonitor/Server.hs).

[cip-0167]: https://github.com/cardano-foundation/CIPs/tree/master/CIP-0167
