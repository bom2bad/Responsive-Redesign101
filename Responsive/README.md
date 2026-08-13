# ระบบบริการการศึกษา (ตัวอย่าง) — โปรเจกต์ 3 หน้า

เว็บไซต์ตัวอย่างระบบบริการการศึกษา จำนวน 3 หน้า สร้างด้วย HTML + CSS ล้วน (ไม่มี framework)
ออกแบบแบบ Mobile-first และรองรับ Desktop / Tablet / Mobile ตามที่โจทย์กำหนด

## โครงสร้างไฟล์
```
edu-portal/
├── index.html        หน้าหลัก (Dashboard นักศึกษา)
├── courses.html       หน้าลงทะเบียนเรียน
├── grades.html         หน้าผลการเรียน
├── css/style.css      สไตล์ชีตหลัก (external CSS, mobile-first + media query)
├── js/main.js          สคริปต์เปิด/ปิดเมนูมือถือ
├── images/             ภาพประกอบ (SVG ตัวอย่าง ไม่ใช่ข้อมูลบุคคลจริง)
└── README.md
```

## เทคนิคที่ใช้ตามเกณฑ์โจทย์
- **Semantic HTML**: `header`, `nav`, `main`, `section`, `aside`, `footer`, `table`, `dl` ใช้ตามบทบาทของข้อมูลจริง
- **External CSS**: ไฟล์เดียว `css/style.css` ใช้ชื่อ class แบบสื่อความหมาย เช่น `.action-grid`, `.course-card`, `.cart-summary`, `.grade-table`
- **Flexbox**: ใช้กับ header/nav, การ์ด, layout เนื้อหา + aside, footer
- **CSS Grid**: ใช้กับ `.action-grid`, `.course-grid`, `.stat-grid`, `.id-card__body`
- **Mobile-first**: CSS หลักเขียนสำหรับมือถือก่อน แล้วขยาย layout ด้วย `@media (min-width: 768px)` และ `@media (min-width: 1440px)`
- **ไม่มี Horizontal Scroll บนมือถือ**: ใช้ `overflow-x:hidden` ที่ body, ตารางเกรดพับเป็นการ์ดบนจอเล็กแทนการเลื่อนแนวนอน, รูปภาพใช้ `max-width:100%`
- **ข้อมูลตัวอย่าง**: ชื่อ รหัสนักศึกษา รายวิชา และอาจารย์ทั้งหมดเป็นข้อมูลสมมติ

## วิธีทดสอบ Responsive
เปิดไฟล์ `index.html` ด้วยเบราว์เซอร์ แล้วเปิด DevTools (คลิกขวา → Inspect → Toggle device toolbar) ตั้งขนาดจอทดสอบ:
- 1440 × 900 px (Desktop)
- 768 × 1024 px (Tablet)
- 390 × 844 px (Mobile)

ตรวจสอบว่าไม่มี scrollbar แนวนอนที่เนื้อหาหลัก และข้อความ/รูปภาพไม่ล้นออกนอกกรอบ

---

## ขั้นตอนการส่งงาน

### 1) อัปโหลดขึ้น GitHub
```bash
cd edu-portal
git init
git add .
git commit -m "Initial commit: ระบบบริการการศึกษา 3 หน้า"
git branch -M main
git remote add origin https://github.com/<ชื่อผู้ใช้ของคุณ>/edu-portal.git
git push -u origin main
```
จากนั้นเปิด repository ให้เป็น **Public** แล้วคัดลอกลิงก์ เช่น
`https://github.com/<ชื่อผู้ใช้ของคุณ>/edu-portal`

### 2) Deploy ด้วย Vercel
1. เข้า https://vercel.com แล้วเข้าสู่ระบบด้วยบัญชี GitHub
2. กด **Add New → Project** แล้วเลือก repository `edu-portal`
3. Framework Preset เลือก **Other** (เพราะเป็น static HTML ล้วน) และปล่อยค่า Build/Output เป็นค่าเริ่มต้น
4. กด **Deploy** รอสักครู่ ระบบจะให้ลิงก์สาธารณะ เช่น
   `https://edu-portal-<random>.vercel.app`
5. คัดลอกลิงก์นั้นไปแนบส่งงาน

### 3) แคปหน้าจอลงไฟล์ Word
1. เปิดเว็บไซต์ที่ deploy แล้ว (หรือไฟล์ในเครื่อง) ผ่าน Chrome/Edge
2. เปิด DevTools → Toggle device toolbar → ตั้งขนาด **1440×900**, **768×1024**, **390×844** ทีละขนาด
3. แคปหน้าจอทั้ง 3 หน้า (index / courses / grades) ที่ทั้ง 3 ขนาดจอ รวม 9 ภาพ
4. วางภาพทั้งหมดลงไฟล์ Microsoft Word พร้อมหัวข้อกำกับแต่ละภาพ เช่น
   "หน้าหลัก — Desktop (1440×900)", "หน้าลงทะเบียนเรียน — Tablet (768×1024)" เป็นต้น
