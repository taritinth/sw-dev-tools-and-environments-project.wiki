# Testing our project

* [**Frontend**](#Frontend)
* [**Backend**](#Backend)
* [**End-to-End test**](#End-to-End-test)
* [**Code**](#Code)

## Frontend
```
git clone https://github.com/taritinth/sw-dev-tools-and-environments-project.git

cd frontend

yarn
```
### Unit test & Component test
* How to run
```
yarn test:utils
```

***

## Backend
```
git clone https://github.com/taritinth/sw-dev-tools-and-environments-project.git

cd backend

yarn
```
### Unit test & Component test
* How to run
```
yarn test
```

***

## End-to-End test
1. รันคำสั่งใน terminal เพื่อทำการ start server ด้วย environment สำหรับทดสอบ End-to-End
```
cd backend

yarn mock:e2e
```
รอจนกว่าจะขึ้นคำสั่งต่อไปนี้ แสดงว่ารันเสร็จสิ้นแล้ว และเปิด terminal นี้ทิ้งไว้
```
MongoDB connection established successfully mongodb://127.0.0.1:27018/
Mock Server is running at http://localhost:8080/
```
2. เปิด terminal เพิ่มขึ้นมา เพื่อรันคำสั่งสำหรับทดสอบ End-to-End
```
cd frontend

yarn test:e2e
```
3. เมื่อทำการรันเสร็จ จะมีหน้าต่างของ cypress เด้งขึ้นมา
4. \*\*รอจนกว่าโปรเจคจะ build เสร็จ\*\*
5. จากนั้นกดไฟล์ `application.spec.js`
6. รอจนการทดสอบแบบอัตโนมัติรันเสร็จสิ้น

***

# Code
## Frontend
### Unit test & Component test
> เป็นการทดสอบการแสดงผลของ UI component ต่าง ๆ ในแต่ละหน้า ได้แก่ home page, profile page, search page และ apply page และเป็นการทดสอบการเรียก axios เกี่ยวกับการจัดการกับข้อมูลที่ได้รับ โดยการ mock up API ขึ้นมา
* Home page
<div align='center'>
<img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task5/home_utils1.png' width='31%'></img>
<img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task5/home_utils2.png' width='30%'></img>
<img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task5/home_utils3.png' width='25%'></img>
</div><br>
<div align='center'>
<img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task5/home_utils4.png' width='30%'></img>
<img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task5/home_utils5.png' width='30%'></img>
<img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task5/home_utils6.png' width='27%'></img>
</div><br>

* Profile page
<div align='center'>
<img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task5/profile_utils1.png' width='46%'></img>
<img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task5/profile_utils2.png' width='49%'></img>
</div><br>
<div align='center'>
<img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task5/profile_utils3.png' width='49%'></img>
<img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task5/profile_utils4.png' width='49%'></img>
</div><br>

* Search page
<div align='center'>
<img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task5/search_utils1.png' width='48%'></img>
<img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task5/search_utils2.png' width='49%'></img>
</div><br>

## Backend
### Unit test & Component test
> เป็นการทดสอบการทำงานของ api โดยมีการเชื่อมต่อ mock up database และเป็นการทดสอบการ query ของ mock up database ว่าสามารถ query แล้วได้ข้อมูลที่ถูกต้อง
* API Testing
<div align='center'>
<img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task5/backend/api_application.png' width='30%'></img>
<img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task5/backend/api_application2.png' width='25%'></img>
<img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task5/backend/api_application3.png' width='27%'></img>
</div><br>
<div align='center'>
<img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task5/backend/api_application4.png' width='24%'></img>
<img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task5/backend/api_init.png' width='30%'></img>
<img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task5/backend/api_job1.png' width='27%'></img>
</div><br>

* Database Testing
<div align='center'>
<img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task5/backend/db_application.png' width='31%'></img>
<img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task5/backend/db_init.png' width='38%'></img>
</div><br>
<div align='center'>
<img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task5/backend/db_job.png' width='30%'></img>
<img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task5/backend/db_job2.png' width='27%'></img>
<img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task5/backend/db_job3.png' width='30%'></img>
</div><br>

## End-to-End test
> เป็นการทดสอบการทำงานตลอดทั้ง flow ของ flow ผู้สมัครงานค้นหาและสมัครงาน โดยมีขั้นตอนการทดสอบแบบอัตโนมัติ
<div align='center'>
<img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task5/e2e/app_e2e.png' width='49%'></img>
</div><br>

***
[**Back to top**](#Testing-our-project)

