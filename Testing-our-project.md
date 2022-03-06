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
