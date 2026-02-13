## Overview

The Quantus Multisig pallet provides secure multi-signature wallet functionality with built-in economic incentives and storage management. Unlike stateless approaches (e.g., Parity Substrate multisig), this implementation stores full transaction data on-chain for transparency while enforcing cleanup through economic mechanisms.

---

## Core Requirements

### 1. Multisig Account Management
- **Deterministic Address Generation**: Addresses must be derivable from signers + threshold + user-provided nonce
- **Immutable Configuration**: Signers and threshold cannot be changed post-creation
- **Unique Identification**: User provides nonce for uniqueness (multiple multisigs with same signers+threshold need different nonces)
- **Minimal On-chain Storage**: Only essential data stored (signers, threshold, counters, deposit)

### 2. Proposal Lifecycle
- **Full Call Storage**: Complete call data stored on-chain (transparency requirement)
- **Expiry Enforcement**: All proposals must have bounded lifetime
- **Approval and Execution Separate**: When threshold is reached, status becomes `Approved`; any signer then calls `execute()` to dispatch the call (no auto-execution)
- **Status Tracking**: Active → Approved → (execute) → Removed; or Active/Approved → Cancelled → Removed
- **Unique Proposal IDs**: Simple nonce (u32) for proposal identification

### 3. Economic Security Model

#### **Non-refundable Fees (Burned)**
Purpose: Spam prevention and deflationary pressure

| Fee | Purpose | Charged On | Destination |
|-----|---------|------------|-------------|
| **MultisigFee** | Barrier to entry, spam prevention | Multisig creation | Burned |
| **ProposalFee** | Spam prevention, dynamic pricing | Proposal creation | Burned |

**Design Requirements:**

**MultisigFee:**
- **Purpose:** Creates economic barrier to prevent multisig spam
- **Trade-offs:** 
  - Higher → Better spam protection, lower adoption
  - Lower → More accessible, higher spam risk

**ProposalFee with Dynamic Pricing:**
- **Purpose:** Base fee for spam prevention, scaled by complexity
- **Formula:** `FinalFee = BaseFee × (1 + SignerCount × StepFactor)`
- **Rationale:** Larger multisigs consume more resources (storage, computation, block space)
- **Trade-offs:**
  - Linear scaling → Fair resource pricing
  - Flat fee → Simpler, but doesn't account for complexity
- **Considerations:** Step factor determines how aggressively fees scale with multisig size

**Why Burned (not treasury)?**
- Creates deflationary pressure on token supply
- Simpler implementation (no treasury account dependency)
- Spam attacks reduce circulating supply
- Lower transaction costs (withdraw vs transfer)

#### **Deposits (Locked as storage bonds)**
Purpose: Storage rent and cleanup incentives

| Deposit | Purpose | Returned When |
|---------|---------|---------------|
| **MultisigDeposit** | Storage bond, prevents multisig spam | **Returned to creator** when multisig dissolved |
| **ProposalDeposit** | Storage rent | Auto-returned (Executed/Cancelled) or manually removed (Expired) |

**Design Requirements:**

**MultisigDeposit:**
- **Purpose:** Storage bond, spam prevention
- **Lock Duration:** Until multisig dissolved (requires: no proposals, zero balance, threshold approvals)
- **Final Disposition:** **Returned to creator** when multisig is dissolved (via `approve_dissolve` with threshold approvals)
- **Trade-offs:**
  - Higher → Better spam protection, higher barrier to entry
  - Lower → More accessible, less spam protection

**ProposalDeposit:**
- **Purpose:** Compensates for temporary storage
- **Immediate Return:**
  - **Executed:** When any signer calls `execute()` on an Approved proposal → deposit returned to proposer
  - **Cancelled:** When proposer calls `cancel()` (Active or Approved) → deposit returned to proposer
- **Expired Proposals (no auto-cleanup in propose):**
  - Proposer's expired proposals are **not** removed when calling `propose()` (removed for predictable weight)
  - Proposer recovers deposits and frees quota via `claim_deposits()` (batch cleanup of all their expired proposals)
  - Any signer can remove a single expired Active proposal via `remove_expired()` (deposit → original proposer)
- **Trade-offs:**
  - Predictable weight for propose (no iteration/cleanup)
  - Manual cleanup via `claim_deposits()` or `remove_expired()` for expired proposals

---

## Protocol Economics

### **Deflationary Model**

**1. Multisig Creation Burn**
- **Source:** MultisigFee × creation rate
- **Effect:** Reduces circulating supply with each multisig created
- **Considerations:** 
  - Fee should not discourage legitimate use
  - Higher adoption → greater deflationary pressure
  - Balance between accessibility and spam protection

**2. Proposal Fee Burn**
- **Source:** ProposalFee × proposal rate
- **Scaling:** Dynamic pricing burns more from complex multisigs
- **Effect:** Recurring supply reduction from active multisig usage
- **Considerations:**
  - Primary deflationary mechanism (proposals >> multisig creation)
  - Fee level affects multisig usage patterns
  - Higher fees → fewer proposals but more supply reduction

**3. Spam Attack Deflation**
- **Mechanism:** Attackers pay fees that are burned
- **Effect:** DOS attacks reduce circulating supply
- **Economic Deterrent:** Attack cost must exceed attack benefit
- **Calculation:** `Attack Cost = Fee × Spam Count` (all burned)
- **Design Goal:** Make spam economically irrational while reducing supply

### **Cost Mitigation**

**Storage Cost Analysis:**
- **Multisig Data:** O(MaxSigners) - scales with signer count
- **Proposal Data:** O(MaxCallSize) - scales with call complexity
- **Total Storage:** O(Multisigs × MaxTotalProposalsInStorage × MaxCallSize)
- **Risk:** Unbounded growth without limits

**Mitigation Strategies:**

**1. Hard Limits (Per-Multisig Caps)**
- **MaxTotalProposalsInStorage:** Caps total storage per multisig
  - Includes: Active + Executed + Cancelled
  - Forces: Periodic cleanup to continue operation
  - Trade-off: Higher → more flexible, more storage risk
- **MaxSigners:** Limits multisig complexity and storage footprint
  - Consideration: Balance between security needs and resource costs
