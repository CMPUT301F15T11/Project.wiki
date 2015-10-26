##UC09.01.01
**Use case Name**: PushMakeOffline  
**Use case label**: UC09.01.01  
**Use Story**: US09.01.01  
**Test case**: testMakeOffline() in testOffline.java  
**Participating actor**: Owner  
**Goal**: Owner wants to make changes to his inventory items while offline, and when device is connected to Internet, the changes will be automatically updated.  
**Trigger**: Owner's device is not connected to Internet currently, and owner makes some changes(e.g add, remove or edit items) to his own inventory  
**Precondition**: Owner has an inventory and has made some changes to it.  
**Postcondition**: Changes to the inventory are pushed online  
**Basic Flow**:  
1. Owner makes changes to his inventory  
2. System saves the changes locally  
3. Owner's device is connected to Internet  
4. System pushes the changes to the inventory online  
**Exceptions**:  
4. System cannot reach to its database online  
4.1 it displays an "Connection Error" and try later  

##UC09.02.01
**Use case Name**: PushTradeOffline  
**Use case label**: UC09.02.01  
**Use Story**: US09.02.01  
**Test case**: testPushTradeOnline() in testOffline.java  
Participating actor: Borrower  
**Goal** : Borrower wants to make trades while offline, and when his device connect to Internet, the trade will be recieved by the Owner of this trade.  
**Trigger**: Borrower's device is not connected to Internet currently, and he chooses to propose a trade to one of his friends  
**Precondition**: Borrower has at least a DVD and a friend to trade with  
**Postcondition**: Trades are sent to the owner of this trade  
**Basic Flow**:  
1. Borrower proposed a new trade with a selected friend while not connecting to Internet  
2. System saves the trade locally  
3. Borrower's device is connected to Internet  
4. System pushes trade online  
5. Owner of this trade recieves the trade proposal  
**Exception**:  
1. Borrower don't have a friend  
1.1 system displays "You don't have a friend to trade with"  
1. Borrower don't have a DVD  
1.2 system displays "You don't have a DVD to trade with"  
4. System cannot reach to its database online  
4.1 it displays an "Connection Error" and try later  

##UC09.01.03 
**Use case name**: CacheOffline  
**Use case label**: UC09.01.03  
**Use Story**: US09.01.03  
**Test case**: testCacheOffline() in testOffline.java  
**Participating actor**: Borrower  
**Goal** : Borrower wants to check his friend's inventory while offline.  
**Trigger** : Borrower's device is not connected to Internet currently, and he tries to browse in the inventories of his friends which he previous looked at.  
**Precondition**: Borrower clicked into one of his friends' inventory while offline  
**Postcondition**: Inventory is showed to the borrower  
**Basic Flow**:  
1. Borrower is checking an inventory of a selected friend's while connecting to Internet  
2. System saves(cache) the inventory of this friend's locally  
3. Borrower's device is not connected to Internet anymore and he wants to see this inventory again  
4. System displays this inventory from the caching file  
5. Borrower is diaplayed with this inventory  
**Exception**:  
1. Borrower don't have a friend  
1.1 System displays an empty friend list
4. System cannot retrieve this file  
4.1 system displays "cache file not found"   
