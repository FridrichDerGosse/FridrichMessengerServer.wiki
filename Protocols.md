# Message Structure
The base message is a dictionary with a few given values. For each request, those values will be different, although one key is **always** needed: <br>

## `type`
The type briefly describes the purpose of the message, giving the server a better idea of how to treat it. The type can be one of the following:
<br><br>
***
### `login`
Log into an existing user account. <br>
**Requires**:
* `String` username
* `String` password

**Returns**
* `Boolean` success
* (fail) `String` cause
* (fail) `String` details


***
### `register`
Create a new account. Note: usernames have to be unique. <br>
**Requires**:
* `String` username
* `String` password

**Returns**
* `Boolean` success
* (fail) `String` cause
* (fail) `String` details


***
### `create_chat`
Log into an existing user account. <br>

**Requires**:
* `String` name - How the chat should be named
* `List[Int]` user_ids - The ids of the users that should participate in that chat

**Returns**
* `Boolean` success
* (fail) `String` cause
* (fail) `String` details


***
### `get_chats`
Log into an existing user account. <br>

**Returns**
* `Boolean` success
* (success) `list[dict]` data
* (fail) `String` cause
* (fail) `String` details


***
### `send_message`
Log into an existing user account. <br>

**Requires**:
* `String` content - The actual message body
* `Integer` chat_id - The chat to post in

**Returns**
* `Boolean` success
* (fail) `String` cause
* (fail) `String` details


***
### `get_messages`
Log into an existing user account. <br>

**Requires**:
* `Integer` chat_id - The chat from where to get the messages

**Returns**
* `Boolean` success
* (success) `list[dict]` data
* (fail) `String` cause
* (fail) `String` details


***
### `user_lookup`
Get a users username and id from either of them. <br>

**Optional** (**ON OF THEM HAS TO BE GIVEN**):
* `Integer` id - The ID of the user you are searching for
* `String` username - The username of the user you are searching for

**Returns**
* `Boolean` success
* (success) `dict` data
* (fail) `String` cause
* (fail) `String` details


***
### `leave_chat`
Get a users username and id from either of them. <br>

**Optional** (**ON OF THEM HAS TO BE GIVEN**):
* `Integer` chat_id - The ID of chat you are trying to leave

**Returns**
* `Boolean` success
* (fail) `String` cause
* (fail) `String` details


<br><br><br>
## Example message
### Request
```json
{
    "type": "send_message",
    "chat_id": 1,
    "content": "Hello World!"
}
```
### Answer
```json
{
    "success": true
}
```