- **MaxCallSize:** Caps individual proposal storage
  - Trade-off: Larger → more flexibility, more storage per proposal

**2. Manual Cleanup (No Auto-Cleanup in propose)**
- **Design:** `propose()` does **not** perform cleanup (predictable weight; no iteration parameters)
- **Proposer batch cleanup:** `claim_deposits(multisig_address)` — iterates all proposals, removes caller's expired Active proposals, returns all deposits to caller, frees per-signer quota. Weight: dynamic (charged for worst-case iteration and cleanup, refunded for actual).
- **Single-proposal cleanup:** Any signer can call `remove_expired(multisig_address, proposal_id)` for one expired Active proposal; deposit goes to original proposer
- **Effect:** Proposers must explicitly call `claim_deposits()` to recover expired deposits and free quota; any signer can help via `remove_expired()`

**3. Per-Signer Proposal Limits (Filibuster Protection)**
- **Mechanism:** Each signer can have maximum `MaxTotalProposalsInStorage / signers_count` proposals
- **Purpose:** Prevents single signer from monopolizing proposal queue
- **Effect:** Fair allocation of storage capacity among all signers
- **Example:** 5 signers, 20 max total → 4 proposals max per signer
- **Enforcement:** Checked on proposal creation, tracked per-signer
- **Trade-off:** Adds complexity but ensures fair access to multisig storage

**4. Time-Bounded Locks**
- **MaxExpiryDuration:** Maximum proposal lifetime
- **Purpose:** Prevents infinite-duration deposit locks
- **Effect:** Forces regular storage turnover
- **Trade-off:** Shorter → faster turnover, may not suit all use cases
- **Consideration:** Should exceed typical decision-making timeframe

**5. Dynamic Weight Charging (Fair Resource Pricing)**
- **Mechanism:** Charge for worst-case where applicable, refund based on actual usage
- **Implementation:** 
  - **`propose()`**: Upfront `propose_high_security(call.len())`; actual weight refunded as `propose(call_size)` or `propose_high_security(call_size)` (no cleanup, no iteration parameters)
  - **`approve()`**: Charges worst-case call size (MaxCallSize), refunds based on actual call size
  - **`execute()`**: Charges worst-case call size (MaxCallSize), refunds based on actual call size
  - **`cancel()`**: Fixed cost (no iteration, no cleanup)
  - **`claim_deposits()`**: Upfront worst-case (MaxTotalProposalsInStorage iterated, MaxTotal/2 cleaned); actual weight from `cleanup_proposer_expired()` return (iterated, cleaned)
- **Purpose:** Fair charging without DoS vulnerability
- **Trade-offs:**
  - `propose()`: No cleanup, so no iteration/cleanup weight; only call-size and HS path
  - `claim_deposits()`: Pay for actual iteration and cleanup (separate i and r parameters)
  - `approve()` / `execute()`: Pay for actual call size only
  - `cancel()`: Fixed, predictable cost

---

## Security Requirements

### **1. Reentrancy Protection**

**Requirement:** Calls dispatched by multisig must not allow reentrancy attacks

**Implementation Pattern: CEI (Checks-Effects-Interactions)**

```rust
fn do_execute() {
    // CHECKS: Validate call
    let call = decode_call()?;
    
    // EFFECTS: Update storage BEFORE external interaction
    proposal.status = Executed;
    Proposals::insert(...);
    Multisigs::mutate(...);
    
    // INTERACTIONS: Now dispatch (even if reentrancy, already marked Executed)
    call.dispatch(...);
}
```

**Protection Against:**
- Reentrancy attacks via malicious calls
- Double-execution exploits
- State inconsistencies during external calls

### **2. Spam Prevention**

**Requirement:** Multi-layered defense against multisig and proposal spam

**Multisig Creation Protection:**

| Layer | Mechanism | Protection |
|-------|-----------|------------|
| **Economic** | MultisigFee (burned) | Makes multisig spam expensive |
| **Storage Cost** | MultisigDeposit (locked) | Locks capital until cleanup |
| **Complexity Limit** | MaxSigners cap | Limits computational and storage cost per multisig |

**Proposal Spam Protection:**

| Layer | Mechanism | Protection |
|-------|-----------|------------|
| **Economic** | ProposalFee (burned) | Makes proposal spam expensive |
| **Storage Cost** | ProposalDeposit (locked) | Locks capital until cleanup |
| **Storage Caps** | MaxTotalProposalsInStorage limit | Caps total storage per multisig |
| **Per-Signer Limits** | Fair allocation of proposal quota | Prevents single signer monopolization |
| **Time Limits** | MaxExpiryDuration bound | Prevents infinite locks |
| **Dynamic Pricing** | SignerStepFactor scaling | Higher fees for complex multisigs |
| **Dynamic Weight Refunds** | Charge for actual storage iteration | Prevents weight undercharging exploitation |
| **Size Limits** | MaxCallSize cap | Prevents storage bloat per proposal |

**Attack Scenarios:**

**Multisig-Level Attacks:**

**1. Multisig Spam Attack**
- **Method:** Attacker creates many multisigs to bloat chain storage
- **Cost:** `(MultisigFee + MultisigDeposit) × multisig_count`
- **Defense Layers:**
  - Economic: MultisigFee burned immediately (permanent cost)
  - Storage Cost: MultisigDeposit locked (opportunity cost)
  - Complexity Limit: MaxSigners caps per-multisig storage
- **Result:** High aggregate cost deters spam
- **Design Requirement:** `MultisigFee × spam_count >> attack benefit`

**Proposal-Level Attacks:**

**2. DOS Attack (Flood Active Proposals)**
- **Method:** Attacker creates maximum active proposals to block legitimate users
- **Defense Layers:**
  - Economic: High aggregate cost
  - Time-bound: Proposals expire, freeing slots
- **Result:** Attack blocked + supply reduced
- **Design Requirement:** `Attack Cost >> Attack Benefit`

**3. Storage Bloat Attack (Bypass Active Limit)**
- **Method:** Create proposals, execute immediately, repeat to fill total storage
- **Cost:** `ProposalFee × MaxTotalProposalsInStorage` → Burned
- **Defense Layers:**
  - Economic: Very high aggregate cost (2× active limit)
  - Hard Cap: MaxTotalProposalsInStorage enforced
  - Cleanup Required: Attacker must cleanup to continue
