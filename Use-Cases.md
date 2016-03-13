<h2> Use Cases </h2>

<table width="300px">
  <tr>
    <td> <b>Use Case Name </b></td>
    <td> 11 Add My Thing </td>
  </tr>
  <tr>
    <td> <b>Related User Story </b></td>
    <td> 01.01.01 </td>
  </tr>
  <tr>
    <td> <b>Test Function(s) </b></td>
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testAddItem</a> </td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> Owner (Primary)</td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td>Owner adds a new item to their list of owned items. </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> Owner clicks on the Create New button.</td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> Owner must be a registered user.</td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> The item is added to the Owner’s list of owned items</td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>


  <tr>
    <td> <b> Basic Flow </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> Owner clicks on the Create New button. </td>
  </tr>

  <tr>
    <td> <b>2 </b>  </td>
    <td> System opens an interface with item attributes to include, prompting Owner to complete. </td>
  </tr>

  <tr>
    <td> <b>3 </b>  </td>
    <td> Owner adds required information in all fields.  </td>
  </tr>

  <tr>
    <td> <b>4 </b>  </td>
    <td> Owner clicks the Save button. </td>
  </tr>

  <tr>
    <td> <b>5 </b>  </td>
    <td> System tells Owner the item has been successfully added. </td>
  </tr>

  <tr>
    <td> <b>6 </b>  </td>
    <td> System returns Owner to initiating interface. </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>

  <tr>
    <td> <b> Exceptions </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>4 </b>  </td>
    <td>Owner does not complete all fields.  </td>
  </tr>
  <tr>
    <td> <b>4.1 </b>  </td>
    <td>System prompts user with a meaningful message regarding the missing fields.  </td>
  </tr>
  <tr>
    <td> <b>4.2 </b>  </td>
    <td>System returns to step 3.  </td>
  </tr>
</table>
<hr />


<table>
  <tr>
    <td> <b>Use Case Name </b></td>
    <td>12 View My List</td>
  </tr>
  <tr>
    <td> <b>Related User Story </b></td>
    <td> 01.02.01 </td>
  </tr>
  <tr>
    <td> <b>Test Function(s) </b></td>
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testViewItem</a> </td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> Owner (Primary)</td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> Owner views the list of their items along with item descriptions and statuses. </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> Owner clicks on the View My Items button. </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> Owner must be a registered user. </td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> The list of items added to the app by the owner is displayed, along with the item descriptions and statuses </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>


  <tr>
    <td> <b> Basic Flow </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> System searches for all items listed by the Owner. </td>
  </tr>

  <tr>
    <td> <b> 2 </b>  </td>
    <td> System displays all items listed by the owner. </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>

  <tr>
    <td> <b> Exceptions </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> Owner has no items listed. </td>
  </tr>

  <tr>
    <td> <b> 1.1 </b>  </td>
    <td> System displays no items. </td>
  </tr>

</table>
<hr />

<table width="300px">
  <tr>
    <td> <b>Use Case Name </b></td>
    <td> 13 Select My Thing</td>
  </tr>
  <tr>
    <td> <b>Related User Story </b></td>
    <td> 01.03.01 </td>
  </tr>
  <tr>
    <td> <b>Test Function(s) </b></td>
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testSelectItem</a> </td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> Owner (Primary)</td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> Owner selects one thing in their list of things to view its description and status.</td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td>Owner clicks the thing he wants to view in the list of things. </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> Owner must know the thing that he wants to view from the list.</td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> On success, the owner is able to view the thing’s description and status.</td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>


  <tr>
    <td> <b> Basic Flow </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> System opens the view that has a detailed description and status of the thing that has been clicked.  </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>

  <tr>
    <td> <b> Exceptions </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> There may be nothing in the list of things. In this case, there is no single thing the owner can click, so this case cannot be completed. </td>
  </tr>



</table>
<hr />

<table width="300px">
  <tr>
    <td> <b>Use Case Name </b></td>
    <td>14 Edit My Thing </td>
  </tr>
  <tr>
    <td> <b>Related User Story </b></td>
    <td> 01.04.01 </td>
  </tr>
  <tr>
    <td> <b>Test Function(s) </b></td>
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testEditItem</a> </td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> Owner (Primary)</td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td>Owner edits the selected thing in their list of things. </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> Owner views a thing. </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> Owner must know what to edit, and select and view the thing that is going to be edited.</td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>


  <tr>
    <td> <b> Basic Flow </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> System allows the owner to edit the fields while viewing their select item. </td>
  </tr>
  <tr>
    <td> <b>2 </b>  </td>
    <td> Owner edits the data fields and clicks the Save button. </td>
  </tr>
  <tr>
    <td> <b>3 </b>  </td>
    <td> System makes the changes made by the owner on the data and makes sure every data and views are updated accordingly. </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>

  <tr>
    <td> <b> Exceptions </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>2 </b>  </td>
    <td> Owner makes an invalid edit (i.e., types characters on price) and clicks the Save button. </td>
  </tr>
  <tr>
    <td> <b>2.1 </b>  </td>
    <td> 3.1	System notifies the owner that the change cannot be made, does not change the existing data, and stays on the edit screen. </td>
  </tr>
