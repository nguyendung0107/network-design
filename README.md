## 📌 Giới thiệu
Dự án thiết kế và triển khai hệ thống mạng cho trụ sở mới của công ty 
Mục tiêu: xây dựng hạ tầng mạng **ổn định, bảo mật, dễ mở rộng**,

## 🏢 Kiến trúc mạng
Áp dụng mô hình **Thiết kế Mạng Phân cấp (Hierarchical Network Design)**:
- **Core Layer**: Router kết nối Internet, chạy OSPF để quảng bá tuyến.
- **Distribution Layer**: Switch Layer 3 định tuyến liên VLAN (SVI).
- **Access Layer**: Switch Layer 2 cho từng tầng, kết nối PC, máy in, Access Point.

## 🗂️ Phân chia VLAN & Subnet
Mỗi phòng ban có VLAN và subnet riêng:
- VLAN 10: management – `192.168.10.0/26`
- VLAN 20: Research – `192.168.10.64/26`
- VLAN 30: Human resource – `192.168.10.128/26`
- VLAN 40: marketing – `192.168.10.192/26`
- VLAN 50: accounting – `192.168.11.0/26`
- VLAN 60: finance – `192.168.11.64/26`
- VLAN 70: logistic and store – `192.168.11.128/26`
- VLAN 80: customer care – `192.168.11.192/26`
- VLAN 90: guest area – `192.168.12.0/26`
- VLAN 100: administration – `192.168.12.64/27`
- VLAN 110: ICT – `192.168.12.128/26`
- VLAN 120: IT – `192.168.12.192/27`

> Mỗi subnet hỗ trợ ~60 host (có dây + Wi-Fi).  
> Địa chỉ IP được cấp phát tự động qua DHCP Server đặt tại phòng máy chủ.
## ⚙️ Các bước triển khai 
1. **Triển khai trên Cisco Packet Tracer / GNS3**:
   - CÀI ĐẶT CƠ BẢN TẤT CẢ CÁC THIẾT BỊ + SSH TRÊN ROUTER VÀ SWITCH
   - CHỈ ĐỊNH TẤT CẢ VLAN CỘNG VỚI TẤT CẢ CỔNG TRUY CẬP VÀ CỔNG TRUNK
   - BẢO MẬT CỔNG CHUYỂN ĐỔI CỦA 12 SWITCH
   - MẠNG CON VÀ ĐỊA CHỈ IP
   - OSPF TRÊN ROUTER VÀ 13 SWITCH
   - ĐỊA CHỈ TĨNH CHO CÁC THIẾT BỊ SERVER
   - CẤU HÌNH DHCP SERVER, DNS SERVER, HTTPS SERVER
   - ĐỊNH TUYẾN INTER-VLAN TRÊN 13 SWITCH VỚI ĐỊA CHỈ IP DHCP HỖ TRỢ
   - CẤU HÌNH MẠNG KHÔNG DÂY 
   - XÁC MINH VÀ KIỂM TRA CẤU HÌNH

## 🌐 Dịch vụ mạng
- **DHCP Server**: cấp phát IP động cho tất cả thiết bị đầu cuối.
- **DNS Server**: phân giải tên miền nội bộ.
- **HTTP Server**: cung cấp dịch vụ web.
- **Mail Server**: SMTP/POP3, hỗ trợ gửi nhận email nội bộ.
- **WLAN**: Access Point cho mỗi phòng ban, VLAN riêng cho Guest Wi-Fi.

## 🔐 Bảo mật
- **SSH**: cấu hình trên tất cả router, sw layer3, sw layer2 để quản trị từ xa.
- **Port-Security**: bật chế độ `sticky` để ghi nhận MAC, violation mode = `shutdown`.
- **Cấu hình cơ bản**:
  - Hostname cho từng thiết bị
  - Mật khẩu Line Console & Enable
  - Banner cảnh báo truy cập
  - Tắt domain lookup
  - Mã hóa tất cả mật khẩu

## ⚙️ Công nghệ triển khai
- Cisco Packet Tracer (mô phỏng)
- Thiết kế mạng phân cấp
- VLAN & Inter-VLAN Routing (SVI)
- Subnetting IPv4
- DHCP chuyên dụng
- OSPF định tuyến động
- SSH bảo mật truy cập
- WLAN cho từng phòng ban
- Port-Security trên switch

## ✅ Kiểm thử
- Ping giữa các VLAN → thành công
- Truy cập web nội bộ qua HTTP Server
- Gửi/nhận email qua Mail Server
- Thiết bị đầu cuối nhận IP động từ DHCP
- Quản trị router qua SSH

---


