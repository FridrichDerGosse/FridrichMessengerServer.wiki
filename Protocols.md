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



<br><br><br>
## example message
```json
{
    "type": "send_message",
    "chat_id": 1,
    "content": "Hello World!",
}
```