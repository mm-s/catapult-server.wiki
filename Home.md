Welcome to the catapult-server wiki!

`state`
Information supporting the tokenomics model

catapult can be doted the following compilation options:
```
   --state-disk  (slower, requires less RAM memory, persistent)
   --state-ram   (faster, required more RAM memory, non-persistent)
```

`non-persistent state` include an eventual <b>perforance</b> penalty, which happens during the process initialization, where the absence of persistent data produces the need for reconstructing the state from the evidence source (blocks).


