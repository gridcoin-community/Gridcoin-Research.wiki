Currently the block validation is split among functions:
`ProcessBlock`, `CheckBlock`, `AcceptBlock` and `ConnectBlock`.

Block validation can be further split
based on when they are performed and what data they require.
Some can be done as soon as receiving a block, like format and
version validation.
Some checks can be done in-between.
The most complex checks, like transaction, stake and reward validation,
are done when attaching a block to the current best chain.

todo