</table>
<hr />

<table width="300px">
  <tr>
    <td> <b>Use Case Name </b></td>
    <td> 15 Delete My Thing  </td>
  </tr>
  <tr>
    <td> <b>Related User Story </b></td>
    <td> 01.05.01 </td>
  </tr>
  <tr>
    <td> <b>Test Function(s) </b></td>
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testDeleteItem</a> </td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> Owner (Primary)</td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> Owner deletes the selected item from their list of items. </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td>Owner clicks the Delete button while viewing an item. </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td>Owner must select and view the item that is going to be deleted. </td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> On success, the item is deleted from the list of their items</td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>


  <tr>
    <td> <b> Basic Flow </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td>Owner clicks on the Delete button while viewing the selected item.  </td>
  </tr>
  <tr>
    <td> <b>2 </b>  </td>
    <td>System prompts a warning message if the owner really wants to delete the item. </td>
  </tr>
  <tr>
    <td> <b>3 </b>  </td>
    <td>Owner selects yes to delete the item.  </td>
  </tr>
  <tr>
    <td> <b>4 </b>  </td>
    <td>System deletes the item from their list of items and displays a deleted successfully message.  </td>
  </tr>
  <tr>
    <td> </td>
    <td> </td>
  </tr>

  <tr>
    <td> <b> Exceptions </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>3 </b>  </td>
    <td> Owner selects no, then proceed back to viewing the select thing status.  </td>
  </tr>
</table>
<hr />

<table width="300px">
  <tr>
    <td> <b>Use Case Name </b></td>
    <td> 31 User Profile </td>
  </tr>
  <tr>
    <td> <b>Related User Story </b></td>
    <td> 03.01.01 </td>
  </tr>
  <tr>
    <td> <b>Test Function(s) </b></td>
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testUserProfile</a> </td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> Owner (Primary)</td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> Owner registers a new user profile or logs into a pre-existing one. </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> Owner types his user id in the start screen and presses the log in/register button. </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> Owner must know his/her user id. </td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> Owner successfuly logs into his/her User Profile. </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>
  <tr>
    <td> <b> Basic Flow </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> System logs the user into his/her User Profile page. </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>
</table>
<hr />

<table width="300px">
  <tr>
    <td> <b>Use Case Name </b></td>
    <td> 32 Edit User Profile </td>
  </tr>
  <tr>
    <td> <b>Related User Story </b></td>
    <td> 03.02.01 </td>
  </tr>
  <tr>
    <td> <b>Test Function(s) </b></td>
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testUpdateProfile</a> </td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> User (Primary)</td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> Make changes to the User's profile information </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> User selects the “edit profile” button to access the Edit User Profile page then makes changes to the information </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> The User must be a registered user and be on the edit profile screen and then make valid changes to the profile information </td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> The User's changes to the profile is saved and updates previous view to display the update </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>

  <tr>
    <td> <b> Basic Flow </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> User is on his/her profile page </td>
  </tr>

  <tr>
    <td> <b>2 </b>  </td>
    <td> User selects “Edit My Profile” </td>
  </tr>

  <tr>
    <td> <b>3 </b>  </td>
    <td> System displays new view with editable text fields for profile information </td>
  </tr>

  <tr>
    <td> <b>4 </b>  </td>
    <td> User makes changes to the editable text fields </td>
  </tr>

  <tr>
    <td> <b>5 </b>  </td>
    <td> User presses “Save Profile” </td>
  </tr>

  <tr>
    <td> <b>6 </b>  </td>
    <td> System updates the profile and profile page </td>
  </tr>

  <tr>
    <td> <b>7 </b>  </td>
    <td> System returns to profile page </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>

  <tr>
    <td> <b> Exceptions </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>4 </b>  </td>
    <td> User enters invalid characters to a field </td>
  </tr>

  <tr>
    <td> <b>4.1 </b>  </td>
    <td> System display an invalid character/string has been entered and notifies user to enter something valid </td>
  </tr>

  <tr>
    <td> <b>5 </b>  </td>
    <td> User presses “Cancel” </td>
  </tr>

  <tr>
    <td> <b>5.1 </b>  </td>
    <td> System returns to profile page </td>
  </tr>
