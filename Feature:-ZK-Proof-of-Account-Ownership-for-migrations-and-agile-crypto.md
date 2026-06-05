## Problem:

Cryptography might need to be changed for whatever reason - quantum computers, flaws in the algo, etc

This is unlikely, but when it happens, it can be extremely damaging

## The Vision

How about we have a chain where the crypto can just be updated without much hassle. When the old cryptography is no longer deemed safe, everyone just switches to a new cryptography. Ideally the app can handle this all without even involving the user. Fully self sovereign migration of funds. 

## Solution
A migration pallet keeps a table with an account and a Poseidon hash of a derived secret

A ZK proof can be submitted proving a user's account ownership - we can take the ZK proof

The migration pallet is dormant until needed so it doesn't introduce an additional attack vector (attacking the ZK proof)

Once migration is needed
- Transactions with the old crypto are halted
- The migration pallet becomes active
- Transactions with a new cryptography are activated
- Wallets use the migration secret (ZK proof) to prove ownership of their account and transfer to their new accounts using the new cryptographic scheme

## Without Migration Pallet

If the old crypo has not actually been broken yet, this system is not needed. New cryptography can just be rolled out and wallets can migrate without the ZK proof system. Users can send funds from their old accounts to their new accounts. Wallets can make this very simple / semi automated. 

In this case though the old cryptography is not turned off, so users who are late will have their funds compromised

The ZK proof system is a perfect agile crypto solution
