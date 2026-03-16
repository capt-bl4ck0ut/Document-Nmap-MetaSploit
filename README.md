# Document-Nmap-MetaSploit
# NMAP
## Quét một địa chỉ IP hoặc tên miền
Lệnh cơ bản để quét một HOST, lệnh này sẽ quét các cổng phổ biến trên host để kiểm tra trạng thái mở đóng được lọc
```nmap
nmap <IP>
Thử với nmap 8.8.8.8
```
<img width="1919" height="662" alt="image" src="https://github.com/user-attachments/assets/a428eb3e-1ba1-4b36-9c1f-ede3de121158" />
Trong ví dụ này sẽ thử sử dụng IP 8.8.8.8 của google, kết quả cho thấy dịch vụ chỉ mở các cổng cần thiết cho chức năng: DNS (53) và HTTPS (443).
## Quét nhiều HOST
Để quét nhiều thiết bị trong một dải mạng
```nmap
nmap 192.168.1.0/24
```
Lệnh này sẽ quét tất cả các địa chhir IP trong dải `192.168.1.0 - 192.168.1.255`
## Quét cổng cụ thể
```nmap
nmap -p <Port> <IP>
nmap -p 2000 192.168.1.1
```
## Quét hệ điều hành và phiên bản dịch vụ
Để phát hiện phiên bản và dịch vụ chạy trên host
```nmap
nmap -O -sV <IP>
nmap -O -sV 192.168.1.1
-O : Phát hiện hệ điếu hành
-sV: Pát iện phiên bản dịch vụ
```
## Quét nhanh hơn sử đụng
```nmap
nmap -F <IP>
nmap -F 8.8.8.8
Tùy chọn -F để quét nhanh hơn
```
## Quét tàng hình
Để quét mà không bị phát hiện dễ dàng:
```nmap
nmap -sS <IP>
Tùy chọn -sS sử dụng kỹ thuật SYN scan, giúp giảm khả năng bị ghi nhận bởi hệ thống giám sát.
```
## Chỉ kiểm tra HOST còn sống
```nmap
nmap -sn 8.8.8.8/24
```
## Trộn IP thật với 10 IP giả để làm rối log Admin
```nmap
nmap -D RND:10 vku.udn.vn
```
## Chạy bộ Script check CVE
```nmap
nmap --script vuln target.com
```
## Kiểm tra default creds, weak pass
```nmap
nmap --script "auth" target.com
```
# MetaSploit

