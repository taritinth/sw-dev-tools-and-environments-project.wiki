# Killer feature - ผู้สมัครงานค้นหาและสมัครงาน

* [**User Flow**](#User-Flow)
* [**UI Flow**](#UI-Flow)
* [**Acceptance Test**](#Acceptance-Test)
* [**List of tasks**](#List-of-tasks)
* [**Deployment**](#Deployment)
* [**Demo and Review**](#Demo-and-Review)
* [**Coding with Team**](#Coding-with-Team)

## User Flow
<div align='center'><img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task2/feat1_userflow.png' width='100%'></img></div><br>

1. เมื่อผู้ใช้งาน login เข้าสู่ระบบจะมาอยู่ที่หน้า `Home Page`
2. จากนั้นให้ผู้ใช้งานกดเข้าไปใน `Profile Page` เพื่อเพิ่มประวัติส่วนตัว ประวัติการศึกษา ช่องทางติดต่อ และอัพโหลดเรซูเม่ ฯลฯ
3. เมื่อผู้ใช้งานเพิ่มหน้าโปรไฟล์สำเร็จจะกลับมาสู่หน้า `Home Page` อีกครั้ง
4. ผู้ใช้งานกดเข้าหน้า `Search Job Page` เพื่อทำการค้นหางาน
5. ผู้ใช้งานเลือกตำแหน่งงานที่สนใจ และจะเข้ามาสู่หน้า `Apply Page`
6. หากผู้ใช้งานสนใจให้กด "Apply" เพื่อทำการสมัครต่อไป

## UI Flow
### Home Page
<div align='center'>
<img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task4/home.png' width='60%'></img></div><br>

* เมื่อผู้ใช้ (ผู้สมัครงาน) เข้ามายังหน้า `Home Page` จะพบกับ banner ที่สามารถไปยังหน้าค้นหางานประเภทต่าง ๆ ได้แก่ การฝึกงาน, งาน Part-time และงาน Full-time
* ในแต่ละ banner จะมีปุ่ม Explore สำหรับเข้าไปยังหน้าประกาศรับงานประเภทนั้น ๆ
