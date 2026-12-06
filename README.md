# Sliding-Window-Protocol
# Name : ARUNACHALAM M
# Reg no : 212225230019
## AIM
## ALGORITHM:
1. Start the program.
2. Get the frame size from the user
3. To create the frame based on the user request.
4. To send frames to server from the client side.
5. If your frames reach the server it will send ACK signal to client
6. Stop the Program
## PROGRAM
# server.py
```


import socket

s = socket.socket()
s.bind(('localhost', 8000))
s.listen(5)

c, addr = s.accept()

size = int(input("Enter number of frames to send: "))
l = list(range(size))

w = int(input("Enter Window Size: "))

st = 0
i = 0

while i < len(l):
    st += w
    c.send(str(l[i:st]).encode())

    ack = c.recv(1024).decode()

    if ack:
        print(ack)

    i += w

c.send("END".encode())

c.close()
s.close()

```
# client.py
```


import socket

s = socket.socket()
s.connect(('localhost', 8000))

while True:
    data = s.recv(1024).decode()

    if data == "END":
        break

    print(data)

    s.send("Acknowledgement received from the server".encode())

s.close()
```
## OUPUT

<img width="1910" height="1078" alt="image" src="https://github.com/user-attachments/assets/fd1b21c0-07cf-44a3-a620-46613936f939" />

## RESULT
Thus, python program to perform stop and wait protocol was successfully executed
