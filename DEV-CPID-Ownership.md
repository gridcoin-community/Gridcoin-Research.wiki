See also [Erkan's task #101](https://github.com/Erkan-Yilmaz/Gridcoin-tasks/issues/101).

I have an idea for secure cpid ownership. Force the user to change cpid :)

## Current situation and problems

todo

Beacon "contract" is created ass follows:
```
cross_project_id is (boinc internal cross project id, not a CPID);
boinc_user_email is (boinc email);
hashRand is (random data);
sOutPubKey is (beacon public key);

AddContract(
  "beacon",
  MD5( hex( cross_project_id ) + boinc_user_email ),
  EncodeBase64(
    MagicFunction_probably_MD5(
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

## Ownership Proof

External _cpid_ is The CPID we all know and is formed by server according to formula below. Internal _cross_project_id_ is randomly assigned by server, but can be changed by client as part of standard boinc cpid merging procedure.

```
external_cpid := MD5( hex( cross_project_id ) + email_address )
```

So Gridcoin can **replace** _cross_project_id_ with hash of user public key and send it to Boinc client. On next project update, servers use this _cross_project_id_ to generate _external_cpid_. Gridcoin network can verify _external_cpid_ using the formula below.
To prevent this process from repeating every 6 months, beacon keys should be generated only once. And stored in the wallet as other secret keys and not in the config.

```
cross_project_id := SHA256/128( beacon_pubkey )
external_cpid == MD5( hex( SHA256/128( beacon_pubkey )) + email_address )
```

If user has other hosts attached, they may undo our trick because the oldest _cross_project_id_ has authority. So users must detach all other hosts and re-attach them after the process is done.

## Transition

Changing CPID will naturally break user stats just like a split cpid. On the other hand, staseb.fr allows you to merge cpids and boincstats should show your total credit correctly. User balance wont be affected, only the owed amount. A solution could be to make the change mandatory after majority of owed research reward is paid out. Or we can support cpid merging in gridcoin as described below.

User sends beacon in the **new format** signed by both the old and new beacon keys while the old one is still active. The new beacon includes reference to old cpid and requires cpid to be derived in a way described in my previous message. User then starts mining with the new cpid signed by new beacon keys. The network internally merges RAC, Mag and Owed until the old beacon expires.

As a side effect the network will preserve owed amount when user changes his email or other unfortunate event happens that cause his cpid to be changed.

## Roadmap

Up to the point 8 all changes must be restricted to testnet. Then new blocks will be accepted into the production network, but not yet generated automatically. This gives a window to update. Then a leisure will enable then changes for regular users too.

1. Initiate peer review of the algorithm
2. Manually **test** if cpid can be changed as described
3. Design the new beacon format
4. Integrate new bacon semantics into NN code
   - Wait for [[NN to be ported to C++|DEV-Neural-Network]]?
5. Implement block verify for new beacon and PoR stake blocks
6. Modify the staking code if necessary
7. Implement command to send beacon it the new format
8. Test the above in **testnet** then release mandatory update
9. Implement boinc cpid changing and automatic sending of new beacons
10. Test everything again and release leisure
