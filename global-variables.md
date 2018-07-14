## smarty variables
CURRENT_LANG: the current language the user uses. Should be provided in the url.<br>
CURRENT_ACTION: the action provided in $_REQUEST['action']. Used to stay on the same page when changing the language.<br>
TEMPLATE: CURRENT_ACTION . ".html"; used to display the template corresponding to the current action in main.html.<br>