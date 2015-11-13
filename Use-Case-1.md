  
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
1. Owner clicks on "Inventory" from the main manu  
2. System returns the interface of the inventory  
3. Owner clicks on the top right corner and choose "Add"  
4. System returns the list view  
5. Owner clicks on "Add New!"  
6. System returns the interface of adding DVD  
5. Owner enters information and click "save"  
6. System saves information  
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
1. Owner clicks on "Inventory" from the main manu  
2. System returns the interface of the inventory  
3. Owner clicks on one DVD name  
4. System returns the details interface  
5. Owner can see the details  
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
1. Owner clicks on "Inventory" from the main manu  
2. System returns the interface of the inventory  
3. Owner clicks on one DVD  
4. System returns the details of DVD  
5. Owner clicks on the top right corner and choose "Edit"  
6. System returns the interface let Owner to edit  
7. Owner choose "Yes" or "No" on the "Sharable" option  
**Exception**:  
3 There is no DVD  
3.1 system displays in screen--"Oops, no DVD's in your inventory".   
7 Owner did not choose either one  
7.1 system displays in screen--"You have to choose the sharable option.  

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
1. Owner clicks on "Inventory" from the main manu  
2. System returns the interface of the inventory    
3. Owner clicks into one DVD  
4. System returns the details interface of the DVD   
5. Owner can see the information and click on the top right corner "Edit"  
6. System returns the edit interface  
7. Owner clicks "save" after changing the information  
**Exception**:  
3 There is no DVD  
3.1 system displays in screen--"Oops, no DVD's in your inventory".  
7 Owner forgets to click "save"  
7.1 system displays in screen--"Are you sure to quit? All your changes will not be saved.".  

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
**First way**:  
1. Owner clicks on "Inventory" from the main manu  
2. System returns the interface of the inventory  
3. Owner clicks into one DVD  
4. System returns the details of the DVD  
5. Owner clicks "Remove" on the top right corner  
6. System returns "Yes" or "No" interface  
7. Owner clicks "Yes" to confirm or clicks "No" to disagree  
  
**Second way**:  
1. Owner clicks on "Inventory" from the main manu  
2. System returns the interface of the inventory  
3. Owner taps on the DVD wants to remove for a while  
4. System returns a confirmation message appears  
5. Owner clicks "Yes" to confirm or clicks "No" to disagree  
  
**Exception**:  
3 There is no DVD in the inventory  
3.1 system displays in screen--"Oops, no DVDs in your inventory".  
3 Owner taps on the screen too quickly  
3.1 system will count the clicks as single click and bring owner to the details of this DVD.  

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
1. Owner clicks on "Inventory" from the main manu  
2. System returns the interface of the inventory  
3. Owner clicks on one DVD and goes into details  
4. System returns the details interface  
5. Owner clicks on the top right corner and choose "Edit"  
6. System returns the edit interface  
7. Owner chooses the category the DVD belongs to  
  
**Exception**:  
3 There is no DVD in the inventory  
3.1 system displays in screen--"Oops, no DVDs in your inventory".  
7 Owner didn't choose the category  
7.1 system displays in screen--"Each DVD should belong to one category".  