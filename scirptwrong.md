# รายงานข้อผิดพลาดที่พบและแก้ไข (Script Wrong Report)

## ข้อผิดพลาดที่พบในโค้ดเดิม (`src/login.vue`)

### 1. ชื่อคลาส CSS ไม่ตรงกัน
- **ที่:** `<label class="lable">`
- **ปัญหา:** สะกด `lable` ซึ่งผิด — แก้เป็น `label`
- **ผลกระทบ:** ไม่มีผลต่อการแสดงผลเพราะใช้ class name ที่กำหนดเอง แต่สะกดผิดเป็นภาษาอังกฤษ

### 2. ไม่มี `placeholder` ใน input
- **ที่:** `<input type="text">` ทุกอัน
- **ปัญหา:** ผู้ใช้ไม่รู้ว่าควรกรอกอะไร
- **แก้ไข:** เพิ่ม `placeholder="กรอกรหัสนักศึกษา"`, `placeholder="กรอกชื่อ"`, `placeholder="กรอกนามสกุล"`

### 3. ไม่มี validation ก่อน submit
- **ที่:** ฟังก์ชัน `alert_data()`
- **ปัญหา:** ถ้าผู้ใช้กด submit โดยไม่กรอกข้อมูล alert จะแสดง "ยินดีต้อนรับ" พร้อมช่องว่าง
- **แก้ไข:** เพิ่ม `if` check ว่าทุก field มีค่าหรือไม่ ถ้าไม่มีให้ alert "กรุณากรอกข้อมูลให้ครบทุกช่อง" และ `return` ออก

### 4. ฟังก์ชันใช้ underscore (`alert_data`) ไม่ใช่ camelCase
- **ที่:** `function alert_data()`
- **ปัญหา:** ใน Vue 3 กับ JavaScript สมัยใหม่นิยมใช้ camelCase (`alertData`) มากกว่า snake_case
- **แก้ไข:** เปลี่ยนเป็น `function alertData()` และอัปเดต `@submit.prevent="alertData"`

### 5. การต่อ string ด้วย `+` แทน template literal
- **ที่:** `alert("ยินดีต้อนรับ " + name.value + " " + ...)`
- **ปัญหา:** อ่านยากและสะกดผิดง่าย
- **แก้ไข:** ใช้ template literal: `` alert(`ยินดีต้อนรับ ${studentId.value} ${name.value} ...`) ``

### 6. ไม่มี `required` attribute ใน form fields
- **ที่:** `<input>`, `<select>` ทุกอัน
- **ปัญหา:** browser validation ไม่ทำงาน ช่วยลดโอกาส submit ข้อมูลเปล่า
- **แก้ไข:** เพิ่ม `required` ในทุก input, select, radio

### 7. CSS ไม่มี focus state
- **ที่:** input และ select
- **ปัญหา:** ผู้ใช้ไม่เห็น feedback เวลาคลิกที่ช่องกรอก
- **แก้ไข:** เพิ่ม `:focus` style พร้อม border สีเขียวและ shadow

### 8. CSS ขาด hover/active state สำหรับปุ่ม
- **ที่:** `.wrapper button`
- **ปัญหา:** ไม่มี visual feedback เวลาวางเมาส์หรือกดปุ่ม
- **แก้ไข:** เพิ่ม `:hover` (สีเข้มขึ้น) และ `:active` (สีเข้มที่สุด)

### 9. ระยะห่างและขนาดเล็กไป
- **ที่:** `.wrapper` มี padding 20px, button padding 10px
- **ปัญหา:** ดูแน่น ไม่สบายตา
- **แก้ไข:** เพิ่ม padding wrapper เป็น 30px, button padding 12px, input padding 10px 12px
- **แก้ไข:** เพิ่ม box-shadow และ background สีอ่อนให้ wrapper

### 10. missing studentId ใน alert
- **ที่:** `alert_data()` ไม่ได้แสดง studentId
- **ปัญหา:** รหัสนักศึกษาถูกกรอกแต่ไม่แสดงใน alert
- **แก้ไข:** เพิ่ม `${studentId.value}` ในข้อความ alert

---

## สรุป
| หัวข้อ | ก่อน | หลัง |
|--------|------|------|
| class name | `lable` | `label` |
| placeholder | ไม่มี | มี |
| validation | ไม่มี | มี check ครบทุก field |
| function style | `alert_data` (snake_case) | `alertData` (camelCase) |
| string format | `+` concatenation | template literal |
| required | ไม่มี | มีทุก field |
| focus style | ไม่มี | มี border + shadow |
| button hover | ไม่มี | มี `:hover` + `:active` |
| ขนาด UI | เล็ก แน่น | ใหญ่ขึ้น สบายตา |
| studentId in alert | ไม่แสดง | แสดงแล้ว |