- **Result:** Attack blocked at higher cost threshold
- **Design Consideration:** Total limit should be 2× active limit minimum

**7. Filibuster Attack (Single Signer Monopolization)**
- **Method:** One signer creates maximum proposals to block others from participating
- **Cost:** `ProposalFee × per_signer_limit` → Burned
- **Defense Layers:**
  - Per-Signer Limit: Each signer capped at `MaxTotalProposalsInStorage / signers_count`
  - Economic: Still requires paying fees for each proposal
  - Fair Allocation: Other signers retain their quota
- **Result:** Attack blocked at individual level, other signers unaffected
- **Design Consideration:** Floor division ensures at least 1 proposal per signer

**5. Weight Undercharging Attack (Iteration Cost Exploitation)**
- **Method:** Fill multisig with many proposals, then call `claim_deposits()` or create new proposals after cleanup
- **Attack Vector:** Without proper weight calculation, attacker could pay for few operations while node performs expensive iteration
- **Defense Layers:**
  - **`propose()` has no cleanup:** No iteration in propose; weight = f(call_size) only (predictable, no undercharge risk from iteration)
  - **`claim_deposits()` charges for actual iteration AND cleanup:** 
    - Upfront: Worst-case (MaxTotal iterated, MaxTotal/2 cleaned)
    - Actual: `cleanup_proposer_expired()` returns (cleaned, total_iterated); weight = WeightInfo(total_iterated, cleaned)
    - Attacker pays for actual reads and writes performed
  - **`approve()`, `cancel()`, `execute()`:** Fixed or call-size-based weight only (no iteration)
- **Design Requirement:** 
  - `propose()` = f(call_size) only (no cleanup)
  - `claim_deposits()` = f(iterated, cleaned) with upfront worst-case and actual refund
  - `approve()`, `cancel()`, `execute()` = no iteration cost

**6. Infinite Lock Attack**
- **Method:** Set expiry far in future to lock deposits indefinitely
- **Defense:** MaxExpiryDuration validation rejects far-future expiry
- **Effect:** Deposits cannot be locked beyond reasonable timeframe
- **Design Requirement:** MaxExpiryDuration should exceed legitimate use cases

### **3. Access Control Requirements**

**Permission Matrix:**

| Action | Authorized Actors | Verification Method |
|--------|------------------|---------------------|
| **create_multisig** | Anyone (pays fees) | N/A |
| **propose** | Signers only | `signers.contains(caller)` (no auto-cleanup) |
| **approve** | Signers only | `signers.contains(caller)` |
| **execute** | Signers only | `signers.contains(caller)` + proposal status == Approved |
| **cancel** | Proposer only | `proposer == caller`; proposal Active or Approved |
| **remove_expired** | Signers only | `signers.contains(caller)` + proposal Active + expired |
| **claim_deposits** | Any account | Cleans only caller's expired proposals |
| **approve_dissolve** | Signers only | `signers.contains(caller)` + threshold approvals required |

**Cleanup (No Auto-Cleanup in propose):**
- **`propose()`** does **not** clean expired proposals (predictable weight)
- **`claim_deposits()`**: Proposer batch-cleans all their expired Active proposals; deposits returned to caller; weight = f(iterated, cleaned)
- **`remove_expired()`**: Any signer can remove one expired Active proposal; deposit → original proposer

**Security Properties:**
- Only signers can propose, approve, and execute
- Any signer can call `execute()` once proposal is Approved (no single-point privilege)
- Only proposer can cancel their own proposal (Active or Approved)
- Any signer can remove expired proposals via `remove_expired()` (deposit still goes to proposer)
- Dissolve requires threshold approvals (cannot be done unilaterally)

### **4. Data Integrity Requirements**

**Immutability Guarantees:**
- Signers list: Immutable after creation
- Threshold: Immutable after creation
- Proposal call data: Immutable after creation
- Approvals: Append-only (never removed)

**Uniqueness Guarantees:**
- User-provided nonce ensures unique multisig addresses (for same signers+threshold)
- Proposal nonce provides unique proposal IDs (simple u32, not hash)
- Sorted signers ensure deterministic address generation
- Address = hash(pallet_id || sorted_signers || threshold || nonce)

### **5. Transparency Requirements**

**Full Call Visibility:**
- Complete call data stored on-chain (not just hash)
- Anyone can inspect pending proposals
- Indexers can track complete history
- Eliminates "blind signing" risk

**Event Emission Requirements:**
- Complete proposal data in execution events
- All approvers listed in events
- Execution results tracked on-chain
- Optimized for off-chain indexers (SubSquid)

---

## Data Structures

### **MultisigData Requirements**
```rust
struct MultisigData {
    creator: AccountId,                                     // Original creator (receives deposit back on dissolve)
    signers: BoundedVec<AccountId>,                        // Sorted, immutable
    threshold: u32,                                         // Immutable, 1 ≤ threshold ≤ signers.len()
    proposal_nonce: u32,                                    // Counter for unique proposal IDs
    deposit: Balance,                                       // Locked MultisigDeposit amount (returned to creator on dissolve)
    active_proposals: u32,                                  // Counter for active proposals (for limits)
    proposals_per_signer: BoundedBTreeMap<AccountId, u32>,  // Per-signer proposal count (filibuster protection)
}
```

**Note:** 
- No `nonce` field - nonce is only used for address derivation at creation time
- `creator` field IS present - deposit is returned to creator on dissolve
- No `last_activity` field - not needed for current logic

### **ProposalData Requirements**
```rust
struct ProposalData {
    proposer: AccountId,                       // Deposit recipient
    call: BoundedVec<u8>,                      // Full encoded call (transparent)
    expiry: BlockNumber,                       // current_block < expiry ≤ current_block + MaxExpiryDuration
    approvals: BoundedVec<AccountId>,          // Sorted, append-only
    deposit: Balance,                          // ProposalDeposit amount (returned immediately or on cleanup)
    status: ProposalStatus,                    // Active | Approved (Executed/Cancelled removed immediately)
}

enum ProposalStatus {
    Active,      // Collecting approvals
    Approved,    // Threshold reached; any signer can call execute()
    Executed,   // (Not stored - removed immediately after execution)
    Cancelled,  // (Not stored - removed immediately after cancellation)
}

**Storage Behavior:**
- Only **Active** and **Approved** proposals exist in storage
- **Executed** proposals: Removed immediately when `execute()` runs, deposit returned, event emitted
- **Cancelled** proposals: Removed immediately when proposer calls `cancel()`, deposit returned
- **Expired** proposals: Remain in storage until removed via `claim_deposits()` or `remove_expired()`
```

