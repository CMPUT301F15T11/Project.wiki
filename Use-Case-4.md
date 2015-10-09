##UC04.01.01 
**Use case name**: OfferTrade  
**Use case label**: UC04.01.01  
**Use Story**: US04.01.01  
**Test case**: offerTrade() in testTrade.java  
**Participating actor**: borrower, friend  
**Goal **: borrower is able to offer a trade with a friend  
**Tigger** : borrower wants to offer a trade with a friend  
**Precondition**: borrower knows which DVD he/she wants  
**Postcondition**: The offer sended to owner  
**Basic Flow**:	  
1. Borrower selects a DVD in friend's inventory, and offers a trade	  	
2. System presents the borrower's inventory, and ask for DVDs to be trades  
3. Borrower selects 0 or more DVDs in the inventory, and comfirm  
4. System sends the offer  
**Exception**:	  
None  

##UC04.02.01
**Use case name**: NotifyTrade  
**Use case label**: UC04.02.01  
**Use Story**: US04.02.01  
**Test case**: notifyTrade() in testTrade.java  
**Participating actor**: owner, borrower  
**Goal **: owner is able to be notified of the trade  
**Tigger** : borrower offers a trade  
**Precondition**: owner has received the offer from borrower  
**Postcondition**: None  
**Basic Flow**:	  
1. System notify owner there is a offer of trade  
**Exception**:	  
None  

##UC04.03.01 
**Use case name**: DecideTrade  
**Use case label**: UC04.03.01  
**Use Story**: US04.03.01  
**Test case**: testDecideTrade() in testTrade.java  
**Participating actor**: owner, borrower  
**Goal **: Owner be able to accept or decline a trade  
**Tigger **: trade between borrower and owner  
**Precondition**: borrower offers a trade  
**Postcondition**: owner get a trade  
**Basic Flow**:	  
1. Borrower sends a trade  
2. System notify owner there is a offer of trade  
3. Owner decides to accept or decline  
4. System saves trade if owner accepts  
**Exception**:	 
None  

##UC04.04.01 
**Use case name**: CountDeclineTrade  
**Use case label**: UC04.04.01  
**Use Story**: US04.04.01  
**Test case**:  testCountDecline() in testTrade.java  
**Participating actor**: owner   
**Goal **: Owner can offer a counter trade initialized with the items of the declined trade  
**Tigger **: Owner can know how many trades  
**Precondition**: None  
**Postcondition**: Get counter results  
**Basic Flow**:	  
1. User declines a trade  
2. System returns the value record  
**Exception**:	  
None  

##UC04.05.01  
**Use case name**: EditTrade  
**Use case label**: UC04.05.01  
**Use Story**: US04.05.01  
**Test case**:  testEditTrade() in testTrade.java  
**Participating actor**: Borrower or Owner  
**Goal** : Borrower or Owner be able to edit trade  
**Tigger **: Borrower or Owner can edit trade  
**Precondition**: There is at least one trade  
**Postcondition**: Trades be edited  
**Basic Flow**:	  
1. System records the trade  
2. Borrower or owner click "Edit" to edit  
**Exception**:	  
1 No record  


##UC04.06.01
**Use case name**: DeleteTrade  
**Use case label**: UC04.06.01  
**Use Story**: US04.06.01  
**Test case**:  testDeleteTrade() in testTrade.java  
**Participating actor**: borrower  
**Goal **: Borrower be able to delete trade  
**Tigger **: Borrower does not want one trade record  
**Precondition**: There is at least one record  
**Postcondition**: record deleted  
**Basic Flow**:	  
1. System records the trade  
2. Borrower or owner click "Delete" to delete  
3. System delete the trade record  
**Exception**:	  
None  

##UC04.07.01 
**Use case name**: EmailTrade  
**Use case label**: UC04.07.01  
**Use Story**: US04.07.01  
**Test case**:  testEmailTrade() in testTrade.java  
**Participating actor**: Owner, borrower  
**Goal **: Both parties can get email of trade records   
**Tigger **: Easy for both parties to manage trade  
**Precondition**: There is a trade  
**Postcondition**: Get email of this trade  
**Basic Flow**:  
1. System records the trade   
2. Owner and borrower provide email address  
3. System sends emails to both  
4. Both get email  
**Exception**:	  
2 Invalid email address format  

##UC04.08.01
**Use case name**: BrowseOneWayTrade  
**Use case label**: UC04.08.01  
**Use Story**: US04.08.01  
**Test case**: testBrowseOneWayTrade() in testTrade.java  
**Participating actor**: Owner or borrower  
**Goal** : Owner or borrower be able to browse all past and current trades include themself  
**Tigger** : Easy for owner or borrower to see record  
**Precondition**: There is a trade  
**Postcondition**: Browse all trades  
**Basic Flow**:	  
1. System records the trade  
2. Owner or borrower click "Browse"  
3. System lets owner or borrower choose "As owner" or "As borrower" or "All"  
4. Owner or borrower chooses "As owner" or "As borrower"  
5. System returns a list of records  
**Exception**:	  
None  

##UC04.09.01
**Use case name**: BrowseAllTrade  
**Use case label**: UC04.09.01  
**Use Story**: US04.09.01  
**Test case**: testBrowseAllTrade() in testTrade.java  
**Participating actor**: Owner or borrower  
**Goal** : Owner or borrower can browse all past and current trades as either borrower or owner  
**Tigger **: Easy to organize trade records  
**Precondition**: There is at least one record  
**Postcondition**: All records are displayed  
**Basic Flow**:	  
1. System records the trade  
2. Owner or borrower click "Browse"  
3. System lets owner or borrower choose "As owner" or "As borrower" or "All"  
4. Owner or borrower chooses "All"  
5. System returns a list of records  
**Exception**:	  
None  