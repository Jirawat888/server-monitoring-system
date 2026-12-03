# ระบบตรวจสอบสถานะเซิร์ฟเวอร์ (Server Status Monitor)

ระบบสำหรับตรวจสอบสถานะการเชื่อมต่อของเซิร์ฟเวอร์แบบ Real-time

## สมาชิกผู้พัฒนา
- นายจิรวัฒน์ ชมภู(รหัสนักศึกษา 6814952008)

## วิธีการติดตั้งและรันระบบ
1. Clone repository นี้ไปยังเครื่องคอมพิวเตอร์ของคุณ
2. ตั้งค่าเซิร์ฟเวอร์ที่ต้องการทดสอบใน `config/servers.json`
3. รันคำสั่ง:
   ```bash
   docker-compose up -d
ผลการทดสอบการทำงาน
ภาพแสดงสถานะระบบตอนปกติ (Online)
<img width="1919" height="1079" alt="serveronline" src="https://github.com/user-attachments/assets/6fe8f141-eeae-48b9-a555-62963eb59ff2" />

ภาพแสดงสถานะระบบตอนจำลองการล่ม (Offline)
<img width="1916" height="1075" alt="serveroffline" src="https://github.com/user-attachments/assets/71098f2f-6c5a-4b08-856e-6ff48df421be" />
