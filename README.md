T-A-P

Thread • Async • Process

โปรเจกต์นี้จัดทำขึ้นเพื่อศึกษาและเปรียบเทียบการทำงานแบบ Concurrency และ Parallelism ในภาษา Python โดยใช้ 3 วิธีหลัก ได้แก่

🔹 Async (asynchronous programming)

🔹 Multithreading

🔹 Multiprocessing

เพื่อให้เห็นความแตกต่างของการทำงานในงานประเภทต่าง ๆ เช่น งานที่รอ I/O และงานที่ใช้ CPU หนัก ๆ

 โครงสร้างโปรเจกต์
T-A-P/
│
├── async_fetch.py        # ตัวอย่างการทำงานแบบ Async
├── download_thread.py    # ตัวอย่างการทำงานแบบ Thread
├── cpu_process_pool.py   # ตัวอย่างการทำงานแบบ Process
└── README.md

🔎 รายละเอียดแต่ละไฟล์
1️⃣ async_fetch.py

ใช้ asyncio สำหรับการทำงานแบบ Asynchronous
เหมาะกับงานที่เป็น I/O-bound เช่น:

เรียก API

ดาวน์โหลดข้อมูลจากเว็บ

อ่าน/เขียนไฟล์ที่ต้องรอเวลา

ข้อดี:

ใช้ทรัพยากรน้อย

ทำงานหลายอย่างพร้อมกันได้ดีในงานที่ต้อง “รอ”

2️⃣ download_thread.py

ใช้ threading สำหรับการทำงานแบบหลายเธรด

เหมาะกับ:

งาน I/O-bound

งานที่ต้องทำหลายอย่างพร้อมกันแต่ใช้หน่วยความจำร่วมกัน

ข้อดี:

เขียนง่าย

แชร์ข้อมูลกันได้ระหว่าง thread

ข้อจำกัด:

Python มี GIL (Global Interpreter Lock) ทำให้ไม่เหมาะกับงาน CPU หนัก ๆ

3️⃣ cpu_process_pool.py

ใช้ multiprocessing สำหรับการทำงานหลาย process

เหมาะกับ:

งานที่เป็น CPU-bound

งานคำนวณหนัก เช่น การประมวลผลข้อมูลจำนวนมาก

ข้อดี:

ทำงานขนานจริง (parallel)

ไม่ติดข้อจำกัด GIL

 วิธีการรันโปรแกรม

รันแต่ละไฟล์ด้วยคำสั่ง:

python async_fetch.py
python download_thread.py
python cpu_process_pool.py

 จุดประสงค์ของโปรเจกต์

ศึกษาความแตกต่างระหว่าง Async, Thread และ Process

ทำความเข้าใจว่าแต่ละวิธีเหมาะกับงานแบบไหน

เปรียบเทียบแนวคิด Concurrency และ Parallelism ใน Python

 สรุปการเลือกใช้งาน
ประเภทงาน	ควรใช้วิธี
เรียก API จำนวนมาก	Async
ดาวน์โหลดหลายไฟล์	Thread
งานคำนวณหนัก	Process
