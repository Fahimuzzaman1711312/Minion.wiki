# Title: Administration 
**Actor:** Admin
<br>
### Scenario:

* User has to put his/her `Email`/`Username `and `Password` in the given format.
* If the data matches the system will permit the user to `login.`
* If the data `doesn’t match`, the system will show in display to the user that his/her input  doesn’t match with the `registered data`. 
* User will get a option to change his/her password by clicking `Forgot Password `.

### Exception:

* Too many server request are not controllable for the server.
* Too much user at a same time can cause server traffic.
* User Input error.

### Precondition:

* Users can read and write `English`.
* Users have devices that support `Internet service`.
* Users have Internet connection by `GPRS` or `WIFI`.
* Users are familiar with `web browsing` and can interact with `website`.

### Post condition:

* **Successful:** User can `login` their `accounts`.
* **Unsuccessful:** User can’t login  and showing `error` message and ask for rechecking `Email`/`Username` and `Password ` please. 
* **Exception :** Stay in the `same page `if possible.
