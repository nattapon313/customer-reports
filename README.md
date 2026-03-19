# 📊 Multi-Customer Reports System

ระบบส่ง Report ให้ลูกค้าหลายรายผ่าน Vercel

## 📁 โครงสร้าง

```
/customer-reports
├── index.html (หน้าหลัก)
├── vercel.json (config)
├── README.md
├── /green (Report Green)
│   ├── index.html
│   ├── data.json
│   └── script.js
├── /electricity (Report Electricity)
│   ├── index.html
│   ├── data.json
│   └── script.js
├── /facebook (Report Facebook)
│   ├── index.html
│   ├── data.json
│   └── script.js
└── /assets (ไฟล์ร่วมกัน)
    ├── style.css
    ├── utils.js
    └── chart-library.js
```

## 🚀 วิธี Deploy ไปยัง Vercel

### 1. Push code ไป GitHub
```bash
git add .
git commit -m "Initial customer reports setup"
git push origin main
```

### 2. Connect ไปยัง Vercel
- ไปที่ https://vercel.com
- Log in ด้วย GitHub
- Click "New Project"
- เลือก repository `customer-reports`
- Click "Deploy"

### 3. ได้ URL ทันที
```
https://[project-name].vercel.app/              → หน้าแรก
https://[project-name].vercel.app/green         → Report Green
https://[project-name].vercel.app/electricity   → Report Electricity
https://[project-name].vercel.app/facebook      → Report Facebook
```

## 📝 วิธีเพิ่มลูกค้าใหม่

1. **สร้างโฟลเดอร์ใหม่** เช่น `/newclient`
2. **สร้างไฟล์ 3 อัน:**
   - `index.html` (copy จาก green/index.html แล้วแก้ไข)
   - `data.json` (ใส่ข้อมูลลูกค้า)
   - `script.js` (copy จาก green/script.js)

3. **Update `vercel.json`** เพิ่มลูกค้าใหม่:
```json
{
  "rewrites": [
    { "source": "/green", "destination": "/green/index.html" },
    { "source": "/electricity", "destination": "/electricity/index.html" },
    { "source": "/facebook", "destination": "/facebook/index.html" },
    { "source": "/newclient", "destination": "/newclient/index.html" }
  ]
}
```

4. **Push ขึ้น GitHub** → Vercel deploy อัตโนมัติ

## 📊 ตัวแปรที่เปลี่ยนในแต่ละลูกค้า

ในไฟล์ `data.json` ให้แก้ไข:
- `company.name` - ชื่อบริษัท
- `company.industry` - ประเภทอุตสาหกรรม
- `company.reportMonth` - เดือนรายงาน
- `summary.*` - ข้อมูลสรุป (ยอดขาย, ลูกค้าใหม่, การเติบโต)
- `monthlyData` - ข้อมูลรายเดือน

## 🎨 ฟีเจอร์

✅ Dashboard หน้าแรกแสดงรายชื่อลูกค้า
✅ Report แต่ละลูกค้ามี URL สั้น และสวยงาม
✅ ข้อมูล JSON แยกต่างหาก ทำให้ง่ายต่อการอัปเดต
✅ CSS ร่วมกัน ประหยัด code
✅ Chart แสดงสถิติรายเดือน
✅ Table รายละเอียด
✅ Format currency ประเทศไทย

## 💡 Tips

- ไฟล์ `data.json` คือที่เก็บข้อมูลจริง ๆ ของแต่ละลูกค้า
- ไฟล์ `script.js` เหมือนกันทุกลูกค้า (ไม่ต้องแก้)
- ไฟล์ `index.html` แต่ละลูกค้า ใช้เดียวกันได้ (แค่ชื่อ H1 ต่างกัน)
- ไฟล์ใน `/assets` ใช้ร่วมกันทั้งหมด

## 📞 Support

ต้องเพิ่มลูกค้าใหม่หรือแก้ไข? เพียงแค่:
1. สร้างโฟลเดอร์และไฟล์ตามขั้นตอน
2. Push ขึ้น GitHub
3. Vercel deploy อัตโนมัติ ใน 1-2 นาที
