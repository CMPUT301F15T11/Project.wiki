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
1. Owner clicks on "Friend" from the main menu
2. System returns the interface of the friend  
3. Owner Click on one DVD  
4. System returns the options  
5. Owner clicks "CHECK INVENTORY"  
6. System returns the list of friend's inventories  
7. Owner clicks on the top right corner  
8. System returns list options  
9. Owner clicks on "Search"  
10. System returns the input interface  
11. Owner inputs the name and clicks "SEARCH!"  
12. System returns the details of searched DVD  
**Exception**:	  
12 There is no matching inventory name  
12.1 System displays nothing    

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
1. Owner clicks on "Friend" from the main menu
2. System returns the interface of the friend  
3. Owner Click on one DVD  
4. System returns the options  
5. Owner clicks "CHECK INVENTORY"  
6. System returns the list of friend's inventories  
7. Owner clicks on the top right corner  
8. System returns list options  
9. Owner clicks on "Browse"  
10. System returns all categories  
11. Owner clicks one category  
12. System returns the details of DVD belongs to clicked category  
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
	