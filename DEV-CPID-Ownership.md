See also [Erkan's task #101](https://github.com/Erkan-Yilmaz/Gridcoin-tasks/issues/101).

I have an idea for secure cpid ownership. Force the user to change cpid :)

## Current situation and problems

Each BOINC client generates an internal cross-project ID, which is the MD5 of the concatenation of its domain name, IP address, free disk space, and a timestamp. This is reported to the projects to which the client is attached. The projects convert it to an external cross-project ID by hashing it with the client's email address (this is intended to prevent spoofing). The external ID is exported in statistics files. 



Beacon "contract" is created as follows:
```
cross_project_id is (boinc internal cross project id, not a CPID);
boinc_user_email is (boinc email);
hashRand is (random data);
sOutPubKey is (beacon public key);

AddContract(
  "beacon",
  MD5( hex( cross_project_id ) + boinc_user_email ),
  EncodeBase64(
    MagicFunction_probably_MD5( //CPIDv2 in cpid.cpp
      boinc_user_email,
      cross_project_id,
      hashRand
    ) + ";" +
    hashRand.GetHex() + ";" +
    GRCAddress + ";" +
    sOutPubKey
  )
);
```

External _cpid_ is The CPID we all know and is formed by server according to formula below. Internal _cross_project_id_ is randomly assigned by server, but can be changed by client as part of standard boinc cpid merging procedure.

```
external_cpid := MD5( hex( cross_project_id ) + email_address )
```

## TomasBrod proposal (flawed)

### Ownership Proof

So Gridcoin can **replace** _cross_project_id_ with hash of user public key and send it to Boinc client. On next project update, servers use this _cross_project_id_ to generate _external_cpid_. Gridcoin network can verify _external_cpid_ using the formula below.
To prevent this process from repeating every 6 months, beacon keys should be generated only once. And stored in the wallet as other secret keys and not in the config.

```
cross_project_id := SHA256/128( beacon_pubkey )
external_cpid == MD5( hex( SHA256/128( beacon_pubkey )) + email_address )
```

If user has other hosts attached, they may undo our trick because the oldest _cross_project_id_ has authority. So users must detach all other hosts and re-attach them after the process is done.

And I looks like I forgot that the email is not supposed to be public. In order to verify the CPID, user email address must be stored in the blockchain. This is a flaw in my proposal.
As this proposal is flawed, I deleted transition and road-map sections.

## ToneMackay proposal

Note: summarized by Tomasbrod, Tone, edit as you wish.

Eliminate the CPID completely from the game and use only the User IDs from each project separately. For each project the user is participating in, include boinc user id into the beacon. To prove ownership of the account, users must enter their gridcoin addresses or beacon public keys into boinc project website. This can be custom gridcoin field or even user profile page.

How to verify association of beacon public key and boinc project user ID?

* Include beacon keys into exported stats
  * requires modification of all project servers
  * would add 253MiB to SETI user.xml and 79MiB to WCG
* Include beacon keys on public boinc user page (either xml or html profile)
  * requires modification of all project servers
  * requires one request per beacon per project by all neural network nodes

When to verify the association without overloading the servers?

* verify before accepting beacon into block
  * Every staker receiving a New beacon must make a request to the project website.
* verify all beacons in NN
  * requires one request per every beacon per project by all NN nodes
* verify new beacons in NN
  * requires one request per New beacon per project by all NN nodes
  * is verified only once, can be exploited

Ideally, if we were able to push changes to the exported stats we could get our own stats file created which simply contained CPID:PublicKey:RAC (reducing amount of data downloaded). With new exported stats we could also push for an alternative data format such as JSON.

## [TheCharlatan](/TheCharlatan)'s proposal

Currently the main problem with the beacons is that when a client moves its funds from one wallet to another it also needs to dump its private keys and reimport them to its new wallet. This is not safe, and a hassle for the user. Also beacons are currently deleted by a single user, which is not optimal. It could be solved by the following scheme:

A new beacon address is generated, with its private and public key hardcoded into the wallet. Every client imports this key into their wallet. (not sure if the importing part is a good idea yet, since it may bloat the wallet, incoming transactions can be hidden in the gui from the user though.)

To register a CPID, a client makes a transaction to the beacon address with the boinchash tag. The new UTXO on the beacon is claimed by the miner for himself, as a reward for accepting the beacon. 

The client then makes a second transaction with a 1 of 2 multisig. A network rule is then enforced, that no transaction from the Beacon Key may be included in a block, if less than 6 months of blocktime have passed since the creation of the UTXO.

This concludes the registration process. Once the 6  months are over the miner mining the next block spends the transaction to himself and invalidates the beacon again. 

To readvertise its CPID before its invalidation the client just goes through the whole process again, using the same pubkey
as before, and thus invalidates the previous registration instance. As long as both are valid, an UTXO with 1 of 2 preceded by a spend to the beacon, the CPID counts as registered. 

