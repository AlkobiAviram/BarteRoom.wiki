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
[Deployment Diagrams](https://www.dropbox.com/s/m0uw6fqs1qanhm9/deployment.doc.odt?dl=0) 
<hr\>
### 3. CRC Cards & Class/Object 
[CRC Cards](a.jpg) 
<br> 
[ Class/Object Diagrams](a.jpg) 
<hr\>
### 4. Sequence Diagrams 
[Possible post-budget creation scenarios](a.jpg)  
<br> 
[Registration or signing in with Google service scenario](a.jpg) 
<hr\>
### 5. Persistence 
[Persistence Diagram](a.jpg) 
<hr\>
### 6. Non Functional Requirements
There are no non-functional requirements at this stage.
<br>
<hr\>
### 7. Risks Management 
| Risks  |The severity of the impact on the project  | Probability that the risk will occur |What steps will performed lowering risk |If the risk is realized | 
| --- | ------------- | ----------------------| ----- | ----| 
| Spam Bots | Spam bots that submit garbage values to the database (Google's Datastore) and corrupt the authenticity of the data (Global statistics won't be as accurate)| The probability for this risk to occur is a function of the exposure the service gets | A captcha on the registration page and an additional captcha that will appear on the entry submission form after a user have submitted several entries in an improbable timeframe| Find the offending users and remove all their entries from the database| 
|Denial of Service | Overload the website with requests that cause the website to work slowly or not at all|As mentioned above, the probability is a function of the exposure and success level of the service| Using CDN services such as Cloudflare to help mitigate the attacks | Once a DoS attack has been identified, the CDN will be turned on to help mitigate the attack|   
|Brute Force Attacks | Hack a Budgeteer account by brute forcing the password and tamper with the data|Depends on the will of the person to get the information| After 2 failed login attempts a captcha will be added to the login page| Reset the user's password, send it to his mail, and block attacker |   
<hr\>
### 8. User Manual 
[User Manual](https://github.com/itai-m/BudgetBuddy/wiki/User-Manual) 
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