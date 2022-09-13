# Message Structure
The base message is a dictionary with a few given values. For each request, those values will be different, although one key is **always** needed: <br>

## type
The type briefly describes the purpose of the message, giving the server a better idea of how to treat it.
<br><br>
***
### - login
Log into an existing user account. <br>
**Requires**:
* `String` username
* `String` password

***
### - register
Create a new account. Note: usernames have to be unique. <br>
**Requires**:
* `String` username
* `String` password

***
### - get_users
Get a list off all registered users. Optional with filter. <br>
**Optional**:
* `String` keyword - results have to contain *keyword*

***
### - get_chats
Log into an existing user account. <br>




<br><br><br>
## example message
```json
{
    "type": "send_message",
    "chat_id": 1,
    "content": "Hello World!",
}
```