Now comes the interesting part: To migrate a CPID to another wallet, the client spends its 1 of 2 multisig to his new wallet. The CPID is then marked as booked, until it is claimed, or erased again after a further 6 months. A CPID can only be claimed by the same procedure as above using the pubkey of the address to which the CPID was transfered to. 

The implementation would be quite involved, but afterwards beacons would be completely decentralized and users could easily
change their CPIDs from one wallet to another. For the transfer a button in the gui could be made that would clearly instruct the user what to do. 

The timelock could also be implemented using BIP-65. The transaction script would then read:
```javascript
IF
    <now + 3 months> CHECKLOCKTIMEVERIFY DROP
    <User pubkey> CHECKSIGVERIFY
ELSE
    <Beacon pubkey> CHECKSIGVERIFY
ENDIF
```

The user then hashes the script, encodes it as a P2SH address and sends it out. The user can redeem the beacon again with the following scriptSig: 
```javascript 
0 <User signature> 0
```
After 6 months have passed, a miner can also redeem the transaction output the user created with the following, thus eliminating the beacon again
```
0 <Beacon signature> 1
```

Secure Account Association proposal (TomasBrod)
-------------------------

This proposal extends the
[Dynamic Witness Participation
proposal](/gridcoin/Gridcoin-Research/wiki/DEV-Neural-Network#dynamic-withess-participation--proposal-tomasbrod)
to also process ownership of CPIDs, but can be implemented
independently.

Users wishing to associate (boinc) project account to
his reward key will follow this procedure:

1. Generate Gridcoin reward key in the wallet
2. Add Gridcoin public key to his account on the boinc project 
3. Send an association request transaction
4. Wait for confirmation by NN Witness

The key string can be added to existing field on the
boinc account. No modification to boinc server necessary.
Fields that can contain the key are:

 * User name
 * website url
 * profile
 * custom field

The association request transaction is sent to
predetermined burn address with appropriate 
burn amount and the following data:

 * Reward public key
 * project name
 * Account ID
 * Cross Project ID

The ARTx should be included in block as any normal
transaction.

NN Witness will load all pending ARTxes and proceed
to verify that the user profile on the selected
project really contains the expected reward key in one
of the allowed fields. If all is in order, it then
includes this information in the stats block
(superblock).

Requests that are already confirmed or are too old
must be ignored. There can be only limited number of
account associations in stats block and for consensus
reason must be ordered by descending burn amount then
ascending account ID. Requests that don't fit should
be dropped.

The Burn amount can be added to reward for producing
or voting for this Stats block.

Once the registration is confirmed, the key string
can be removed from the project page.

This proposal is agnostic to CPIDs or Account IDs.
If CPIDs are still used, this registration can be done
for any one of whitelisted projects with the same CPID.
If account IDs are used, it must be done for each
project separately (key should be the same).

An upside of using UserID over CPID is that user rewards wouldn't be interrupted by a CPID change (either accidental or malicious). A disadvantage of UserID is that we'd need to advertise a beacon for each individual project.

---

# CM's proposal

* Retrieve a private-key signed message from each individual BOINC project containing: "UserID Timestamp UserKey" using public-key cryptography (a simple example would be openssl - open to least verbose alternatives). Would need to introduce this functionality within the profile of a project server.
  * Originally, the proposed message was "UserID Timestamp", however this would enable registering an UserID on any other crypto network which utilized such functionality within the BOINC profile. By including the UserKey, if the key advertising the beacon doesn't match we could invalidate the beacon.
* External system (Gridcoin) broadcasts this signed message to peers within a project-specific beacon burn address. Import the burn address as a watch-only address to prevent looking back blocks, eliminating the 6 month limit.
* Peers attempt to decrypt message with project's public key (which would be downloadable from the project server)
  * If successful: 
     * If past beacon (network registration transaction) exists, check timestamp & reject if identical - preventing replay attacks. If the legit user, they would need to generate a newly signed message.
     * If timestamp new or the past beacon doesn't exist: Ownership of UserID for a specific project verified.
  * If unsuccessful: Reject ownership of UserID.

It's more difficult for an attacker to claim external system rewards if they aren't able to just include an address in their profile & they need to run a wallet per UserID they claim. Offsets the risk of account compromise on a large scale for the purpose of claiming rewards (concern raised within the workshop).

If a project wishes to cut off external systems from rewarding their users, they can simply change or remove the public key.

An upside of using UserID over CPID is that user rewards wouldn't be interrupted by a CPID change (either accidental or malicious). A disadvantage of UserID is that we'd need to advertise a beacon for each individual project.

Another disadvantage is that the user would need to manually go to the project profile, generate the message, paste in the conf (or within the client) then broadcast the beacons. We could investigate implementation of OAuth2 within BOINC to enable approving the Gridcoin access to an user's profile (for generating & extracting this message) to reduce the manual steps required by users.

If a beacon is ever stolen, or a hacker breaks into their account and registers a new beacon using their private message, the user just needs to log back in (change the password obviously), generate a new message and advertise a new beacon. No more need for a centralized entity responsible for maintaining the list of beacons (no Rob master key for beacon deletion).



