##UC10.01.01 
**Use case Name**: ImageDownload  
**Use case label**: UC10.01.01  
**Use Story**: US10.01.01  
**Test case**: testImageDownload() in testConfiguration.java  
**Participating actor**: User  
**Goal**: User be able to specify if download images or not  
**Trigger** : User can config image download or not  
**Precondition**: There is enough space to store image  
**Postcondition**: Image store or not  
**Basic Flow**:  
1. User set up download images or not  
2. System stores in the memory space  
**Exception**:  
2 Not enough memory space  
2.1 system returns "Memory out of space"  

##UC10.02.01
**Use case Name**: EditProfile  
**Use case label**: UC10.02.01  
**Use Story**: US10.02.01  
**Test case**: testEditProfile() in testConfiguration.java  
**Participating actor**: User  
**Goal**: User be able to edit the profile  
**Trigger** : User can do everything with the profile  
**Precondition**: User has authority  
**Postcondition**: Profile changed  
**Basic Flow**:  
1. Owner clicks on "CONFIG" from the main menu  
2. System returns the interface of the config  
3. Owner clicks "MY PROFILE"  
4. System returns the interface of my profile  
5. Owner inputs "Contact" and "City" and clicks "SAVE"  
6. System saves the information  
**Exception**:  
5 No changes made  
5.1 system returns nothing  