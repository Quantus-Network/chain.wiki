# Quantus Multisig Pallet - Requirements Specification

## Overview

The Quantus Multisig pallet provides secure multi-signature wallet functionality with built-in economic incentives and storage management. Unlike stateless approaches (e.g., Parity Substrate multisig), this implementation stores full transaction data on-chain for transparency while enforcing cleanup through economic mechanisms.

---

## Core Requirements

### 1. Multisig Account Management
- **Deterministic Address Generation**: Addresses must be derivable from signers + nonce
- **Immutable Configuration**: Signers and threshold cannot be changed post-creation
- **Unique Identification**: Multiple multisigs with identical signers must have unique addresses
- **Creator Tracking**: Original creator tracked for deposit recovery

### 2. Proposal Lifecycle
- **Full Call Storage**: Complete call data stored on-chain (transparency requirement)
- **Expiry Enforcement**: All proposals must have bounded lifetime
- **Auto-Execution**: Proposals execute automatically when threshold reached (UX requirement)
- **Status Tracking**: Clear lifecycle: Active → Executed/Cancelled → Removed
- **Unique Proposal Hashing**: Identical calls must be distinguishable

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
- **Considerations:** Should be proportional to typical multisig account value and usage frequency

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

#### **Refundable Deposits (Locked)**
Purpose: Storage rent and cleanup incentives

| Deposit | Purpose | Returned When |
|---------|---------|---------------|
| **MultisigDeposit** | Storage rent, prevents multisig spam | Multisig dissolved |
| **ProposalDeposit** | Storage rent | Auto-returned (Executed/Cancelled) or manually removed (Expired) |

**Design Requirements:**

**MultisigDeposit:**
- **Purpose:** Compensates for persistent storage, incentivizes cleanup
- **Lock Duration:** Until multisig dissolved (requires: no proposals, zero balance)
- **Trade-offs:**
  - Higher → Better storage protection, higher barrier to entry
  - Lower → More accessible, less cleanup incentive
- **Considerations:** Should reflect cost of storage over expected multisig lifetime

**ProposalDeposit:**
- **Purpose:** Compensates for temporary storage
- **Immediate Auto-Return:**
  - **Executed:** Deposit returned immediately when threshold reached
  - **Cancelled:** Deposit returned immediately when proposer cancels
- **Auto-Cleanup (Active Multisigs):**
  - **Expired proposals:** Automatically removed when next proposal created
  - Deposits returned to **original proposers** (not to propose caller)
  - Zero manual intervention needed for active multisigs
- **Manual Cleanup (Inactive Multisigs):**
  - If multisig becomes inactive, expired proposals remain until manual cleanup
  - Any signer can trigger cleanup (deposit → original proposer)
- **Trade-offs:**
  - Immediate return for executed/cancelled → Better UX
  - Auto-cleanup for expired → Zero overhead during normal usage
  - Grace period for expired → Enables queryability and indexing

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

**2. Auto-Cleanup with Economic Incentive**
- **Primary (Active Multisigs):** Auto-cleanup on ANY multisig activity cleans ALL expired proposals
  - Triggered by: `propose()`, `approve()`, `cancel()`
  - Deposits automatically returned to original proposers
  - Zero overhead for users (happens naturally during normal usage)
  - Weight charged based on number of proposals in storage (not number cleaned)
- **Secondary (Inactive Multisigs):** Manual cleanup (`remove_expired`, `claim_deposits`)
  - Any signer can trigger cleanup (deposit → original proposer)
  - Economic incentive: Opportunity cost of locked capital motivates cleanup
- **Effect:** Active multisigs naturally self-clean; inactive ones require manual intervention
- **Grace Period:** Expired proposals remain queryable until cleaned (good for indexers/audits)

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
- **Mechanism:** Charge for worst-case, refund based on actual usage
- **Implementation:** For `approve()` and `cancel()` extrinsics:
  - **Upfront:** Weight charged for MaxTotalProposalsInStorage (worst-case)
  - **Refund:** Weight refunded based on actual proposals in storage
  - **Formula:** `actual_weight = WeightInfo(call_size, actual_storage_count)`
