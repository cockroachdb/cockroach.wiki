# Storage Key Design Doc

## Objective

Partition the RocksDB keyspace by range. This will resolve several
classes of race conditions arising from the shared top-level keyspace,
at the expense of making splits (and merges) more expensive.

## Goals

* Ensure that a new range created by a split does not share storage
  with the range it was split from (fixing
  [#1644](https://github.com/cockroachdb/cockroach/issues/1644))
* Ensure that when a range is removed from a store and re-added,
  the new copy does not share storage with the old copy (fixing
  [#768](https://github.com/cockroachdb/cockroach/issues/768))

## Background

Currently, keys in the distributed sorted map correspond more or less
directly to keys in RocksDB. This makes splits and merges cheap
(since the bulk of the data does not need to be moved to a new
location), but it introduces ambiguity since the same RocksDB key
may be owned by different ranges at different times.

For a concrete example of the problems this can cause (discussed more
fully in
[#1644](https://github.com/cockroachdb/cockroach/issues/1644)),
consider a node `N3` which is temporarily down while a range `R1` is
split (creating `R2`). When the range comes back up, the leaders of
both `R1` and `R2` (`N1` and `N2` respectively) will try to bring it
up to date. If `R2` acts first, it will see that `N3` doesn't have any
knowledge of `R2` and so it sends a snapshot. The snapshot will replace
data in `R2`'s keyspace, which `N3`'s replica of `R1` still covers.
`N3` cannot correctly process any messages relating to `R2` until `R1`
has caught up to the point of the split.

A related issue occurs with replica changes: when a replica of `R1` is
removed from `N1`, the actual data is garbage-collected lazily. If the
range is then re-added to `N1`, the new leader may try to initialize
the range in a race with the garbage collector removing it.

## Detailed Design

### Raft Replica ID

First, we introduce the concept of a **raft replica ID**. A replica ID
is generated with every `ChangeReplicas` call and stored in the
`Replica` message of the range descriptor. Replica IDs are
monotonically increasing within a range and never reused. They are
generated using a `next_replica_id` field which will be added to the
`RangeDescriptor` (alternative generation strategies include using
the raft log position or database timestamp of the `EndTransaction`
call that commits the membership change, but this information is less
accessible at the point where it would be needed).

The `Store`'s internal maps will use the (raft ID, replica ID) pair as
keys, and `Range` will have a `replicaID` attribute. This will allow
two `Ranges` with the same raft ID to coexist (this will only occur
during brief windows, as the older replica will be garbage-collected
soon after we discover a newer replica of the same range). The `Store`
will also maintain a map from raft ID to the highest existing replica
ID for that range. The `DistSender` will send the replica ID in the
header of every request, and the receiver will reject requests with
incorrect replica IDs (This will be rare since a range will normally
be absent from a node for a time before being re-replicated).

The raft transport will send the replica ID with every
`RaftMessageRequest` (TODO(bdarnell): how will it get it? Will
`MultiRaft` itself need to be aware of replica IDs for proper
synchronization?). This is how the `Store` will learn of the replica
ID for new ranges. The `Store` will drop incoming messages with a
replica ID that is less than the last known one for the range (in
order to minimize disruption from out-of-date servers).

### Key encoding

Second, we introduce a new level of key encoding at the storage level.
For clarity, the existing `proto.EncodedKey` type will be renamed to
`proto.MVCCKey`, and the three levels of encoding will be as follows:

* `Key`: a raw key in the monolithic sorted map.
* `StorageKey`: a `Key` prefixed with a raft ID and replica ID.
* `MVCCKey`: a `StorageKey` suffixed with a timestamp.

The functions in `storage/engine` will take `StorageKeys` as input and
use `MVCCKeys` internally. All code outside the `storage` package will
continue to use raw `Keys`, and even inside the `storage` package
conversion to `StorageKey` will usually be done immediately before a
call to an MVCC function.

The actual encoding will use fixed-width big-endian integers, similar
to the encoding of the timestamp in MVCCKey. Thus a fully-encoded key
is:

```
+---------------------------------------------------------+
|                     proto.MVCCKey                       |
+---------------------------------+
|       proto.StorageKey          |
                     +------------+
                     | proto.Key  |

Raft id | Replica ID | Raw key    | Walltime | Logical TS |
8 bytes | 8 bytes    | (variable) | 8 bytes  | 4 bytes    |
```

TODO(bdarnell): Do we need 64 bits for raft ID? for replica ID? Should
they be varints? or will rocksdb's prefix encoding make that moot?

### Splitting and snapshotting

Ranges can be created in two ways (ignoring the initial bootstrapping
of the first range): an existing range splits into a new range on the
same store, or a raft leader sends a snapshot to a store that should
have a replica of the same range but doesn't. Splitting is currently
handled as a special case which avoids copying most of the data, which
leads to races as described in
[#1644](https://github.com/cockroachdb/cockroach/issues/1644).

With the introduction of `StorageKey` encoding, a raft snapshot that
arrives before the left-hand range has processed a split no longer
corrupts the left-hand range, so snapshots can be processed just as
before. Splits, however, will need to

1. Scan the engine for any data under the storage key of the new
   range. If there is anything there, then a snapshot occurred before
   the split and we must not write over the data that it has put
   there. Instead, we just discard any data that we would have copied
   into the new range. Note that this is not racy since it is
   serialized by the single raft goroutine per `Store`.
2. Iterate over all data in the current range that belongs in the new
   range. Delete each record from this range and copy it to the new
   one (or discard it if the new range already exists). It is
   important that the delete and copy happen in the same batch so the
   split is atomic.

TODO(bdarnell): `ApplySnapshot` happens in the `Store`'s raft
goroutine, but raft may call other (read-only) methods on its own
goroutine. I think this is safe (raft already has to handle the data
changing out from under it in other ways), but we should double-check
that raft behaves sanely in this case.

## Future work

* Whenever a split and snapshot race, we are wasting work, since the
  snapshot will be ignored if the split completes while the snapshot
  is in flight. It's probably worthwhile to prevent or delay sending
  snapshots when an in-progress split should be able to accomplish the
  same thing more cheaply. This is less of an issue currently as new
  ranges are started in a leaderless state and so no snapshots will be
  sent until a round of elections, but we intend to kick-start
  elections in this case to minimize unavailability so we will need to
  be mindful of the cost of premature snapshots.
