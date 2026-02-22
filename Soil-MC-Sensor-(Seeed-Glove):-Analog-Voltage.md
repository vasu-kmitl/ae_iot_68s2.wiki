## Pinouts

Capacitive Moisture Sensor is a soil moisture sensor based on capacitance changes.
* https://wiki.seeedstudio.com/Grove-Capacitive_Moisture_Sensor-Corrosion-Resistant/

<img height="300" alt="image" src="https://github.com/user-attachments/assets/4e165800-6559-4daf-b28a-896f88eadf62" />

## Schematic
<img width="1257" height="354" alt="image" src="https://github.com/user-attachments/assets/413af38b-74b1-4681-8602-96b5904da0b1" />

## Reading
* เนื่องจาก output เป็น analog voltage สามารถใช้ analog channel เพื่ออ่านค่าได้
* ให้ศึกษาเรื่อง ADC เพื่อให้อ่านค่าได้อย่างเหมาะสมแม่นยำ<br>
https://github.com/vasu-kmitl/ae_iot_68s1/wiki/ADC

* ในกรณีนี้ เลือกใช้ Native IO27 เพื่ออ่านค่า
<img width="563" height="1000" alt="image" src="https://github.com/user-attachments/assets/85c805c0-841d-484f-931f-ca6c18a8165e" />

## ADC Reading on Artron Farm One's Native Analog Input
```
from machine import ADC, Pin
from time import sleep

adc = ADC(Pin(32))       # IO32 (Native ESP32 port / No extra circuit on Artron Farm One Board)
adc.atten(ADC.ATTN_11DB) # for 3.3V Full range

while True:
    d = adc.read()
    print(d)
    sleep(1)
```

## Calibration
* ในการใช้งานที่ถูกต้อง จำเป็นต้องมีการ calibrate ค่าของ sensor ให้สัมพันธ์กับค่าทางกายภาพจริงที่ต้องการอ่าน
* ในกรณีนี้ เป็นการใช้เซนเซอร์เพื่อวัดค่าความชื้น จึงต้องทำการ calibrate ค่าของเซนเซอร์กับความชื้นดิน
* ตัวอย่างส่วนใหญ่นิยมอ่านค่าเซนเซอร์จุ่มน้ำแทนความชื้น 100% และเซนเซอร์ในอากาศแทนความชื้น 0% ซึ่ง 
* แนวคิดข้างต้น "ผิด" เนื่องจากสิ่งที่ต้องการวัดที่จริง คือ ความชื้นใน "ดิน" โดยการอ่านค่า capacitance ซึ่งวิธีข้างต้นไม่มีดิน ค่าที่ได้จึงเป็นเพียงตัวแทน capacitance ของน้ำและอากาศ
* วิธีที่ถูกต้องคือการเตรียมตัวอย่างดินที่ความชื้นต่างๆกัน ตั้งแต่แห้งสนิท (ด้วยตู้อบลมร้อน) ไปจนถึงเปียกที่ field capacity (อิ่มตัวด้วยน้ำ/อุ้มน้ำโดยไม่หยดหรือล้นออกมา) ทำแล้ววัดค่า digital number ที่สัมพันธ์กับ capacitance ที่ความชื้นที่ต่างกันนั้น
* ควรทดลองโดยมีค่าความชื้น 4-5 ระดับ และแต่ละระดับ มีจำนวนตัวอย่าง 3 ซ้ำเป็นอย่างน้อย
* หลังจากการวัด ให้นำดินไปอบในตู้อบลมร้อน ชั่งมวลดินทั้งเปียกและแห้ง แล้วคำนวณค่าความชื้น ดังนี้<br>

**MC=(w−d)/w∗100<br>**
where <br>
\- MC is the moisture content (% dry basis)<br>
\- w is the weight while wet<br>
\- d is the weight while dry<br>

* จากนั้นนำไป plot graph แล้วหาสมการ regression เพื่อใช้ในการคำนวณค่าความชื้นจากค่า digital number ที่ได้
<img width="573" height="384" alt="image" src="https://github.com/user-attachments/assets/61eee3fd-a25c-4623-9a26-cf307129051a" />

