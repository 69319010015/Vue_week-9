<template>
  <div class="wrapper">
    <h2>สมัครสมาชิก</h2>
    <form @submit.prevent="alertData">
      <div>
        <label class="label">รหัสนักศึกษา : <input type="text" v-model="studentId" placeholder="กรอกรหัสนักศึกษา" required /></label>
        <span class="live-value">ค่าที่กรอก : {{ studentId }}</span>
        <span v-if="errors.studentId" class="error">{{ errors.studentId }}</span>
      </div>
      <div>
        <label class="label">ชื่อ : <input type="text" v-model="name" placeholder="กรอกชื่อ" required /></label>
        <span class="live-value">ค่าที่กรอก : {{ name }}</span>
        <span v-if="errors.name" class="error">{{ errors.name }}</span>
      </div>
      <div>
        <label class="label">นามสกุล : <input type="text" v-model="surname" placeholder="กรอกนามสกุล" required /></label>
        <span class="live-value">ค่าที่กรอก : {{ surname }}</span>
        <span v-if="errors.surname" class="error">{{ errors.surname }}</span>
      </div>
      <div>
        <label class="label">เพศ :</label>
        <div class="radio-group">
          <label class="radio-option"><input type="radio" v-model="gender" value="ชาย" required /> ชาย</label>
          <label class="radio-option"><input type="radio" v-model="gender" value="หญิง" /> หญิง</label>
        </div>
        <span class="live-value">ค่าที่เลือก : {{ gender }}</span>
        <span v-if="errors.gender" class="error">{{ errors.gender }}</span>
      </div>
      <div>
        <label class="label">การเดินทาง : <select v-model="travel" required>
          <option value="" disabled>โปรดเลือกการเดินทาง</option>
          <option value="เดิน">เดิน</option>
          <option value="จักรยานยนต์">จักรยานยนต์</option>
          <option value="รถ">รถ</option>
          <option value="รถโดยสาร">รถโดยสาร</option>
        </select></label>
        <span class="live-value">ค่าที่เลือก : {{ travel }}</span>
        <span v-if="errors.travel" class="error">{{ errors.travel }}</span>
      </div>
      <div>
        <label class="label">เวลาว่าง : <select v-model="freeTime" required>
          <option value="" disabled>โปรดเลือกเวลาว่าง</option>
          <option value="เช้า">เช้า</option>
          <option value="กลางวัน">กลางวัน</option>
          <option value="เย็น">เย็น</option>
        </select></label>
        <span class="live-value">ค่าที่เลือก : {{ freeTime }}</span>
        <span v-if="errors.freeTime" class="error">{{ errors.freeTime }}</span>
      </div>
      <div>
        <label class="label">อาชีพ : <select v-model="job" required>
          <option value="" disabled>โปรดเลือกอาชีพ</option>
          <option value="นักเรียน">นักเรียน</option>
          <option value="นักศึกษา">นักศึกษา</option>
          <option value="พนักงาน">พนักงาน</option>
          <option value="อื่นๆ">อื่นๆ</option>
        </select></label>
        <span class="live-value">ค่าที่เลือก : {{ job }}</span>
        <span v-if="errors.job" class="error">{{ errors.job }}</span>
      </div>
      <div>
        <label class="label" for="งานอดิเรก  {{hobby}}">งานอดิเรก  {{hobby}}</label>
        <div class="radio-group">
          <label class="radio-option"><input type="radio" v-model="hobby" value="หมา" required /> หมา</label>
          <label class="radio-option"><input type="radio" v-model="hobby" value="แมว" /> แมว</label>
        </div>
        <span v-if="errors.hobby" class="error">{{ errors.hobby }}</span>
      </div>
      <button type="submit">สมัครสมาชิก</button>
    </form>
  </div>
  <div>
    <label>มาโรงเรียน:{{ travel }}</label>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const studentId = ref('')
const name = ref('')
const surname = ref('')
const gender = ref('')
const travel = ref('')
const freeTime = ref('')
const job = ref('')
const hobby = ref('')

const errors = ref({
  studentId: '',
  name: '',
  surname: '',
  gender: '',
  travel: '',
  freeTime: '',
  job: '',
  hobby: ''
})

function clearErrors() {
  errors.value = {
    studentId: '',
    name: '',
    surname: '',
    gender: '',
    travel: '',
    freeTime: '',
    job: '',
    hobby: ''
  }
}

function alertData() {
  clearErrors()
  let hasError = false

  if (!studentId.value) { errors.value.studentId = 'กรุณากรอกรหัสนักศึกษา'; hasError = true }
  if (!name.value) { errors.value.name = 'กรุณากรอกชื่อ'; hasError = true }
  if (!surname.value) { errors.value.surname = 'กรุณากรอกนามสกุล'; hasError = true }
  if (!gender.value) { errors.value.gender = 'กรุณาเลือกเพศ'; hasError = true }
  if (!travel.value) { errors.value.travel = 'กรุณาเลือกการเดินทาง'; hasError = true }
  if (!freeTime.value) { errors.value.freeTime = 'กรุณาเลือกเวลาว่าง'; hasError = true }
  if (!job.value) { errors.value.job = 'กรุณาเลือกอาชีพ'; hasError = true }
  if (!hobby.value) { errors.value.hobby = 'กรุณาเลือกงานอดิเรก'; hasError = true }

  if (hasError) return

  alert(`ยินดีต้อนรับ ${studentId.value} ${name.value} ${surname.value} ${gender.value} ${travel.value} ${freeTime.value} ${job.value} ${hobby.value}`)
}
</script>

<style>
.wrapper {
  max-width: 450px;
  margin: 40px auto;
  padding: 30px;
  border: 1px solid #ddd;
  border-radius: 12px;
  font-family: 'Sarabun', sans-serif;
  background: #fafafa;
  box-shadow: 0 2px 10px rgba(0,0,0,0.08);
}
.wrapper h2 {
  text-align: center;
  margin-bottom: 25px;
  color: #333;
  font-size: 24px;
}
.wrapper div {
  margin-bottom: 18px;
}
.label {
  display: block;
  margin-bottom: 6px;
  font-weight: bold;
  color: #444;
}
.wrapper input[type="text"],
.wrapper select {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid #ccc;
  border-radius: 6px;
  box-sizing: border-box;
  font-size: 15px;
  transition: border-color 0.2s;
}
.wrapper input[type="text"]:focus,
.wrapper select:focus {
  border-color: #4CAF50;
  outline: none;
  box-shadow: 0 0 4px rgba(76,175,80,0.3);
}
.radio-group {
  display: flex;
  gap: 25px;
  padding-top: 5px;
}
.radio-option {
  display: flex;
  align-items: center;
  gap: 6px;
  cursor: pointer;
  font-size: 15px;
}
.wrapper button {
  width: 100%;
  padding: 12px;
  background: #4CAF50;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 17px;
  transition: background 0.2s;
}
.wrapper button:hover {
  background: #388E3C;
}
.wrapper button:active {
  background: #2E7D32;
}
.live-value {
  color: #1976D2;
  font-size: 13px;
  margin-top: 4px;
  display: block;
  font-style: italic;
}
.error {
  color: #d32f2f;
  font-size: 13px;
  margin-top: 4px;
  display: block;
}
</style>
