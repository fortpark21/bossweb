# bossweb — หน้ารวมโปรเจกต์ของบอส

🌐 **เว็บจริง:** https://fortpark21.github.io/bossweb/

หน้าเว็บที่รวมผลงานทุกชิ้นของบอสไว้เป็น "ตลับเกมบนชั้น" กดการ์ดแล้วไปที่ผลงานได้เลย
มีช่องค้นหา ตัวกรองประเภท/สถานะ และป้ายนับคนเข้าชมของทุกเว็บ (จาก GoatCounter)

ไม่มีเซิร์ฟเวอร์ ไม่มีฐานข้อมูล ไม่ต้อง build: **ทุกอย่างอยู่ในไฟล์ HTML ล้วน** แก้ไฟล์แล้วอัปขึ้น `main` ก็จบ

## ในรีโปมีอะไรบ้าง

| ไฟล์ | คืออะไร | เปิดที่ |
|---|---|---|
| `index.html` | หน้ารวมโปรเจกต์ (ข้อมูลการ์ดฝังอยู่ในบรรทัด `const DATA = /*DATA*/…/*END*/`) | [/bossweb/](https://fortpark21.github.io/bossweb/) |
| `README.md` | ไฟล์นี้ | |
| `thaikeyhelper/ThaiKeyHelper.exe` | สำเนาสำรองของ ThaiKeyHelper 1.0.0 (ปุ่มบนการ์ดชี้ไป GitHub Releases แล้ว; การ์ดใช้ช่อง `dl`, `desc`, `note` เพิ่ม) | [ดาวน์โหลด](https://fortpark21.github.io/bossweb/thaikeyhelper/ThaiKeyHelper.exe) |

## การ์ดบนหน้าแรกตอนนี้ (8 ใบ)

| การ์ด | ประเภท | ลิงก์ผลงาน | ลิงก์เบื้องหลัง |
|---|---|---|---|
| ThaiKeyHelper | อื่น ๆ | ปุ่มดาวน์โหลดจาก [GitHub Releases](https://github.com/fortpark21/thai-key-helper/releases/latest) (โปรแกรม Windows) | [GitHub](https://github.com/fortpark21/thai-key-helper) |
| petit-planet | เกม | [petit-planet-farm-planner](https://fortpark21.github.io/petit-planet-farm-planner/) | [GitHub](https://github.com/fortpark21/petit-planet-farm-planner) |
| ตัวช่วยจัดคลัง Petit Planet | เว็บแอป | [petit-planet-inventory](https://fortpark21.github.io/petit-planet-inventory/) | [GitHub](https://github.com/fortpark21/petit-planet-inventory) |
| menalars | เกม | [menalars](https://fortpark21.github.io/menalars/) | [GitHub](https://github.com/fortpark21/menalars) |
| AutoGenSubtitle | อื่น ๆ | – (โปรแกรมบนพีซี) | GitHub `ThaiSubMaker` (รีโปส่วนตัว) |
| YouTube on CD | อื่น ๆ | [cd-player-web](https://fortpark21.github.io/cd-player-web/) | [GitHub](https://github.com/fortpark21/cd-player-web) |
| ชั้นวางเกมของ Mizen | เกม | [mizengames.netlify.app](https://mizengames.netlify.app) | – |
| CharRoster | เว็บแอป | [https://fortpark21.github.io/charroster-web/](https://fortpark21.github.io/charroster-web/) | GitHub `charroster-web` (แยกรีโป, ไม่อยู่ใต้ bossweb) |

ตรวจแล้ว (14 ธ.ค. 2026) ลิงก์ผลงานทุกอันเปิดได้

## เปิดหน้าแรกได้ 3 แบบ

| ลิงก์ | ใครใช้ | ทำอะไรได้ |
|---|---|---|
| [`/bossweb/`](https://fortpark21.github.io/bossweb/) | คนทั่วไป | ดูอย่างเดียว ไม่เห็นปุ่มแก้ไข ป้ายโหมด และปุ่ม/ป้าย "เบื้องหลัง" (GitHub ฯลฯ) |
| [`/bossweb/#view`](https://fortpark21.github.io/bossweb/#view) | ทุกคน | บังคับโหมดดูอย่างเดียว |
| [`/bossweb/#admin`](https://fortpark21.github.io/bossweb/#admin) | บอส | เพิ่ม / แก้ / ลบการ์ดได้ และเห็นปุ่ม "เบื้องหลัง" (ไม่มีรหัสผ่าน) |

> โหมด `#admin` แก้ได้แค่ **ในเบราว์เซอร์เครื่องที่เปิดอยู่เท่านั้น** (เก็บใน localStorage ชื่อ `bossweb.v1`)
> คนอื่นจะยังไม่เห็นอะไรเปลี่ยน จนกว่าจะ "ส่งออก แล้วอัปขึ้น GitHub" ตามขั้นตอนข้างล่าง

## วิธีเพิ่ม / แก้การ์ด

### ทางที่ 1: ให้ Claude แก้ให้ (ง่ายสุด)
บอกในแชทว่าจะเพิ่ม/แก้การ์ดอะไร Claude จะแก้ `DATA` ใน `index.html` แล้วเปิด PR ให้ บอสกด **Merge** อย่างเดียว

### ทางที่ 2: แก้เองผ่านหน้าเว็บ
1. เปิด https://fortpark21.github.io/bossweb/#admin มุมขวาบนจะขึ้นป้าย **โหมดแอดมิน**
2. แก้การ์ด:
   - **+ เพิ่มโปรเจกต์** = เพิ่มการ์ดใหม่ · ปุ่ม **แก้ไข / ลบ** อยู่ใต้การ์ดแต่ละใบ
   - ช่องในฟอร์ม: ชื่อ, ประเภท (เว็บแอป / เกม / อื่น ๆ), สถานะ (กำลังทำ / เสร็จแล้ว / พักไว้)
   - **ลิงก์ผลงาน** = หน้าเว็บที่คนอื่นเปิดใช้ได้ · **ลิงก์เบื้องหลัง** = GitHub, Claude, Supabase ฯลฯ
     (ต้องมีอย่างน้อย 1 อัน · หน้าในเว็บเดียวกันใส่แบบ `./charroster/` ได้)
   - รูป: วาง URL รูป หรือกดเลือกไฟล์ (ระบบย่อเหลือกว้าง 480px ให้เอง)
3. กด **ส่งออกไฟล์อ่านอย่างเดียว** → ได้ไฟล์ `boss-projects-readonly.html` ในโฟลเดอร์ดาวน์โหลด
4. **เปลี่ยนชื่อไฟล์นั้นเป็น `index.html`**
5. เปิด https://github.com/fortpark21/bossweb/upload/main → ลากไฟล์ `index.html` ใส่
   → เลือก **Commit directly to the `main` branch** → กด **Commit changes**
6. รอ 1–3 นาที แล้วเปิดเว็บใหม่ด้วย **Ctrl+F5**

### ข้อควรรู้
- **ไฟล์ที่ส่งออกจะตัดลิงก์เบื้องหลังทิ้ง** เพื่อไม่ให้คนทั่วไปเห็น ลิงก์พวกนี้เหลืออยู่แค่ในเบราว์เซอร์ที่ใช้ `#admin`
  → อย่าล้างข้อมูลเว็บนี้ในเบราว์เซอร์ (Clear site data)
  (หมายเหตุ: `index.html` ตอนนี้ถูกแก้ผ่าน PR โดยตรง จึงยังมีลิงก์เบื้องหลังอยู่ ส่วนใหญ่เป็นรีโป GitHub; รีโปส่วนตัว/Supabase คนอื่นเปิดไม่ได้อยู่แล้ว)
- เปิด `#admin` จากเครื่องอื่นครั้งแรก จะเริ่มจากข้อมูลในไฟล์
- ถ้าเบราว์เซอร์บันทึกไม่ได้ (เช่นโหมดไม่ระบุตัวตน) จะมีแถบเตือนสีแดง → แก้ในหน้าต่างปกติแทน
- ถ้าแก้ไฟล์เองแล้วการ์ดหายหมด แปลว่า JSON ระหว่าง `/*DATA*/` กับ `/*END*/` เสีย (เช่นลืมจุลภาค)

## ตัวนับคนเข้าชม (GoatCounter)

ป้ายด้านบนหน้าแรกโชว์ **ยอดรวมทุกเว็บ** + **7 วันล่าสุด** + **ป้ายคะแนนแยกตามเว็บ** และแต่ละการ์ดมีตัวเลข "… ครั้ง"

ทำงานแบบนี้:
1. ทุกเว็บของบอสมีสคริปต์นี้ไว้ท้ายหน้า (ส่งยอดเข้าบัญชี GoatCounter `fortpark21`):
   ```html
   <script data-goatcounter="https://fortpark21.goatcounter.com/count" async src="//gc.zgo.at/count.js"></script>
   ```
   ตอนนี้ใส่แล้วใน: bossweb, bossweb/charroster, petit-planet (2 หน้า), petit-planet-inventory, menalars, cd-player-web
2. หน้าแรกอ่านตัวเลขจาก `https://fortpark21.goatcounter.com/counter/<path>.json` (สาธารณะ ไม่ต้องใช้รหัส)
   - `TOTAL` = ยอดรวมทุกเว็บ, `TOTAL?start=week` = 7 วันล่าสุด
   - ยอดต่อการ์ด = `path` ของลิงก์ผลงาน เช่น `/menalars/` + `/menalars/index.html`
     (หน้าที่ตั้งชื่อ path เอง และเว็บนอก `fortpark21.github.io` ให้เพิ่มใน `GC_EXTRA` ใน `index.html`)
3. GoatCounter อัปเดตตัวเลขทุก ~4 ชั่วโมง ตัวเลขจึงไม่ขยับทันที

ต้องเปิดตัวเลือก **Allow adding visitor counts on your website** ไว้ที่
https://fortpark21.goatcounter.com/settings/main (เปิดแล้ว ณ 12 ธ.ค. 2026)
ถ้าปิดหรือ GoatCounter ล่ม ป้ายตัวนับจะซ่อนตัวเอง หน้าเว็บส่วนอื่นยังใช้ได้ปกติ

**เพิ่มตัวนับให้เว็บใหม่:** วางสคริปต์ข้อ 1 ไว้ก่อน `</body>` ของเว็บนั้น แล้วใส่ลิงก์ผลงานของการ์ดให้ตรงกับเว็บนั้น

## Character Codex (ย้ายไปรีโป `charroster-web` แล้ว)

สมุดรวมตัวละครจากเรื่องที่ชอบ เปิดครั้งแรกจะว่าง กด **＋ เพิ่มเรื่อง** แล้วทำตามวิซาร์ด 3 ขั้น:
1. พิมพ์ชื่อเรื่อง (ไทยหรืออังกฤษ)
2. เลือกเรื่องที่ตรงจากผลค้นหา
3. ระบบดึงรายชื่อตัวละครมาให้อัตโนมัติ

แหล่งข้อมูลฟรี ไม่ต้องมีคีย์: **AniList** (อนิเมะ/มังงะ), **TVmaze** (ซีรีส์), **Wikidata** (หนัง/เกม/ชื่อไทย)

- ข้อมูลที่เพิ่มเก็บในเบราว์เซอร์ (localStorage `charroster.userdata.v1`) ไม่มีเซิร์ฟเวอร์
- ใช้ **⬇ ส่งออก JSON** เก็บสำรอง และ **⬆ นำเข้า JSON** เพื่อย้ายไปเครื่องอื่น
- หน้านี้ย้ายออกจาก bossweb ไปอยู่ [charroster-web](https://github.com/fortpark21/charroster-web) แก้ต่อที่นั่น (รีโป [CharRoster](https://github.com/fortpark21/CharRoster) เป็นแอป React+Express ที่ต้องมีเซิร์ฟเวอร์ และยังเป็นส่วนตัว)
  หน้านี้เป็นไฟล์ HTML เดี่ยวที่แก้ต่อเองในรีโปนี้

## Deploy (GitHub Pages)

- เว็บขึ้นจาก branch **`main`** โฟลเดอร์ราก (`/`) อัตโนมัติ
- อะไรที่ merge / commit เข้า `main` จะขึ้นเว็บภายใน 1–3 นาที → เปิดใหม่ด้วย **Ctrl+F5**
- ดูสถานะการ deploy ได้ที่ https://github.com/fortpark21/bossweb/actions
- รีโปต้องเป็น **Public** (GitHub Pages ฟรีใช้กับรีโปส่วนตัวไม่ได้)

ลองบนเครื่องตัวเองก่อนขึ้นจริง:
```bash
python3 -m http.server 8000    # รันในโฟลเดอร์รีโป แล้วเปิด http://localhost:8000/
```
(ตัวนับ GoatCounter ไม่นับยอดจาก localhost)
