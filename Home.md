Welcome, 

this project is an incomplete implementation of classical game battleship. ıt only implements board logic as exposed by api. Api is deployed on azure:  
https://battleship20210316115224.azurewebsites.net/

Auto-generated swagger file is at sources folder. 

Sample usage:

Get New board: 
--------------

curl -X GET https://battleship20210316115224.azurewebsites.net/battleshipapi/GetNewBoard -H  "accept: text/plain" -d ""

returned id: c7ee5461-ed7e-49a4-b309-11de9827b4d3

Getboard: 
---------

curl -X POST "https://battleship20210316115224.azurewebsites.net/battleshipapi/GetBoard?boardId=c7ee5461-ed7e-49a4-b309-11de9827b4d3" -H  "accept: text/plain" -d ""


AddShipToBoard:
---------------

Place ship on board. 
It is vertical placed, length=2 ship at position (3,3)

curl -X POST "https://battleship20210316115224.azurewebsites.net/battleshipapi/AddShipToBoard?boardId=c7ee5461-ed7e-49a4-b309-11de9827b4d3&row=3&col=3&shipLength=2&alignVertical=true" -H  "accept: text/plain" -d ""

response: {"success":true,"message":"Ship placed."}

Attack:
------

Attack at position (3,3). 

 curl -X POST "https://battleship20210316115224.azurewebsites.net/BattleShipApi/Attack?boardId=c7ee5461-ed7e-49a4-b309-11de9827b4d3&row=3&col=3" -H  "accept: text/plain" -d ""

 {"hitted":true,"success":true,"message":"Bombing attack occurred at position (3,3).\n Bomb hitted a ship!\n"}

Attack at position (4,3) to sink the ship. 

 
 curl -X POST "https://battleship20210316115224.azurewebsites.net/BattleShipApi/Attack?boardId=c7ee5461-ed7e-49a4-b309-11de9827b4d3&row=4&col=3" -H  "accept: text/plain" -d ""
response: 
{"hitted":true,"success":true,"message":"Bombing attack occurred at position (4,3).\n Bomb hitted a ship!\nA ship sinked! Sinked ship details:\nstart position:(3,3), length:2"}

Latest board state: 
-------------------

curl -X POST "https://battleship20210316115224.azurewebsites.net/battleshipapi/GetBoard?boardId=c7ee5461-ed7e-49a4-b309-11de9827b4d3" -H  "accept: text/plain" -d ""

response:
"{\"BoardId\":\"c7ee5461-ed7e-49a4-b309-11de9827b4d3\",\"Squares\":[[null,null,null,null,null,null,null,null,null,null,null],[null,null,null,null,null,null,null,null,null,null,null],[null,null,null,null,null,null,null,null,null,null,null],[null,null,null,{\"Bombed\":true,\"Hitted\":true,\"ContainsShip\":true,\"ShipOnTheSquare\":{\"PosX\":3,\"PosY\":3,\"ShipLength\":2,\"Alignment\":1,\"Sinked\":true,\"PositionsPlaced\":[{\"Item1\":3,\"Item2\":3},{\"Item1\":4,\"Item2\":3}]}},null,null,null,null,null,null,null],[null,null,null,{\"Bombed\":true,\"Hitted\":true,\"ContainsShip\":true,\"ShipOnTheSquare\":{\"PosX\":3,\"PosY\":3,\"ShipLength\":2,\"Alignment\":1,\"Sinked\":true,\"PositionsPlaced\":[{\"Item1\":3,\"Item2\":3},{\"Item1\":4,\"Item2\":3}]}},null,null,null,null,null,null,null],[null,null,null,null,null,null,null,null,null,null,null],[null,null,null,null,null,null,null,null,null,null,null],[null,null,null,null,null,null,null,null,null,null,null],[null,null,null,null,null,null,null,null,null,null,null],[null,null,null,null,null,null,null,null,null,null,null],[null,null,null,null,null,null,null,null,null,null,null]],\"FloatingShips\":[],\"SinkedShips\":[]}" 


