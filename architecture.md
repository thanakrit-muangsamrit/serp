# สถาปัตยกรรม VillaDash

## ภาพรวม

VillaDash เป็นเว็บแอป React สำหรับแดชบอร์ดการดำเนินงานวิลล่า ใช้ TypeScript, Vite, Tailwind และ components ที่มีอยู่ใน `client/`; API ใช้ Express + tRPC และข้อมูลถาวรใช้ MySQL ผ่าน Drizzle ORM ที่ `server/` และ `drizzle/` ตามลำดับ

## การเข้าสู่ระบบและสิทธิ์

- `client/src/components/SignIn.tsx` เป็นหน้าล็อกอิน VillaDash; การสร้าง default admin เกิดฝั่งเซิร์ฟเวอร์เพียงครั้งเดียว ไม่มีการแสดงรหัสผ่านบนหน้าเว็บ
- ไม่มีหน้า `/bootstrap-admin`; ระบบสร้างผู้ดูแลเริ่มต้น `bright` จาก secret ฝั่งเซิร์ฟเวอร์เท่านั้น
- `OWNER_OPEN_ID` ใช้ระบุเจ้าของโปรเจกต์สำหรับสิทธิ์ OAuth; ไม่ใช้สร้างผู้ดูแลแอป
- `server/routers/workspace.ts` สร้าง `bright` ครั้งเดียวตอน startup เมื่อไม่มี admin/claim โดยอ่านรหัสผ่านจาก `VILLADASH_DEFAULT_ADMIN_PASSWORD` ที่จัดเก็บเป็น secret; TOTP ต้องตั้งค่าตอนล็อกอินครั้งแรก
- `server/routers/workspace.ts` จัดการ password verification, สร้าง session แบบ token hash, TOTP enrollment/login, reset, rate limiting และ one-time admin initialization แบบ transaction/lock
- `server/_core/context.ts` resolve session ต่อคำขอ; protected/admin procedures ใน `server/_core/trpc.ts` enforce authorization และ permissions
- Cookie แอปใช้ชื่อเฉพาะของ VillaDash, `HttpOnly`, `Secure`, `SameSite=None` เพื่อรองรับ embedded HTTPS Preview; ไม่ใช้ชื่อ platform-owned cookie สำหรับ custom login
- OAuth identity ที่ไม่ตรงกับเจ้าของโปรเจกต์ไม่สามารถยกระดับสิทธิ์หรือ claim ผู้ดูแลคนแรกได้

## ฐานข้อมูล

- Schema อยู่ใน `drizzle/schema.ts`; migration ที่ commit อยู่ใน `drizzle/` และรันด้วย `pnpm db:migrate`
- `DATABASE_URL` มาจาก Manus-managed database ใน runtime; ห้ามพิมพ์หรือ commit ค่า DSN
- Preview และ production ใช้ managed database เดียวกัน จึงต้องตรวจประวัติ migration และหลีกเลี่ยงการทดสอบที่เขียนข้อมูลจริงโดยไม่จำเป็น
- รหัสผ่านเก็บเป็น scrypt hash; session token ถูกเก็บในรูป hash; ค่า TOTP ถูกเข้ารหัสก่อนจัดเก็บ

## Build และ runtime

- `pnpm dev` รัน Express/tRPC พร้อม Vite middleware บน port 3000
- `pnpm build` สร้าง client assets ที่ `dist/public` และ server bundle ที่ `dist/index.js`
- `Dockerfile` เป็น production container; health endpoint คือ `/api/health`
- route manifest สำหรับ Preview อยู่ที่ `client/public/manus-routes.json`

## แนวทางหน้าตาและการโต้ตอบ

คงรูปแบบ dashboard ภาษาไทยและระบบนำทางเดิมที่มี sidebar, กลุ่มเมนูตามงาน และหน้าจอแบบ responsive ใช้สีแบรนด์/ธีมที่จัดเก็บใน setting เดิม สไตล์เน้นข้อมูลชัดเจน การทำงานรวดเร็ว และลดสิ่งตกแต่งที่ไม่เกี่ยวกับงาน ไม่เปลี่ยน visual system ในงานนี้
