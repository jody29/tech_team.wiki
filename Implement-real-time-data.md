## Socket.io
> Socket.IO enables real-time, bidirectional and event-based communication.
It works on every platform, browser or device, focusing equally on reliability and speed.

![image](https://user-images.githubusercontent.com/66092262/112726659-eb09a200-8f1e-11eb-843c-294913c0e0ec.png)

With sockets, when the server receives a new message it will send it to the client and notify them, bypassing the need to send requests between client and server. This means that when the client receives a new message, it will automatically showcase the message without having to reload the client.

Socket.IO is composed of two parts:
* A server that integrates with (or mounts on) the Node.JS HTTP Server socket.io
* A client library that loads on the browser side socket.io-client

## How did we implemented this in our application?
We wanted to create a chat function in our application, so that users can communicate in real-time with each other. We did this by using the socket.io module and library.  

We started by making a `websocket.js` file. In this file we made the socket server.

### Defining the variables for the socket
```js
const server = require('http').Server(app)
const io = require('socket.io')(server)
```

### Starting the socket when there is a connection
```js
io.on('connection', (socket) => {
        socket.username = 'Anonymous' // Username for the socket library

        socket.on('new_message', async (data) => { // When someone sends a message, the socket will start this async function
            try {
                if (data.message == '') return
                await dbObject.collection('chats').updateOne( // This will store the message into the database
                    { chatNumber: parseInt(data.chatId) },
                    {
                        $push: {
                            messages: {
                                message: data.message,
                                userId: data.userId,
                                date: dateFormat(data.date, 'chatFormat'),
                            },
                        },
                    }
                )

                io.sockets.emit('new_message', { // This will make sure that the message will be send real-time
                    message: data.message,
                    username: data.username,
                    date: dateFormat(data.date, 'chatFormat'),
                })
            } catch (err) {
                console.log('het ging fout!')
            }
        })

        socket.on('typing', (data) => { // This will make sure that the user can see that his match is typing
            socket.broadcast.emit('typing', { username: data.username })
        })
    })
```

### sources

**Socket + MongoDB** <br>
Eze, E. S. (2019, 1 maart). How to Build a Real-time Chat App With NodeJS, Socket.IO, and MongoDB. DEV Community. https://dev.to/rexeze/how-to-build-a-real-time-chat-app-with-nodejs-socketio-and-mongodb-2kho