---

## API Requirements

### **1. create_multisig(signers, threshold, nonce)**

**Purpose:** Create deterministic multisig account

**Pre-conditions:**
- `threshold > 0`
- `1 ≤ signers.len() ≤ MaxSigners`
- `threshold ≤ signers.len()`
- No duplicate signers
- Derived address must not already exist
- Caller balance ≥ MultisigFee + MultisigDeposit

**Post-conditions:**
- Multisig stored at deterministic address = hash(pallet_id || sorted_signers || threshold || nonce)
- MultisigFee → Burned
- MultisigDeposit reserved from creator
- Signers sorted and stored
- Counters initialized (proposal_nonce=0, active_proposals=0)

**Costs:**
- **MultisigFee:** Non-refundable, burned (spam prevention)
- **MultisigDeposit:** Reserved until dissolution, then returned to creator (storage bond)

### **2. propose(multisig_address, call, expiry)**

**Purpose:** Create proposal for multisig execution

**⚠️ No auto-cleanup:** `propose()` does **not** remove expired proposals. To free quota and recover deposits, proposer must call `claim_deposits()` or any signer can call `remove_expired()`.

**Pre-conditions:**
- Caller is signer of multisig
- **High-Security Check:** If multisig is high-security, call must be whitelisted (see High-Security Integration)
- `total_proposals < MaxTotalProposalsInStorage`
- `proposer_proposals < MaxTotalProposalsInStorage / signers_count` (per-signer limit)
- `call.len() ≤ MaxCallSize`
- `current_block < expiry ≤ current_block + MaxExpiryDuration`
- Caller balance ≥ ProposalFee(signers.len()) + ProposalDeposit

**Errors:**
- `CallNotAllowedForHighSecurityMultisig` - If multisig is high-security and call is not whitelisted
- `TooManyProposalsInStorage` - Total proposals ≥ MaxTotalProposalsInStorage
- `TooManyProposalsPerSigner` - Proposer's proposals ≥ per-signer limit

**Post-conditions:**
- Proposal created with status = Active (or Approved if threshold = 1; then `ProposalReadyToExecute` emitted; execution requires calling `execute()`)
- Proposer auto-added as first approver
- ProposalFee(signers.len()) → Burned
- ProposalDeposit reserved from proposer
- Counters incremented (active_proposals, proposals_per_signer)

**Costs:**
- **ProposalFee:** Non-refundable, burned, dynamically scaled by signer count
- **ProposalDeposit:** Refundable when proposal is executed, cancelled, or cleaned (expired)

### **3. approve(multisig_address, proposal_id)**

**Purpose:** Add approval to proposal; if threshold reached, status becomes Approved (no execution here)

**Pre-conditions:**
- Caller is signer of multisig
- Proposal exists (by ID) and status = Active
- `current_block ≤ expiry`
- Caller not in approvals list

**Post-conditions:**
- Approval added to proposal
- If `approvals.len() ≥ threshold`: Status set to **Approved**, `ProposalReadyToExecute` event emitted. Any signer must then call `execute()` to dispatch the call.

**Dynamic Weight:**
- Charges worst-case upfront (MaxCallSize)
- Refunds based on actual call size

### **3b. execute(multisig_address, proposal_id)**

**Purpose:** Dispatch an Approved proposal (any signer)

**Pre-conditions:**
- Caller is signer of multisig
- Proposal exists (by ID) and status = **Approved**
- `current_block ≤ expiry`

**Post-conditions:**
- Call decoded and dispatched as multisig_address origin
- Proposal **immediately removed** from storage
- Deposit **immediately returned** to proposer
- Counters decremented (active_proposals, proposals_per_signer)
- `ProposalExecuted` event emitted

**Dynamic Weight:**
- Charges worst-case upfront (MaxCallSize)
- Refunds based on actual call size

### **4. cancel(multisig_address, proposal_id)**

**Purpose:** Cancel proposal (proposer only)

**Pre-conditions:**
- Caller == proposer
- Proposal exists (by ID) and status = **Active or Approved** (both can be cancelled)

**Post-conditions:**
- Proposal **immediately removed** from storage
- Deposit **immediately returned** to proposer
- Counters decremented (active_proposals, proposals_per_signer)

**Dynamic Weight:** Fixed cost (no iteration, no cleanup)

**Note:** ProposalFee NOT refunded (already burned)

### **5. remove_expired(multisig_address, proposal_id)**

**Purpose:** Manually remove one expired **Active** proposal (any signer)

**When Needed:**
- No auto-cleanup in `propose()`; use this or `claim_deposits()` to free storage and return deposits
- Any signer can call; deposit always goes to **original proposer** (not caller)

**Pre-conditions:**
- Caller is a signer of multisig
- Proposal exists (by ID) and status = Active
- `current_block > expiry`

**Note:** Executed/Cancelled are removed when executed/cancelled. This only applies to Active+Expired.

**Post-conditions:**
- ProposalDeposit unreserved (→ original proposer)
- Proposal removed from storage
- Counters decremented (active_proposals, proposals_per_signer)

### **6. claim_deposits(multisig_address)**

**Purpose:** Batch cleanup of **caller's** expired Active proposals (proposer only cleans their own)

**When Needed:**
- No auto-cleanup in `propose()`; this is the main way to recover expired deposits and free per-signer quota
- Batch-recover deposits from multiple expired proposals in one call

**Pre-conditions:**
- Caller has ≥1 expired Active proposal as proposer

**Behavior:**
- Iterates through ALL proposals in the multisig
- Removes all that match: proposer=caller AND expired AND status=Active
- Deposits returned to caller; counters decremented

