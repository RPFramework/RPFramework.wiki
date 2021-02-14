# ShopSystem

## Description
ShopSystem module is highly customizable and allows players to buy both physical(Vehicles and furnitures) and virtual items(Arma Items). Starting from 6.0.0, the module supports real time prices updating,useful for implementing dynamic economies.

------------

## How to create a new shop?


Shops can be create both using configs (Which are well commented and easy to understand) and the Eden Editor.
This means that you'll be able to extract premade compositions, or share yours, for easing the process of adding new shops to the map.

Let's take a look to the variables structure of a shop object:



### Physical Shops

##### Variables:

! Make sure to set those variables with setVariable command ! <br>
`object setVariable ['shopSystemShop',["MyClassName",200,2],true]`<br>

! Make sure to make those variables global !
* buyableThing --> [_className,_price,_type] <br>
  &nbsp;&nbsp;&nbsp;&nbsp; _className --> Class of the item `<String>` <br>
  &nbsp;&nbsp;&nbsp;&nbsp; _price --> Price of the item `<Int>` <br>
  &nbsp;&nbsp;&nbsp;&nbsp; _type --> Item's type `<Int>`  <br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  &nbsp;&nbsp;&nbsp;&nbsp;     	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0 - Vehicle <br>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  &nbsp;&nbsp;&nbsp;&nbsp;     	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1 - Virtual Item <br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  &nbsp;&nbsp;&nbsp;&nbsp;     	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2 - Physical Item (Furnitures) <br>
  
* MethLab  `<Bool>` `(object setVariable ['methLab',true,true])`

You can download [this custom composition](https://onedrive.live.com/?authkey=%21AOTYjJvrQ9OLkaA&cid=88090D72AA6B2FC3&id=88090D72AA6B2FC3%2183510&parId=88090D72AA6B2FC3%2183509&action=locate) for a few examples on how to setup properly a physical shop. (In this composition we do have a fishing nets sale)

  
### Virtual Shop 
##### Variables:
! Make sure to set those variables with setVariable command ! <br>
`object setVariable ['shopSystemShop',[["MyClassName",20]],[["MyClassName",5]],true]`<br>

! Make sure to make those variables global !<br>
* shopSystemShop --> [_shopName,_buyItems,_sellItems] <br>
  &nbsp;&nbsp;&nbsp;&nbsp; _shopName --> Shop's name `<String>` <br>
  &nbsp;&nbsp;&nbsp;&nbsp; _buyItems --> Buyable Items list `<Multi Dimensional Array>` <br>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`[["className", BUYprice], ["className1", BUYprice], ["className2", BUYprice]]`  <br>
     &nbsp;&nbsp;&nbsp;&nbsp; _sellItems --> Soldable Items list `<Multi Dimensional Array>` <br>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`[["className", sellPrice], ["className1", sellPrice], ["className2", sellPrice]]`  <br> 
 
* policeStation --> Is this shop a police station? `<Bool>`   
* medicStation --> Is this shop only for medics?`<Bool>`

You can download [this custom composition](https://1drv.ms/u/s!AsMva6pyDQmIhYw3DJFe7NwTXthPvw?e=eZy3Kh) for a few examples on how to setup properly a virtual shop.


## Dynamic Prices : What can I do?
Starting by taking a look at the server sided [config.hpp](https://github.com/RPFramework/RPFramework/blob/master/%40RPF_Server/addons/rpf_server/Functions/modules/ShopSystem/config.hpp), adding an item in the trackedItems section will make the price of the latter updatable , otherwise it will be treated as a normal item, and will be impossible to dynamically update its "properties".

Let's suppose we're adding the following entry to the trackedItems class <br/>
`    	class ItemMap {`<br/>
				&nbsp;&nbsp;&nbsp;&nbsp; `buyPrice = 30;`<br/>
				&nbsp;&nbsp;&nbsp;&nbsp; `sellPrice = 10;`<br/>
			`};`<br/>
In this way, at the beginning of the mission, the item 'itemMap' will cost 30 and will be sellable at 10.
Now, let's suppose we want to change the buy price of the item 'itemMap' to 50, nothing easier: <br/>

`1 - Item Classname <String>`<br/>
`2 - New Price <Int>`<br/>
`3 - Buy or Sell price? <Binary> <0 - Buy | 1 - Sell>`<br/>

`["itemMap",50,0] call ServerModules_fnc_updateItemprice;`

Our item will now cost 50, edits will be broadcasted to all players, so be careful while using this function.