- **Purpose:** Fair charging without DoS vulnerability
- **Trade-offs:**
  - Prevents undercharging attack (many active proposals → expensive iteration but low cleanup)
  - Users pay for actual storage read costs (not cleanup costs)
  - More complex weight calculation but economically fair
- **Auto-Cleanup Cost:** Weight includes cost of iterating ALL proposals to identify expired ones
  - **Not charged for:** Number of proposals cleaned (deletion count)
  - **Charged for:** Number of proposals in storage (iteration count)
  - **Rationale:** Reading/decoding proposals is the expensive operation, not deletion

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
- **Method:** Fill multisig with many active (non-expired) proposals, then repeatedly call `approve()` or `cancel()`
- **Attack Vector:** Without proper weight calculation, attacker pays for cleaning 0 proposals but node performs expensive iteration through all active proposals
- **Cost to Attacker:** `ProposalFee × proposal_count` (to fill storage) + low transaction fees (if undercharged)
- **Cost to Network:** High (O(N) reads/decodes per transaction if undercharged)
- **Defense Layers:**
  - **Dynamic Weight Refunds:** Weight charged based on actual storage size (proposals iterated), not cleanup count
  - **Formula:** `weight = WeightInfo(call_size, actual_storage_count)` where `actual_storage_count` = proposals in storage
  - **Upfront Charge:** Worst-case weight charged initially (MaxTotalProposalsInStorage)
  - **Refund Logic:** Refund difference between worst-case and actual storage size
  - **Result:** Attacker pays full cost for iteration even if no proposals are cleaned
- **Why This Works:**
  - Reading/decoding proposals is expensive (O(N) where N = storage size)
  - Deletion is cheap in comparison
  - Charging for iteration count (not cleanup count) ensures fair pricing
- **Design Requirement:** `weight = f(proposals_iterated)`, not `f(proposals_cleaned)`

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
| **propose** | Signers only | `signers.contains(caller)` + **auto-cleanup** of all expired proposals |
| **approve** | Signers only | `signers.contains(caller)` + **auto-cleanup** of all expired proposals |
| **cancel** | Proposer only | `proposer == caller` + **auto-cleanup** of all expired proposals |
| **remove_expired** | Signers only (inactive multisigs) | `signers.contains(caller)` + proposal expired |
| **claim_deposits** | Proposer only (inactive multisigs) | `proposer == caller` (batch) |
| **dissolve_multisig** | Creator OR any signer | `is_creator OR is_signer` |

**Auto-Cleanup Mechanism (Primary):**
- **Any multisig activity automatically removes ALL expired proposals** before executing
- **Triggered by:** `propose()`, `approve()`, `cancel()`
- **Deposits returned to original proposers** (not to caller)
- **Weight charging:** Based on number of proposals iterated (storage size), not number cleaned
- This is the **primary cleanup path** for active multisigs
- Manual cleanup (`remove_expired`, `claim_deposits`) only needed for **inactive** multisigs

**Security Properties:**
- Only signers can initiate/approve proposals
- Only proposer can cancel their own proposal
- Any signer can cleanup (prevents deposit hostage if proposer inactive)
- Execute is automatic (no privilege escalation via timing)
- Expired proposals auto-cleaned on next activity (deposit returned to original proposer)

### **4. Data Integrity Requirements**

**Immutability Guarantees:**
- Signers list: Immutable after creation
- Threshold: Immutable after creation
- Proposal call data: Immutable after creation
- Approvals: Append-only (never removed)

**Uniqueness Guarantees:**
- Global nonce ensures unique multisig addresses
- Proposal nonce provides unique proposal IDs (simple u32, not hash)
- Sorted signers ensure deterministic address generation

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
    signers: BoundedVec<AccountId>,                        // Sorted, immutable
    threshold: u32,                                         // Immutable, 1 ≤ threshold ≤ signers.len()
    nonce: u64,                                             // Unique ID for address derivation
    proposal_nonce: u32,                                    // Counter for unique proposal hashes
    creator: AccountId,                                     // Deposit recipient
    deposit: Balance,                                       // Locked MultisigDeposit amount
    last_activity: BlockNumber,                             // For activity tracking
    active_proposals: u32,                                  // Counter for active proposals (tracking only, no hard limit)
    proposals_per_signer: BoundedBTreeMap<AccountId, u32>,  // Per-signer proposal count (filibuster protection)
}
```

### **ProposalData Requirements**
```rust
struct ProposalData {
    proposer: AccountId,                       // Deposit recipient
    call: BoundedVec<u8>,                      // Full encoded call (transparent)
    expiry: BlockNumber,                       // current_block < expiry ≤ current_block + MaxExpiryDuration
    approvals: BoundedVec<AccountId>,          // Sorted, append-only
    deposit: Balance,                          // ProposalDeposit amount (returned immediately or on cleanup)
    status: ProposalStatus,                    // Active only (Executed/Cancelled removed immediately)
}

