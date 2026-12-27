# คู่มือย้าย n8n 3.4.2, PostgreSQL และ Docker Compose ไปยัง Linux VPS ในยุโรป

เมื่อย้ายระบบ n8n ที่โฮสต์เองหรือชุดบริการ Docker Compose กับ PostgreSQL ไปยังเซิร์ฟเวอร์ใหม่ ปัญหามักเกิดจากสามจุดหลัก ได้แก่ การเปลี่ยนชื่อโฟลเดอร์ทำให้ Compose สร้าง prefix ของ volume เปลี่ยนไป การขาดคีย์ `N8N_ENCRYPTION_KEY` ระหว่างกู้คืน หรือการพยายามถอยรุ่นจาก n8n 3.x โดยเปลี่ยนแค่แท็กของ image

เอกสารนี้สรุปขั้นตอนตรวจสอบทางเทคนิคก่อนสลับระบบ พร้อมรายละเอียดและเงื่อนไขจริงของ KVM Linux VPS แบบดูแลระบบเองจาก MOTSELL ในเยอรมนีและฟินแลนด์

## สามจุดทางเทคนิคที่ต้องตรวจก่อนย้ายเซิร์ฟเวอร์

### 1. การเปลี่ยน prefix ของ volume และ `external: true` ใน Docker Compose

