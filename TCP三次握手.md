1. **客户端发送 SYN**  
   - 客户端处于 `CLOSED` 状态，主动发起连接请求，进入 `SYN-SENT` 状态。  
   - 发送 `SYN=1, seq=x`（x 是初始序列号）给服务器。  

2. **服务器响应 SYN-ACK**  
   - 服务器处于 `LISTEN` 状态，收到客户端的 `SYN` 请求后，进入 `SYN-RCVD` 状态。  
   - 服务器回应 `SYN=1, ACK=1, seq=y, ack=x+1`（y 是服务器的初始序列号，ack=x+1 确认客户端的 SYN）。  

3. **客户端发送 ACK，连接建立**  
   - 客户端收到服务器的 `SYN-ACK` 后，进入 `ESTABLISHED` 状态。  
   - 发送 `ACK=1, seq=x+1, ack=y+1` 给服务器，表示确认连接。  
   - 服务器收到 ACK 后，也进入 `ESTABLISHED` 状态，三次握手完成，双方可以开始数据传输。  

<img width="794" alt="image" src="https://github.com/user-attachments/assets/36d6ed8b-100e-42c1-9ac2-7b9485c6b328" />