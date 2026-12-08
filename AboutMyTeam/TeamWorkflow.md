# Team Workflow

## สมาชิกในทีม

| ชื่อ-สกุล | รหัสนักศึกษา | GitHub username | Branch | หน้าที่ |
|---|---|---|---|---|
| นายศุภกร กรมรินทร์ | 673380061-4 | supakron-exe | Supakorn_0614 | หัวหน้าทีม, พัฒนาส่วน Fizz |
| นายณัชพล เพ็งพล | 673380267-4 | natchapolp-glitch | Natchapol_2674 | พัฒนาส่วน Buzz |
| นายณภัทร อรัญพูล | 673380036-3 | center7122548-arch | Napat_0363 | พัฒนาส่วน FizzBuzz และ loop 1–100 |

## กระบวนการทำงานร่วมกันของทีม

1. หัวหน้าทีมสร้าง Team repository เพิ่มสมาชิกเป็น Collaborators และสร้าง branch ให้สมาชิกทุกคน
2. สมาชิกแต่ละคน clone repository ลงเครื่องของตนเอง และทำงานบน branch ของตนเองเท่านั้น ห้ามแก้ไขบน main โดยตรง
3. พัฒนาโปรแกรมด้วยภาษา Java ตามกระบวนการ TDD โดยใช้ JUnit
   - Red: เขียน test ที่ยังไม่ผ่านก่อน แล้ว commit
   - Green: เขียนโค้ดให้น้อยที่สุดเพื่อให้ test ผ่าน แล้ว commit
   - Refactor: ปรับปรุงโค้ดให้ดีขึ้นโดย test ยังผ่าน แล้ว commit
4. Source code ทั้งหมดเก็บไว้ในโฟลเดอร์ Project
5. ก่อน merge ให้ดึงงานล่าสุดจาก main มารวมใน branch ของตนเอง (git pull origin main) และรัน test ให้ผ่านทั้งหมด
6. เมื่อมั่นใจว่างานถูกต้องแล้วจึง merge เข้า main ตามลำดับ Fizz → Buzz → FizzBuzz
7. หากเกิด conflict ให้สมาชิกในทีมร่วมกันแก้ไข แล้ว commit ผลการแก้ไข
