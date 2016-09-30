Address is a reference in RSCoin, which represents wallet, i.e. entity holding some coins.

In RSCoin we use two types of addresses:

* Simple
* Multisig

## Simple

Simple address is an address, which is controlled by exactly one party. In particular, it's party holding _secret key_ (further _SK_), from which address is generated (recall that _address_ is represented by _public_ component of Ed25519 key pair).

To perform transaction, user signs it with it's _SK_, provides this *signature* along with transaction, this way proving it's having this address in control. For details see [[Transactions]].

## Multisig

Multisignature address is an address, controlled by few parties. More specifically, _multisig_ is an _M-of-N_ address. It means that address is controlled by _N_ parties and at least _M_ parties have to confirm the transaction to get it performed. Under confirming we mean signing transaction with party's secret key.

In case of _simple_ addresses, we don't even need to store all of them in system, cause address itself determines it's owner. However in case of _multisig_ addresses we need to introduce some storage, so that when someone would like to perform transaction with _multisig_ address, system would have possibility to check, which parties control this address.

Committing transaction, which has a _multisig_ address is split in two steps:

1. Registering MS address
2. Performing a transaction

For handling _MS addresses_ we have two cases, when we need to collect signatures. For this purpose we introduced special entity, _Notary_.

### Registering MS address

Main idea behind first step, _Registering MS address_ is gathering signatures of all _N_ parties (instead of single user's signature). This is done in following:
1. _User_ proposes _ms allocation request_ to _Notary_
   
   In the request user sends _ms allocation data_, which is basically list of all _N_ parties and _M_ threshold.

   Along with this he attaches his signature of data. I.e. signature of _ms allocation data_, done with _User_'s _SK_. 

2. _MS allocation request_ is registered on _Notary_
3. All _N_ parties of _MS address_ should request _ms allocation data_ from _Notary_, sign it with their key and return the key to _Notary_
4. Once this is done and _Notary_ has all _N_ signatures required, it publishes _ms allocation data_ along with them to _Bank_
5. _Bank_ checks all signatures are correct and relevant to _ms allocation data_ and publishes this data on the next *HBlock*, this way address gets known to all participants of system.

After step 5, address is registered on system and can be used as input or output in transactions.

### Performing a transaction

Second step, _Performing a transaction_ is described in section [[Transactions]].

### Allocation key and spending key

// (?) Before reading this section, I recommend you to read [[Transactions]].

Recall, that _MS address allocation_ contains following fields:
* List of parties
* Threshold

In simplest case, party in the list is represented by it's _PK_. So that we can sign transaction by paired _SK_, this way conforming our agreement to perform this transaction. Same holds for _ms address_ registration.

But consider following case: what if we want _PK1_ for transaction confirmation and _PK2_ for _ms address_ registration be separated. So for registering _MS address_ we would sign _ms allocation data_ we use _SK1_ and _SK2_ for transaction confirmation.

For this case we designed following distinction: party in the list is represented either by _PK_ or by pair of public keys `allocationPK` and `spendingPK` (as described above).

But what's the benefit of introducing such scheme with two distinguished keys? Suppose we have a system, in which money are sent to address at one time and are to be spent only some time later, say in two months. This way we may generate two key pairs `(allocationSK, allocationPK)` and `(spendingSK, spendingPK)`. Right after generation we drop `spendingSK` to flash card, that is then put to some secure storage (such as deposit box in Switzerland) and retrieved back only after two months. With no access to `spendingSK` there is no possibility to confirm transaction (and hence spend money). Then, after two months, one takes that flash card back and is able to spend money.

### DDOS attack prevention

Going even further, we might think of following security concern: how do we prevent DDOS attacks?

More particularly, we have basic RSCoin inrastructure with Bank and Mintettes ([[Infrasture]]),
with simple addresses already secured from DDOS by design.

All we have to consider is _MS address_-related stuff. So, what are potential leaks of introducing multisigs in a described above way?
It turns out that it's only Notary, on which some concerns may arise. Address registration process is handled by Notary (no Bank or Mintettes participate in this process). Transaction sending also, cause transaction is to get Bank or Mintettes only after all signatures are collected by Notary. And after they're collected, transaction is proceed just in the same exact way it would be proceed in case of transaction, that uses only _simple_ addresses as inputs.

On Notary there are two potential leaks:
* you can DDOS Notary with transactions that don't even need to get ever signed
* you can DDOS Notary with MS allocation requests

First case we prevent by simply blocking some _MS addresses_ in case some simingly adversary activity. We limit amount of pending (i.e. not signed) transactions for particular _MS address_ and introduce some TTL for pending transactions so that they won't consume all the memory eventually.

But second case is slightly more difficult. We can not limit anything by address cause we have not yet address known to system. And attacker may potentially generate as many addresses as he need and we would have no possibility to distinguish among them.
There exist at least few ways of how we could manage this. We decided to leverage potential load from DDOS via address allocations on separate entity (or entities). This is made in following: among ms allocation and it's sign by _allocation key_ Notary excepts requester to provide signature of his _allocation key_ by some other key, key we trust.

This could be extended to concept of certificate chains. Along with allocation request we provide a chain of PKs and signatures, proving our identity. Like we have few PKs hardcoded in system, so called root PKs. Root PK is authorized by definition.
If some other PK can provide a signature of self, made by authorized key, then it's also authorized. This way we mantain a chain of arbitrary length, which proves that we are actually a known actor of system.

And we then request User to provide along with allocation request a signature, made by authorized party. This way we leverage possible load on a set of authorized parties, not Notary.

#### Implementation

In current RSCoin we implement limited size cert chain of max length 2.

Basically, it's triple `(masterPK, allocationPK, allocatuionPK.sig)`, where `allocatuionPK.sig` is made by `masterSK`.

* Master key: `(masterSK, masterPK)`
* Allocation key: `(allocationSK, allocationPK)`