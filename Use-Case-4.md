##UC04.01.01  
**Use case name**: OfferTrade  
**Use case label**: UC04.01.01  
**Use Story**: US04.01.01  
**Test case**: testOfferTrade() in testTrade.java  
**Participating actor**: borrower, friend  
**Goal**: borrower is able to offer a trade with a friend  
**Trigger** : borrower wants to offer a trade with a friend  
**Precondition**: borrower knows which DVD he/she wants  
**Postcondition**: The offer sended to owner  
**Basic Flow**:  
1. Borrower selects a DVD in friend's inventory, and offers a trade  
2. System presents the borrower's inventory, and ask for DVDs to be trades  
3. Borrower selects 0 or more DVDs in the inventory, and comfirm  
4. System sends the offer  
**Exception**：  
1 There is no DVD in friend's inventory  
1.1 system returns an empty list  
2 There is no borrower  
2.1 system returns "No borrower"  

##UC04.02.01  
**Use case name**: NotifyTrade  
**Use case label**: UC04.02.01  
**Use Story**: US04.02.01  
**Test case**: testNotifyTrade() in testTrade.java  
**Participating actor**: owner, borrower  
**Goal**: owner is able to be notified of the trade  
**Trigger** : borrower offers a trade  
**Precondition**: owner has received the offer from borrower  
**Postcondition**: None  
**Basic Flow**:  
1. System notify owner there is a offer of trade  
**Exception**:  
1.Something goes wrong with the notify system  
1.1 System displays "System Error -- Notification"   

##UC04.03.01  
**Use case name**: DecideTrade  
**Use case label**: UC04.03.01  
**Use Story**: US04.03.01  
**Test case**: testDecideTrade() in testTrade.java  
**Participating actor**: owner, borrower  
**Goal**: Owner be able to accept or decline a trade  
**Trigger**: trade between borrower and owner  
**Precondition**: borrower offers a trade  
**Postcondition**: owner get a trade  
**Basic Flow**:  
1. Borrower sends a trade  
2. System notify owner there is a offer of trade  
3. Owner decides to accept or decline  
4. System saves trade if owner accepts  
**Exception**:  
2 Something goes wrong with the notify system  
2.1 "System error"  
3 Owner does not accept  
3.1 system returns "Trade unsuccessfully"  

##UC04.04.01 
**Use case name**: CounterTrade  
**Use case label**: UC04.04.01  
**Use Story**: US04.04.01  
**Test case**:  testCounterTrade() in testTrade.java  
**Participating actor**: owner, borrower  
**Goal**: Owner can offer a counter trade initialized with the items of the declined trade  
**Trigger**: Owner declines original trade and wants to offer a counter trade to borrower  
**Precondition**: owner declines a trade  
**Postcondition**: borrower receives a counter trade  
**Basic Flow**:  
1. Owner declines a trade and offers a counter trade  
2. System presents the borrower's inventory, and ask for DVDs Owner wants  
3. Owner selects 0 or more DVDs in the inventory, and confirm  
4. System sends the offer to borrower  
**Exception**:  
2 No DVD in borrower's inventory  
2.1 system returns an empty list  

##UC04.05.01  
**Use case name**: EditTrade  
**Use case label**: UC04.05.01  
**Use Story**: US04.05.01  
**Test case**:  testEditTrade() in testTrade.java  
**Participating actor**: Borrower or Owner  
**Goal** : Borrower or Owner be able to edit trade  
**Trigger**: Borrower or Owner can edit trade  
**Precondition**: There is at least one trade  
**Postcondition**: Trades be edited  
**Basic Flow**:	  
1. System records the trade  
2. Borrower or owner click "Edit" to edit  
**Exception**:  
1 No record  
1.1 system returns an empty record list  


##UC04.06.01  
**Use case name**: DeleteTrade  
**Use case label**: UC04.06.01  
**Use Story**: US04.06.01  
**Test case**:  testDeleteTrade() in testTrade.java  
**Participating actor**: borrower  
**Goal**: Borrower be able to delete trade  
**Trigger**: Borrower does not want one trade record  
**Precondition**: There is at least one record  
**Postcondition**: record deleted  
**Basic Flow**:  
1. System records the trade  
2. Borrower or owner click "Delete" to delete  
3. System delete the trade record  
**Exception**:  
2 User has no trade record  
2.1 system returns an empty record list  

