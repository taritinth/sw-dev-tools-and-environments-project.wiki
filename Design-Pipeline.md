# Design Pipeline
ออกแบบ Pipeline สำหรับทำ CI/CD เพื่อให้สามารถผลิตและส่งมอบ Software ไปยังผู้ใช้ได้อย่างต่อเนื่อง เกิดความราบรื่น และลดต้นทุนด้านเวลาในระหว่างการพัฒนา Software
โดยอาศัยหลักการของ Automation คือ การทำทุกอย่างให้เป็นไปอย่างอัตโนมัติ โดยพวกเราได้ออกแบบ Pipeline สำหรับ test โปรเจคคร่าว ๆ ดังนี้
- Pull Code
- Download Dependency
- Unit Testing
- Component Testing
- Code Coverage Report

Software Tool ที่นำมาใช้สำหรับสร้าง Pipeline คือ `Jenkins` ที่ http://128.199.188.21:8080/ โดยมี 2 Pipelines ดังนี้
* [**Frontend Pipeline**](#Frontend-Pipeline)
* [**Backend Pipeline**](#Backend-Pipeline)

# Frontend Pipeline
### Pull Code
* ดึง Code ทั้งหมดจาก Branch `main`
```
        stage('Pull code') {
            steps {
