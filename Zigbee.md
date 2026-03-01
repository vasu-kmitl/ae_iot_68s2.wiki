# Equipment:
* Firebeetle 2 Board ESP32-C6 Microcontroller\
https://www.hackster.io/tech_nickk/getting-started-with-zigbee-on-beetle-esp32-c6-mini-5f68b1
* SONOFF Zigbee 3.0 USB Dongle Plus | ZBDongle-P\
https://sonoff.tech/products/sonoff-zigbee-3-0-usb-dongle-plus-zbdongle-p

## Official Espressif's Zigbee Page
* https://docs.espressif.com/projects/arduino-esp32/en/latest/zigbee/zigbee.html

## Tutorial ที่น่าสนใจ:
* https://wiki.seeedstudio.com/xiao_esp32c6_zigbee_arduino/

`
# 🎯 ภาพรวมระบบ (Smart Irrigation Lab)

ระบบ 3 ชั้น:

```
[ Soil Node ]      [ Valve Node ]
        \               /
         \             /
          --- Zigbee ---
                 |
        [ Coordinator (Dongle) ]
                 |
           Zigbee2MQTT
                 |
              MQTT
                 |
        Dashboard / Automation
```

---

# 🔵 บทบาทของแต่ละส่วน

### 1️⃣ Node (ESP32-C6)

ทำหน้าที่เป็น “อุปกรณ์ปลายทาง”

* Soil node → วัดค่า → report
* Valve node → รับคำสั่ง → เปิด/ปิด

มันไม่รู้จัก MQTT
มันไม่รู้จัก cloud
มันรู้แค่ Zigbee

---

### 2️⃣ Coordinator (Dongle)

ทำหน้าที่เป็น

> “ผู้ควบคุมเครือข่าย Zigbee”

* สร้าง network
* อนุญาต join
* จัดการ security
* route ข้อมูล

มันไม่รู้เรื่อง irrigation logic

---

### 3️⃣ Zigbee2MQTT

ทำหน้าที่เป็น

> “ตัวแปลภาษา”

Zigbee ⇄ MQTT

มันคือ bridge

---

### 4️⃣ MQTT layer

ทำหน้าที่เป็น

> “data bus”

* publish soil
* subscribe valve
* automation logic
* dashboard

---

# 🧠 Concept สำคัญที่ควรเข้าใจ

### 🔹 Node ต้องเป็นมาตรฐาน

ถ้า node ประกาศตัวเป็น:

* On/Off Light
* Temperature Sensor
* Humidity Sensor

Coordinator จะเข้าใจทันที

---

### 🔹 Coordinator ไม่ต้องเขียนโปรแกรม

Dongle ไม่ต้อง flash code
มันแค่ทำงานร่วมกับ Zigbee2MQTT

---

### 🔹 Application logic ไม่ควรอยู่ใน node

ตัวอย่าง:

❌ Soil node เปิดวาล์วเอง
✅ MQTT/Automation ตัดสินใจ

เพราะ:

* เปลี่ยน logic ได้ง่าย
* scale ได้
* debug ง่าย

---

# 🔥 Smart Irrigation Concept ที่ดี

ข้อแนะนำ structure ในเชิง concept:

```
Soil node → publish moisture
MQTT → ตัดสินใจ
Valve node → execute command
```

แยก sensing ออกจาก actuation

---

## ลำดับงานตาม Layer

> “Device layer”
> “Control logic layer”
> “Data analytics / optimization layer”

---

# 💡 สิ่งที่ควรตกผลึกก่อนลงรายละเอียด
1. ชนิด Valve: binary (ON/OFF) หรือ proportional?
2. ชนิด Soil Sensor: threshold control หรือ hysteresis?
3. Automation จะอยู่ที่ Node-RED หรือ Python script?
4. ระบบนี้เป็น centralized control ใช่ไหม? (ไม่ให้ node ตัดสินใจเอง)

---

# 🔮 มุมมองในอนาคต (แต่ยังไม่ต้องทำตอนนี้)

* Sleepy end device (ประหยัดแบต)
* Multi-zone
* Fail-safe (ถ้า MQTT ล่ม)
* Manual override

`