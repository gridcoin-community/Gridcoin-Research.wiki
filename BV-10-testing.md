~try to send the 'protocol;test' contract signed by project master key~

~Wait for changes to be merged and stuff.~

~can stake (and the staked block does not disappear)~

~is possible to sync from snapshot~

~verify there are no big forks~

(skip this) initiate CBR while the network is still not updated

~wait for network to update (min 80%)~

Note  that 3.7.15.1 is incomplete. It has bv10, but does not have some new
protocol rules (mintLimiter, iVerificationPhase). These are not under the
protection of blockversion so attempt to execute previous point will cause
issues.

do NOT send 'protocol;blockreward1' contract yet
(try how it behaves when such contract would expire)

~Set '-startv10=1' on select high balance wallets and try to stake with them.~

~should start the bv10 fork~

~wait for at least 30 version 10 blocks to be staked~

~check hashes in testnet channel~

~examine getblockstats / exportstats~

~send the 'protocol;blockreward1' contract signed by project master key~

wait some blocks and observe whether the stake interest is correct

check hashes
see how difficulty evolved

hard to test the mint limiter, because cbr is alredy over what would be
the mint limiter

check that getpeerinfo works

try sendmany with account(?)

try sendmany without account specified