**Post-conditions:**
- All caller's eligible expired proposals removed
- All deposits returned in single transaction
- Counters decremented (active_proposals, proposals_per_signer)

**Dynamic Weight:**
- Upfront: Worst-case (MaxTotalProposalsInStorage iterated, MaxTotal/2 cleaned)
- Actual: Weight from `cleanup_proposer_expired()` return (iterated, cleaned); refund difference

**Limitation:** Only cleans caller's own proposals (not other proposers')

### **7. approve_dissolve(multisig_address)** (extrinsic name: `approve_dissolve`; weight: `approve_dissolve_threshold_reached` upfront, refunds to `approve_dissolve` or `approve_dissolve_threshold_reached` based on path)

**Purpose:** Approve dissolving multisig (threshold-based approval)

**Pre-conditions:**
- Caller is a signer
- No proposals exist (any status)
- Multisig balance = 0
- Caller has not already approved dissolve

**Approval Process:**
- Each signer calls `approve_dissolve()` 
- Approval tracked in `DissolveApprovals` storage
- When `approvals.len() ≥ threshold`, multisig is automatically dissolved

**Post-conditions:**
- If threshold NOT reached:
  - Approval added to `DissolveApprovals`
  - `DissolveApproved` event emitted
- If threshold reached:
  - MultisigDeposit **returned to creator**
  - Multisig removed from storage
  - DissolveApprovals cleared
  - `MultisigDissolved` event emitted

**Important:** 
- Requires threshold approvals (not just creator or any single signer)
- Deposit is **returned to creator** (not burned)

---

## Configuration Parameters

| Parameter | Purpose | Trade-offs | Considerations |
|-----------|---------|------------|----------------|
| **MaxSigners** | Limits multisig complexity | Higher → more flexible, more computation | Typical use: 3-10, Max reasonable: 50-100 |
| **MaxTotalProposalsInStorage** | Caps total storage per multisig | Higher → more flexible, more storage risk | Includes Active + Executed + Cancelled; forces periodic cleanup |
| **MaxCallSize** | Limits proposal storage | Larger → more flexibility, more storage | Should accommodate common call types |
| **MaxExpiryDuration** | Bounds proposal lifetime | Shorter → faster turnover, may limit use cases | Should exceed typical decision timeframes |
| **MultisigFee** | Spam prevention, protocol revenue | Higher → better protection, lower adoption | Should be proportional to token value |
| **MultisigDeposit** | Storage rent | Higher → better protection, higher barrier | Should reflect storage cost over lifetime |
| **ProposalFee** | Spam prevention, primary revenue | Higher → better protection, limits usage | Balance between revenue and accessibility |
| **ProposalDeposit** | Storage rent, cleanup incentive | Higher → stronger incentive, more capital locked | Opportunity cost should motivate cleanup |
| **SignerStepFactor** | Dynamic pricing scaling | Higher → more aggressive scaling | 0.5-2% typical, scales complexity cost |

### Configuration Guidelines

**For High-Value Chains (expensive token):**
- Lower fees (less barrier to entry)
- Higher deposits (storage more valuable)
- Tighter limits (resource protection)

**For Low-Value Chains (cheap token):**
- Higher fees (maintain spam protection)
- Lower deposits (accessibility)
- More generous limits (encourage usage)

**For Enterprise Use:**
- Higher MaxSigners (complex governance)
- Longer MaxExpiryDuration (slow decision-making)

**For Public Use:**
- Moderate MaxSigners (typical 3-7 signers)
- Moderate limits (balance flexibility/protection)
- Shorter MaxExpiryDuration (faster turnover)

---

## Comparison: Quantus vs. Parity Substrate Multisig

| Feature | Quantus | Parity Substrate |
|---------|---------|------------------|
| **Call Storage** | Full call on-chain | Hash only (off-chain coordination) |
| **Proposal ID** | Simple nonce (4 bytes, u32) | Hash (32 bytes, Blake2_256) |
| **Execution** | Separate `execute()` after threshold (status → Approved) | Manual execute with full call |
| **Transparency** | ✅ Full (anyone can inspect) | ⚠️ Hash-only (blind until execute) |
| **Setup Cost** | Fee (burned) + Deposit (refundable on dissolve) | 0 (no creation fee) |
| **Proposal Cost** | Fee + Deposit (fee → burned, deposit refundable) | Deposit only (refundable) |
| **Storage Cleanup** | No auto-cleanup in propose(); use claim_deposits() or remove_expired() | Automatic on execute |
| **Deposit Return** | Immediate (execute/cancel); expired via claim_deposits() or remove_expired() | Immediate return |
| **Weight Charging** | Dynamic: propose/approve/execute by call size; claim_deposits by iterated+cleaned; cancel fixed | N/A |
| **Spam Resistance** | 🛡️ Strong (burned fees + limits) | ⚠️ Moderate (deposit only) |
| **UX** | Better (full call visible, simple IDs) | Worse (need off-chain coordination) |
| **Storage Cost** | Efficient (full call + 4-byte ID) | Lower (hash only but 32-byte ID) |
| **Multisig Management** | Explicit creation | Stateless (derived on-the-fly) |

**Trade-off Summary:**
- **Quantus:** Pay for transparency. Higher costs, better visibility, stronger spam protection, explicit cleanup (claim_deposits/remove_expired)
- **Parity:** Free but blind. Zero cost, hash-only coordination, automatic cleanup, weaker spam protection

**Use Case Recommendations:**
- **Quantus:** When transparency and audit trail are critical, willing to pay for security
- **Parity:** When coordination is easy, low-cost priority, temporary operations

---

## High Security Considerations

### **Guardian Compatibility**

**Requirement:** Support for multisig-as-guardian pattern

1. **Guardian Should Be Multisig:**
   - Pattern: 5-of-7 guardian multisig protecting 3-of-5 operational multisig
   - Cannot enforce by pallet (social convention)

2. **Scheduled Transaction Safety:**
   - Integration with Scheduler pallet enables review period
   - Full call transparency enables pre-execution audit

### **Threat Model**

**Scenario 1: Compromised Signers**
- **Risk:** Attacker controls threshold-1 signers
- **Mitigation:** 
  - High threshold (5-of-7 not 2-of-3)
  - Social layer monitoring
  - Cancellation capability

