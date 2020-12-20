# Title: Administration 
**Actor:** Admin
<br>
### Scenario:

* User has to put his/her `Email`/`Username `and `Password` in the given format.
* If the data matches the system will permit the user to `login.`
* If the data `doesn’t match`, the system will show in display to the user that his/her input  doesn’t match with the `registered data`. 
* User will get a option to change his/her password by clicking `Forgot Password `.

### Exception:

* Too `many server request` are not controllable for the server.
* Too much user at a same time can cause `server traffic`.
* User `Input error`.

### Precondition:

* Admin can read and write `English`.
* Admin has devices that support `Internet service`.
* Admin has Internet connection by `GPRS` or `WIFI`.
* Admin is familiar with `web browsing` and can interact with `website`.

### Post condition:

* **Successful:** User can `login` their `accounts`.
* **Unsuccessful:** User can’t login  and showing `error` message and ask for rechecking `Email`/`Username` and `Password ` please. 
* **Exception :** Stay in the `same page `if possible.

***

# Title: Driver Service
**Actor:**   User/ Driver 
### Scenario: 

* User has to choose acting as a `Client (Himself) or Driver` option.
* User has put his/her `name, age, blood group, NID number/Passport number/Birth Certificate number, contact number, email id and location` for getting their desire services.
* Client can view about the `Profile `of driver.
* Client can `post` on website for his/her `desire` driver .

### Exception:
* Too `many server reques`t is not controllable for the server.
* Too much user at a same time can cause `server traffic`.
* User Input `error`.

### Precondition:
* Users (Client/Driver) can read and write `English`.
* Users(Client/Driver) have devices that support `Internet service`.
* Users (Client/Driver)have Internet connection by `GPRS or WIFI`.
* Users (Client/Driver)are familiar with `web browsing`and can interact with website.
* Users(Client/Driver) have `registered` on the system.
* Users (Client/Driver)have to `log into the system `for posting or accepting for their service.


### Postcondition:

* **Successful:** Client/Driver can `post or accept` the job successfully.
* **Unsuccessful:** Due to server problem Client/Driver `can't post or accept` the job and showing `error` message and ask for rechecking `Email`/`Username` and `Password ` please.
* **Exception:** Stay in the `same page` if possible.
