## Analog Input on Artron Farm One Board
* พิจารณาจาก Schematic Diagram https://dl.artronshop.co.th/Farm1/Schematic_IOXESP32%20Farm%20Base_2021-11-24.pdf

<img height="150" alt="image" src="https://github.com/user-attachments/assets/6d138e2d-d84c-4cdf-bae6-c64030c971c0" /><br><br>
<img height="300" alt="image" src="https://github.com/user-attachments/assets/42b8dcee-bd74-4bc1-8656-60c5be3b87b9" /><br><br>
<img width="315" height="319" alt="image" src="https://github.com/user-attachments/assets/d504a903-2ba2-48e7-973c-438483f47202" /><br>

* หากป้อน Analog Input เข้า A1 แรงดันจะถูกหาร 3 แล้วป้อนเข้าขา 36
* หากป้อน Analog Input เข้า A2 แรงดันจะถูกหาร 3 แล้วป้อนเข้าขา 39

## Code 1: ADC Reading on Artron Farm One's Analog Input
```
from machine import ADC, Pin
from time import sleep

adc = ADC(Pin(36))       # A1 Channel on Artron Farm One Board
adc.atten(ADC.ATTN_11DB) # for 3.3V Full range

while True:
    d = adc.read()
    print(d)
    sleep(1)
```

* Artron Farm One Board ใช้จงจร Voltage Divider และ ฺBuffer เพื่อลดสัญญาณลง 3 เท่า ทำให้สามารถรับสัญญาณสูงสุดได้ถึง 9.9V (จากปกติ 3.3V ใน ESP32 โดยทั่วไป) แต่ก็ส่งผลให้ output จากวงจรวัดทั่วไปที่ใช้แหล่งจ่ายไฟ 3.3V ซึ่งมี output ไม่เกิน 3.3V หรือ 5V มี resolution ลดลง 3 หรือ 2 เท่า ตามลำดับ คือแสดงค่า digital สูงสุดได้เพียง 4096/3 หรือ 4096/2 จากค่าเต็มสเกลที่ 4096
* อย่างไรก็ตาม Artron Farm One เตรียม header ที่เชื่อมต่อกับ IO pin ปกติ ไว้ด้วย ดังภาพ

<img height="400" alt="image" src="https://github.com/user-attachments/assets/fe9232e8-7ac7-4fac-bc7a-feaedd6e77d2" />
<img width="557" height="478" alt="image" src="https://github.com/user-attachments/assets/eda454bd-c2b5-4d0d-af0d-e16e01138c7c" />



* โดยมี pin ที่เชื่อมกับ ADC อยู่ 2 pins คือ 27 และ 32 ซึ่งทั้ง 2 ขานี้จะได้ resolution และ sensitivity มาตรฐานของ ESP32 คือ 3.3V = 2^12 = 4096

## Code 2: ADC Reading on Artron Farm One's Native Analog Input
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
## ADC Attenuation
* สิ่งที่ต้องพิจารณาในการใช้ ADC อย่างมีประสิทธิภาพบน MicroPython คือการกำหนด Attenuation ที่เหมาะสม
* เนื่องจากที่จริงแล้ว ADC บน ESP32 ใช้ Vref = 1.1V

$$ \text{Attenuation (dB)} = 20 \times \log_{10} \left( \frac{V_{in}}{V_{out}} \right) $$
$$ \frac{V_{in}}{V_{out}} = 10^{\text{dB}/20} = \text{Ratio} $$

* โดย  
\- Vin คือ แรงดันที่ป้อนให้กับ ESP32 เพื่อแปลงเป็นค่า digital  
\- Vout คือ แรงดันที่ ADC ได้รับ  
\- Ratio หรือ สัดส่วนระหว่าง Vin/Vout คืออัตราการลดทอนสัญญาณ  

* ที่ Attn = 0dB (ไม่มีการลดขนาดสัญญาณ) ค่า digital 4096 = 1.1V
* ESP32 สามารถตั้งค่า Attn เป็น -2.5dB -6dB และ -11dB เพื่อให้สามารถวัดแรงดันที่สูงกว่า 1.1V ได้  

<img width="624" height="177" alt="image" src="https://github.com/user-attachments/assets/ca065556-c7d7-4df6-ab55-536d6f4a3789" /><br>

\*  Vin = Vout * Ratio โดย Vin (max) = 1.1 * Ratio คือ Vin ที่ป้อนแล้วได้แรงดันที่ ADC 1.1V (maximum ADC voltage)<br>
\** Vin สูงสุดที่ Attn 11 dB คำนวณได้ 3.9V แต่ ESP32 รับแรงดันได้เพียง 3.3V ส่งผลให้ช่วงปลายของย่านนี้ มีปัญหา saturation และ nonlinearity<br>
\*** ถ้าเป็น MicrpPython Default ATTN จะเท่ากับ 0dB (Vref 1.1V) ต้องใช้ adc.atten(ADC.ATTN_11DB) เพื่อใช้ Vref 3.3V<br>
ถ้าเป็น Arduino C Default ATTN จะเท่ากับ 11dB (Vref 3.3V) ต้องใช้ analogSetAttenuation(ADC_0db); เพื่อใช้ Vref 1.1V<br>

<img width="650" height="380" alt="image" src="https://github.com/user-attachments/assets/97108ab8-d1e2-43dd-bd25-cd86f447ae76" />

* ความไม่เป็นเส้นตรงนี้ ผู้ใช้จึงควรเลือก ค่า ATTN และ พิจารณา Linear Range ให้เหมาะสมกับการวัด แล้วควรมีการทำ calibration เพื่อได้ค่าการวัดที่มีความแม่นยำ