</table>
<hr />

<table width="300px">
  <tr>
    <td> <b>Use Case Name </b></td>
    <td> 33 Go to Thing’s Owner </td>
  </tr>
  <tr>
    <td> <b>Related User Story </b></td>
    <td> 03.03.01 </td>
  </tr>
  <tr>
    <td> <b>Test Function(s) </b></td>
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testGetOwnerInfo</a> </td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> User (Primary)</td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> Display the thing owner’s profile </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> User selects the “view owner’s profile” button </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> User is viewing an thing and would like to get more information about the thing’s owner </td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> The thing's owner's profile information is displayed </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>

  <tr>
    <td> <b> Basic Flow </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> User is viewing a thing </td>
  </tr>

  <tr>
    <td> <b>2 </b>  </td>
    <td> User presses the view owner’s profile button </td>
  </tr>

  <tr>
    <td> <b>3 </b>  </td>
    <td> System displays the owner’s information </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>

  <tr>
    <td> <b> Exceptions </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b> 2 </b>  </td>
    <td> User is not connected to the internet </td>
  </tr>

  <tr>
    <td> <b> 2.1 </b>  </td>
    <td> System displays that the User is not connected to the internet and please try again later. </td>
  </tr>

</table>
<hr />

<table width="300px">
  <tr>
    <td> <b>Use Case Name </b></td>
    <td> 41 Search For Things By Keyword </td>
  </tr>
  <tr>
    <td> <b>Related User Story </b></td>
    <td> 04.01.01 </td>
  </tr>
  <tr>
    <td> <b>Test Function(s) </b></td>
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testSearchKeyword</a> </td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> User (Primary)</td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> User finds things after entering keyword </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> User presses the ‘Search’ field </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> The user knows what keywords he/she wants to enter </td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> The user is presented with a list of all things that are currently not borrowed and the thing’s description contains all of the keywords </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>

  <tr>
    <td> <b> Basic Flow </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> User presses on the search text field </td>
  </tr>

  <tr>
    <td> <b>2 </b>  </td>
    <td> System prompts user for input </td>
  </tr>

  <tr>
    <td> <b>3 </b>  </td>
    <td> User enters keywords </td>
  </tr>

  <tr>
    <td> <b>4 </b>  </td>
    <td> User presses on ‘Search’ button </td>
  </tr>

  <tr>
    <td> <b>5 </b>  </td>
    <td> System lists matching things  </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>

  <tr>
    <td> <b> Exceptions </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>3 </b>  </td>
    <td> User enters invalid characters to a field </td>
  </tr>

  <tr>
    <td> <b>3.1 </b>  </td>
    <td> System display an invalid character/string has been entered and notifies user to enter something valid </td>
  </tr>

  <tr>
    <td> <b>4 </b>  </td>
    <td> User presses “Cancel” </td>
  </tr>

  <tr>
    <td> <b>4.1 </b>  </td>
    <td> System returns to profile page </td>
  </tr>
</table>
<hr />

<table width="300px">
  <tr>
    <td> <b>Use Case Name </b></td>
    <td> 42 Search For All Things </td>
  </tr>
  <tr>
    <td> <b>Related User Story </b></td>
    <td> 04.02.01 </td>
  </tr>
  <tr>
    <td> <b>Test Function(s) </b></td>
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testSearchAllThings</a> </td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> User (Primary)</td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> User is presented with a list of all things that are not currently borrowed with its description, owner username, and status. </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> User has pressed the ‘Search’ button </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> The user has searched for things </td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> The search results are displayed with the thing’s description, owner username, and status </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>

  <tr>
    <td> <b> Basic Flow </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> User pressed the ‘Search’ button </td>
  </tr>

  <tr>
    <td> <b>2 </b>  </td>
    <td> System displays things with its description, owner username, and status </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>

  <tr>
    <td> <b> Exceptions </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>2 </b>  </td>
    <td> User does not have connection to the internet. </td>
  </tr>

  <tr>
    <td> <b>2.1 </b>  </td>
    <td> System displays that it is unable to retrieve information due to no internet connection." </td>
  </tr>
</table>
<hr />

