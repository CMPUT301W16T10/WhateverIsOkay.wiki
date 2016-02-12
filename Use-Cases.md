<h2> Sample Table </h2>
<p> copy and reuse </p>
<table width="300px">
  <tr>
    <td> <b>Use Case Name </b></td>
    <td> </td>
  </tr>

  <tr>
    <td> <b>Participating Actors </b></td>
    <td> </td>
  </tr>

  <tr>
    <td> <b>Goal </b></td>
    <td> </td>
  </tr>

  <tr>
    <td> <b>Trigger </b></td>
    <td> </td>
  </tr>

  <tr>
    <td> <b>Precondition </b></td>
    <td> </td>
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
    <td>  </td>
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
    <td>  </td>
  </tr>



</table>
<hr />

<table>
  <tr>
    <td> <b>Use Case Name </b></td>
    <td> View My Items</td>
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

<table>
  <tr>
    <td> <b>Use Case Name </b></td>
    <td> See Bids On My Items </td>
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

<table>
  <tr>
    <td> <b>Use Case Name </b></td>
    <td> View My Borrowed Items </td>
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
    <td> View My Items Being Borrowed </td>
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


