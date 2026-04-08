# Incident Report: Transaction Flood Load Test

**Date:** April 8, 2026
**Severity:** None (load test, no data loss or chain disruption)
**Duration:** ~5 minutes of elevated load
**Affected node:** Penestanan (local dev node)

---

## Abstract

We submitted a burst of ~32,000 transactions to a single node (Penestanan) on a 4-node devnet. The node accepted all transactions into its ready queue, produced blocks throughout, and converged with the network afterward. No transactions were lost and no chain integrity issues occurred.

Several alarming-looking log messages appeared during the test -- "Possible safety violation," "Ran out of free WASM instances," and "channel is full" warnings. After investigation, all three are benign: the first is a misleading label on a harmless no-op in upstream Substrate code, the second is a WASM instance cache miss that self-heals by allocating on the fly, and the third is a notification channel overflow that does not affect transaction intake or block production.

The only recommended code change is a three-line guard to suppress the misleading "safety violation" warning.

---

## What Happened

| Time | Event |
|------|-------|
| T+0 | ~32,000 transactions submitted to Penestanan via RPC |
| T+0 to T+~5m | Transactions validated and entered the ready queue (peak: 32,304 ready) |
| T+0 to T+~5m | Warning logs appeared: WASM instance cache misses, notification channel overflow, re-finalization no-ops |
| T+~5m onward | Pool drains normally as blocks include transactions; all 4 nodes stay in consensus |

Dashboard at peak load:

| Node | Txs in ready queue | Finalized | Peers | Block |
|------|-------------------|-----------|-------|-------|
| a1-planck | ~1,047 | #846 | 3 | ~1,047 |
| a2-planck | ~1,053 | #846 | 3 | ~1,053 |
| nebuchadnezzar | ~1,052 | #845 | 3 | ~1,052 |
| **Penestanan** | **32,304** | **#846** | **3** | **32,304** |

The telemetry field "transactions in queue" is `txpool_status.ready` -- the count of validated transactions in the pool's ready queue, confirmed at `sc-service-0.56.0/src/metrics.rs:229`.

---

## Log Messages Explained

### 1. "Possible safety violation: attempted to re-finalize last finalized block"

**Verdict: False alarm. Completely harmless.**

This warning comes from upstream Substrate (`sc-service-0.56.0/src/client/client.rs:872-877`):

```rust
if hash == info.finalized_hash {
    warn!(
        "Possible safety violation: attempted to re-finalize last finalized block {:?} ",
        hash,
    );
    return Ok(())
}
```

Our `finalize_canonical_at_depth` runs after every block import. It computes `finalize_number = best_number - 179`. When an imported block does not advance the best block (e.g., it's on a weaker fork), the finalize target is the same block that was already finalized. Substrate detects `hash == info.finalized_hash`, logs this scary-sounding warning, and returns `Ok(())`. No state change occurs.

**Why this can never be a real safety violation here:** Finalization depth is 179 blocks at 12-second block time = ~36 minutes of lag. The flood lasted ~5 minutes. Shallow tip reorgs cannot reach the finalization boundary.

### 2. "Ran out of free WASM instances"

**Verdict: Performance warning only. No transactions dropped.**

Source: `sc-executor-0.47.0/src/wasm_runtime.rs:140-146`:

```rust
None => {
    tracing::warn!(target: "wasm-runtime", "Ran out of free WASM instances");
    let mut instance = self.module.new_instance()?;
    f(&*self.module, &mut *instance, self.version.as_ref(), ext)
},
```

When the pre-allocated WASM instance cache is exhausted, the executor allocates a fresh instance on the fly and proceeds normally. Validation is slower (no instance reuse), but succeeds. All 32,304 transactions were validated and entered the ready queue.

### 3. "Trying to notify an import but the channel is full"

**Verdict: Noise. Does not affect transaction intake or block production.**

Source: `sc-transaction-pool-44.1.0/src/graph/validated_pool.rs:348-362`.

The tx import notification channel has a hardcoded buffer of 1,024 (`validated_pool.rs:748`). This channel only signals the mining worker *when* to consider rebuilding the block template -- it does not carry transactions. The miner pulls transactions directly from the pool's `ready()` iterator during block building. Mining template rebuilds are separately capped at 2/sec. Overflowing this channel has no effect on transaction acceptance or block content.

### 4. "block has an unknown parent" / Reorg messages

**Verdict: Normal PoW behavior during temporary desync.**

While Penestanan was busy validating transactions, peer nodes continued mining. Blocks arrived slightly out of order during catch-up, causing transient "unknown parent" rejections (re-requested automatically by the sync layer) and shallow best-chain switches resolved by heaviest-work fork choice.

---

## System Limits (smallest to largest)

| Stage | Limit | Source | Impact when exceeded |
|-------|-------|--------|---------------------|
| Tx notification channel | 1,024 | `sc-transaction-pool` `validated_pool.rs:748` (upstream, hardcoded) | Warning logged; miner misses rebuild trigger (harmless) |
| Mining rebuild rate | 2/sec | `client/consensus/qpow/src/lib.rs:429` | Block template rebuilt at most every 500ms |
| Block weight budget | 4.5s ref time | `runtime/src/configs/mod.rs:78-80` (6s × 75% normal ratio) | Remaining txs wait in pool for next block |
| Block size | 3.75 MiB | `runtime/src/configs/mod.rs:84` (5 MiB × 75% normal ratio) | Remaining txs wait in pool for next block |
| Block build timeout | 10s | `node/src/service.rs:455` (`Duration::from_secs(10)`) | Block sealed with whatever fit so far |
| Tx pool capacity | 36,772 txs / 256 MiB | `node/src/service.rs:578-585` | Lowest-priority txs evicted |
| Finalization depth | 179 blocks (~36 min) | `runtime/src/configs/mod.rs:154` (`MaxReorgDepth = 180`) | Blocks older than this are finalized |

---

## Recommendation

**One code change: suppress the false re-finalize warning.**

In `client/consensus/qpow/src/chain_management.rs`, add an early return before calling `client.finalize_block()` when the target is already finalized:

```rust
// Before the finalize_block call (around line 240):
if finalize_number <= client.info().finalized_number {
    return Ok(());
}
```

This avoids calling into Substrate's `apply_finality_with_block_hash` with an already-finalized hash, eliminating the misleading "Possible safety violation" warning entirely.

**No other changes needed.** The chain accepted all 32,304 transactions, continued producing blocks, maintained consensus across all 4 nodes, and drained the pool normally. Every warning message was either a benign upstream log or expected PoW sync behavior.

---

## Conclusion

The Quantus chain handled a 32k transaction flood without dropping a single transaction, without disrupting block production, and without any chain integrity issues. The system operated within its design parameters throughout. The only action item is a minor guard to suppress a misleading log message inherited from Substrate's GRANDPA-oriented finalization code path, which does not apply to our PoW depth-based finalization model.
