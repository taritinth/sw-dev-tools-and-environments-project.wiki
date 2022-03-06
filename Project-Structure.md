# Project Structure

* [**Frontend**](#Frontend)
* [**Backend**](#Backend)
* [**Responsibility**](#Responsibility)

## Frontend
<div align='center'><img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task5/frontend_struc.png' width='100%'></img></div><br>

### component 
* `AnnouncementsList.vue` : เป็นส่วนที่แสดงรายการของประกาศงาน
* `ApplicationDetails.vue` : เป็นส่วนที่แสดงรายละเอียดของใบสมัครงาน
* `CreateJob.vue` : เป็นส่วนที่ใช้สำหรับการสร้างประกาศงาน
* `JobDescription.vue` : เป็นส่วนที่แสดงรายละเอียดของการประกาศงาน
* `UserTitle.vue` : เป็นส่วนที่แสดง title ในส่วนของ user 
* `JobTitle.vue` : เป็นส่วนที่แสดง title ในส่วนของ job
### layouts
  * `dashboard.vue` : เป็น side bar component ที่จะถูกเรียกใช้ในหน้าต่าง ๆ ที่มีการใช้ side bar
### pages
* `applied page` : เป็นหน้าแสดงรายการที่ผู้สมัครยื่นสมัครแต่ละบริษัท
* `profile page` : เป็นส่วนที่ใช้สำหรับกรอกข้อมูล หรือ upload file ข้อมูลส่วนตัว
* `search page` : เป็นส่วนที่ใช้สำหรับหางานที่ต้องการ และเลือก filter เฉพาะประเภทของงานได้
* `home page` : เป็นส่วนที่แสดงประเภทของงาน คือ Internships, Full-time, Part-time
* `signin page` : เป็นส่วนที่แสดงหน้าเข้าสู่ระบบของเว็บแอปพลิเคชัน
* `signup page` : เป็นส่วนที่แสดงหน้าสมัครสมาชิกของเว็บแอปพลิเคชัน

## Backend
<div align='center'><img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task5/backend_struc.png' width='100%'></img></div><br>

* `controllers` : เป็นฟังก์ชันการทำงานข้างในทั้งหมดของระบบ และ response กลับไปในรูปแบบของ json
* `middleware` : เป็นตัวกลางสำหรับเช็คก่อนการทำงานภายใน route ถ้า request ตรงนี้ไม่ผ่านก็จะไม่เข้าไปทำงานด้านใน
* `models` : สร้าง schema เพื่อใช้ระบุเป็น table และ datatype
* `routes` : เป็นส่วนที่กำหนด route path สำหรับเก็บฟังก์ชันการทำงานต่าง ๆ ของระบบโดยมีการจัดเป็น route แต่ละ route เช่น application, auth เป็นต้น

## Responsibility

### Responsibility of this task (task 5)
<table>
<tr>
<th>No.</th>
<th>Name</th>
<th>Frontend</th>
<th>Backend</th>
</tr>
<tr>
<td>1</td>
<td>kulasatee</td>
<td>Unit Testing<br>
End-to-End Testing</td>
<td>End-to-End Testing</td>
</tr>
<tr>
<td>2</td>
<td>BeanCyw</td>
<td>Component Testing<br>
End-to-End Testing</td>
<td>End-to-End Testing</td>
</tr>
<tr>
<td>3</td>
<td>taritinth</td>
<td>Component Testing<br>
End-to-End Testing</td>
<td>Unit Testing<br>
Component Testing<br>
End-to-End Testing</td>
</tr>
<tr>
<td>4</td>
<td>maurelle</td>
<td>Component Testing<br>
End-to-End Testing</td>
<td>End-to-End Testing</td>
</tr>
<tr>
<td>5</td>
<td>angellllegna</td>
<td>Unit Testing<br>
End-to-End Testing</td>
<td>End-to-End Testing</td>
</tr>
<tr>
<td>6</td>
<td>thescenez</td>
<td>Unit Testing<br>
End-to-End Testing</td>
<td>End-to-End Testing</td>
</tr></table>

***

[**Back to top**](#Project-Structure)
