# 2c.SIMULATING ARP /RARP PROTOCOLS
## AIM
To write a python program for simulating ARP protocols using TCP.
## ALGORITHM:
## Client:
1. Start the program
2. Using socket connection is established between client and server.
3. Get the IP address to be converted into MAC address.
4. Send this IP address to server.
5. Server returns the MAC address to client.
## Server:
1. Start the program
2. Accept the socket which is created by the client.
3. Server maintains the table in which IP and corresponding MAC addresses are
stored.
4. Read the IP address which is send by the client.
5. Map the IP address with its MAC address and return the MAC address to client.
P
## PROGRAM - ARP
## SimpleServer.py:
```
import socket
s=socket.socket()
s.bind(('localhost',8000))
s.listen(5)
c, addr=s.accept()
address={"165.165.80.80":"6A:08:AA:C2", "165.165.79.1":"8A:BC:E3:FA"};
while True:
    ip=c.recv(1024).decode()
    try:
        c.send(address[ip].encode())
    except KeyError:
        c.send("Not Found".encode())
```
## SimpleClient.py:
```
import socket
s=socket.socket()
s.connect(('localhost',8000))
while True:
    ip=input("Enter logical Address : ")
    s.send(ip.encode())
    print("MAC Address", s.recv(1024).decode())
```



## OUPUT - ARP
## Server:
<img width="1443" height="207" alt="694375375-e6b6fe6e-cd8c-440a-b56a-7092a99ba801" src="https://github.com/user-attachments/assets/365c3215-e0a0-4a9a-81ae-d1abf1803a9d" />

## Client:
<img width="1428" height="257" alt="694375795-d8444808-3fbe-4204-9ea7-82fc477fbf42" src="https://github.com/user-attachments/assets/0a25d177-e02c-4944-aed3-6c0d7a1c71b2" />

## PROGRAM - RARP
## Server:
```
import socket
s=socket.socket()
s.bind(('localhost',9000))
s.listen(5)
c, addr=s.accept()
address={"6A:08:AA:C2":"192.168.1.100", "8A:BC:E3:FA":"192.168.1.99"};
while True:
    ip=c.recv(1024).decode()
    try:
        c. send(address[ip].encode())
    except KeyError:
        c.send("Not Found".encode())
```
## Client:
```
import socket
s=socket.socket()
s.connect(('localhost',9000))
while True:
    ip=input("Enter MAC Address : ")
    s.send(ip.encode())
    print("Logical Address", s.recv(1024).decode())
```

## OUPUT -RARP
## Server.py
<img width="1046" height="116" alt="695656973-0953170d-004a-403e-8c98-63cfba7e015d" src="https://github.com/user-attachments/assets/22520284-53a5-404c-81bf-bf9a97523268" />
## Client.py
<img width="1040" height="175" alt="695657351-295cad96-c9a7-418e-a895-0022da420fd6" src="https://github.com/user-attachments/assets/ff2db8ce-e4bf-4671-846e-27e05fc055e7" />



## RESULT
Thus, the python program for simulating ARP protocols using TCP was successfully 
executed.
