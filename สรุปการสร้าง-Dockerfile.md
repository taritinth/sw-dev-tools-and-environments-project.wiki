# สรุปการสร้าง Dockerfile

## Frontend
1. กำหนด Base Image ที่จะใช้ภายใน Container โดยระบุเพิ่มเติมเป็น Builder Stage เพื่อให้นำ Source Code ใน Stage นี้ไปใช้ซ้ำภายใน Stage อื่น ๆ ได้
```
FROM node:16.13.2-alpine as builder
```

2. กำหนด Working Directory เพื่อใช้เป็น Default Location ที่จะใช้คำสั่งต่าง ๆ ภายใน Dockerfile
```
WORKDIR /app
```

3. คัดลอกไฟล์ `package.json` และ `package-lock.json` เข้าไปยัง Working Directory ที่กำหนดไว้
```
COPY package*.json ./
```

4. หลังจากคัดลอกไฟล์ `package.json` และ `package-lock.json` เข้าไปยัง Working Directory แล้ว จะทำการรันคำสั่ง npm install --production เพื่อติดตั้ง Dependencies สำหรับ Production เท่านั้น (ไม่ติดตั้ง Dev Dependencies)
