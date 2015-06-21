<hr\>
### 1. Capabilities & Risks 

| * | Capabilities  |      Description      | Risks |
|---| ------------- | ----------------------| ----- |    
|1| Login | user login - user has to create an account  | must build solid account authentication  |
|2| Register | before loging in user must register unique id and userID | user trys to create same account more then once or two users try to register the same username or password  | 
|3| add  | add item to barter account  | make sure every item in user account is legitimate   |
|4| edit | edit item to in user account    | "  |       
|5| remove | delete item from account    | make sure item is removed from database completley |    
|6| negotiate for item | user can click "negotiate" on an item he wants to barter   | user must authorize the barter pre to the negtiations in order to avoid spam and non-realistic barters (such as a tv for a gum) |
<hr\>
#### 2. Deployment Diagrams 
[Deployment Diagrams](https://www.dropbox.com/s/p6fcj7brw2w5152/deployment.pdf?dl=0) 
<hr\>
### 3. CRC Cards & Class/Object 
[CRC cards](https://www.dropbox.com/s/67cvzbgbmwgfaz3/CRC%20cards.pdf?dl=0)
<br> 
[Class/Object Diagrams](https://www.dropbox.com/s/d6ilwpd0szf5neq/CRC%20calass.pdf?dl=0) 
<hr\>
### 4. Sequence Diagrams 
[Sequence Diagrams](https://www.dropbox.com/s/ttcqxsz1mk1ddc1/Sequence%20Diagrams.png?dl=0)  
<br>  
<hr\>
### 5. Persistence 
[Persistence Diagram](https://www.dropbox.com/s/6fd6svozryiphza/Persistence%20Diagram.pdf?dl=0) 
<hr\>
### 6. Non Functional Requirements
1. a user must be logged in in order to bid / watch list / edit / search
2. communication between users - massages will be sent between users when taking part in a bid
3. a trasaction will connect two users and their selected items 
4. a user will be able to choose more then one item to bid another users item
<br>
<hr\>
### 7. Risks Management  

| * | Capabilities  |      Description      | Risks |
|---| ------------- | ----------------------| ----- |    
|1| Login | user login - user has to create an account  | must build solid account authentication  |
|2| Register | before loging in user must register unique id and userID | user trys to create same account more then once or two users try to register the same username or password  | 
|3| add  | add item to barter account  | make sure every item in user account is legitimate   |
|4| edit | edit item to in user account    | "  |       
|5| remove | delete item from account    | make sure item is removed from database completley |    
|6| negotiate for item | user can click "negotiate" on an item he wants to barter   | user must authorize the barter pre to the negtiations in order to avoid spam and non-realistic barters (such as a tv for a gum) |


| * | Risk  | risk to project | chance of risk actually accouring | measures taken | action in case of risk accouring |
|---| ----- | --------------- | --------------------------------- | -------------- |---------------------- |    
|1| a user bid on an non existing item  |  2   |    1     |   user massage system      |     users will communicate via massages to insure that the current item is valid                  |
|2| invalid user details | 1  | 1  | strict user authentication  | user will be forced to create a valid user account  | 
|3| user sells fictitious items | 3 | 1  | users can send complaints go admin | admin can block or remove the user |
<hr\>
### 8. User Manual 
[User Manual](https://github.com/AlkobiAviram/BarteRoom/wiki/user-manual) 
<hr\>
### 9. SDS -BarteRoom Reviews
 1. Ploni_1 (Project X) [Review](link)
<br/>
 2. Ploni_2 (Project X) [Review](link)
<br/>
 3. Ploni_3 (Project X) [Review](link)
<br/>
 4. Ploni_4 (Project X) [Review](link)
<br/>
 5. Ploni_5 (Project X) [Review](link)
<hr\>