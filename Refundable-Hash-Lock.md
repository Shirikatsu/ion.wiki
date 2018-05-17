This design allows cross-chain atomic value transfers between two turing-complete blockchains. It requires that both participants are also active on both chains and can readily monitor them. This mechanism relies on each user having visibility of the other blockchain as hash pre-images used for verifying the withdrawals/refunds will be made visible via this method.

[[images/bidirectional-atomic-swap.png]]

1) Bob selects _RefundRef_
2) Alice select _WithdrawRef_
3) Alice and Bob agree on a trade agreement and exchange _H(RefundRef)_ and _H(WithdrawRef)_
4) Bob deposits his funds with the trade agreement on chain B
5) Alice deposits her funds with the trade agreement on chain A
6) Alice withdraws from chain B with _WithdrawRef_
7) Bob witnesses _WithdrawRef_ and withdraws from chain A with it

If Bob does not deposit his funds under the same trade agreement i.e. the wrong hashes were supplied, Alice simply does not deposit.

If Alice deposits and Bob then attempts to refund, he supplies the _RefundRef_ in his refund which Alice witnesses and uses it to refund her own funds. Note that Bob cannot simultaneously attempt to refund because Alice holds the knowledge of the _WithdrawRef_ required.

If Alice attempts to withdraw by supplying _WithdrawRef_ required, she cannot simultaneously attempt to refund because Bob holds the knowledge of the _RefundRef_ required.

This set up means that neither party can exploit the other in the traditional manner. However a transaction withholding attack by either party compromises the otherwise secret information:
* If both parties deposit and Alice attempts a withdrawal with _WithdrawRef_, this transaction is included in the TxPool. Bob can then scour the transaction pool, extract _WithdrawRef_, issue a withdrawal from chain A and a refund from chain B by attempting to hold back Alice's withdrawal. He can do this if he happens to be the miner of the next block and choose which transactions to include or if he floods the network with higher gas-paid transactions to attempt to encourage other miners to exclude Alice's transaction.
* If both parties deposit and Bob attempts a refund with _RefundRef_, this transaction is included in the TxPool and a similar attack as above is carried out.

This proves that finality must be somehow governed by an external third-party source as any on-chain mechanism to exchange proofs ultimately results in the vulnerability described above.