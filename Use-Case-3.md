##UC03.01.01  
**Use case name**: SearchInventory  
**Use case label**: UC03.01.01  
**Use Story**: US01.01.01  
**Test case**:  testSearchInventory() in testSearch.java  
**Participating actor**: borrower  
**Goal** : Borrower be able to search the inventories of friends  
**Trigger** : Borrower can see friends' DVD  
**Precondition**: At least one friend in friend list  
**Postcondition**: View friend's DVD  
**Basic Flow**:	  
1. Borrower enters the inventory name  
2. System return the results  
3. Borrower clicks into one friend's inventory  
4. System returns the interface of friend's DVD list  
**Exception**:	  
1 There is no matching inventory name  
1.1 System displays nothing  
1 Empty string  
1.2 System displays an error -- "You entered nothing"  

##UC03.01.02
**Use case name**: SearchByCategory  
**Use case label**: UC03.01.02  
**Use Story**: US03.01.02  
**Test case**:  testSearchByCategory() in testSearch.java  
**Participating actor**: Borrower  
**Goal**: Borrower be able to search category of friends  
**Trigger** : Borrower can see friends' inventory  
**Precondition**: Has at least one friend  
**Postcondition**: View friend's DVD  
**Basic Flow**:	  
1. Borrower enters the friend's category  
2. System return the results  
3. Borrower clicks into one firend's inventory  
4. System returns the interface of friend's DVD list  
**Exception**:	  
1 Empty String  
1.1 System displays an error -- "You entered nothing"  

##UC03.01.03  
**Use case name**: SearchByTextQuery   
**Use case label**: UC03.01.03  
**Use Story**: US03.01.03  
**Test case**:  testSearchByText in testSearch.java  
**Participating actor**: borrower  
**Goal**: Borrower be able to search by given the textual query  
**Trigger**: View friend's DVD  
**Precondition**: At least one friend in friend list  
**Postcondition**: View friend's DVD  
**Basic Flow**:	   
1. Borrower enters the text query  
2. System return the results  
3. Borrower clicks into one firend's inventory  
4. System returns the interface of friend's DVD list  
**Exception**:	  
1 There is no matching text  
1.1 System returns nothing  
1 Empty string  
1.2 System displays an error -- "You entered nothing"  

##UC03.02.01
**Use case name**: SearchShared  
**Use case label**: UC03.02.01  
**Use Story**: US03.02.01    
**Test case**:  testSearchShared in testSearch.java  
**Participating actor**: owner, borrower  
**Goal**: Borrower be able to search publicly shared DVD from owner  
**Trigger**: Borrower can see owner's inventory  
**Precondition**: Owner has at least one public DVD  
**Postcondition**: View owner's DVD  
**Basic Flow**:  
1. Borrower enters anything   
2. System return the results of owner's public shared   
3. Borrower clicks into one firend's inventory  
4. System returns the interface of friend's DVD list  
**Exception**:	  
1 Empty String  
1.1 System displays an error -- "You entered nothing"  
	