<table width="300px">
  <tr>
    <td> <b>Use Case Name </b></td>
    <td> 51 Bid on a Thing </td>
  </tr>
  <tr>
    <td> <b>Related User Story </b></td>
    <td> 05.01.01 </td>
  </tr>
  <tr>
    <td> <b>Test Function(s) </b></td>
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testBid</a> </td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> Borrower (Primary)</td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> Place a bid on an item which is available. </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> Borrower selects the bid option when viewing an item. </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> Borrower must currently be viewing an item. </td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> Borrower's bid is added to the thing, and its status is now 'bidded' if it was 'available'. </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>


  <tr>
    <td> <b> Basic Flow </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> Borrower clicks the bid option after filling up their bid amount in the data field. </td>
  </tr>
  <tr>
    <td> <b>2 </b>  </td>
    <td> System asks for confirmation the borrower wants to place bid  </td>
  </tr>
  <tr>
    <td> <b>3 </b>  </td>
    <td> Borrower selects yes </td>
  </tr>
  <tr>
    <td> <b>4 </b>  </td>
    <td> System adds the bid to the item and marks it as an item bidded on by the borrower  </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>

  <tr>
    <td> <b> Exceptions </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> Borrower enters a non numeric value. System warns borrower and remains in current state </td>
  </tr>
  <tr>
    <td> <b>2 </b>  </td>
    <td> Borrower selects no. System will return to the precondition state </td>
  </tr>
  <tr>
    <td> <b>3 </b>  </td>
    <td> Borrower is offline. System notifies borrower that the bid did no go through and returns to precondition state </td>
  </tr>
</table>
<hr />

<table width="300px">
  <tr>
    <td> <b>Use Case Name </b></td>
    <td> 52 See My Pending Things </td>
  </tr>
  <tr>
    <td> <b>Related User Story </b></td>
    <td> 05.02.01 </td>
  </tr>
  <tr>
    <td> <b>Test Function(s) </b></td>
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testSeePendingItems</a> </td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> Borrower (Primary)</td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> Borrower is presented with a list of things that he/she has bidded on that are pending. </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> Borrower selections ‘My Pending Things’ option </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> Borrower wants to view his/her pending things </td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> Borrower's is displayed with a list of things that he/she has bidded on that are on pending </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>


  <tr>
    <td> <b> Basic Flow </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> Borrower presses the ‘My Pending Things’ button </td>
  </tr>
  <tr>
    <td> <b>2 </b>  </td>
    <td> System displays the list of pending things  </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>

  <tr>
    <td> <b> Exceptions </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> Borrower is not connected to the internet. </td>
  <tr>
    <td> <b>1.1 </b>  </td>
    <td> System displays that it is unable to retrieve information due to no internet connection. </td>

  </tr>
</table>
<hr />

<table width="300px">
  <tr>
    <td> <b>Use Case Name </b></td>
    <td> 53 Notify Owner of Bid </td>
  </tr>
  <tr>
    <td> <b>Related User Story </b></td>
    <td> 05.03.01 </td>
  </tr>
  <tr>
    <td> <b>Test Function(s) </b></td>
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testNotification</a> </td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> None </td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> Send notification to owner indicating a bid. </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> Borrower makes a bid on one of the owner's things. </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> Owner has a thing marked as available or bidded. </td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> Notification appears for owner. </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>


  <tr>
    <td> <b> Basic Flow </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> Borrower makes a bid on an item.  </td>
  </tr>
  <tr>
    <td> <b>2 </b>  </td>
    <td>System compiles a notification containing the borrower's username, item bidded on, and bid amount which is sent to owner. </td>
  </tr>
</table>
<hr />


<table>
  <tr>
    <td> <b>Use Case Name </b></td>
    <td> 54 See My Things with Offers </td>
  </tr>
  <tr>
    <td> <b>Related User Story </b></td>
    <td> 05.04.01 </td>
  </tr>
  <tr>
    <td> <b>Test Function(s) </b></td>
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testViewBids</a> </td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> Owner (Primary) </td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> Owner views the list of all owned items which have a bid placed on them. <td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> Owner selects the View My Items menu.</td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> Owner is on the User Profile screen. </td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> Owner is viewing a list of things and current bids.</td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>


  <tr>
    <td> <b> Basic Flow </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> System fetches all of the bids on the item and displays them on along with the name of the item on My Items list. </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>

  <tr>
    <td> <b> Exceptions </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b> 1 </b>  </td>
    <td>Owner is not connected to internet. System notifies owner and remains on the precondition screen. </td>
  </tr>
</table>
<hr />


