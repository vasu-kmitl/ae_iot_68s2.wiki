# Modbus XY-MD03 Temperature & RH Module
_(เป็นโมดูลเดียวกันกับ XY-MD02 ต่างกันที่ casing)_
* https://shopee.co.th//Diymore-DC5-28V-RS485-เครื่องส่งสัญญาณอุณหภูมิและความชื้น-Modbus-XY-MD03-เครื่องเก็บอุณหภูมิและความชื้น-PE-กันน้ํา-i.166913933.23883756229
* https://attach01.oss-us-west-1.aliyuncs.com/IC/Datasheet/GY21249.pdf

## Wiring
<img height="300" alt="image" src="https://github.com/user-attachments/assets/00a1f4e9-91b8-4ce8-8962-07a0f4234e2b" />

## MODBUS Functions
<img width="712" height="817" alt="image" src="https://github.com/user-attachments/assets/60f7fbf8-8cb2-46ec-b26e-766c17594687" />

# Format คำสั่งเพื่อขอข้อมูล (request) จากอุปกรณ์ (Slave)
```
[Slave Address] 
[Function Code] 
[Register Address [High byte] [Low Byte]]  // ตำแหน่งของ register แรก
[Register Number [High byte] [Low Byte]]   // จำนวน register ที่ต้องการขอ
[CRC [High byte] [Low Byte]] // ตรวจสอบความถูกต้องของการส่งข้อมูล
```
# Format ข้อมูลที่ตอบกลับ (response) จากอุปกรณ์ (Slave)
```
[Slave Address] 
[Function Code] 
[Register #1 [High byte] [Low Byte]]
…
[Register #N [High byte] [Low Byte]] // ตามจำนวนที่ขอ
[CRC [High byte] [Low Byte]] // ตรวจสอบความถูกต้องของการส่งข้อมูล
```
## ตัวอย่างการอ่านค่าจาก Modbus XY-MD03
* https://khunsomsak.medium.com/วิธีใช้-rs485-high-precision-sht20-temperature-humidity-sensor-e813418724bc

## ตัวอย่างการ request ขอข้อมูลจากอุปกรณ์ (Slave)
<img width="590" height="227" alt="image" src="https://github.com/user-attachments/assets/c72db99e-fbbb-4eac-b5a2-be21acb982e7" />

## ตัวอย่างการตอบกลับ (พร้อมข้อมูล) จากอุปกรณ์ (Slave)
<img width="612" height="322" alt="image" src="https://github.com/user-attachments/assets/fcea8bc4-8d09-48eb-82a0-b802a0af6670" />

## RS485 Pinout for Artron Farm One Board
* https://dl.artronshop.co.th/Farm1/Schematic_IOXESP32%20Farm%20Base_2021-11-24.pdf
<img width="205" height="69" alt="image" src="https://github.com/user-attachments/assets/f33e242a-a056-4026-a4cc-e58cd4003e00" />

# Code
* https://github.com/vasu-kmitl/ae_iot_68s1/blob/main/xy_md03.py

```
# Modbus XY-MD03 Temperature & RH Module
# Works on ESP32 MicroPython

from machine import UART, Pin
import time

# For Artron Farm 1 board https://dl.artronshop.co.th/Farm1/Schematic_IOXESP32%20Farm%20Base_2021-11-24.pdf
TX_PIN = 15     # ESP32 example
RX_PIN = 4
DE_RE  = 2      # DE+RE̅ tied together

uart = UART(1, baudrate=9600, bits=8, parity=None, stop=1, tx=TX_PIN, rx=RX_PIN)
de = Pin(DE_RE, Pin.OUT)
de.value(0)  # start in read mode

def crc16(data: bytes):
    crc = 0xFFFF
    for b in data:
        crc ^= b
        for _ in range(8):
            crc = (crc >> 1) ^ 0xA001 if (crc & 1) else (crc >> 1)
    # return little-endian (Lo, Hi) as sent on the wire
    return bytes([crc & 0xFF, (crc >> 8) & 0xFF])

def txrx(req: bytes, resp_len: int) -> bytes:
    frame = req + crc16(req) # append CRC and transact
    de.value(1)              # set to send
    time.sleep_us(100)
    uart.write(frame)
    uart.flush()
    de.value(0)              # set to read
    time.sleep_ms(50)        # give slave time to respond
    return uart.read(resp_len) or b""

def read_temp_rh(addr=1):
    # Function 0x04: Read Input Registers, start=0x0001, qty=0x0002 (temp & RH)
    req = bytes([addr, 0x04, 0x00, 0x01, 0x00, 0x02])
    # Expected response: addr, 0x04, bytecount=4, T_hi, T_lo, H_hi, H_lo, CRC_lo, CRC_hi  -> 9 bytes
    resp = txrx(req, 9)
    if len(resp) != 9 or resp[0] != addr or resp[1] != 0x04 or resp[2] != 4:
        raise RuntimeError("Bad/empty response: %r" % resp)
    # verify CRC
    if crc16(resp[:-2]) != resp[-2:]:
        raise RuntimeError("CRC mismatch")
    t_raw = (resp[3] << 8) | resp[4]
    # signed 16-bit for temperature (tenths of °C)
    if t_raw & 0x8000:
        t_raw -= 0x10000
    h_raw = (resp[5] << 8) | resp[6]
    temp_c = t_raw / 10
    rh = h_raw / 10
    return temp_c, rh

# demo
while True:
    try:
        t, h = read_temp_rh(addr=1)
        print("T = %.1f °C, RH = %.1f %%RH" % (t, h))
    except Exception as e:
        print("Error:", e)
    time.sleep(2)
```
