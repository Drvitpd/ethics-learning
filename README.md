# Skill: Model-based Learning Web App & GitHub Pages — V1.1

## เป้าหมาย
สร้างเว็บแอปภาษาไทยจากเอกสารต้นทาง โดยใช้โมเดลที่สื่อข้อเท็จจริง ไม่ใช้ภาพคน ตรวจสอบเนื้อหาและสิทธิเผยแพร่ก่อนนำขึ้นเว็บ

## ขั้นตอนพัฒนาและสอบทาน
1. ระบุแหล่งต้นฉบับ รุ่น วันที่ เลขสไลด์ และแยกกรณีสมมติจากข้อกำหนดจริง
2. ออกแบบหน้าเข้าเรียน โลโก้ แผนบทเรียน โมเดล แบบทดสอบพร้อมเหตุผล และความคืบหน้า รองรับมือถือและ Mac
3. ใช้ HTML/CSS/JS แบบ static ไม่ต้องติดตั้ง dependency ใช้ไฟล์สัมพัทธ์หรือฝัง asset; ไม่เก็บข้อมูลส่วนตัวหรือ token ใน repository
4. ประตูรหัสผ่านแบบ client-side มีไว้สำหรับกิจกรรมอบรมเท่านั้น ไม่ใช่ access control; เนื้อหาและรหัสสามารถถูกตรวจจาก source หรือหลบเลี่ยงได้ ถ้าต้องป้องกันจริงใช้ระบบ server-side authentication นอกเหนือจาก GitHub Pages
5. ทดสอบรหัสผิด/ถูก และตัวพิมพ์เล็ก/ใหญ่ทุกรูปแบบ (case-insensitive) การออกจากระบบ การเปิดทุกบทเรียน การบันทึกความคืบหน้า การตอบ/ตรวจคะแนน/เริ่มใหม่ และมือถือ ตรวจ console errors
6. ตรวจเอกสารกฎหมายต้นฉบับก่อนเผยแพร่จริง และให้ผู้ทรงคุณวุฒิสอบทานถ้าต้องใช้เชิงวิชาชีพ

## นำขึ้น GitHub Pages (บัญชี drvitpd)
- ชื่อ repository ที่เสนอ: `ethics-learning` (ตรวจว่าไม่ซ้ำก่อนสร้าง ห้ามทับงานเดิม)
- แตก ZIP แล้วเปิด https://github.com/new ด้วยบัญชี drvitpd สร้าง repository ชื่อ ethics-learning แบบ Public หากอนุญาตเผยแพร่เนื้อหาแล้ว
- ใน repository เลือก Add file > Upload files อัปโหลด index.html และ .nojekyll ที่ root ของ main แล้ว Commit changes (ไฟล์ .nojekyll เป็นทางเลือกสำหรับ static site)
- Settings > Pages > Build and deployment > Source: Deploy from a branch > main > /(root) > Save
- ตรวจ Actions และ Pages ว่าการ deploy สำเร็จ เปิด URL จริงบน Safari/Chrome และทดสอบรหัสผ่านที่ได้รับจากผู้จัดอบรม (ไม่ใส่ใน QR)
- URL ที่วางแผน: https://drvitpd.github.io/ethics-learning/ ; QR ที่แนบชี้ไปยัง URL นี้เท่านั้น ยังไม่ยืนยันว่าเว็บไซต์เปิดใช้งานจนกว่าจะ deploy สำเร็จ หากใช้ repo อื่นให้สร้าง QR ใหม่
- เมื่อแก้ไข ให้สำรองไฟล์เดิม บันทึกรุ่นใหม่ Commit และทดสอบอีกครั้งที่ URL เดิม

## เกณฑ์ก่อนอนุมัติเผยแพร่
เนื้อหาตรงต้นฉบับ, ภาพไม่ถูกตัด, มือถือใช้งานได้, แบบทดสอบตรวจถูก, ไม่มี secret/ข้อมูลส่วนตัวใน repo, URL/QR ตรงกันและเปิดได้จริง, ผู้มีสิทธิอนุมัติการเผยแพร่แล้ว

อ้างอิง: GitHub Docs — Configuring a publishing source for your GitHub Pages site: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
