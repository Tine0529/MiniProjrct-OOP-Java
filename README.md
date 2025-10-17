💻 Fakebook App — Java Swing Login & Register System
📘 รายละเอียดโปรเจกต์

Fakebook App เป็นโปรแกรม GUI ที่สร้างด้วยภาษา Java (Swing Framework)
มีระบบ Login / Register ที่บันทึกข้อมูลผู้ใช้ลงในไฟล์ users.txt
พร้อมการตรวจสอบความถูกต้องของข้อมูล เช่น ความปลอดภัยของรหัสผ่านและรูปแบบอีเมล

🧩 ฟีเจอร์หลัก (Features)

🔹 หน้าหลัก (Main Login GUI)

แสดงหน้าล็อกอินที่มีช่องกรอก Username และ Password
ปุ่ม Login → ตรวจสอบข้อมูลจากไฟล์ users.txt
ปุ่ม Register → เปิดหน้าต่างสมัครสมาชิกใหม่
แสดงข้อความแจ้งเตือนกรณีล็อกอินไม่สำเร็จ

🔹 หน้าสมัครสมาชิก (Register Window)

กรอกข้อมูล Username, Password, Gmail
ตรวจสอบว่า Username ไม่ซ้ำกับในไฟล์
ตรวจสอบความปลอดภัยของรหัสผ่าน เช่น
ต้องมีตัวพิมพ์ใหญ่, ตัวพิมพ์เล็ก, ตัวเลข, และอักขระพิเศษ
ตรวจสอบอีเมลต้องลงท้ายด้วย @gmail.com
เมื่อข้อมูลถูกต้องจะบันทึกลงใน users.txt และแสดงข้อความ “Register Successful!”

🔹 การบันทึกข้อมูลผู้ใช้

ข้อมูลผู้ใช้จะถูกเก็บในไฟล์ users.txt ในรูปแบบ
username,password,gmail

🔹 หลังจาก Login สำเร็จ
ระบบจะเปลี่ยนหน้าจอเป็นข้อความ
Successfully logged in!!

🧠 โครงสร้างไฟล์
📁 FakebookApp/
├── FakebookApp.java        # main class พร้อมระบบ Login
├── RegisterWindow.java     # class สำหรับหน้าต่างสมัครสมาชิก
└── users.txt               # ไฟล์เก็บข้อมูลผู้ใช้ (จะถูกสร้างอัตโนมัติ)

⚙️ เทคโนโลยีที่ใช้
ภาษา: Java
GUI Framework: Swing
File Handling: FileReader, BufferedReader, FileWriter, BufferedWriter
Validation: Regular Expression (regex)

🚀 วิธีรันโปรแกรม
เปิดโปรแกรมใน IDE เช่น IntelliJ IDEA, Eclipse หรือ VS Code
สร้างไฟล์ FakebookApp.java และ RegisterWindow.java (หรือรวมไว้ในไฟล์เดียวได้ตามตัวอย่าง)

รันโปรแกรมโดยใช้คำสั่ง
javac FakebookApp.java
java FakebookApp


หน้าต่าง Fakebook App จะปรากฏขึ้น
📋 ตัวอย่างผลลัพธ์
🪪 หน้าล็อกอิน
Username: [________]
Password: [________]
[Register]  [Login]


หากล็อกอินสำเร็จ → “Successfully logged in!!”
📝 หน้าสมัครสมาชิก
ตรวจสอบความถูกต้องของรหัสผ่านและ Gmail ก่อนบันทึก
🧑‍💻 สรุปแนวคิดที่ใช้
โปรเจกต์นี้แสดงถึงความเข้าใจในเรื่อง
การสร้าง GUI ด้วย Swing
การจัดการข้อมูลผู้ใช้ผ่าน ไฟล์ข้อความ (File I/O)
การตรวจสอบความถูกต้องของข้อมูล (Input Validation)
การใช้ OOP (Object-Oriented Programming) ในการแยกหน้าต่างและโครงสร้างโปรแกรม
