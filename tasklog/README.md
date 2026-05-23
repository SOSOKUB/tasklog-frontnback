# Daily Task Log

Web app สำหรับจัดการงานประจำวัน — แยก task ตามผู้ใช้, real-time sync, export CSV

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18 + Vite |
| Backend | Node.js + Express + Socket.io |
| Database | MongoDB Atlas |
| Deploy Frontend | Vercel |
| Deploy Backend | Railway |

## AI ที่ใช้

- **Claude (Anthropic)** — สร้างโค้ดทั้งหมด (backend + frontend + CSS + deployment guide)

---

## 🚀 Deploy ขั้นตอน

### 1. เตรียม GitHub Repo

```bash
git init
git add .
git commit -m "init tasklog"
git remote add origin https://github.com/<your-username>/tasklog.git
git push -u origin main
```

### 2. Deploy Backend บน Railway

1. ไปที่ https://railway.app → New Project → Deploy from GitHub repo
2. เลือก folder `server` (หรือสร้าง repo แยกสำหรับ server)
3. เพิ่ม Environment Variables:
   ```
   MONGODB_URI=mongodb+srv://chayangoon30302_db_user:sodazaalj30302@cluster0.8tex2uk.mongodb.net/tasklog?appName=Cluster0
   PORT=4000
   CLIENT_URL=https://your-frontend.vercel.app
   ```
4. Railway จะ auto-detect Node.js และ deploy — copy URL ที่ได้ เช่น `https://tasklog-server.up.railway.app`

> **ทางเลือก:** ใช้ Render.com → New Web Service → ทำเหมือนกัน

### 3. Deploy Frontend บน Vercel

1. ไปที่ https://vercel.com → New Project → Import GitHub repo
2. **Root Directory**: `client`
3. **Build Command**: `npm run build`
4. **Output Directory**: `dist`
5. เพิ่ม Environment Variable:
   ```
   VITE_API_URL=https://your-backend.railway.app
   ```
6. Deploy → copy URL เช่น `https://tasklog.vercel.app`

### 4. อัปเดต Backend

กลับไปที่ Railway → เพิ่ม/แก้ไข:
```
CLIENT_URL=https://tasklog.vercel.app
```

---

## ✅ Features

- **Login** — กรอกชื่อเข้าใช้, task แยกตาม user
- **Add task** — ชื่องาน + สถานะ + deadline
- **Dashboard** — สรุป TODO/DOING/DONE พร้อม progress bar
- **Filter** — กรองตามสถานะ + งานที่สายแล้ว
- **Edit** — แก้ชื่อ, สถานะ, deadline ได้
- **Delete** — มี confirm ก่อนลบ
- **Real-time** — เปิด 2 tab แล้ว sync อัตโนมัติผ่าน Socket.io
- **Export CSV** — เลือกสถานะ + ช่วงวันที่ก่อน export

## Local Development

```bash
# Terminal 1 — Backend
cd server
cp .env.example .env   # แก้ไข MONGODB_URI ถ้าต้องการ
npm install
npm run dev

# Terminal 2 — Frontend
cd client
echo "VITE_API_URL=http://localhost:4000" > .env
npm install
npm run dev
```
