# 2a_Stop_and_Wait_Protocol
## AIM 
To write a python program to perform stop and wait protocol
## ALGORITHM
1. Start the program.
2. Get the frame size from the user
3. To create the frame based on the user request.
4. To send frames to server from the client side.
5. If your frames reach the server it will send ACK signal to client
6. Stop the Program
## PROGRAM
### client.py
```python
import socket 
s=socket.socket() 
s.bind(('localhost',8000)) 
s.listen(5) 
c,addr=s.accept() 
while True: 
    i=input("Enter a data: ") 
    c.send(i.encode()) 
    ack=c.recv(1024).decode() 
    if ack: 
        print(ack) 
        continue 
    else: 
        c.close() 
        break 
```
### server.py
```python
import socket 
s=socket.socket() 
s.connect(('localhost',8000)) 
while True: 
    print(s.recv(1024).decode()) 
    s.send("Acknowledgement Recived".encode())
```

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/0458b995-911b-4cab-8d9a-ac9120b7d230" />

## OUTPUT
<img width="812" height="235" alt="image" src="https://github.com/user-attachments/assets/a57628df-6bf8-4662-813a-2ede2c9e6363" />
<img width="814" height="287" alt="image" src="https://github.com/user-attachments/assets/30b8ae42-7c5e-4f6c-abf0-0bed65836c91" />

## RESULT
Thus, python program to perform stop and wait protocol was successfully executed.
