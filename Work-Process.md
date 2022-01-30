# Work Process

<div align='center'><img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task3/work_process.png' width='100%'></img></div><br>

### รูปแบบขั้นตอนการทำงานของทีม
* `fork repository` หลักนั้นมาเก็บไว้ใน repository ของสมาชิกแต่ละคนเพื่อทำการแก้ไข
* `clone repository` ลงมาในเครื่อง เพื่อแก้ไข/เพิ่มโค้ด ตามที่ต้องการ
* `push` โค้ดที่ได้ทำการแก้ไขแล้ว
* สร้าง `pull request` ไปที่ repository หลัก เพื่อขออนุญาต merge เข้ากับงานใน repository หลัก
* reviewer (1-2 คน) ทำการ `review pull request` โดยใช้ `เงื่อนไข` ต่าง ๆ ตามที่เห็นสมควรกับการ merge แล้วจึงทำการ merge
* หาก reviewer เห็นว่ายังไม่ผ่าน จะทำการ `request change` เพื่อให้กลับไปแก้ไข

### Approve Condition
* ความถูกต้องสมบูรณ์ของงาน
* ตรงตามเงื่อนไขที่กำหนดไว้ในแต่ละงาน
* คุณภาพของโค้ด (Code Quality)