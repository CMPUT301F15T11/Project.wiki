##UC06.01.01 
**Use case Name**: AttachPhoto  
**Use case label**: UC06.01.01  
**Use Story**: US06.02.01  
**Test case**: testAttachPhoto() in testPhoto.class  
**Participating actor**: owner  
**Goal**: Owner be able to attach photos optionally of DVD  
**Trigger**: User can upload photo  
**Precondition**: Owner can make changes to the photo information  
**Postcondition**: Photo saved in the photo area  
**Basic Flow**:  
1. Owner clicks on "Inventory" from the main manu  
2. System returns the interface of the inventory  
3. Owner clicks on one DVD  
4. System returns the details of DVD  
5. Owner clicks on the top right corner and choose "Edit"  
6. System returns the interface let owner to edit  
7. Owner clicks on the photo area and go to all uploaded photos  
8. System returns all uploaded photos  
9. User clicks add button to add photos  
10. System saves the added photos  
**Exception**:  
9 No photo in local storage  
9.1 system returns an empty photo list  
10 Check the format of the photo  
10.1 system returns "Invalid format"  

##UC06.02.01
**Use case Name**: ViewPhoto  
**Use case label**: UC06.02.01  
**Use Story**: US06.02.01  
**Test case**: testViewPhoto() in testPhoto.java  
**Participating actor**: owner  
**Goal**: Owner be able to see the uploaded photos  
**Trigger**: Owner wants to see uploaded photos  
**Precondition**: There is any photo uploaded. Otherwise, just show add button  
**Postcondition**: Owner can see all uploaded photos  
**Basic Flow**:  
1. Owner clicks on "Inventory" from the main manu  
2. System returns the interface of the inventory  
3. Owner clicks into one DVD  
4. System returns the details interface of the DVD  
5. Owner can see the information and click on the top right corner "Edit"  
6. System returns the edit interface  
7. Owner clicks on the photo area  
8. System returns all uploaded photos  
**Exception**:  
8 No photo uploaded before  
8.1 system returns an empty photo list  

##UC06.03.01
**Use case Name**: DeletePhoto  
**Use case label**: UC06.03.01  
**Use Story**: US06.03.01  
**Test case**: testDelete() in testPhoto.java  
**Participating actor**: owner  
**Goal**: Owner be able to delete uploaded photos  
**Trigger**: Tap on the photo owner wants to delete and click "Yes"  
**Precondition**: There is any uploaded photos  
**Postcondition**: Delete photos  
**Basic Flow**:  
1. Owner clicks on "Inventory" from the main manu  
2. System returns the interface of the inventory  
3. Owner clicks into one DVD  
4. System returns the details interface of the DVD  
5. Owner can see the information and click on the top right corner "Edit"  
6. System returns the edit interface  
7. Owner clicks on the photo area  
8. System returns all uploaded photos  
9. Owner taps on one photo owner wants to delete  
10. System returns a confirmation message appears  
11. Owner choose "Yes" to delete or choose "No" to cancel  
**Exception**:  
3 No DVD  
3.1 system returns an empty DVD list  
9 No photo uploaded before  
9.1 system returns an empty photo list  

##UC06.04.01
**Use case Name**: PhotoSize  
**Use case label**: UC06.04.01  
**Use Story**: US06.04.01  
**Test case**: testSize() in testPhoto.java  
**Participating actor**: sysadmin, owner, borrower  
**Goal**: To make sure the receipt image size is less than 65536 bytes  
**Trigger**: To make sure the photo does not occupy too much sapce  
**Precondition**: The free spcae is enough to store the receipt image  
**Postcondition**: Saving the receipt image in local  
**Basic Flow**:  
1. Borrower clicks into owner's profile  
2. System save the receipt image in local  
**Exception**:  
2 No enough space for receipt image  
2.1 system returns "No More Space"  

##UC06.05.01
**Use case Name**: DownloadPhoto  
**Use case label**: UC06.05.01  
**Use Story**: US06.05.01  
**Test case**: testDownload in testPhoto.java  
**Participating actor**: borrower  
**Goal**: Borrower can decide to download photos or not  
**Trigger**: Borrower wants to keep owner's photo  
**Precondition**: There is enough space to store the receipt image  
**Postcondition**: Photos are downloaded or not  
**Basic Flow**:  
1. Borrower click into owner's profile  
2. System returns the profile interface  
3. Borrower taps on the photo wants to save and choose "Yes" or "No" for the photo downloads  
4. System store the owner's photo in borrow's local space  
**Exception**:  
3 No photo to be downloaded  
3.1 system downloads nothing  
4 Not enough storage space  
4.1 system returns "No More Space"  

