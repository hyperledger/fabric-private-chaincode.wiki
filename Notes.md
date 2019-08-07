* where should the TLCC MRENCLAVE be stored?
  * on the ledger through a normal chaincode?
  * in a config transaction (e.g., the genesis block)

  **MST**: i'd argue that it must be in the channel configuration definition in the genesis block (or any later update): This is the only place "humans" approve it (when joining a channel and/or signing a config upgrade).  Certainly it must be there for clients which are part of an org and rely on their orgs peer/admin to ensure their security. A normal chaincode as ercc cannot really give you the necessary assurance as the peer endorsement is mechanical and i don't see how you can code realistically any security check on MRENCLAVE inside a chaincode (at least baring major breakthrouhs in property based attestation). Iff the client enforces everything, then maybe you could encode it just inside ecc with the client verifying the appropriateness before engaging the first time.

  PS: i was originally thinking you could also make it explicit

  **BUR**: yes, I agree with MST. TLCC MRENCLAVE should be written to the ledger with the genesis block or some other special FPC configuration transaction. I suggest that we create a task to identify how to write FPC configurations tx to the ledger and how this information can be accessed and processed.

* similarly for the IAS certificates, where should those be stored?
  **MST**: seems to me to be the identical situation as for TLCC MRENCLAVE

* what happens in the case of risk management?

  **MST**: not sure what risk you are referring? If we talk hardware attack i think provenance is the best you can get and that you should have through ecc, you don't need anything additional for tlcc?  For software attacks/bug leading to confidentialy leakage, fixes it seems difficult to do for existing chaincodes, probably only something you can do for new ones.  If the failure/attack is leading only to integrity (not exploitable for confidentiality) then probably you can have some upgrade procedure but you probably would have to add explicitly used TLCC code identity in each transaction. Also given that we have to imprint the ecc enclave with the TLCC code identity, e.g., in their sealed storage, updating this will be non-trivial. 