<table>
  <tr>
    <td> <b>Use Case Name </b></td>
    <td> 55 See Offers on My Things </td>
  </tr>
  <tr>
    <td> <b>Related User Story </b></td>
    <td> 05.05.01 </td>
  </tr>
  <tr>
    <td> <b>Test Function(s) </b></td>
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testBidsOnItems</a> </td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> Owner (Primary) </td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> Owner views all the bids on one of their items.</td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> Owner clicks on one of the items they want to see the bids on.</td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> Owner must be a registered user. The selected item must belong to the user. The selected item cannot be borrowed already. </td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> All of the bids for the items are displayed.</td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>


  <tr>
    <td> <b> Basic Flow </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> System finds all bids pertaining to the item specified by the user, when they select the item. </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>

  <tr>
    <td> <b> Exceptions </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b> 1 </b>  </td>
    <td> Item has no bids. </td>
  </tr>

  <tr>
    <td> <b> 1.1 </b>  </td>
    <td> System displays no bids. </td>
  </tr>
</table>
<hr />

<table width="300px">
  <tr>
    <td> <b>Use Case Name </b></td>
    <td>56 Accept Offer On My Thing </td>
  </tr>
  <tr>
    <td> <b>Related User Story </b></td>
    <td> 05.06.01 </td>
  </tr>
  <tr>
    <td> <b>Test Function(s) </b></td>
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testAcceptOfferOnMyThing</a> </td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> Owner (Primary)</td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td>Owner accepts an existing bid on an item. </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td>Owner clicks on the Accept Bid button. </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td>Owner must be a registered user and must own an item with a bid on it. </td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> The item’s bid is accepted, the item’s status becomes Borrowed (to borrower), and all other bids are declined. </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>


  <tr>
    <td> <b> Basic Flow </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> Owner clicks on the Accept Bid button. </td>
  </tr>
  <tr>
    <td> <b>2 </b>  </td>
    <td> System prompts Owner if they wish to accept the bid. </td>
  </tr>
  <tr>
    <td> <b>3 </b>  </td>
    <td> Owner clicks yes. </td>
  </tr>
  <tr>
    <td> <b>4 </b>  </td>
    <td> System changes item’s status to Borrowed. </td>
  </tr>
  <tr>
    <td> <b>5 </b>  </td>
    <td> System changes item’s borrower to Borrower and rate to Rate from Bid. </td>
  </tr>
  <tr>
    <td> <b>6 </b>  </td>
    <td> System declines all other outstanding Bids on item. </td>
  </tr>
  <tr>
    <td> <b>7 </b>  </td>
    <td> System notifies Owner the bid has been successfully accepted. </td>
  </tr>
  <tr>
    <td> <b>8 </b>  </td>
    <td> System returns to Owner’s List of Things With Bids. </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>

  <tr>
    <td> <b> Exceptions </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> Owner clicks no. </td>
  </tr>

  <tr>
    <td> <b>2</b>  </td>
    <td> System notifies Owner the bid was not accepted. </td>
  </tr>

  <tr>
    <td> <b>3</b>  </td>
    <td> Exit use case. </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>

  <tr>
    <td> <b> Open Issues </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> Other Borrowers not notified of decline. </td>
  </tr>



</table>
<hr />

<table width="300px">
  <tr>
    <td> <b>Use Case Name </b></td>
    <td>57 Decline Offer On My Thing </td>
  </tr>
  <tr>
    <td> <b>Related User Story </b></td>
    <td> 05.07.01 </td>
  </tr>
  <tr>
    <td> <b>Test Function(s) </b></td>
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testDeclineOfferOnMyThing</a> </td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> Owner (Primary)</td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> Owner declines an existing bid on an item. </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> Owner clicks on the Decline Bid button. </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> Owner must be a registered user and must own an item with a bid on it. </td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> The item’s bid is declined and removed from the item’s current bids. </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>


  <tr>
    <td> <b> Basic Flow </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> Owner clicks on the Decline Bid button.  </td>
  </tr>
  <tr>
    <td> <b>2 </b>  </td>
    <td> System prompts Owner if they wish to decline the bid.  </td>
  </tr>

  <tr>
    <td> <b>3</b>  </td>
    <td> Owner clicks yes.  </td>
  </tr>

  <tr>
    <td> <b>4</b>  </td>
    <td> System removes bid from item’s current bids.  </td>
  </tr>

  <tr>
    <td> <b>5 </b>  </td>
    <td> System notifies Owner the bid has been successfully declined.  </td>
  </tr>
  <tr>
    <td> </td>
    <td> </td>
  </tr>

  <tr>
    <td> <b> Exceptions </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>3 </b>  </td>
    <td> Owner clicks no. </td>
  </tr>
  <tr>
    <td> <b>3.1 </b>  </td>
    <td> System notifies Owner the bid was not declined. </td>
  </tr>
  <tr>
    <td> <b>3.2 </b>  </td>
    <td> Exit use case. </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>

  <tr>
    <td> <b> Open Issues </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> Borrower not notified of decline. </td>
  </tr>



