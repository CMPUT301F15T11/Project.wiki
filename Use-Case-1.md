  
##UC01.01.01
**Use case Name**: AddDVD  
**Use case label**: UC01.01.01  
**Use Story**: US01.01.01  
**Test case**: testAdd() in testInventory.java  
**Participating actor**: owner  
**Goal**: Owner be able to add DVD  
**Trigger**: Owner has one DVD adding to the inventory  
**Precondition**: Owner needs to know the name of the DVD  
**Postcondition**: DVD added to the DVD list  
**Basic Flow**:  
1. Owner clicks on "Inventory" from the main menu  
2. System returns the interface of the inventory  
3. Owner clicks on the top right corner and choose "Add"  
4. System returns the list view  
5. Owner clicks on "Add New!"  
6. System returns the interface of adding DVD  
7. Owner enters information and click "save"  
8. System saves information  
**Exception**:  
5 If owner enters an empty name  
5.1 system displays in the screen--"Please enter your name".  
5 If the name owner entered is same as any others  
5.2 System displays in the screen--"Someone else has used this name, please change another one".  

##UC01.02.01
**Use case Name**: SeeDVDDetails  
**Use case label**: UC01.02.01.  
**Use Story**: US01.02.01  
**Test case**: testSeeDetails() in testInventory.java  
**Participating actor**: owner  
**Goal**: Owner be able to view each DVD's details  
**Trigger**: Owner can see the details of each DVD  
**Precondition**: There is at least one DVD  
**Postcondition**: Owner can see all details of one DVD which clicked  
**Basic Flow**:    
1. Owner clicks on "Inventory" from the main menu  
2. System returns the interface of the inventory  
3. Owner clicks on one DVD name  
4. System returns the options  
5. Owner choose "CHECK THIS DVD"  
6. System returns the details of the DVD  
**Exception**:  
3 There is no DVD  
3.1 system displays in screen--"Oops, no DVD's in your inventory".  

##UC01.03.01
**Use case Name**: AuthorityDVD  
**Use case label**: UC01.03.01  
**Use Story**: US01.03.01  
**Test case**: testAuthority() in testInventory.java  
**Participating actor**: owner  
**Goal**: Owner be able to decide the item is public or private  
**Trigger**: Owner wants others see the DVD or not  
**Precondition**: There is at least one DVD and have authority to change  
**Postcondition**: Changes to the item to be private or public  
**Basic Flow**:  
1. Owner clicks on "Inventory" from the main menu  
2. System returns the interface of the inventory  
3. Owner clicks on one DVD  
4. System returns the options  
5. Owner clicks on the "EDIT THIS DVD"  
6. System returns the interface let owner to edit  
7. Owner check or not check the checkbox beside the "Shareable"  
**Exception**:  
7 Owner did not check checkbox  
7.1 System sets to not shareable default  

##UC01.04.01
**Use case Name**: EditDVD  
**Use case label**: UC01.04.01  
**Use Story**: US01.04.01  
**Test case**: testEditModify() in testInventory.java  
**Participating actor**: owner  
**Goal**: Owner be able to edit and mofify DVD  
**Trigger**: Owner wants to make some changes to the DVD   
**Precondition**: There is at least one DVD  
**Postcondition**: Changes to the DVD information and save locally  
**Basic Flow**:  
1. Owner clicks on "Inventory" from the main menu  
2. System returns the interface of the inventory    
3. Owner clicks on one DVD  
4. System returns the options  
5. Owner clicks on the "EDIT THIS DVD"  
6. System returns the interface let owner to edit  
7. Owner clicks "save" after changing the information  
8. System saves the information  
**Exception**:  
no exception  

##UC01.05.01 
**Use case Name**: DeleteDVD  
**Use case label**: UC01.05.01  
**Use Story**: US01.05.01  
**Test case**: testDelete() in testInventory.java  
**Participating actor**: owner  
**Goal**: Owner be able to delete the item  
**Trigger**: Owner can remove the DVD do not want  
**Precondition**: There is at least one DVD  
**Postcondition**: The save file should be removed from the system  
**Basic Flow**:  
1. Owner clicks on "Inventory" from the main menu  
2. System returns the interface of the inventory  
3. Owner clicks on one DVD  
4. System returns the options  
5. Owner clicks on the "REMOVE THIS DVD"  
6. System removes the DVD  
**Exception**:  
no exception  

##UC01.06.01  
**Use case Name**: CategoryDVD  
**Use case label**: UC01.06.01  
**Use Story**: US01.06.01  
**Test case**: testCategory() in testInventory.java  
**Participating actor**: owner  
**Goal**: DVD is in one of 10 categories  
**Trigger**: Easy for owner to allocate category  
**Precondition**: There is at least one DVD  
**Postcondition**: Save the category in the details  
**Basic Flow**:    
1. Owner clicks on "Inventory" from the main menu  
2. System returns the interface of the inventory  
3. Owner clicks on one DVD  
4. System returns the options  
5. Owner clicks on the "EDIT THIS DVD"  
6. System returns the interface let owner to edit  
7. Owner chooses the category from the list and clicks on "save"  
8. System saves the information  
**Exception**:  
7 Owner didn't choose the category  
7.1 System chooses the default category -- "Games"  