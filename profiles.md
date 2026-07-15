# รายงานสิ่งที่ทำ (Report)

## ไฟล์ที่สร้าง/แก้ไข

### 1. `src/login.vue`
- สร้างฟอร์มสมัครสมาชิกด้วย Vue 3 Composition API (`<script setup>`)
- มี header `<h2>` แสดงข้อความ "สมัครสมาชิก"
- มี label class `lable` ดังนี้:
  - **รหัสนักศึกษา** — input type text, bind กับ `const studentId = ref('')`
  - **ชื่อ** — input type text, bind กับ `const name = ref('')`
  - **นามสกุล** — input type text, bind กับ `const surname = ref('')`
  - **เพศ** — radio box (ชาย, หญิง) bind กับ `const gender = ref('')`
  - **การเดินทาง** — listbox `<select>` (เดิน, จักรยานยนต์, รถ, รถโดยสาร) bind กับ `const travel = ref('')`
  - **เวลาว่าง** — listbox `<select>` (เช้า, กลางวัน, เย็น) bind กับ `const freeTime = ref('')`
  - **อาชีพ** — listbox `<select>` (นักเรียน, นักศึกษา, พนักงาน, อื่นๆ) bind กับ `const job = ref('')`
  - **งานอดิเรก** — radio box (หมา, แมว) bind กับ `const hobby = ref('')`
- ปุ่ม submit กดแล้วเรียกฟังก์ชัน `alertData()`
- มี per-field validation warning: ถ้าช่องไหนว่างจะแสดงข้อความสีแดงใต้ช่องนั้น (เช่น "กรุณากรอกรหัสนักศึกษา", "กรุณากรอกชื่อ", "กรุณาเลือกเพศ" ฯลฯ) แทน alert เดียว
- มี live-value display แบบ real-time สีฟ้าใต้ทุกฟิลด์ แสดงค่าที่กรอก/เลือกทันที (เช่น `ค่าที่กรอก : [ชื่อ]`, `ค่าที่เลือก : [การเดินทาง]`)
- มี label `งานอดิเรก {{hobby}}` แสดงค่าที่เลือกแบบ real-time
- มี label `มาโรงเรียน:{{ travel }}` แสดงค่าการเดินทางที่เลือก
- ฟังก์ชัน `alertData()` แสดง `alert()` ข้อความ "ยินดีต้อนรับ [รหัสนักศึกษา] [ชื่อ] [นามสกุล] [เพศ] [การเดินทาง] [เวลาว่าง] [อาชีพ] [งานอดิเรก]"
- มี CSS styled wrapper และ class `.lable`

### 2. `src/App.vue`
- อัปเดตให้ import และแสดง `<Login />` component

### 3. `profiles.md`
- ไฟล์รายงานนี้ สรุปสิ่งที่ทำทั้งหมด