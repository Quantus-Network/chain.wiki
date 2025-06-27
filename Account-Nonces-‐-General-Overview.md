
# Understanding the Account Nonce in Substrate / Polkadot

## 1 · Why accounts have a nonce

| Goal | How the nonce helps |
|------|---------------------|
| **Replay protection** | Prevents anyone from broadcasting an old, already‑executed transaction, because the runtime will reject a duplicate nonce. |
| **Deterministic ordering** | Lets validators determine the exact order of multiple transactions from the same account (`0 → 1 → 2 …`). |
| **Accurate fee charging** | Guarantees a transaction is unique before fees are withdrawn or resources accounted for. |

---

## 2 · Where the nonce lives

Every Substrate chain stores an `AccountInfo` struct for each live account inside the **system pallet**:

```rust
pub struct AccountInfo<Index, AccountData> {
    pub nonce: Index,
    // balance, providers, consumers, …
}
```

The `nonce` field (often `u32`/`u64`) sits in runtime storage, so every full node, collator, or validator knows the current nonce for every account.

---

## 3 · Life‑cycle of a transaction and its nonce

1. **Construction (off‑chain)**  
   * Wallet or SDK queries `system_accountNextIndex` (RPC) or `system.account` to fetch the current nonce `n`.  
   * The nonce is embedded in the signed payload along with call data, tip, era, genesis hash, etc., then the payload is signed.

2. **Validation in the transaction pool**  
   * The `CheckNonce` `SignedExtension` runs in “dry‑run” mode.  
   * It checks `nonce == system::AccountInfo.nonce`.  
   * The pool tags the tx as *Requires* `(account, n)` and *Provides* `(account, n)` to avoid duplicates and gaps.

3. **Block inclusion & execution**  
   * When the block author includes the tx, the runtime dispatches the call.  
   * **Immediately after successful dispatch** the system pallet increments storage: `nonce = n + 1`.  
   * Weight/fee logic then withdraws the fee.

4. **Finality & propagation**  
   * Once the block is finalized (GRANDPA / parachain approval), the new nonce is canonical and visible to RPCs.

---

## 4 · Who enforces the nonce rule?

| Layer | Component | Responsibility |
|-------|-----------|----------------|
| **Runtime** | `frame_system::CheckNonce` | Canonical check; increments nonce after success. |
| **Nodes / Validators** | Transaction pool & block executor | Reject stale or duplicate nonces; re‑execute blocks. |
| **Wallets / SDKs** | Polkadot‑JS, Subxt, Ledger, … | Query the latest nonce and build correct payloads. |

---

## 5 · Edge cases & practical tips

* **Pending txs** – `system_accountNextIndex` ignores the pool. If you queue several txs quickly, track the nonce locally: `n, n+1, n+2 …`.
* **Batch calls** – Only the outer `utility::batch` carries the nonce; inner calls run sequentially inside one transaction.
* **Multisig & proxy** – The nonce used is that of the *signing* origin (multisig or proxy account).
* **Reaped accounts** – If an account is deleted (balance < existential deposit) its nonce resets to `0`; avoid **immortal** transactions that could later be replayed.
* **Unsigned / Root calls** – These origins bypass `CheckNonce`; only `Signed` origins increment the nonce.
* **Off‑chain workers & inherents** – Also unsigned, so no nonce involved.

---

## 6 · Nonce vs. proof‑of‑work “mining nonce”

The **account nonce** is per‑account and exists on every Substrate chain regardless of consensus.  
It is **unrelated** to the “block‑header nonce” that PoW miners tweak in Bitcoin‑style systems—the name overlap is historical.

---

## Key takeaway

> The Substrate/Polkadot account nonce is a simple counter that turns every signed extrinsic into a *one‑shot* message.  
> Wallets set it, `CheckNonce` validates it, and `frame_system` increments it after success; any node that sees a duplicate or stale value will drop the transaction or the entire block.
