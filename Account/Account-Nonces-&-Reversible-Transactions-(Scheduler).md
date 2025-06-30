## Overview

The main purpose of the nonce system is to prevent replay attacks- signature signs payload containing nonce so an attacker can't reuse the signature. See [Account Nonce Overview](https://github.com/Quantus-Network/chain/wiki/Account-Nonce-in-Substrate%C2%A0--Polkadot)

Scheduling a transaction is a signed transaction that increases account nonce 

When the scheduler runs the scheduled extrinsic it's not a signed extrinsic- since it's run with system privileges and does not increase the nonce. 

Below is the exact life-cycle of a scheduled transaction (“task”) and what happens to your account-nonce at each stage.


## 1. Submitting the *scheduler* Extrinsic

| Phase | What the chain does | Account nonce |
|-------|--------------------|---------------|
| **Build & Sign** | You sign one of `pallet_scheduler::{schedule*, schedule_named, schedule_after}` using your current nonce `n`. | `n` |
| **Transaction‑Pool Check** | `CheckNonce` verifies `nonce == system::AccountInfo.nonce`. | `n` |
| **Block Execution** | The extrinsic dispatches; once it succeeds, `frame_system` **increments** the stored nonce → **`n + 1`**. | `n + 1` |

> **Only this outer extrinsic is counted as a signed transaction, so it is the *only* point at which your nonce changes.**

---

## 2. What the Scheduler Stores

A `Scheduled` item is written containing:

* the **call** (or its pre‑image hash)  
* the **origin** to use later—usually `RawOrigin::Signed(account)`  
* timing info (`DispatchTime::At(block)` or a periodic tuple)  
* a refundable anti‑spam **deposit**

No change is made to `system::AccountInfo`.

---

## 3. Later Blocks: Executing the Scheduled Call

* On each block, the pallet’s `on_initialize` scans the agenda.
* Due items are **dispatched internally**:

```rust
call.dispatch(origin.clone())
```

No signed‑extensions are involved (including `CheckNonce`).

| Outcome | Effect on nonce |
|---------|-----------------|
| Success, failure, weight refund, periodic repeats | **No change** – nonce remains `n + 1`. |

---

## 4. Practical Consequences & Tips

1. **Subsequent transactions**  
   *After the scheduling extrinsic is in a block, your next external tx must use nonce **`n + 1`** – even before the scheduled call fires.*

2. **Fees**  
   *You pay for scheduling; the execution weight is charged to the block, safeguarded by the deposit for named schedules.*

3. **Cancelling**  
   *`cancel` / `cancel_named` is another signed tx → bumps nonce once more.*

4. **Replay safety**  
   *Because internal dispatch bypasses `CheckNonce`, make the inner call mortal or otherwise safe if replay would be harmful.*

5. **Proxy & multisig origins**  
   *The rule is the same: only the act of scheduling moves the origin’s nonce.*

---

## 5. TL;DR

* **Exactly one** nonce bump – when you submit the scheduler extrinsic.  
* **Zero** nonce changes – when the scheduler later executes the call (no matter how often).  
So your account‑nonce increases by **1** for the entire lifetime of the scheduled task.

---
