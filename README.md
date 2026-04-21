# 🔐 Authentication System (Auth) - Standard Flow

> Diagram เดียว เข้าใจทั้งระบบ Authentication สำหรับการพัฒนา Web App ระดับ Production

---

## 📌 Overview

ระบบ Authentication (Auth) คือระบบที่ใช้ตรวจสอบว่า “ผู้ใช้คือใคร”  
และควบคุมสิทธิ์การเข้าถึง (Authorization)

ใน README นี้จะอธิบาย:

- 🔄 Auth Flow (Register / Login / Protected Route / Logout)
- 🔒 Best Practices สำหรับระบบที่ปลอดภัย
- 🧠 แนวคิดที่ Dev มืออาชีพใช้จริง

---

## 🧭 Auth Flow Diagram

```mermaid
flowchart TD
    A[User เปิดหน้า Login / Register] --> B{เลือกทำอะไร}

    B -->|Register| C[กรอกข้อมูล]
    C --> D[Validate]
    D --> E{ข้อมูลถูกต้องไหม}

    E -->|ไม่ถูกต้อง| F[Error]
    F --> C

    E -->|ถูกต้อง| G[เช็คอีเมลซ้ำ]
    G --> H{อีเมลซ้ำไหม}

    H -->|ซ้ำ| I[แจ้ง Error]
    I --> C

    H -->|ไม่ซ้ำ| J[Hash Password]
    J --> K[บันทึกลง DB]
    K --> L[Register สำเร็จ]
    L --> M[ไปหน้า Login]

    B -->|Login| N[กรอกอีเมล/รหัสผ่าน]
    N --> O[Validate]
    O --> P{ข้อมูลครบไหม}

    P -->|ไม่ครบ| Q[Error]
    Q --> N

    P -->|ครบ| R[ค้นหา User]
    R --> S{พบ User ไหม}

    S -->|ไม่พบ| T[Error]
    T --> N

    S -->|พบ| U[Verify Password]
    U --> V{ถูกต้องไหม}

    V -->|ไม่ถูกต้อง| W[Error]
    W --> N

    V -->|ถูกต้อง| X[สร้าง Session / JWT]
    X --> Y[Login สำเร็จ]
    Y --> Z[เข้า Dashboard]

    Z --> AA[เรียก Protected Route]
    AA --> AB[ตรวจ Session / Token]
    AB --> AC{ผ่านไหม}

    AC -->|ไม่ผ่าน| AD[Redirect Login]
    AC -->|ผ่าน| AE[เข้าถึงข้อมูลได้]

    AE --> AF[Logout]
    AF --> AG[ลบ Session / Token]
    AG --> AH[กลับหน้า Login]
```

## 🔍 อธิบาย Flow แบบเข้าใจง่าย
### 1. Register (สมัครสมาชิก)
- ผู้ใช้กรอกข้อมูล
- ระบบ Validate (ตรวจสอบข้อมูล)
- เช็คว่าอีเมลซ้ำหรือไม่
- ทำการ Hash Password
- บันทึกลง Database

## ✅ สำคัญ:
- ห้ามเก็บ password แบบ plain text ต้อง hash เท่านั้น

### 2. Login (เข้าสู่ระบบ)
- ผู้ใช้กรอก email + password
- ระบบค้นหา user
- Verify password กับ hash
- ถ้าถูกต้อง → สร้าง Session หรือ JWT

### 3. Protected Route (หน้าที่ต้อง Login)
ระบบตรวจสอบ:
- Session (Server-side)
- หรือ JWT Token (Client-side)
- ถ้าไม่ผ่าน → Redirect ไป Login
- ถ้าผ่าน → เข้าใช้งานได้

### 4. Logout
- ลบ Session หรือ Token
- ผู้ใช้ถูกออกจากระบบทันที

## 🔐 Best Practices (มาตรฐานที่ควรมี)
### ✅ 1. Validate Input
- ตรวจ email format
- password ต้องมีความยาวขั้นต่ำ
- ห้ามปล่อยข้อมูลว่าง

### ✅ 2. Password Hashing
ใช้:
- bcrypt
- argon2

❌ ห้าม:
- 123456
- password
- admin123

### ✅ 3. Generic Error Message
- ควรใช้:
``` "Email or password is incorrect" ```

- ❌ ไม่ควร:
``` "Email not found" ```
``` "Wrong password" ```

### ✅ 4. Session vs JWT
- Type	เหมาะกับ
- Session	Web App ทั่วไป
- JWT	API / Mobile / SPA

### ✅ 5. Authorization (สิทธิ์)
- user → เข้าหน้า profile
- admin → จัดการระบบได้

## 🚀 Advanced Features (Production Level)
### ระบบจริงควรมี:
- ✉️ Email Verification
- 🔁 Reset Password
- 🚫 Rate Limiting
- 🛡️ CSRF Protection
- 🍪 Secure Cookies
- ⏳ Token Expiration + Refresh Token
- 🔒 Account Lock (login ผิดหลายครั้ง)
- 📜 Audit Log
- 🔐 2FA / MFA

## 🧠 สรุปสั้นๆ

### Register
- กรอกข้อมูล → Validate → เช็คซ้ำ → Hash → Save

### Login
- กรอกข้อมูล → หา user → Verify → สร้าง session/token

### Access
- ตรวจ session/token → ผ่าน = เข้าได้

### Logout
- ลบ session/token

## 💡 Use Cases
เหมาะสำหรับ:
- Next.js / Node.js / Express
- PHP (PDO / Laravel)
- React + API
- Full-stack Web App