**Scenario 2: Social Engineering**
- **Risk:** Signers tricked into approving malicious call
- **Mitigation:**
  - Full call visibility (not just hash)
  - External audit tools for decode
  - Historical analysis via indexers

**Scenario 3: Deposit Lock DOS**
- **Risk:** Malicious proposer creates then abandons proposals, locking deposits
- **Mitigation:**
  - Any signer can cleanup expired proposals (deposit returns to proposer)
  - Economic cost to attacker (fees burned)
  - MaxTotalProposalsInStorage prevents unbounded locks

---

## Future Considerations

### **Potential Extensions**

1. **Mutable Multisigs (Optional Mode)**
   - Allow signer/threshold updates via multisig proposal
   - Requires lockout prevention mechanisms
   - Could use proxy pattern for address continuity

2. **Spending Limits & Guards**
   - Per-proposal value limits
   - Automatic approval for small transfers
   - Time-locked withdrawals

3. **Recovery Mechanisms**
   - Time-delayed recovery by supermajority
   - Guardian override for lost keys
   - Social recovery integration

4. **Optimization**
   - Batch approval (multiple proposals one tx)
   - Compressed call storage
   - Off-chain signature aggregation

5. **UI/UX Enhancements**
   - One-button common operations
   - Human-readable call decoding
   - Approval flow templates

---

## Conclusion

### Design Philosophy

The Quantus Multisig pallet optimizes for three objectives:

**1. Security**
- CEI pattern prevents reentrancy
- Multi-layer spam protection
- Full call transparency eliminates blind signing

**2. Economics**
- Deflationary pressure via burned fees (reduces circulating supply)
- Storage costs mitigated by deposits + hard limits
- Attack cost >> benefit (economically irrational)

**3. Usability**
- Explicit approve then execute (clear two-step flow; any signer can execute once Approved)
- No auto-cleanup in propose (predictable weight); cleanup via claim_deposits() or remove_expired()
- Dynamic weight refunds for propose/approve/execute (call size) and claim_deposits (iterated, cleaned)
- Predictable gas for cancel (fixed); propose weight depends only on call size (no iteration)
- On-chain call storage improves transparency

### Trade-off Summary

**Quantus chooses:**
- Transparency over zero-cost
- Spam protection over accessibility
- Deflationary design over complexity

**Result:** Pay for transparency and security. Unlike zero-cost stateless approaches, this design internalizes storage costs while providing superior UX and attack resistance through economic incentives. All fees are burned, creating deflationary pressure while deterring spam.

### Implementation Notes

This specification is intentionally parameter-agnostic. Concrete values should be determined based on:
- Token economics and value
- Expected usage patterns
- Storage cost considerations
- Target user demographics
- Risk tolerance

See the runtime configuration and README for example parameter sets.

---

## High-Security Integration

The Quantus Multisig pallet integrates with the **Reversible Transfers** pallet for enhanced security scenarios through call whitelisting and delayed execution.

### Architecture

**Separation of Concerns:**
- **Multisig Pallet:** Manages signatures, proposals, and validates allowed calls (whitelisting)
- **Reversible Transfers Pallet:** Manages delayed execution and guardian oversight

**Design Principle:**
Multisig enforces call whitelisting at proposal time, while reversible-transfers provides delayed execution and guardian intervention capabilities.

### How It Works

**Standard Multisig Flow:**
1. Signers create proposal (any `RuntimeCall`)
2. Collect threshold approvals (status becomes Approved)
3. Any signer calls `execute()` → call runs with `Origin::Signed(multisig_address)`

**High-Security Flow:**
1. Multisig account registered as high-security in `reversible-transfers`
2. Signers propose `ReversibleTransfers::schedule_transfer(dest, amount)`
   - **Whitelist check:** Only allowed calls pass (schedule_transfer, schedule_asset_transfer, cancel)
   - Non-whitelisted calls rejected with `CallNotAllowedForHighSecurityMultisig`
3. Collect threshold approvals (status becomes Approved)
4. Any signer calls `execute()` → transfer is **scheduled** with delay (e.g., 48h)
5. Guardian has delay window to cancel via `reversible_transfers::cancel(tx_id)`
6. If no cancellation, transfer executes automatically after delay

### Whitelist Enforcement

**Call Restriction:**
High-security multisigs can only propose whitelisted calls. The whitelist is enforced in `propose()` extrinsic:

**Allowed Calls:**
- `ReversibleTransfers::schedule_transfer` - Schedule delayed native token transfer
- `ReversibleTransfers::schedule_asset_transfer` - Schedule delayed asset transfer
- `ReversibleTransfers::cancel` - Cancel pending delayed transfer

**Rejected Calls:**
- `Balances::transfer_*` - Direct transfers bypassing delay
- `Recovery::remove_recovery` - Security configuration changes
- Any other `RuntimeCall` not in whitelist

**Implementation:**
```rust
// In multisig propose():
if T::HighSecurity::is_high_security(&multisig_address) {
    let decoded_call = RuntimeCall::decode(&call)?;
    ensure!(
        T::HighSecurity::is_whitelisted(&decoded_call),
        Error::CallNotAllowedForHighSecurityMultisig
    );
}
```

### Benefits of This Design

**Modularity:**
- Multisig enforces whitelisting at proposal level
- Reversible-transfers provides delayed execution layer
- Both pallets can be used independently or composed

**Reusability:**
- `HighSecurityInspector` trait defined in shared `primitives/high-security` crate
- Same whitelist used by multisig and transaction extensions
- Consistent security model across EOAs and multisigs

**Defense in Depth:**
- **Layer 1 (Multisig):** Whitelisting prevents non-delayed calls from being proposed
- **Layer 2 (Transaction Extension):** Blocks non-whitelisted calls for high-security EOAs
- **Layer 3 (Reversible Transfers):** Delayed execution with guardian oversight

### Use Cases

**Standard Multisig:**
- **Setup:** 2-of-3 multisig, no special configuration
- **Execution:** Immediate on threshold
- **Use Case:** Day-to-day operations, operational accounts

