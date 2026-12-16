# VillaDash — delivery outcomes

- [ ] Import the attached VillaDash source into the freshly initialized `villadash` managed React/Express/tRPC/Drizzle/MySQL-compatible project, while preserving its fresh managed declaration/configuration, `.git`, installed environment, and local secrets.
- [ ] Preserve and validate existing booking, Customer mapping, housekeeping and Audit, LINE OA, competitor pricing, seasonal settings, and associated operations flows.
- [ ] PDF booking output uses the selected uploaded PDF booking template and saved field positions to place booking values; do not use OCR to read PDF text.
- [ ] Redesign the public Sale Page in Thai as a premium, responsive villa/resort storefront, with configurable hero/booking CTA, gallery, villa/room details, amenities, packages/pricing, reviews, location/map, FAQ/policies, and footer sections as appropriate. Use balanced, restrained motion and honor `prefers-reduced-motion`.
- [ ] Provide theme presets and controls for colors, typography, images, spacing, and section visibility/order, plus clear desktop/mobile live preview in the editor. Preserve booking flow, price/availability data, Sale Page-to-Customer field mapping, and public booking behavior.
- [ ] Create the requested `bright` default admin only once at server startup when no claim/admin exists; read its password from the protected `VILLADASH_DEFAULT_ADMIN_PASSWORD` secret, never source/client code, and require TOTP setup at first login.
- [ ] Inspect managed DB migration history and apply only pending additive migrations; do not reset, drop, or seed over data.
- [ ] Run `pnpm check`, `pnpm test`, `pnpm build`; verify route manifest and managed runtime health.
- [ ] Save the finished changes to canonical `origin/main` checkpoint and publish through the managed permanent publication flow; report a live URL only after confirmed successful publication.
- [ ] Add secure rescheduling for upcoming bookings: staff can select a new check-in date, all stay dates shift consistently while preserving the booked number of nights and price, and blocked/conflicting dates are rejected before saving; preserve audit history and remind staff to sync OTA calendars.
- [ ] Refresh the Thai Sale Page with a modern, responsive resort storefront visual treatment while keeping existing booking behavior and accessibility preferences intact.
- [x] Shorten the operations sidebar with accessible collapsible navigation groups, keep the active page's group expanded, and retain usable scrolling on narrow screens.
- [ ] Sale Page: เปลี่ยนป้าย “ห้อง/ยูนิต” เป็น “ชื่อบ้าน”, default `seawarin` (ย้ายเฉพาะชื่อเก่า “วิลล่าส่วนตัว” และไม่ทับชื่อที่ผู้ใช้กำหนด), เพิ่มบ้านเลขที่และ URL Google Maps ที่ตรวจสอบความปลอดภัยก่อนใช้; แสดงบ้านเลขที่และแผนที่ในหน้า Sale โดยคง `room` key ภายในและไม่สร้าง inventory รายห้อง.
- [ ] แม่แบบหนังสือยืนยันการจองใช้ style ชุดเดียวกับ PDF template สำหรับสี ฟอนต์ ขนาด และการจัดแนว; โลโก้/ระยะขอบจากภาพพื้นหลัง PDF คงไว้ และพิกัดฟิลด์ที่บันทึกแล้วห้ามขยับหรือเขียนทับ.
- [ ] อนุญาตให้ออกเอกสารได้โดยไม่สร้างรายการจอง: แสดงคำเตือนและขอการยืนยันก่อน, เก็บ snapshot/ผู้รับ/เหตุผล/ผู้ออก/เวลาในประวัติแยกหน้า และยังคง Audit.
- [ ] ลบ `<header class="topbar">` ทั้งชุด; บนจอเล็กยังมีตัวควบคุมเปิด navigation ที่เข้าถึงได้โดยไม่สร้าง topbar กลับมา.
- [ ] ธีมคริสต์มาส ฮาโลวีน สงกรานต์ และการเฉลิมฉลองใช้ภาพประกอบ SVG ที่ bundle ในโฟลเดอร์ public; ไม่ใช้อีโมจิหรือ URL รูปภาพภายนอกเป็นของตกแต่ง.