enum ProposalStatus {
    Active,      // Awaiting approvals
    Executed,    // (Not stored - removed immediately after execution)
    Cancelled,   // (Not stored - removed immediately after cancellation)
}

**Storage Behavior:**
- Only **Active** proposals exist in storage
- **Executed** proposals: Removed immediately, deposit returned, event emitted
- **Cancelled** proposals: Removed immediately, deposit returned, event emitted
- **Expired** proposals: Remain in storage until manually removed or auto-cleaned
```

---

## API Requirements

### **1. create_multisig(signers, threshold)**

**Purpose:** Create deterministic multisig account

**Pre-conditions:**
- `threshold > 0`
- `1 ≤ signers.len() ≤ MaxSigners`
- `threshold ≤ signers.len()`
- No duplicate signers
- Caller balance ≥ MultisigFee + MultisigDeposit

**Post-conditions:**
- Multisig stored at deterministic address
- MultisigFee → Burned
- MultisigDeposit reserved from creator
- Global nonce incremented

**Costs:**
- **MultisigFee:** Non-refundable, burned (spam prevention)
- **MultisigDeposit:** Refundable, locked until dissolution (storage rent)

### **2. propose(multisig_address, call, expiry)**

**Purpose:** Create proposal for multisig execution

**🔄 Auto-Cleanup (Primary):**
Before creating new proposal, **ALL expired proposals are automatically removed:**
- Applies to **ALL** expired proposals (not just caller's)
- **Deposits returned to original proposers** (not to propose caller)
- Counters decremented (active_proposals, proposals_per_signer)
- Cleanup events emitted (ProposalRemoved for each cleaned proposal)
- This is the **primary cleanup mechanism** for active multisigs
- Manual cleanup only needed when multisig becomes inactive

**Pre-conditions:**
- Caller is signer of multisig
- **High-Security Check:** If multisig is high-security, call must be whitelisted (see High-Security Integration)
- `total_proposals < MaxTotalProposalsInStorage` (checked AFTER auto-cleanup)
- `caller_proposals < MaxTotalProposalsInStorage / signers_count` (per-signer limit)
- `call.len() ≤ MaxCallSize`
- `current_block < expiry ≤ current_block + MaxExpiryDuration`
- Caller balance ≥ ProposalFee(signers.len()) + ProposalDeposit

**Errors:**
- `CallNotAllowedForHighSecurityMultisig` - If multisig is high-security and call is not whitelisted

**Post-conditions:**
- Proposal created with status = Active
- Proposer auto-added as first approver
- ProposalFee(signers.len()) → Burned
- ProposalDeposit reserved from proposer
- If threshold = 1, auto-executes and immediately removes proposal

**Costs:**
- **ProposalFee:** Non-refundable, burned, dynamically scaled by signer count
- **ProposalDeposit:** Refundable, locked until cleanup (storage rent + cleanup incentive)

### **3. approve(multisig_address, proposal_id)**

**Purpose:** Approve proposal, auto-execute if threshold reached

**🔄 Auto-Cleanup:**
Before approving, **ALL expired proposals are automatically removed:**
- Same behavior as `propose()` - cleans all expired proposals
- Deposits returned to original proposers
- Weight charged based on number of proposals in storage (iterated), not number cleaned
- Refund provided for difference between worst-case and actual storage size

**Pre-conditions:**
- Caller is signer of multisig
- Proposal exists (by ID) and status = Active
- `current_block ≤ expiry`
- Caller not in approvals list

**Post-conditions:**
- Approval added to proposal
- If `approvals.len() ≥ threshold`: Auto-execute
  - Call dispatched as multisig_address
  - Proposal **immediately removed** from storage
  - Deposit **immediately returned** to proposer
  - Event emitted with execution result

### **4. cancel(multisig_address, proposal_id)**

**Purpose:** Cancel proposal (proposer only)

**🔄 Auto-Cleanup:**
Before canceling, **ALL expired proposals are automatically removed:**
- Same behavior as `propose()` and `approve()` - cleans all expired proposals
- Deposits returned to original proposers
- Weight charged based on number of proposals in storage (iterated), not number cleaned
- Refund provided for difference between worst-case and actual storage size

**Pre-conditions:**
- Caller == proposer
- Proposal exists (by ID) and status = Active

**Post-conditions:**
- Proposal **immediately removed** from storage
- Deposit **immediately returned** to proposer
- Active proposals counter decremented
- Per-signer counter decremented

**Note:** ProposalFee NOT refunded (already burned)

### **5. remove_expired(multisig_address, proposal_id)**

**Purpose:** Manually cleanup expired proposal (for inactive multisigs)

**ℹ️ Auto-Cleanup:** In active multisigs, ANY activity (`propose()`, `approve()`, `cancel()`) automatically cleans ALL expired proposals (deposits returned to original proposers). This function is only needed when multisig becomes completely inactive.

**When Needed:**
- Multisig becomes **completely inactive** (no proposals, approvals, or cancellations → no auto-cleanup)
- Want to recover deposit immediately without triggering other operations
- Cleanup for abandoned multisigs

**Pre-conditions:**
- Caller is a signer of multisig
- Proposal exists (by ID) and status = Active
- `current_block > expiry`

**Note:** Executed/Cancelled proposals are automatically removed, so this only applies to Active+Expired

**Post-conditions:**
- ProposalDeposit unreserved (→ original proposer)
- Proposal removed from storage
- Active proposals counter decremented
- Per-signer counter decremented

**Permissions:** Only signers can call, but deposit always → original proposer (allows cleanup even if proposer inactive)

### **6. claim_deposits(multisig_address)**

**Purpose:** Batch cleanup of expired proposals (for inactive multisigs)

**ℹ️ Auto-Cleanup:** In active multisigs, ANY activity (`propose()`, `approve()`, `cancel()`) automatically cleans ALL expired proposals (deposits returned to original proposers). This function is only needed when multisig becomes completely inactive.

**When Needed:**
- Multisig becomes **completely inactive** (no proposals, approvals, or cancellations → no auto-cleanup)
- Proposer wants to batch-recover deposits from multiple expired proposals
- More gas-efficient than multiple `remove_expired()` calls

**Pre-conditions:**
- Caller has ≥1 expired Active proposal as proposer

**Note:** Only removes Active+Expired proposals (Executed/Cancelled already auto-removed)

**Post-conditions:**
- All caller's eligible expired proposals removed
- All deposits returned in single transaction
- Counters decremented

**Limitation:** Only cleans proposer's own proposals (unlike `propose()` auto-cleanup which cleans ALL)

### **7. dissolve_multisig(multisig_address)**

**Purpose:** Remove multisig, return creation deposit

**Pre-conditions:**
- No proposals exist (any status)
- Multisig balance = 0
- Caller is creator OR any signer

**Post-conditions:**
- MultisigDeposit unreserved (→ original creator)
- Multisig removed from storage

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
| **Execution** | Auto on threshold | Manual execute with full call |
| **Transparency** | ✅ Full (anyone can inspect) | ⚠️ Hash-only (blind until execute) |
| **Setup Cost** | Fee + Deposit (non-zero) | 0 (no creation fee) |
| **Proposal Cost** | Fee + Deposit (fee → burned) | Deposit only (refundable) |
| **Storage Cleanup** | Auto on ANY activity (propose/approve/cancel cleans all expired) | Automatic on execute |
| **Deposit Return** | Immediate (exec/cancel), expired auto-cleaned on ANY activity | Immediate return |
| **Weight Charging** | Worst-case upfront, refund based on actual storage size | N/A |
| **Spam Resistance** | 🛡️ Strong (burned fees + limits) | ⚠️ Moderate (deposit only) |
| **UX** | Better (full call visible, simple IDs) | Worse (need off-chain coordination) |
| **Storage Cost** | Efficient (full call + 4-byte ID) | Lower (hash only but 32-byte ID) |
| **Multisig Management** | Explicit creation | Stateless (derived on-the-fly) |

**Trade-off Summary:**
- **Quantus:** Pay for transparency. Higher costs, better visibility, stronger spam protection, auto-cleanup for active multisigs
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
- Auto-execution removes coordination overhead
- Auto-cleanup of expired proposals (happens on ANY multisig activity: propose/approve/cancel)
- Dynamic weight refunds ensure fair charging (pay for actual storage, not worst-case)
- On-chain call storage improves transparency
- Grace period enables queryability and indexing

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
2. Collect threshold approvals
3. Call executes **immediately** with `Origin::Signed(multisig_address)`

**High-Security Flow:**
1. Multisig account registered as high-security in `reversible-transfers`
2. Signers propose `ReversibleTransfers::schedule_transfer(dest, amount)`
   - **Whitelist check:** Only allowed calls pass (schedule_transfer, schedule_asset_transfer, cancel)
   - Non-whitelisted calls rejected with `CallNotAllowedForHighSecurityMultisig`
3. Collect threshold approvals
4. Call executes → transfer is **scheduled** with delay (e.g., 48h)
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
- `HighSecurityInspector` trait defined in reversible-transfers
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
let multisig_address = Multisig::create_multisig(signers, threshold);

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
|| **Execution** | Immediate on threshold | Delayed (scheduled transfers only) |
|| **Guardian** | None | Designated guardian with cancel power |
|| **Cancel Powers** | Proposer (before approval) | Proposer (before approval) + Guardian (during delay) |
|| **Setup** | `create_multisig` only | `create_multisig` + `set_high_security` |
|| **Complexity** | Simple | Higher (whitelist + delay management) |

### Technical Implementation

**HighSecurityInspector Trait:**
Defined in `pallet-reversible-transfers`:

```rust
pub trait HighSecurityInspector<AccountId, RuntimeCall> {
    fn is_high_security(who: &AccountId) -> bool;
    fn is_whitelisted(call: &RuntimeCall) -> bool;
    fn guardian(who: &AccountId) -> Option<AccountId>;
}
```

**Runtime Configuration:**
```rust
// Runtime implements the trait with whitelist logic
pub struct HighSecurityConfig;