**High-Security Custody:**
- **Setup:** 3-of-5 multisig + `reversible_transfers::set_high_security(delay, guardian)`
- **Execution:** Scheduled with delay, guardian can cancel
- **Use Case:** Corporate treasury, high-value accounts, regulated operations

### ⚠️ Security Considerations: Enabling High-Security

**Known Risk: Proposal Race Condition**

When enabling high-security for an existing multisig with active proposals, there is a **transition window** where:
- Proposals created **before** high-security was enabled
- Can still be executed **after** high-security is enabled
- Will **bypass** the whitelist check

**Attack Scenario:**
```
1. Standard multisig created (2-of-3 threshold)
2. Alice proposes non-whitelisted call (e.g., transfer_all)
   ✅ Passes - multisig not yet HS
3. Bob approves (1/2 approvals)
4. ⚠️ High-security enabled via multisig proposal
5. Charlie approves (2/2 threshold reached)
   ✅ Executes - whitelist only checked at propose time
6. 💥 Non-whitelisted call executed on HS multisig
```

**Mitigation Strategies:**

1. **Before Enabling HS (Recommended):**
   - Ensure **no active proposals** exist
   - Cancel all pending proposals or wait for expiry
   - Clean state before transition

2. **Operational Practice:**
   - Enable HS during initial setup (no proposals)
   - Use separate multisigs for different security levels
   - Monitor proposal queue before HS transition

3. **Design Decision:**
   - **Current:** Whitelist checked only in `propose()` (one-time, at creation)
   - **Alternative:** Could also check in `approve()` (before execution)
   - **Trade-off chosen:** Simplicity and gas efficiency over defense-in-depth
   - **Reasoning:**
     - Single check point (propose) is simpler to reason about
     - Lower gas costs (no decode on every approval)
     - Users expected to manage transition state consciously
     - Attack requires coordination across proposal lifecycle
   - **Could be changed:** Adding check in `approve()` is straightforward if needed

### Integration Example

```rust
// 1. Create standard multisig
let multisig_address = Multisig::create_multisig(signers, threshold, 0);

// 2. Enable high-security (via multisig proposal)
// Signers propose and approve:
ReversibleTransfers::set_high_security(delay: 48h, guardian: guardian_account);

// 3. Now multisig is high-security - only whitelisted calls allowed

// ✅ ALLOWED: Schedule delayed transfer
Multisig::propose(
    multisig_address,
    RuntimeCall::ReversibleTransfers(
        Call::schedule_transfer { dest, amount }
    ),
    expiry
);
// → Whitelist check passes
// → Requires threshold approvals
// → Executes as scheduled transfer with 48h delay
// → Guardian has 48h to cancel

// ❌ REJECTED: Direct transfer (bypasses delay)
Multisig::propose(
    multisig_address,
    RuntimeCall::Balances(Call::transfer { dest, amount }),
    expiry
);
// → ERROR: CallNotAllowedForHighSecurityMultisig
// → Proposal fails immediately at whitelist check
```

### Comparison

|| Feature | Standard Multisig | + High-Security |
||---------|------------------|-----------------|
|| **Allowed Calls** | Any RuntimeCall | **Only whitelisted calls** (enforced in `propose()`) |
|| **Whitelist Check** | None | At proposal time (fails immediately) |
|| **Execution** | Any signer calls `execute()` after Approved; call runs immediately | Any signer calls `execute()`; transfer scheduled with delay |
|| **Guardian** | None | Designated guardian with cancel power |
|| **Cancel Powers** | Proposer (before approval) | Proposer (before approval) + Guardian (during delay) |
|| **Setup** | `create_multisig` only | `create_multisig` + `set_high_security` |
|| **Complexity** | Simple | Higher (whitelist + delay management) |

### Technical Implementation

**HighSecurityInspector Trait:**
Defined in `primitives/high-security` crate (`qp-high-security`):

```rust
pub trait HighSecurityInspector<AccountId, RuntimeCall> {
    fn is_high_security(who: &AccountId) -> bool;
    fn is_whitelisted(call: &RuntimeCall) -> bool;
    fn guardian(who: &AccountId) -> Option<AccountId>;
}
```

**Architecture:**
- Trait lives in shared `primitives/high-security` crate
- Both `pallet-multisig` and `pallet-reversible-transfers` depend on this primitive
- Runtime implements the trait with concrete whitelist logic
- Follows Dependency Inversion Principle (DIP) for clean architecture

**Runtime Configuration:**
```rust
// Runtime implements the trait with whitelist logic
pub struct HighSecurityConfig;

impl qp_high_security::HighSecurityInspector<AccountId, RuntimeCall> for HighSecurityConfig {
    fn is_high_security(who: &AccountId) -> bool {
        ReversibleTransfers::is_high_security_account(who)
    }

    fn is_whitelisted(call: &RuntimeCall) -> bool {
        #[cfg(feature = "runtime-benchmarks")]
        {
            // Production whitelist + remark for propose_high_security benchmark
            matches!(call,
                RuntimeCall::ReversibleTransfers(Call::schedule_transfer { .. }) |
                RuntimeCall::ReversibleTransfers(Call::schedule_asset_transfer { .. }) |
                RuntimeCall::ReversibleTransfers(Call::cancel { .. }) |
                RuntimeCall::System(frame_system::Call::remark { .. })
            )
        }
        #[cfg(not(feature = "runtime-benchmarks"))]
        {
            matches!(call,
                RuntimeCall::ReversibleTransfers(Call::schedule_transfer { .. }) |
                RuntimeCall::ReversibleTransfers(Call::schedule_asset_transfer { .. }) |
                RuntimeCall::ReversibleTransfers(Call::cancel { .. })
            )
        }
    }

    fn guardian(who: &AccountId) -> Option<AccountId> {
        ReversibleTransfers::get_guardian(who)
    }
}

// Multisig uses this configuration
impl pallet_multisig::Config for Runtime {
    type HighSecurity = HighSecurityConfig;
    // ...
}
```

**Benchmarking Note:**
`system::remark` is conditionally whitelisted (`#[cfg(feature = "runtime-benchmarks")]`) to enable 
accurate O(c) decode overhead measurement in benchmarks. This call is NOT whitelisted in production builds.

