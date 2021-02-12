`state`
![state in trajectory](https://lh3.googleusercontent.com/proxy/tsZazqSXOoaarAxeUxVNX3cPkpqLb8uX60IBcmIW0v7Y7v8h_D4O13Nf_gVxEJDNurj5OnuOu6ZO7wqYziO1SBLjIJkEB-NWOtc)
Information supporting the tokenomics model

catapult can be doted the following compilation options:
```
   --state-disk  (slower, requires less RAM memory, persistent)
   --state-ram   (faster, required more RAM memory, non-persistent)
```

`non-persistent state` include an eventual <b>perforance</b> penalty, which happens during the process initialization, where the absence of persistent data produces the need for reconstructing the state from the evidence source (blocks).


There exist two representations of the state vector.
A-blockchain Blockchain encoded. The state vector can be encoded in for of a singly linked list of evidences/transactions or state deltas. 
B-ram In-memory C++ Object.

The class specifying the state of an Account is defined in [[src/catapult/state/AccountState.h]]




