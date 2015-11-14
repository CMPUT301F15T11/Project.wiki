##UC02.01.01 
**Use case name**: Track  
**Use case label**: UC02.01.01  
**Use Story**: US02.01.01  
**Test case**: testTrack() in testFriends.java  
**Participating actor**: Owner  
**Goal**: Owner is able to track a known person  
**Trigger** : Owner want to track a known person  
**Precondition**: Owner knows the name of the person who the owner want to tracked  
**Postcondition**: Owner tracked this person  
**Basic Flow**:	  
1. Owner wants to track a person  
2. System asks for name of the person  
3. Owner enters the name  
4. System search for this person, and presents his/her information to owner, also displays all the trades between owner and this friend on the screen.    
**Exception**:	  
4 If there are no matching person		  
4.1 System displays an error	  
4.2 System returns to step 2  

##UC02.02.01
**Use case name**: AddFriend  
**Use case label**: UC02.02.01  
**Use Story**: US02.02.01  
**Test case**: testAddFriend() in testFriends.java  
**Participating actor**: Owner  
**Goal**: Owner is able to add friends  
**Trigger** : Owner wants to add a person as friend  
**Precondition**: Owner knows this person and has tracked him/her  
**Postcondition**: Owner added the person as friend  
**Basic Flow**:	  
1. Owner clicks on "Friend" from the main menu  
2. System returns the interface of the friend  
3. Owner clicks on the top right corner  
4. System returns a list view  
5. Owner clicks "Add new friends"  
6. System returns input interface  
7. Owner inputs a name and clicks "SEARCH!"  
8. System adds name into the friend list  
**Exception**:	  
7 No matching results  
7.1 System returns "[name] is not a user"  

##UC02.03.01
**Use case name**: RemoveFriend  
**Use case label**: UC02.03.01  
**Use Story**: US02.03.01  
**Test case**: testRemoveFriend() in testFriends.java  
**Participating actor**: Owner, Friend  
**Goal**: Owner is able to remove a friend  
**Trigger**: Owner wants to remove a friend in friend list  
**Precondition**: None  
**Postcondition**: Owner removed the friend from friend list  
**Basic Flow**:	  
1. Owner clicks on "Friend" from the main menu  
2. System returns the interface of the friend  
3. Owner clicks the friend wants to remove  
4. System returns the options  
5. Owner clicks on "REMOVE THIS"  
6. System removes the chosen friend  
**Exception**:	  
no exception  

##UC02.04.01
**Use case name**: CreateProfile  
**Use case label**: UC02.04.01  
**Use Story**: US02.04.01  
**Test case**: testCreateProfile() in testFriends.java  
**Participating actor**: User  
**Goal**: User is able to have a profile  
**Trigger** : User first time log in   
**Precondition**: User has no profile yet  
**Postcondition**: User had a profile  
**Basic Flow**:	  
1. System asks for name, contact information and city of user  
2. User enter information  
3. System creates profile for user recording information  
**Exception**:	 
2 If user's name already exited in system  
2.1 System displays an error--"You have already have this username"  


##UC02.05.01
**Use case name**: ViewProfile  
**Use case label**: UC02.05.01  
**Use Story**: US02.05.01  
**Test case**: viewProfile() in testFriends.java  
**Participating actor**: User  
**Goal**: User is able to view profile of anyone  
**Trigger**: User wants to view profile of another user  
**Precondition**: User knows the name of target user or target user is in user's friend list  
**Postcondition**: The target profile is present  
**Basic Flow**:	  
1. Owner clicks on "Friend" from the main menu  
2. System returns the interface of the friend  
3. Owner clicks the friend wants to view  
4. System returns the options  
5. Owner clicks on "CHECK PROFILE"  
6. System returns the profile  
**Exception**:  
no exception      