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
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testAddItem</a>, <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/AppUITesting.java" target="_blank">testUI11</a></td>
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
    <td> Owner must be a registered user and is currently on the "view my items" screen.</td>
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
    <td> System opens an interface with item attributes to include for Owner to complete. </td>
  </tr>

  <tr>
    <td> <b>3 </b>  </td>
    <td> Owner adds required information in as many fields as Owner deems necessary.  </td>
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
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testViewItem</a>, <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/AppUITesting.java" target="_blank">testUI12</a></td>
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
    <td> Owner clicks on the VIEW MY ITEMS button. </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> Owner must be a registered user and logged in. </td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> The list of items added belonging to the logged in user is displayed, along with the item descriptions and statuses </td>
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
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testSelectItem</a>, <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/AppUITesting.java" target="_blank">testUI13</a></td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> Owner (Primary)</td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> Owner selects a item in the list of items to view its status and bids placed, view or edit its description, or accept a bid.</td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td>Owner clicks an item he wants to view in My Items screen. </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> Owner must be in the My Items screen</td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> On success, the owner is able to view the item's status, description and bids placed, edit its description or accept a bid.</td>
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
    <td> System opens the view that has a detailed description, status and bids placed of the item that has been clicked.  </td>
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
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testEditItem</a>, <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/AppUITesting.java" target="_blank">testUI14</a></td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> Owner (Primary)</td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td>Owner edits the selected item in their list of items. </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> Owner selects the item he/she wants to edit from the My Items screen. </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> Owner must know what to edit, and be in the My Items screen after pressing View My Items button from the User Profile screen.</td>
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
    <td> System notifies the owner that the change cannot be made, does not change the existing data, and stays on the edit screen. </td>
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
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testDeleteItem</a>, <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/AppUITesting.java" target="_blank">testUI15</a></td>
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
    <td> Owner selects the item he/she wants to delete from the My Items screen. </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> Owner must know what to delete, and be in the My Items screen after pressing View My Items button from the User Profile screen.</td>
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
    <td>Owner clicks on the Delete button while viewing the selected item in the View Item screen.  </td>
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
    <td>System deletes the item from their list of items, updates accordingly and displays a deleted successfully message.  </td>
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
    <td> Owner selects no, then proceed back to viewing the select item in the View Item screen.  </td>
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
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testUserProfile</a>, <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/AppUITesting.java" target="_blank">testUI31</a></td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> Owner (Primary)</td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> Owner views the User Profile page with editable contact information and menu buttons. </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> Owner types a username and password in the start screen and presses the log in/register button. </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> Owner must start the app and be on the Login screen, and know his/her username and password, or have a set of username and password in mind. </td>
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

  <tr>
    <td> <b> Exceptions </b>  </td>
    <td>  </td>
  </tr>

  <tr>
    <td> <b> 1 </b>  </td>
    <td> Username is already used but the password is wrong, therefore raises a wrong password error and remains in the Login screen. (Could be that the owner typed the wrong password or tried to register an existing username.  </td>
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
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testUpdateProfile</a>, <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/AppUITesting.java" target="_blank">testUI32</a></td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> Owner (Primary)</td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> Owner make changes to the User Profile page </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> Owner edits his/her Name/Email/Phone and then presses the UPDATE button </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> Owner must be logged in and be on the User Profile screen, and then make valid changes to the text fields </td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> Owner successfully updates his/her User Profile </td>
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
    <td> Owner is on his/her User Profile page </td>
  </tr>

  <tr>
    <td> <b>2 </b>  </td>
    <td> Owner edits Name/Email/Phone text fields </td>
  </tr>

  <tr>
    <td> <b>3 </b>  </td>
    <td> Owner presses the UPDATE button </td>
  </tr>

  <tr>
    <td> <b>4 </b>  </td>
    <td> System updates the profile and profile page and pops up an alert displaying "Updated" </td>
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
    <td> User enters invalid characters to a field </td>
  </tr>

  <tr>
    <td> <b>2.1 </b>  </td>
    <td> System display an invalid character/string has been entered and notifies user to enter something valid </td>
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
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testGetOwnerInfo</a>, <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/AppUITesting.java" target="_blank">testUI33</a></td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> Owner (Primary)</td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> Display the Game's Owner’s profile </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> Owner presses the “VIEW OWNER” button </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> Owner is viewing an Item and wants to view the Item's Owner </td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> The Item's Owner's User Profile page is displayed </td>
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
    <td> Owner is viewing an Item</td>
  </tr>

  <tr>
    <td> <b>2 </b>  </td>
    <td> User presses the "VIEW OWNER" button </td>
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
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testSearchKeyword</a>, <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/AppUITesting.java" target="_blank">testUI41</a></td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> Borrower (Primary)</td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> Borrower finds Items after entering keyword(s) </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> Borrower types in keywords in the search field in the "Search for Items" page S</td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> The user knows what keywords he/she wants to enter</td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> The Borrower is presented with a list of all Items that are currently not borrowed and the Items' description contains all of the keywords </td>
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
    <td> Borrower presses on the search text field </td>
  </tr>

  <tr>
    <td> <b>2 </b>  </td>
    <td> Borrower types in keywords </td>
  </tr>

  <tr>
    <td> <b>3 </b>  </td>
    <td> System displays Items whose description contains the keywords </td>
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
    <td> Borrower enters invalid characters to a field </td>
  </tr>

  <tr>
    <td> <b>2.1 </b>  </td>
    <td> System display an invalid character/string has been entered and notifies user to enter something valid </td>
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
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testSearchAllThings</a>, <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/AppUITesting.java" target="_blank">testUI42</a></td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> Borrower (Primary)</td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> Borrower is presented with a list of all Items that are not currently borrowed with its description, owner username, and status. </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> Borrower presses ‘SEARCH FOR ITEMS’ button </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> The Borrower is on the User Profile page </td>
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
    <td> Borrower presses the ‘SEARCH FOR ITEMS’ button </td>
  </tr>

  <tr>
    <td> <b>2 </b>  </td>
    <td> System displays a list of Items with its description, owner username, and status </td>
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
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testBid</a>, <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/AppUITesting.java" target="_blank">testUI51</a></td>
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
    <td> Borrower is presented with a list of Items he/she has bidded on that are pending. </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> Borrower presses the ‘VIEW MY BIDS PLACED’ button</td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> Borrower wants to view his/her Items that he/she has bidded on and are pending </td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> Borrower is displayed with a list of Items he/she has bidded on that are pending </td>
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
    <td> Borrower presses the ‘VIEW MY BIDS PLACED’ button </td>
  </tr>
  <tr>
    <td> <b>2 </b>  </td>
    <td> System displays the list of pending Items</td>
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
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testBidsOnItems</a>, <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/AppUITesting.java" target="_blank">testUI55</a></td>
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
    <td> <b>2 </b>  </td>
    <td> System displays bids. </td>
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
    <td>Owner must be a registered user and must own an item with a bid on it and is currently viewing the item. </td>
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
    <td> Owner clicks on the bid to accept. </td>
  </tr>
  <tr>
    <td> <b>2 </b>  </td>
    <td> System prompts Owner if they wish to accept the bid, decline the bid or cancel. </td>
  </tr>
  <tr>
    <td> <b>3 </b>  </td>
    <td> Owner clicks accept. </td>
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
    <td> System returns to initiating screen. </td>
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
    <td> Owner clicks cancel. </td>
  </tr>

  <tr>
    <td> <b>3.1</b>  </td>
    <td> System returns to viewing the item </td>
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
    <td> Owner must be a registered user and must own an item with a bid on it and must be currently viewing the item. </td>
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
    <td> Owner clicks on the bid in question.  </td>
  </tr>
  <tr>
    <td> <b>2 </b>  </td>
    <td> System prompts Owner if they wish to accept the bid, decline the bid, or cancel.  </td>
  </tr>

  <tr>
    <td> <b>3</b>  </td>
    <td> Owner clicks decline.  </td>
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
    <td> Owner clicks cancel. </td>
  </tr>

  <tr>
    <td> <b>3.1 </b>  </td>
    <td> System returns to viewing the item. </td>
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
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testViewBorrowedItems</a>, <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/AppUITesting.java" target="_blank">testUI61</a></td>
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
    <td> Borrower clicks on the CURRENTLY BORROWED ITEMS button. </td>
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
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testViewItemsBeingBorrowed</a>, <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/AppUITesting.java" target="_blank">testUI62</a></td>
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
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testCheckPhotoSize</a> </td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> User (Primary) </td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> Limit the size of each photograph to be under 65536 bytes in size</td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> User clicks the Add Photo button. </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> User must be in Add Item or Edit Item View. </td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> The photo is added. </td>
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
    <td> System checks that the size of the photo is under 65536 bytes. </td>
  </tr>

  <tr>
    <td> <b>2 </b>  </td>
    <td> System adds the photo to the item. </td>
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
    <td> Size of the photo is greater than 65536 bytes.  </td>
  </tr>
  <tr>
    <td> <b>1.1 </b>  </td>
    <td> System notifies the user that the size is too large and does not add the photo.  </td>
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
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank">testMarkGeoLocation</a> </td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> Owner (Primary)</td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> Select and notify the bidder of the geo location on map of where for him/her to receive the item. </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> Owner clicks the Accept button after clicking the bid. </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> Onwer must be in the ViewItem screen of a bidded item. </td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> The bidder is notified of the geo location on map to meet. </td>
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
    <td> System opens a new intent on where the owner can specify a location on map. </td>
  </tr>

  <tr>
    <td> <b>2 </b>  </td>
    <td> Owner selects a locaton using geo location or map functionality then clicks the Send button. </td>
  </tr>

  <tr>
    <td> <b>3 </b>  </td>
    <td> System sends a notification to the bidder of the location to meet. </td>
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
    <td> Owner's app closes while on the select a location screen.  </td>
  </tr>
  <tr>
    <td> <b> 2.1 </b>  </td>
    <td> System does not commit the Accept bid on that item.  </td>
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
    <td> <a href = "https://github.com/CMPUT301W16T10/WhateverIsOkay/blob/master/app/src/androidTest/java/com/example/suhussai/gameshare/ItemTest.java" target="_blank"> testViewGeoLocation </a> </td>
  </tr>
  <tr>
    <td> <b>Participating Actors </b></td>
    <td> Borrower (Primary)</td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> View the geo location on map of where the owner of thing (lender) specified to meet. </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> Select the thing in the Currently Borrowed Items list. </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> Borrower must be in the Currently Borrowed Items Screen. </td>
  </tr>

  <tr>
    <td> <b>Postcondition </b></td>
    <td> The borrower can view the geo locaton on the map to meet with lender. </td>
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
    <td> The borrower can view the geo location and the location on map to meet up with the lender. </td>
  </tr>


</table>
<hr />