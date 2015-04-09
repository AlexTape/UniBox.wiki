
The UniBox Server is implementing different type of messages.
```java
    public enum MessageType {

        /** The chat. */
        CHAT,

        /** The error. */
        ERROR,

        /** The game. */
        GAME,

        /** The system. */
        SYSTEM
    }
```
Each message type has it´s own prediction. The following routes are able to deliver different kinds of messages around the registered clients. Please read carefully if you want to deliver messages beside the default messaging functions derived by the Client API or overwrite the default functionality of the frontend javascript app.

### Asynchron long polling routes

```
Type:        GET
URL:         /Communicator
Parameter:   -
Output:      text/html
```
This request delivers a long polling http response to receive **plain** messages.

```
Type:        GET
URL:         /Communicator/JavaScript
Parameter:   -
Output:      text/html
```
This request delivers a long polling http response to receive **javascript** messages. **GAME Message will not delivered via this route**.

```
Type:        GET
URL:         /Communicator/Serial
Parameter:   -
Output:      text/html
```
This request delivers a long polling http response to receive **serialized object** messages. **CHAT Messages will not delivered via this route**.

### Messaging routes

```
Type:        POST
URL:         /Communicator
Parameter:   action=[connect|post]&message=[STRING]
Output:      text/html
```
This request is able to promote a new user with action=connect as a SYSTEM Message (e.g. User XY joined..). Furthermore this route is used to inject new messages with the action=post parameter. The concrete message content will be specified within the message parameter value. If anything went wrong you will get a 422 Http-State. **PLAIN Messages are currently not forwareded to any client**.

```
Type:        POST
URL:         /Communicator/JavaScript
Parameter:   action=[connect|post]&message=[STRING]
Output:      text/html
```
This request is able to promote a new user with action=connect as a SYSTEM Message (e.g. User XY joined..). Furthermore this route is used to inject new messages with the action=post parameter. The concrete message content will be specified within the message parameter value. If anything went wrong you will get a 422 Http-State. **JavaScript Messages are forwarded as CHAT Messages**.

```
Type:        POST
URL:         /Communicator/Serial
Parameter:   action=[connect|post]&message=[STRING]
Output:      text/html
```
This request is able to promote a new user with action=connect as a SYSTEM Message (e.g. User XY joined..). Furthermore this route is used to inject new messages with the action=post parameter. The concrete message content will be specified within the message parameter value. If anything went wrong you will get a 422 Http-State. **Serial Messages can be forwarded as different types, like CHAT, ERROR, GAME or SYSTEM Messages**.