impl HighSecurityInspector<AccountId, RuntimeCall> for HighSecurityConfig {
    fn is_high_security(who: &AccountId) -> bool {
        ReversibleTransfers::is_high_security_account(who)
    }

    fn is_whitelisted(call: &RuntimeCall) -> bool {
        matches!(
            call,
            RuntimeCall::ReversibleTransfers(Call::schedule_transfer { .. }) |
            RuntimeCall::ReversibleTransfers(Call::schedule_asset_transfer { .. }) |
            RuntimeCall::ReversibleTransfers(Call::cancel { .. })
        )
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
The `propose()` extrinsic uses dynamic weight calculation to charge accurately based on whether the multisig is high-security or not:

```rust
// Weight charged upfront (worst-case: high-security with max expired proposals)
#[pallet::weight(<T as Config>::WeightInfo::propose_high_security(
    call.len() as u32,
    T::MaxTotalProposalsInStorage::get()
))]
pub fn propose(...) -> DispatchResultWithPostInfo {
    let is_high_security = T::HighSecurity::is_high_security(&multisig_address);
    
    // Check whitelist for HS multisigs
    if is_high_security {
        let decoded_call = RuntimeCall::decode(&call)?;
        ensure!(T::HighSecurity::is_whitelisted(&decoded_call), Error::CallNotAllowed);
    }
    
    // Auto-cleanup expired proposals
    let iterated_count = Self::auto_cleanup_expired_proposals(...);
    
    // Calculate actual weight and refund difference
    let actual_weight = if is_high_security {
        <T as Config>::WeightInfo::propose_high_security(call_size, iterated_count)
    } else {
        <T as Config>::WeightInfo::propose(call_size, iterated_count)
    };
    
    Ok(PostDispatchInfo { actual_weight: Some(actual_weight), pays_fee: Pays::Yes })
}
```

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
