When the user encrypts a cell or reveals it, the cell changes its state, along with its display. Here are possible states and format of a cell.

## "init" state
**Protection**: no range protection

**Format**: "init", background is white and the font color is black (it can be customized in settings)

**Detect**: when no protection AND font style is NOT "line-through"

A cell becomes "init" when a cell has never been encrypted, neither revealed. A cell that was in another state may return to "init" state in the following cases: 
- when the program checks for state and format consistancy (CheckStateConsistancy), if a cell that is supposed to be encrypted, is also empty, then it will be automatically set back to "init" state.
- when the program checks for state and format consistancy (CheckStateConsistancy), a cell that is encrypted but it's value cannot be decrypted, will be automatically set to "init" state.


## "encrypted" state
**Protection**: protection with label "encrypted"

**Format**: "encrypted", font style is "line-through", background is light-red and the font color is dark-red (it can be customized in settings)

**Detect**: when protection with label "encrypted" OR font style is "line-through"

A cell becomes "encrypted" when it has been once encrypted using keystore interface (button or menu). It's value is then changed to the encrypted data, until is revealed, later on by the user. If the encrypted cell is then emptied, it will return to "init" state. If the encrypted data is replaced by a value that is not encrypted, it will return to "init" state.


***

***

***

***



## "revealed-minute" state
**Protection**: protection with label "revealed-minute"

**Format**: "revealed-minute", background is light-red and the font color is dark-red (it can be customized in settings)

**Detect**: when protection with label "revealed-minute"

A cell becomes "revealed-minute" when it was once encrypted and then revealed, later on by the user using the option "just for few seconds". If the revealed cell is then emptied, it will return to "init" state. 


## "revealed-lock" state
**Protection**: protection with label "revealed-lock"

**Format**: "revealed-lock", background is light-red and the font color is dark-red (it can be customized in settings)

**Detect**: when protection with label "revealed-lock"

A cell becomes "revealed-lock" when it was once encrypted and then revealed, later on by the user using the option "until next lock". If the revealed cell is then emptied, it will return to "init" state. 


## "revealed-permanent" state
**Protection**: protection with label "revealed-permanent"

**Format**: "revealed-permanent", background is light-red and the font color is dark-red (it can be customized in settings)

**Detect**: when protection with label "revealed-permanent"

A cell becomes "revealed-permanent" when it was once encrypted and then revealed, later on by the user using the option "permanently". If the revealed cell is then emptied, it will return to "init" state. 


