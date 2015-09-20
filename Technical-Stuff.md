###Work in progress

##Data sent to api.php  
* User-Agent = "SholiApp"
* POST-request with values for
 * item
 * count
 * jsonArray
    * {"itemTitle":Title of Item, "itemCount":Count if item}
 * auth
 * function
    * possible values {listall, saveMultiple, deleteMultiple, update, delete}
    * currently not being used {clear, save, delete}


Expected data from api.php  
* jsonArray for list which will be converted to a java object and displayed in the list
  * {'itemTitle': Title of item, 'itemCount' => Count of item, 'checked' => false}
     * 'checked' is important for future implementations
* Errors should give back the values defined in CONSTANTS.php as well as a message
  * This will be used in the app to display the message