##UC04.07.01  
**Use case name**: EmailTrade  
**Use case label**: UC04.07.01  
**Use Story**: US04.07.01  
**Test case**:  testEmailTrade() in testTrade.java  
**Participating actor**: Owner, borrower  
**Goal**: Both parties can get email of trade records   
**Trigger**: Easy for both parties to manage trade  
**Precondition**: There is a trade  
**Postcondition**: Get email of this trade  
**Basic Flow**:  
1. System records the trade  
2. Owner and borrower provide email address  
3. System sends emails to both  
4. Both get email  
**Exception**:  
2 Invalid email address format  
2.1 system returns "Invalid email"  

##UC04.08.01  
**Use case name**: BrowseOneWayTrade  
**Use case label**: UC04.08.01  
**Use Story**: US04.08.01  
**Test case**: testBrowseOneWayTrade() in testTrade.java  
**Participating actor**: Owner or borrower  
**Goal** : Owner or borrower be able to browse all past and current trades include themself  
**Trigger** : Easy for owner or borrower to see record  
**Precondition**: There is a trade  
**Postcondition**: Browse all trades  
**Basic Flow**:	  
1. System records the trade  
2. Owner or borrower click "Browse"  
3. System lets owner or borrower choose "As owner" or "As borrower" or "All"  
4. Owner or borrower chooses "As owner" or "As borrower"  
5. System returns a list of records  
**Exception**:  
4 Owner or borrower chooses nothing  
4.1 system returns "Select one"  
5 No records record before  
5.1 system returns an empty record list  


##UC04.09.01  
**Use case name**: BrowseAllTrade  
**Use case label**: UC04.09.01  
**Use Story**: US04.09.01  
**Test case**: testBrowseAllTrade() in testTrade.java  
**Participating actor**: Owner or borrower  
**Goal** : Owner or borrower can browse all past and current trades as either borrower or owner  
**Trigger**: Easy to organize trade records  
**Precondition**: There is at least one record  
**Postcondition**: All records are displayed  
**Basic Flow**:	  
1. System records the trade  
2. Owner or borrower click "Browse"  
3. System lets owner or borrower choose "As owner" or "As borrower" or "All"  
4. Owner or borrower chooses "All"  
5. System returns a list of records  
**Exception**:  
4 Owner or borrower chooses nothing  
4.1 system returns "Select one"  
5 No records record before  
5.1 system returns an empty record list  

##UC04.10.01  
**Use Case Name**: SetTradeToComplete  
**Use Case Label**: UC04.10.01  
**Use Story**: US04.10.01  
**Participating actor**: Owner  
**Goal**:Owner can set a trade to complete when the borrower returns the DVD and the DVD is then available to trade again.  
**Trigger**: better to track status of DVDs.  
**Precondition**: Borrower returns DVD  
**Postcondition**:DVD is available again to trade  
**Basic Flow**:  
1.System records the trade  
2.Owner clicks any "Trade logs"  
3.Owner clicks any "Current incoming" trade  
4.Owner clicks "Set to complete" button  
5.Trade is set to complete status  
**Exception**:  
2 No records record before  
2.1 System returns an empty record list  
3 No records record before  
3.1 System returns an empty record list  
  
##UC04.11.01
**Use Case Name**: ChangeTradeStatus  
**Use Case Label**: UC04.11.01  
**Use Story**: US04.11.01  
**Participating actor**: Owner or borrower  
**Goal**: Trade of owners or borrowers is assigned to be either in-progress or complete  
**Trigger**: Easy to organize trade records  
**Precondition**: Owner accept trade request  
**Postcondition**:Set trade to in-progress or current status  
**Basic Flow**:  
1.Owner accept the trade request  
2.System assign trade to in-progress  
2.Owner or borrower click "set to complete"  
3.System assign trade to complete  
**Exception**:  
2 No records record before  
2.1 system returns an empty record list  
  
##UC04.12.01  
**Use Case Name**: BrowseInprogress/CompleteTrade  
**Use Case Label**: UC04.12.01  
**Use Story**: US04.12.01  
**Participating actor**: Owner or borrower  
**Goal**: Owner or borrower can browse all in progess and complete trades as either borrower or owner  
**Trigger**: Easy to organize trade records  
**Precondition**: There is at least one record in in-progress or complete status  
**Postcondition**:All trade records are displayed  
**Basic Flow**:  
1.Owner or borrower clicks "In progress"  
2.System returns all current incoming trade and current outgoing trade  
3.Owner or borrower clicks "Complete"  
4.System returns all completed trade  
**Exception**:  
2 No records record before  
2.1 system returns an empty record list  
4 No records record before  
4.1 System returns an empty record list  