</table>
<hr />


<table>
  <tr>
    <td> <b>Use Case Name </b></td>
    <td>  61 View Things I Have Borrowed Currently </td>
  </tr>
  <tr>
    <td> <b>Related User Story </b></td>
    <td> 06.01.01 </td>
  </tr>
  <tr>
    <td> <b>Test Function(s) </b></td>
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testViewBorrowedItems</a> </td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> Borrower (Primary) </td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> Borrower views the list of their borrowed items along with the item’s descriptions and owner username. </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> Borrower clicks on the View My Borrowed Items button. </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> Borrower must be a registered user.  </td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> The list of items borrowed by the Borrower is displayed, along with the item’s descriptions and owner username. </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>


  <tr>
    <td> <b> Basic Flow </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> System searches for all items borrowed by the Borrower. </td>
  </tr>

  <tr>
    <td> <b>2 </b>  </td>
    <td> System displays all items and their descriptions and owner username borrowed by the Borrower.</td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>

  <tr>
    <td> <b> Exceptions </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td>  Borrower has no items borrowed.</td>
  </tr>

  <tr>
    <td> <b>1.1 </b>  </td>
    <td>  System displays no items.</td>
  </tr>


</table>
<hr />

<table>
  <tr>
    <td> <b>Use Case Name </b></td>
    <td> 62 View My Things That Are Currently Borrowed </td>
  </tr>
  <tr>
    <td> <b>Related User Story </b></td>
    <td> 06.02.01 </td>
  </tr>
  <tr>
    <td> <b>Test Function(s) </b></td>
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testViewItemsBeingBorrowed</a> </td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> Owner (Primary) </td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> Owner views the list of their borrowed away items along with item’s descriptions and borrowed username. </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> Owner clicks on the View My Items Being Borrowed button. </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td>  Owner must be a registered user.</td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> The list of items belonging to the Owner that are borrowed is displayed, along with the item descriptions and borrower username. </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>


  <tr>
    <td> <b> Basic Flow </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> System searches for all of the Owner’s items that are borrowed. </td>
  </tr>

  <tr>
    <td> <b>2 </b>  </td>
    <td> System displays all such items. </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>

  <tr>
    <td> <b> Exceptions </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td>  Owner has no items borrowed items.</td>
  </tr>

  <tr>
    <td> <b>1.1 </b>  </td>
    <td>  System displays no items.</td>
  </tr>

</table>
<hr />

<table width="300px">
  <tr>
    <td> <b>Use Case Name </b></td>
    <td> 71 Mark My Thing Returned and Available </td>
  </tr>
  <tr>
    <td> <b>Related User Story </b></td>
    <td> 07.01.01 </td>
  </tr>
  <tr>
    <td> <b>Test Function(s) </b></td>
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testMarkMyThingReturnedAndAvailable</a> </td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> Owner (Primary)</td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> Owner marks a Borrowed item that they own as Available upon its return. </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> Owner clicks on the Mark Returned button. </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> Owner must be a registered user and must own an item that currently has Borrowed status. </td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> The item’s status is returned to Available. </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>


  <tr>
    <td> <b> Basic Flow </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> Owner clicks on the Mark Returned button. </td>
  </tr>
  <tr>
    <td> <b>2 </b>  </td>
    <td> System prompts user to agree that the item is returned. </td>
  </tr>
  <tr>
    <td> <b>3 </b>  </td>
    <td> Owner clicks yes. </td>
  </tr>
  <tr>
    <td> <b>4 </b>  </td>
    <td> System notifies Owner the item is now Available. </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>

  <tr>
    <td> <b> Exceptions </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>3 </b>  </td>
    <td> Owner clicks no.  </td>
  </tr>
  <tr>
    <td> <b>3.1 </b>  </td>
    <td> Exit use case. </td>
  </tr>
</table>
<hr />

