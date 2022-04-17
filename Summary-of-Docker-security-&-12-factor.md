## สรุปเรื่อง Top 10 :: Docker security จาก OWASP
> OWASP (Open Web Application Security Project) Docker เป็นแนวทางในการวางแผนและสร้าง container ด้วย Docker อย่างปลอดภัย 

1. D1 Secure User Mapping  
application ใน container ไม่ควร run ด้วย root

2. D2 Patch Management Strategy  
เครื่องมือในการจัดการ container หรือเครื่อง host, base image ส่วนใหญ่จะมี security bug ทำให้ต้องมีการจัดการ patching แบบปกติและฉุกเฉิน

3. D3 Network Separation and Firewalling  
การออกแบบ network ของเครื่องมือ และของ container ว่า container ใดจะเข้าถึงได้จากภายในหรือภายนอก

4. D4 Secure Defaults and Hardening  