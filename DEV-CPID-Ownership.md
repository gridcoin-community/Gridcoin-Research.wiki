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

~Secure~ Gridcoin Account Association proposal (TomasBrod)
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
Fields that can contain the key are (any of them):

 * User name
 * website url
 * profile
 * custom field

The association request transaction is sent to
predetermined burn address with appropriate 
burn amount and the following data:

 * Reward public key (required)
 * project name or ID (required)
 * Account ID (required)
 * Cross Project ID (optional)
 * account name (optional)

The ARTx should be included in block as any normal
transaction.

NN Witness will load all pending ARTxes and proceed
to verify that the user profile on the selected
project really contains the expected reward key in one
of the allowed fields. If all is in order, it then
includes this information in the stats block
(superblock) as an AA record.

The AA record needs to contain at least Account ID
and Reward Public Key. If the idea of project-separate
superblocks is not adopted, then project id or name
is necessary. If it is desired to stay with CPIDs,
a CPID should be included. For TCD proposal, current
credits of the user should be included. And last,
optionally, a user name can be included.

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

With TheCharlatean's help, some more complicated
transaction scripts can be used for the AR transactions
instead of the ad-hoc boincHash format, but I will
leave it unspecified.

This proposal is agnostic to CPIDs or Account IDs.
If CPIDs are still used, this registration can be done
for any one of whitelisted projects with the same CPID.
If account IDs are used, it must be done for each
project separately (key should be the same).

An upside of using UserID over CPID is that user rewards wouldn't be interrupted by a CPID change (either accidental or malicious). A disadvantage of UserID is that we'd need to advertise a beacon for each individual project.
Additionally this system can be easily extended to
support projects on platforms other than boinc.

Added: the keypair will be stored inside wallet, so it
won't be lost if config file gets corrupt. In the event
that user looses his wallet and somehow manages to
recover his coins, but not the account keypair, he can
perform another registration of the same accounts. There
is nothing preventing re-registration (maybe a minimum
time requirement should be added). Of course user would
still need to paste the verification string to profile
to prove he still owns the account.

---

## CM's proposal

### Transparency/Background

* [Original 'project-rain' cryptocurrency field issue](https://github.com/BOINC/boinc/issues/1998): The PR was rejected in accordance with the PMC's policies against the explicit inclusion of (and reference to) virtual currency related code within the core BOINC repo (still possible on an individual project basis).
* [Single user-data field](https://github.com/BOINC/boinc/issues/2087): A scaled back version of 'project-rain' with no explicit reference to virtualcurrencies (implied use, not explicit intended use). Several legitimate risks to BOINC projects were identified during the 2017 workshop, such as painting a massive target on BOINC projects (externally/internally) to hackers monetarily motivated (since projects would have been storing the data being scraped by 3rd party systems).

### Purpose

To prove within any external system that you are the owner of an UserID for an individual BOINC project, without storing external system data within the BOINC project's servers.

### Github links

* [Pull request #2134](https://github.com/BOINC/boinc/pull/2134/)
* [BOINC Issue "Proof of UserID ownership using public key cryptography #2118"](https://github.com/BOINC/boinc/issues/2118)

### Proposed steps within BOINC

* Introduce an additional openssl public/private key pair for this feature, keeping the existing keys separate and safe. Storing the public key in a scrape-able location (perhaps alongside the stats dumps).
* Introduce a link to the user's profile, taking them to a separate php page for generating the signed message.
* Within the new page there would be:
  * Some explanation text.
  * An input textbox (external system data for full handshake).
  * A button for executing the message signing function.
  * An output textbox where the output data will temporarily be displayed.
* The message signing function will:
  * Require:
    * A minimum RAC before enabling the function - reducing the ease of claiming idle account ownership.
    * A verified email account (unless the project doesn't use email verification).
  * Use:
    * [openssl_sign](https://secure.php.net/manual/en/function.openssl-sign.php) to sign the message "$UserID $External_System_Key"
    * External_system_key to provide full handshake, preventing extraction of master UserID from one network for replay on another.
  * Limit the length and accepted characters for $External_System_Key.
  * Potentially be limited to once an hour, if computationally expensive.
     * Downside being the requirement for an additional SQL table.
  * Output the signature and original message to the in-page output textbox. It will not store this data on the BOINC server (message is temporary).

### Proposed use within external system

Pre-req: External system downloads the public-keys (used solely for this function, not the existing keys) from each of the involved projects.

* User manually inputs their UserID signatures generated within each individual BOINC project.
  * If OAuth2 is implemented, streamline this process to improve user experience.
* Broadcast registration transactions for for each project, including the generated encrypted messages. 
* Peers upon receiving the registration transaction:
  * Attempt to verify the signed message (contained within broadcast registration transaction) with the appropriate project public key.
    * If successful:
       * Attempt to verify that the contained $External_System_Key matches the user's beacon key (perform same check for UserID).
         * If keys & Ids match: Approve ownership of UserID.
         * Else: Reject ownership of UserID.
    * If unsuccessful:
       * Reject ownership of UserID.

### Advantages over a [single user-data field](https://github.com/BOINC/boinc/issues/2087)

It's more difficult for an attacker to claim external system rewards if a MinRAC and Email Verification is required. Offsets the risk of account compromise on a large scale for the purpose of claiming rewards (concern raised within the workshop).

If a project wishes to cut off external systems from rewarding new users they can remove the public key from the scrape-able location, however an external system may cache the keys which would enable all currently registered users to continue earning rewards. If at any point a project administrator/owner doesn't want their volunteer userbase rewarded they should contact representatives of the external systems for streamlined removal (not a problem on the GRC network).

An upside of using UserID over CPID is that external system functionality wouldn't be interrupted by a CPID change (either accidental or malicious). A disadvantage of UserID is that each user will need to advertise a registration operation for each individual project (an external system's burden, not boinc's problem).

If an UserID registration is ever stolen on an external system, or if a hacker breaks into their account and issues a new registration transaction, the user just needs to log back in (change their password), generate a new message and advertise a new beacon. No more need for a centralized entity responsible for maintaining the registered userbase (improved decentralization).

### Affected code

* Profile: Link to new PHP page. Alternatively: propose a better link location?
* 2 new PHP files:
  * html/user/openssl_sign_action.php
  * html/user/openssl_sign_form.php
* Additional openssl public/private key pair.

### Issue changelog

* Changed the openssl function section - It was identified that I used incorrect terminology (sign/verify private key signed message, not decryption of private key encrypted data).
* Changed advantages to be more accurate.
* Changed the 'affected code' to reflect the changes to the pull request. It's now just 2 new files, an optional hyperlink and a newly generated openssl key pair.


### Thoughts?

Any suggestions/constructive-criticism would be greatly appreciated, thus far I have not begun to implement this however I don't believe it will be that difficult.

Suggestions for alternatives to openssl? ([Related article](https://paragonie.com/blog/2015/11/choosing-right-cryptography-library-for-your-php-project-guide))

[Relevant Steemit Post](https://steemit.com/boinc/@cm-steem/proof-of-boinc-userid-ownership-using-public-key-cryptography)