<table width="300px">
  <tr>
    <td> <b>Use Case Name </b></td>
    <td> 81 Make Changes Offline To Push Later </td>
  </tr>
  <tr>
    <td> <b>Related User Story </b></td>
    <td> 08.01.01 </td>
  </tr>
  <tr>
    <td> <b>Test Function(s) </b></td>
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testConnectivityPush</a> </td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> Owner (Primary)</td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> Add a thing when offline, and automatically push it when online. </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> Owner adds a thing when offline. </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> Owner is offline. </td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> Owner's new thing is pushed when the owner is online. </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>


  <tr>
    <td> <b> Basic Flow </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> Owner creates a new thing. </td>
  </tr>
  <tr>
    <td> <b>2 </b>  </td>
    <td> System notes that owner is offline and logs change to be pushed. </td>
  </tr>
  <tr>
    <td> <b>3 </b>  </td>
    <td> Owner goes online. </td>
  </tr>
  <tr>
    <td> <b>4 </b>  </td>
    <td> System pushes added things automatically (without prompt). </td>
  </tr>


  <tr>
    <td> </td>
    <td> </td>
  </tr>

</table>
<hr />

<table width="300px">
  <tr>
    <td> <b>Use Case Name </b></td>
    <td> 91 Add Photo </td>
  </tr>
  <tr>
    <td> <b>Related User Story </b></td>
    <td> 09.01.01 </td>
  </tr>
  <tr>
    <td> <b>Test Function(s) </b></td>
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testAddPhoto</a> </td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> Owner (Primary)</td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> Add a photo to an owner’s item </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> Owner selects the “Add Photo” button on the edit item screen </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> Registered user who owns an item goes into edit the item </td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> A photo is associated with the item </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>


  <tr>
    <td> <b> Basic Flow </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> Owner selects the “Add Photo” button </td>
  </tr>

  <tr>
    <td> <b>2 </b>  </td>
    <td> System prompts Owner to select an photo to use </td>
  </tr>

  <tr>
    <td> <b>3 </b>  </td>
    <td> Owner selects a representative photo </td>
  </tr>

  <tr>
    <td> <b>4 </b>  </td>
    <td> System adds the selected photo to the item </td>
  </tr>

  <tr>
    <td> <b>5 </b>  </td>
    <td> System confirms the addition to the Owner </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>

  <tr>
    <td> <b> Exceptions </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>2 </b>  </td>
    <td> Item already has a photo </td>
  </tr>
  <tr>
    <td> <b>2.1 </b>  </td>
    <td> System prompts user that the item has an photo already and would Owner like to continue </td>
  </tr>
  <tr>
    <td> <b>2.2 </b>  </td>
    <td> Owner selects either “no” (photo addition cancelled) or “yes” (returns to basic flow step 2) </td>
  </tr>
</table>
<hr />

<table width="300px">
  <tr>
    <td> <b>Use Case Name </b></td>
    <td> 92 Delete Photo </td>
  </tr>
  <tr>
    <td> <b>Related User Story </b></td>
    <td> 09.02.01 </td>
  </tr>
  <tr>
    <td> <b>Test Function(s) </b></td>
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testDeletePhoto</a> </td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> Owner (Primary)</td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> Delete a photo associated with an item the Owner owns </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> Owner selects the “Delete Photo” button </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> Registered user who owns an item goes into edit the item </td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> Item’s photo is deleted </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>


  <tr>
    <td> <b> Basic Flow </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> Owner selects the “Delete Photo” button </td>
  </tr>

  <tr>
    <td> <b>2 </b>  </td>
    <td> System prompts Owner if sure they wish to delete the photo </td>
  </tr>

  <tr>
    <td> <b>3 </b>  </td>
    <td> Owner selects “yes”  </td>
  </tr>

  <tr>
    <td> <b>4 </b>  </td>
    <td> System delete photo  </td>
  </tr>

  <tr>
    <td> <b>5 </b>  </td>
    <td> System tells user the deletion was successful </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>

  <tr>
    <td> <b> Exceptions </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>2 </b>  </td>
    <td> No photo to delete  </td>
  </tr>
  <tr>
    <td> <b>2.1 </b>  </td>
    <td>  System tells Owner there is no photo to delete </td>
  </tr>
  <tr>
    <td> <b>3 </b>  </td>
    <td> Owner selects “no” </td>
  </tr>
  <tr>
    <td> <b>3.1 </b>  </td>
    <td> System tells Owner the operation was cancelled </td>
  </tr>

</table>
<hr />