**Usage:**
- **Multisig:** Calls `T::HighSecurity::is_whitelisted()` in `propose()` extrinsic
- **Transaction Extension:** Calls `HighSecurityConfig::is_whitelisted()` in `validate()`
- **Single Source of Truth:** Whitelist defined once, used everywhere

### Why This Architecture?

**Defense in Depth:**
- Whitelisting prevents non-delayed calls from being proposed
- Guardian can intervene during delay window
- Multiple layers protect high-value accounts

**Single Source of Truth:**
- Whitelist defined once in runtime
- Used by both multisig and transaction extensions
- No duplication, easy to maintain

**Flexibility:**
- Standard multisigs: full flexibility, immediate execution
- High-security multisigs: restricted but protected
- Easy to add/remove calls from whitelist

**Security:**
- Guardian operates at the transfer layer (where funds actually move)
- Multisig enforces whitelist (prevents bypass attempts)
- Consistent security model across EOAs and multisigs

### Performance and Weights

**Dynamic Weight Selection:**
- **`propose()`:** Upfront weight = `propose_high_security(call.len())` (worst-case HS path). Actual weight refunded: `propose(call_size)` for normal multisig, `propose_high_security(call_size)` for HS. **No cleanup in propose** (no iteration/cleanup parameters).
- **`execute()`:** Upfront = `execute(MaxCallSize)`; actual refund = `execute(actual_call_size)`.
- **`approve()`:** Upfront = `approve(MaxCallSize)`; actual refund = `approve(actual_call_size)`.
- **`claim_deposits()`:** Upfront = worst-case (MaxTotal iterated, MaxTotal/2 cleaned); actual = `claim_deposits(total_iterated, cleaned)` from `cleanup_proposer_expired()` return.

**High-Security Overhead:**
High-security multisigs incur additional costs due to call validation:

| Cost Component | Normal Multisig | High-Security Multisig | Overhead |
|----------------|----------------|------------------------|----------|
| **Base Cost** | ~140M units | ~165M units | +25M units |
| **DB Reads** | 2 | 3 (+HighSecurityAccounts) | +1 read |
| **Decode Cost** | None | ~50k units/byte | O(call_size) |
| **Whitelist Check** | None | ~10k units | +10k units |

**Cost Example (1KB call, 5 expired proposals):**
- **Normal multisig:**
  - Charged: `propose_high_security(1000, 200)` ≈ 3.5B units (worst-case)
  - Actual: `propose(1000, 5)` ≈ 210M units
  - **Refund:** ~3.29B units (94%)
  
- **High-security multisig:**
  - Charged: `propose_high_security(1000, 200)` ≈ 3.5B units (worst-case)
  - Actual: `propose_high_security(1000, 5)` ≈ 280M units
  - **Refund:** ~3.22B units (92%)
  
- **Difference:** ~70M units (~7ms) for high-security validation

**Why This Approach:**
- **Fair:** Normal multisigs pay less (larger refund)
- **Accurate:** Actual weight based on real execution path
- **Safe:** Upfront charge prevents undercharging DoS
- **Efficient:** Only decode calls for HS multisigs that actually need validation

### Implementation Note

See `pallet-reversible-transfers` documentation for:
- Detailed high-security configuration
- Guardian management
- Delay configuration
- Transaction scheduling and cancellation

---

## Benchmarking

### Regenerating Weights

After any changes to the pallet logic, weights must be regenerated:

**1. Build with benchmarking features:**
```bash
cargo build --release --features runtime-benchmarks
```

**2. Run benchmarks:**
```bash
./target/release/quantus-node benchmark pallet \
    --chain=dev \
    --pallet=pallet_multisig \
    --extrinsic='*' \
    --steps=20 \
    --repeat=5 \
    --output=./pallets/multisig/src/weights.rs \
    --template=./.maintain/frame-weight-template.hbs
```

**3. Verify tests still pass:**
```bash
cargo test --package pallet-multisig
```

### Genesis Setup for Benchmarks

When built with `runtime-benchmarks`, dev genesis pre-registers the multisig address used in `propose_high_security` as a high-security account (via `ReversibleTransfers::initial_high_security_accounts`). This ensures the benchmark measures the realistic HS path (read from trie), not the cheaper case where the account is inserted in the same block. The `propose` benchmark uses a different multisig address (not in genesis) to measure the non-HS path.

### Weight Parameters

The benchmarks use the following parameters:

**For `propose()` and `propose_high_security()`:**
- `c`: Call size in bytes (0 to MaxCallSize). **No** iteration/cleanup parameters (propose does not perform cleanup).

**For `approve()`, `execute()`, `cancel()`, and `remove_expired()`:**
- `c`: Call size in bytes (stored proposal call).

**For `claim_deposits()`:**
- `i`: Proposals iterated (1 to MaxTotalProposalsInStorage)
- `r`: Proposals removed/cleaned (1 to MaxTotalProposalsInStorage)
- `c`: Average call size over iterated proposals (computed at runtime from `total_call_bytes / total_iterated`)

**For `approve_dissolve()`:**
- Two paths: threshold not reached (cheap: `approve_dissolve`) vs threshold reached (expensive: `approve_dissolve_threshold_reached`)

**Upfront charging:**
- `propose`: `propose_high_security(call.len())` (no i, r)
- `cancel`: `cancel(MaxCallSize)`
- `remove_expired`: `remove_expired(MaxCallSize)` (no refund; returns DispatchResult)
- `claim_deposits`: Worst-case `(MaxTotal, MaxTotal.saturating_div(2), MaxCallSize)` for (i, r, c)
- `approve_dissolve`: `approve_dissolve_threshold_reached()` (worst-case)

**Actual charging:**
- `propose`: Refund to `propose(call_size)` or `propose_high_security(call_size)` based on is_high_security
- `cancel`: Refund to `cancel(proposal.call.len())`
- `claim_deposits`: Uses `cleanup_proposer_expired()` return `(cleaned, total_iterated, total_call_bytes)`; avg_c = total_call_bytes / total_iterated; actual weight = `claim_deposits(total_iterated, cleaned, avg_c)`; refund difference from upfront
- `approve_dissolve`: Refund to `approve_dissolve()` (threshold not reached) or `approve_dissolve_threshold_reached()` (threshold reached)

---
