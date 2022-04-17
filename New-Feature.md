# Feature: ผู้สมัครงานดูประวัติการสมัครงาน
### สรุปสิ่งที่เพิ่มเข้ามา
หลังจากที่ได้พัฒนา killer feature แล้ว เราได้มีการพัฒนา `Feature: ผู้สมัครงานดูประวัติการสมัครงาน` ตามที่ได้ออกแบบไว้ใน [**Flow ผู้สมัครงานดูประวัติการสมัครงาน**](https://github.com/taritinth/sw-dev-tools-and-environments-project/wiki/Feature-ผู้สมัครงานดูประวัติการสมัครงาน)
> ผู้ใช้งานสามารถกดเข้าหน้า `Applied Page` เพื่อดูประวัติงานทั้งหมดที่ได้สมัครไปได้ ซึ่งในหน้า `Applied page` จะแสดงเป็นรายการ (list) ที่ผู้สมัครงานเคยยื่นในแต่ละบริษัท และแสดงรายละเอียดเบื้องต้นของการสมัครที่ยื่นไป

<div align='center'>
<img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task9/applied1.png' width='50%'></img></div><br>
<div align='center'>
<img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task9/applied2.png' width='50%'></img></div><br>

### การทดสอบใน level ต่าง ๆ ของ feature ใหม่

### Tools ที่ใช้
<table>
<tr align='center'>
<th>
</th>
<th>Frontend</th>
<th>Backend</th>
</tr>
<tr align='center'>
<th>Unit test</th>
<td>Jest</td>
<td>Mocha</td>
</tr>
<tr align='center'>
<th>Component test
</th>
<td>Jest</td>
<td>Mocha</td>
</tr>
</table>

***

### unit test ในฝั่งของ `frontend`
> เป็นการทดสอบการแสดงผลของ UI component ต่าง ๆ ในหน้า `Applied page`

<div align='center'>
<img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task9/task 9 unit test frontend.png' width='50%'></img></div><br>

UI Component ที่ Test
* **Applied page**
  * render page title
  * show list hired applications
  * display application details component
  * display only pending applications
  * display only rejected applications
  * display "No record" for empty applications

How to run
```
npm test:utils
```

### component test ในฝั่งของ `backend`
> เป็นการทดสอบการทำงานของ api โดยมีการเชื่อมต่อ mock up database

<div align='center'>
<img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task9/task 9 component test backend.png' width='50%'></img></div><br>
<div align='center'>
<img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task9/task 9 component test backend 2.png' width='50%'></img></div><br>

How to run
```
npm run test:api
```

***

### สรุปตัวเลขการมีส่วนร่วมกับ code ก่อนและหลังการเพิ่ม feature ใหม่
#### ก่อนการเพิ่ม feature และ การทดสอบ feature ใหม่

<table>
<tr>
<th>No.</th>
<th>Name</th>
<th>Line Change (%)</th>
<th>No. of Commit (%)</th>
</tr>
<tr>
<td>1</td>
<td>kulasatee</td>
<td> 13%</td>
<td> 10%</td>
</tr>
<tr>
<td>2</td>
<td>BeanCyw</td>
<td> 10% (65186) </td>
<td> 10%</td>
</tr>
<tr>
<td>3</td>
<td>taritinth</td>
<td> 15%</td>
<td> 33%</td>
</tr>
<tr>
<td>4</td>
<td>maurelle</td>
<td> 10% (65020)</td>
<td> 10%</td>
</tr>
<tr>
<td>5</td>
<td>angellllegna</td>
<td> 33%</td>
<td> 24%</td>
</tr>
<tr>
<td>6</td>
<td>thescenez</td>
<td>19%</td>
<td>13%</td>
</tr>
</table>

#### หลังการเพิ่ม feature และ การทดสอบ feature ใหม่

<table>
<tr>
<th>No.</th>
<th>Name</th>
<th>Line Change (%)</th>
<th>No. of Commit (%)</th>
</tr>
<tr>
<td>1</td>
<td>kulasatee</td>
<td> 13%</td>
<td> 10%</td>
</tr>
<tr>
<td>2</td>
<td>BeanCyw</td>
<td> 10% 65186 -> 66272 (+1076)</td>
<td> 10%</td>
</tr>
<tr>
<td>3</td>
<td>taritinth</td>
<td> 15%</td>
<td> 33%</td>
</tr>
<tr>
<td>4</td>
<td>maurelle</td>
<td> 10% 65020 -> 65746 (+726)</td>
<td> 10%</td>
</tr>
<tr>
<td>5</td>
<td>angellllegna</td>
<td> 33%</td>
<td> 24%</td>
</tr>
<tr>
<td>6</td>
<td>thescenez</td>
<td>19%</td>
<td>13%</td>
</tr>
</table>