<table width="300px">
  <tr>
    <td> <b>Use Case Name </b></td>
    <td> 93 View Photo </td>
  </tr>
  <tr>
    <td> <b>Related User Story </b></td>
    <td> 09.03.01 </td>
  </tr>
  <tr>
    <td> <b>Test Function(s) </b></td>
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testViewPhoto</a> </td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> Owner or Borrower as User (Primary)</td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> User views an enlarged photo related to an item</td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> User clicks the photo thumbnail</td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> User is registered and is viewing an item (either his own item in new/edit mode or borrower viewing in view mode </td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> The image is shown in larger format to the User </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>


  <tr>
    <td> <b> Basic Flow </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> User clicks the photo thumbnail</td>
  </tr>

  <tr>
    <td> <b>2 </b>  </td>
    <td> A screen shows the image in larger view mode </td>
  </tr>

  <tr>
    <td> <b>3 </b>  </td>
    <td> User selects “back” button to return to previous screen</td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>

  <tr>
    <td> <b> Exceptions </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>2 </b>  </td>
    <td> Item does not have a photo </td>
  </tr>
  <tr>
    <td> <b>2.1 </b>  </td>
    <td> System tells User the item has no photo to show  </td>
  </tr>
</table>
<hr />


<table width="300px">
  <tr>
    <td> <b>Use Case Name </b></td>
    <td> 94 Limit Photo Size </td>
  </tr>
  <tr>
    <td> <b>Related User Story </b></td>
    <td> 09.04.01 </td>
  </tr>
  <tr>
    <td> <b>Test Function(s) </b></td>
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">Test Name</a> </td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> Sys Admin </td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> Goal </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> Trigger </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> Precondition </td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> Post Condition </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>


  <tr>
    <td> <b> Basic Flow </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> Step 1 </td>
  </tr>

  <tr>
    <td> <b>2 </b>  </td>
    <td> Step 2 </td>
  </tr>

  <tr>
    <td> <b>3 </b>  </td>
    <td> Step 3  </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>

  <tr>
    <td> <b> Exceptions </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>4 </b>  </td>
    <td> Exception  </td>
  </tr>
  <tr>
    <td> <b>4.1 </b>  </td>
    <td> Exception Step 1  </td>
  </tr>
  <tr>
    <td> <b>4.2 </b>  </td>
    <td> Exception Step 2 </td>
  </tr>
</table>
<hr />

<table width="300px">
  <tr>
    <td> <b>Use Case Name </b></td>
    <td> 101 Mark Location </td>
  </tr>
  <tr>
    <td> <b>Related User Story </b></td>
    <td> 10.01.01 </td>
  </tr>
  <tr>
    <td> <b>Test Function(s) </b></td>
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">Test Name</a> </td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> Owner (Primary)</td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> Goal </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> Trigger </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> Precondition </td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> Post Condition </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>


  <tr>
    <td> <b> Basic Flow </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> Step 1 </td>
  </tr>

  <tr>
    <td> <b>2 </b>  </td>
    <td> Step 2 </td>
  </tr>

  <tr>
    <td> <b>3 </b>  </td>
    <td> Step 3  </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>

  <tr>
    <td> <b> Exceptions </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>4 </b>  </td>
    <td> Exception  </td>
  </tr>
  <tr>
    <td> <b>4.1 </b>  </td>
    <td> Exception Step 1  </td>
  </tr>
  <tr>
    <td> <b>4.2 </b>  </td>
    <td> Exception Step 2 </td>
  </tr>
</table>
<hr />

<table width="300px">
  <tr>
    <td> <b>Use Case Name </b></td>
    <td> 102 View Location </td>
  </tr>
  <tr>
    <td> <b>Related User Story </b></td>
    <td> 10.02.01 </td>
  </tr>
  <tr>
    <td> <b>Test Function(s) </b></td>
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">Test Name</a> </td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> Borrower (Primary)</td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> Goal </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> Trigger </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> Precondition </td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> Post Condition </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>


  <tr>
    <td> <b> Basic Flow </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>1 </b>  </td>
    <td> Step 1 </td>
  </tr>

  <tr>
    <td> <b>2 </b>  </td>
    <td> Step 2 </td>
  </tr>

  <tr>
    <td> <b>3 </b>  </td>
    <td> Step 3  </td>
  </tr>

  <tr>
    <td> </td>
    <td> </td>
  </tr>

  <tr>
    <td> <b> Exceptions </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b>4 </b>  </td>
    <td> Exception  </td>
  </tr>
  <tr>
    <td> <b>4.1 </b>  </td>
    <td> Exception Step 1  </td>
  </tr>
  <tr>
    <td> <b>4.2 </b>  </td>
    <td> Exception Step 2 </td>
  </tr>
</table>
<hr />
