# ShopSystem

## Description
ShopSystem module is highly customizable and allows players to buy both physical(Vehicles and furnitures) and virtual items(Arma Items). Starting from 6.0.0, the module supports real time prices updating,useful for implementing dynamic economies.

------------

## How to create a new shop?


Shops can be create both using configs (Which are well commented and easy to understand) and the Eden Editor.
This means that you'll be able to extract premade compositions, or share yours, for easing the process of adding new shops to the map.

Let's see a bit the variables structure of a shop object:



### Physical Shops

##### Variables:

! Make sure to set those variables with setVariable command ! <br>
`object setVariable ['shopSystemShop',[["MyClassName",20,1]],[["MyClassName",5,1]],true]`<br>

! Make sure to make those variables global !
* buyableThing --> [_className,_price,_type] <br>
  &nbsp;&nbsp;&nbsp;&nbsp; _className --> Class of the item `<String>` <br>
  &nbsp;&nbsp;&nbsp;&nbsp; _price --> Price of the item `<Int>` <br>
  &nbsp;&nbsp;&nbsp;&nbsp; _type --> Item's type `<Int>`  <br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  &nbsp;&nbsp;&nbsp;&nbsp;     	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0 - Vehicle <br>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  &nbsp;&nbsp;&nbsp;&nbsp;     	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1 - Virtual Item <br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  &nbsp;&nbsp;&nbsp;&nbsp;     	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2 - Physical Item (Furnitures) <br>
  
* MethLab  `<Bool>` `(object setVariable ['methLab',true,true])`

You can download [this custom composition](http://filecloud.io/anef8rh23) for a few examples on how to setup properly a physical shop. (In this composition we do have a fishing nets sale)

  
### Virtual Shop 
##### Variables:
! Make sure to set those variables with setVariable command ! <br>
`object setVariable ['shopSystemShop',[["MyClassName",20,1]],[["MyClassName",5,1]],true]`<br>

! Make sure to make those variables global !<br>
* shopSystemShop --> [_shopName,_buyItems,_sellItems] <br>
  &nbsp;&nbsp;&nbsp;&nbsp; _shopName --> Shop's name `<String>` <br>
  &nbsp;&nbsp;&nbsp;&nbsp; _buyItems --> Buyable Items list `<Multi Dimensional Array>` <br>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  &nbsp;&nbsp;&nbsp;&nbsp;     	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`[["className", BUYprice], ["className1", BUYprice], ["className2", BUYprice]]`  <br>
     &nbsp;&nbsp;&nbsp;&nbsp; _sellItems --> Soldable Items list `<Multi Dimensional Array>` <br>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;     	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`[["className", sellPrice], ["className1", sellPrice], ["className2", sellPrice]]`  <br> 
 
* policeStation --> Is this shop a police station? `<Bool>`   
* medicStation --> Is this shop only for medics?`<Bool>`

You can download [this custom composition](http://filecloud.io/2ow85zser) for a few examples on how to setup properly a virtual shop.


## Dynamic Prices : What can I do?
