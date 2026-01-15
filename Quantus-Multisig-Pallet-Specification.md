# Quantus Multisig Pallet

## Main Features

- A list of signers
- A threshold
- A global nonce (id)
- An expiry
- A bond to be posted until the data is deleted (deposit)
- An address this msig controls - the address is a hash of all the signers addresses + a global nonce. Or maybe just the hash of the global id?

## Data structures

- List of multisigs (signers, threshold, global nonce)
- List of proposals (proposer, transaction, expiry, number of approvals)

## Signing methods

- **Propose** - propose any transaction. The transaction parameter works the same as the one in the scheduler pallet - we provide an extrinsic (encoded). The transaction is stored on chain until the msig is deleted. A fee for the stored data must be paid.
- **Approve** - any one of the signers can approve a transaction
- **Execute** - anyone can call execute as long as the threshold number of signers have approved
- **Cancel** - proposer can cancel (accident). Storage fee returned.

## Permissions

- **Who can propose:** Any signer
- **Who can approve:** Any signer (each weight 1, each can only approve once)
- **Who can execute:** Any signer, or anyone at all - execution tx fees must be paid by who executes.
- **Who can cancel:** Only the proposer.

## Can a multisig be deleted?

- A multisig could in theory vote for its own destruction? But then the account would be lost forever. Not sure this makes sense but if deletion is possible would need to be a proposal on the msig itself.

## High security

If signers are high security, we could whitelist all msig actions, or in the future allow any scheduled transaction.
Note: We can inspect scheduled tx, so we can check what transaction is being scheduled.

If the msig account is made high security with a guardian, the guardian should also be a msig, although we can't enforce this.

We could create a user interface that exposes specific business cases and makes them one button.

Like make a less secure msig, guarded by a more secure (more members) msig - One Button.
