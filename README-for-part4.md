For project part4, we have implemented Use Case 1, 2, 3, most of 6 and most of 10.  
  
## For the Entire Project:  
Relevant Classes are:  
DataManagerController  
Cache  
ContextUtil  
User  
SimulatedDatabase  
&  
MyObserver interface  
BaseActivity  
MainActivity  
NameInputDialog  
InputInvalidDialog  
  
## For Use Case 1 Inventory  
### Models:  
DVD  
Inventory  
### Controllers:  
DVD Controller  
Inventory Controller  
### Views:  
DVDAddActivity  
DVDInfoActivity  
MyInventoryActivity  
MyInventoryDialog  
SearchDialog  
BrowseInventActivity  
CategoryActivity  
  
## For Use Case 2 Friends  
### Models:  
Friend  
Friends  
UserProfile  
SimulatedDatabase  
### Controller:  
FriendsController  
### View:  
FriendListActivity  
FriendListDialog  
FriendProfileActivity  
FriendInventoryActivity  
FriendInventoryDialog  
  
## For Use Case 4 Browse/Search  
### Controllers:  
InventoryController  
DVDController  
### Views:  
SearchDialog  
BrowseInventActivity  
CategoryActivity  
  
## For Use Case 6 Photographs (Only the first 4 user stories)  
### Models:  
Gallery  
DVD  
### Controllers:  
GalleryController  
DVDController  
### ### Views:  
DVDInfoActivity  
PhotoActivity  
DisplayPhotoActivity  
  
## For Use Case 10 Configuration (Only the second user story)  
### Model:  
UserProfile  
### User  
Controller:  
DataManager  
### Views:  
ConfigActivity  
MyProfileActivity  
  
## Note:  
0. Code is perfectly running under API21.  
1. Aside from the classes indicated above, the remaining classes are all not functionable, and to be implemented during the part5. We are sorry for the mess.    
2. We didn't implement the elastic search in part4, but we will do that in part5. Therefore, instead of   communicating with the web service, we create a simulated database offline in order to implement the use case   features.  
3. We have provided some error dialogs in case that user input unexpected values.  
4. We have provided a satisfying UI for every one to use, and that's the reason why we used fragments in Activities.  
5. We have included UML in doc folder. The UML is updated since part3. For those classes which have not been implemented yet, we leave them the same as in part3 (e.g all classes for Trades). We are sorry for having too many lines in UML. We will try to organize them soon.  
6. For other requirements for part4, please move to other wiki pages for details.  
7. It is better to get to know how our app works, by watching the following video demos.  
8. There might be some misunderstanding of the requirements, as well as some inevitable errors, please advise.  
  
Thank you for reading this. Hope you have a great experience with our app.  