หากไฟล์ `compose.yaml` ไม่ได้ระบุ `name:` หรือใช้แฟล็ก `--project-name` Docker Compose จะนำชื่อโฟลเดอร์แม่มาเป็นชื่อโปรเจกต์และเติมไว้หน้าชื่อ volume ใน [การทดสอบชื่อโปรเจกต์ที่ทำซ้ำได้](https://github.com/motsell/motsell/blob/main/notes/compose-project-name.md) เมื่อปรับค่าไฟล์ `compose.yaml` เดียวกันในโฟลเดอร์ `original-workspace` และ `new-workspace` ชื่อ volume ของ PostgreSQL เปลี่ยนจาก `original-workspace_pgdata` เป็น `new-workspace_pgdata` ซึ่งจะทำให้ PostgreSQL บน VPS ใหม่เปิดขึ้นมาพร้อมฐานข้อมูลว่าง

ในทางกลับกัน การกำหนด `name:` แบบตายตัวหรือ `external: true` บนเครื่อง Docker เดียวกันจะปิดการเติม prefix ตามโปรเจกต์ ทำให้สองสภาพแวดล้อมอาจชี้ไปยังพื้นที่เก็บข้อมูลเดียวกันโดยไม่ตั้งใจ

ก่อนสั่งรันคอนเทนเนอร์บนเครื่องปลายทาง ให้ส่งออกไฟล์ JSON ที่ปรับค่าแล้วของต้นทางและปลายทางไว้เฉพาะในเครื่องตัวเอง (ห้ามอัปโหลดไฟล์เหล่านี้ขึ้น Git หรือบันทึกใน CI log เพราะ `docker compose config` จะขยายค่าตัวแปรสภาพแวดล้อมที่มีรหัสผ่านออกมาด้วย):

```sh
docker compose config --format json > source.json
```

เปรียบเทียบไฟล์ทั้งสองในเครื่องโดยไม่ส่งข้อมูลออกสู่เครือข่ายผ่าน [เครื่องมือตรวจสอบออฟไลน์บนเบราว์เซอร์](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave10_20261227&utm_content=th_docker_n8n) หรือ CLI `@motsell/compose-check`:

```sh
npx @motsell/compose-check@0.2.1 --file ./source.json --compare ./destination.json
```

การเปรียบเทียบจะช่วยชี้ความต่างของชื่อจริงของ volume และเครือข่าย เส้นทาง bind mount ตัว image และพอร์ตที่เปิดใช้งาน ชื่อที่ตรงกันไม่ได้คัดลอกข้อมูลให้โดยอัตโนมัติ คุณสามารถลองจำลองปัญหา volume ว่างและการกู้คืนแยกบน Linux VM แบบใช้แล้วทิ้งได้ที่ [แล็บฝึกกู้คืน PostgreSQL](https://github.com/motsell/compose-migration-lab)

### 2. คีย์เข้ารหัส ฐานข้อมูล PostgreSQL และสถานะของ n8n 3.4.2

การส่งออกเวิร์กโฟลว์เป็นไฟล์ JSON เพียงอย่างเดียวไม่ได้สำรองข้อมูลทั้งอินสแตนซ์ของ n8n การย้ายระบบต้องเก็บทั้งสี่ส่วนนี้ไว้ด้วยกัน:

1. ไฟล์ `.env` ส่วนตัวที่มีค่า `N8N_ENCRYPTION_KEY` เดิม เพื่อใช้ถอดรหัสข้อมูลเชื่อมต่อที่เก็บไว้ใน PostgreSQL
2. ไฟล์สำรองเชิงตรรกะของ PostgreSQL แบบ custom format (`pg_dump -Fc`) ที่ตรงรุ่นหลัก ([ชุดเริ่มต้น Compose ของ MOTSELL](https://github.com/motsell/n8n-compose-starter) ใช้ `postgres:17-alpine`)
3. volume แอปพลิเคชัน `n8n_data` ที่เมานต์ไว้ที่ `/home/node/.n8n`
4. การตั้งค่า Caddy และ volume ใบรับรองหากยังคงใช้โดเมนเดิม

ในการทดสอบสาธารณะวันที่ 2 ธันวาคม 2026 ด้วย n8n 3.4.2, PostgreSQL 17.12 และ Caddy 2.11.9 ([บันทึกการทดสอบ](https://github.com/motsell/n8n-compose-starter/blob/main/evidence/n8n-full-starter-20261202.md)) พบว่าขณะสร้างคอนเทนเนอร์ใหม่ Docker อาจคัดลอกไฟล์จาก image ลงใน volume ว่างโดยอัตโนมัติ ทำให้สคริปต์กู้คืนหยุดทำงานเพราะ volume ไม่ว่าง เมื่อกู้คืนลงโปรเจกต์ใหม่ควรหลีกเลี่ยงการสร้างไฟล์เริ่มต้นจาก image ก่อนแตกไฟล์สำรอง และห้ามลบข้อมูลใน volume ที่ใช้งานอยู่เพื่อเลี่ยงการตรวจสอบ

การอัปเกรดจาก n8n 2.x เป็น 3.4.2 จะเปลี่ยนโครงสร้างฐานข้อมูล หากต้องการถอยกลับไป 2.x ต้องกู้คืนข้อมูลสำรองก่อนอัปเกรดลงบน volume แยกต่างหาก การเปลี่ยนแค่แท็ก image ไม่ได้ย้อนโครงสร้างฐานข้อมูล ส่วนระบบที่ติดตั้งผ่าน `npm` หรือ `npx` ต้องย้ายมาใช้ Docker ก่อนขึ้นรุ่น 3.x และการสนับสนุน n8n 1.x จะสิ้นสุดในวันที่ 31 ธันวาคม 2026

### 3. คำนวณพื้นที่ดิสก์ระหว่างการย้ายข้อมูล

ระหว่างขั้นตอนกู้คืน ระบบปฏิบัติการ, Docker image, ไฟล์ dump ที่บีบอัด, ฐานข้อมูล PostgreSQL ที่แตกออกมาแล้วรวมดัชนี, ไฟล์ WAL และพื้นที่ชั่วคราวจะอยู่บนดิสก์เดียวกันพร้อมกัน โปรดดู [คู่มือ VPS สำหรับ n8n (EN)](https://motsell.com/en/guides/vps-for-n8n?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave10_20261227&utm_content=th_docker_n8n) และรวมขนาดโดยประมาณด้วย [เครื่องคำนวณพื้นที่ดิสก์สำหรับการย้าย Docker (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave10_20261227&utm_content=th_docker_n8n#migration-disk-fit)

## แพ็กเกจ KVM Linux VPS ในเยอรมนีและฟินแลนด์ (USD)

MOTSELL ให้บริการ KVM Linux VPS แบบดูแลเองพร้อมดิสก์ NVMe SSD ภายในเครื่องที่ [เยอรมนี (Nuremberg `nbg1`, Falkenstein `fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave10_20261227&utm_content=th_docker_n8n) และ [ฟินแลนด์ (Helsinki `hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave10_20261227&utm_content=th_docker_n8n) หลังส่งมอบคุณจะได้รับที่อยู่ IPv4 (และ IPv6 หากศูนย์ข้อมูลกำหนดให้) พร้อมสิทธิ์เข้าถึง SSH แบบ `root` ทรัพยากร vCPU ใช้ร่วมกันบนโฮสต์ และเครือข่ายสำรอง 10 Gbit/s เป็นการแชร์แบนด์วิดท์โดยไม่มีการการันตีความเร็วเฉพาะต่อ VPS

| แพ็กเกจ | สเปก | 1 เดือน | 3 เดือน | 6 เดือน | 12 เดือน |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

ราคาในแคตตาล็อกแสดงเป็นดอลลาร์สหรัฐ (USD) แพ็กเกจ 4 GB RAM เหมาะสำหรับการเริ่มต้นงานขนาดเล็ก หากต้องรันงาน build เบราว์เซอร์แบบ headless หรือข้อมูล JSON ขนาดใหญ่ควบคู่กับ PostgreSQL ควรเทียบแผน 8 GB หรือ 16 GB RAM ทุกแพ็กเกจมีเฉพาะ CPU และไม่มี GPU

[VPS สำหรับ Docker และ PostgreSQL (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave10_20261227&utm_content=th_docker_n8n#order) · [แพ็กเกจ VPS สำหรับ n8n (EN)](https://motsell.com/en/n8n-vps?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave10_20261227&utm_content=th_docker_n8n#order) · [Minecraft Java VPS (8 GB / 16 GB)](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave10_20261227&utm_content=th_docker_n8n#order) · [ประเมินการย้ายบอต Telegram (EN)](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave10_20261227&utm_content=th_docker_n8n)

สำหรับการเชื่อมต่ออัตโนมัติและการดึงข้อมูลแผน VPS สามารถใช้ [เซิร์ฟเวอร์ VPS Catalog MCP (MIT)](https://github.com/motsell/vps-catalog-mcp) (ในดัชนี [TensorBlock MCP Index](https://tensorblock.co/mcp/servers/github-motsell-vps-catalog-mcp-7d5e11f6)) และ [MOTSELL Go SDK บน pkg.go.dev](https://pkg.go.dev/github.com/motsell/partner-go-sdk)

## การชำระเงิน คิวทรัพยากร และการดูแลระบบ

สำหรับการสั่งซื้อครั้งแรก ไม่จำเป็นต้องสมัครบัญชี MOTSELL หรือเติมยอดเงินล่วงหน้า หลังชำระเงินเรียบร้อยจะได้รับลิงก์เข้าพอร์ทัลทางอีเมล เพื่อเลือกเมืองที่ว่าง ([รายการศูนย์ข้อมูล](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave10_20261227&utm_content=th_docker_n8n)) และอิมเมจ Linux (รวมถึง Ubuntu 24.04 พร้อม Docker CE และปลั๊กอิน Compose ในหมวด Applications หากมีให้เลือก)

การชำระเงินดำเนินการผ่าน Digiseller รายการ API ปัจจุบันของสินค้า (`id_d=2988381`, `v=2`) ระบุบัตรธนาคาร (`Card`), `Alipay`, `PIX`, `PhonePe (UPI)`, `SberPay`, `Faster Payments System`, `Binance Pay`, `USDT`, `Bitcoin`, `Litecoin`, `Ethereum`, `WebMoney`, `PAYMER`, บัตรของขวัญ และ `Digiseller` ช่องทางที่ใช้ได้จริงตามประเทศหรือบัญชีของคุณ สกุลเงิน และยอดรวมสุดท้ายจะแสดงบนหน้าชำระเงินก่อนยืนยัน โดยไม่รับประกันช่องทางหรือสกุลเงินท้องถิ่นเฉพาะ

โปรดตรวจสอบเงื่อนไขการใช้งานสามข้อก่อนสั่งซื้อ:

- หากความจุในตำแหน่งที่เลือกมีจำกัดชั่วคราว คำสั่งซื้ออาจเข้าสู่คิวรอ และระยะเวลาเช่าจะเริ่มนับเมื่อส่งมอบเซิร์ฟเวอร์
- เซิร์ฟเวอร์เป็นแบบดูแลเองทั้งหมด การอัปเดตระบบปฏิบัติการ การอัปเกรด n8n การตั้งค่า DNS และสำรองข้อมูลนอกเซิร์ฟเวอร์เป็นความรับผิดชอบของผู้เช่า
- เซิร์ฟเวอร์ตั้งอยู่ในเยอรมนีและฟินแลนด์ หากผู้ใช้หลักอยู่ในประเทศไทยหรือเอเชียตะวันออกเฉียงใต้ควรทดสอบค่า latency จริงก่อนเลือกตำแหน่ง หากมีคำถามเรื่องการชำระเงินหรือใบแจ้งหนี้ก่อนสั่งซื้อ ติดต่อได้ที่ `support@motsell.com`
