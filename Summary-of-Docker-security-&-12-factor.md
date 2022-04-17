## สรุปเรื่อง Top 10 :: Docker security จาก OWASP
> OWASP (Open Web Application Security Project) Docker เป็นแนวทางในการวางแผนและสร้าง container ด้วย Docker อย่างปลอดภัย 

1. D1 Secure User Mapping  
application ใน container ไม่ควร run ด้วย root

2. D2 Patch Management Strategy  
เครื่องมือในการจัดการ container หรือเครื่อง host, base image ส่วนใหญ่จะมี security bug ทำให้ต้องมีการจัดการ patching แบบปกติและฉุกเฉิน

3. D3 Network Separation and Firewalling  
การออกแบบ network ของเครื่องมือ และของ container ว่า container ใดจะเข้าถึงได้จากภายในหรือภายนอก

4. D4 Secure Defaults and Hardening  
การทำให้แน่ใจว่ามีเพียงสิ่งที่เราต้องการใช้งานเท่านั้นที่ถูกติดตั้งและทำงานอยู่ ไม่ว่าจะเป็นที่ host, container และเครื่องมือในการจัดการ

5. D5 Maintain Security Contexts  
การแยกการทำงานของแต่ละส่วนงานให้อยู่ต่างเครื่องกัน เช่น frontend กับ backend เพื่อให้สามารถจัดการความปลอดภัยแยกกัน ทำให้ช่วยลดความผิดพลาดได้ดีขึ้น
> กลุ่มของเราได้แยกการพัฒนาเป็น Frontend และ Backend ทั้งในการพัฒนาและ docker
```
version: "3"
services:
  frontend:
    image: 808218764127/team-8-frontend
    build: ./frontend
  backend:
    image: 808218764127/team-8-backend
