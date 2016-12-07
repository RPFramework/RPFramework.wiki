Money is being handled completely by the server and when modified, it will be updated instantly to the database.

To make everyone's life easier, there are helper functions for adding and removing money from player's bank and cash balance in `RPFramework\RPFramework.Altis\Functions\core\Money`

These helper functions are:

    Client_fnc_addBank
    Client_fnc_addCash
    Client_fnc_removeBank
    Client_fnc_removeCash

Each one of them only takes one argument and that is the amount of money being added or removed.