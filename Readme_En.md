```text
DIY 17 harmonic equatorial mount, using two 17 harmonic reducers and two 42 stepper motors.

Tutorial https://www.bilibili.com/video/BV1A7Lq6nEEo/?spm_id_from=333.1387.upload.video_card.click&vd_source=d0476bc23ee15909b0cea5e7ea9d3f81
Divided into different chapters.
Files will be continuously improved (you can contact me for improvements based on practical experience).


Fabrication Notes

1. Insulate the circuit board.
2. If your self-soldered board doesn't fit, do not force it in, as it can easily damage the hardware (reserved space 64*85*20mm).
3. There is redundant space; those with strong hands-on skills can modify the modeling to add a laser module.
4. Modify settings such as the reduction ratio according to the circuit board seller's prompts (300:1).
5. Motors use 42 stepper motors, 0.9 step angle, height 40mm.
6. Modify the motor wires according to the pins prompted by the circuit board seller. ****BEFORE PURCHASING****, contact the motor customer service to modify them, and crimp a 4-pin XH2.54mm terminal connector.
&&& tip: NEVER hot-plug the motor, it will burn out the circuit board! &&&&
&&& tip: NEVER hot-plug the motor, it will burn out the circuit board! &&&&
&&& tip: NEVER hot-plug the motor, it will burn out the circuit board! &&&&

1. Harmonic model ZXF17-100, Jiuying Harmonic official Taobao store link
https://item.taobao.com/item.htm?id=711171186832&skuId=4986207825026&spm=a21m98.27004841
&&& tip: Remember to tell customer service that it needs to be equipped with a 42 stepper motor &&&&
&&& tip: Remember to tell customer service that it needs to be equipped with a 42 stepper motor &&&&
&&& tip: Remember to tell customer service that it needs to be equipped with a 42 stepper motor &&&&
2. The harmonic does not need a flange installed, but the manufacturer's included extension block needs to be added.

1. Square shell JLCPCB sheet metal, tell customer service to put the weld seam in the front (reference images are in the same subfolder).
2. Quanzhou CNC parts are placed in the developer program, search "LQ17" to find them.
3. 3D printed parts have 50% infill, print according to file annotations, matte PETG is recommended, cost-effective and layer lines are not obvious.
4. After receiving the machined parts, check if the holes are punched through and if there are any incomplete machining situations, contact customer service promptly to resolve.
5. For TC40 spec tripods, please prototype an adapter plate, and buy bearings, cylindrical pins, and separate locking screws.
6. Tapping requires your own taps (M3, M4, M6, M8 national standard taps, it is best to have a bench vise for fixation, you can also contact Quanzhou customer service to help with tapping).

1. Buy a few extra timing belts as spares.
2. When the parts arrive, check them against the models and reference images to avoid omissions.
3. Regularly change/add oil to the reducer (once a quarter to half a year); check the tension of the timing belt, and moderately adjust the tightness according to actual weather changes; check for loose screws, and tighten them if loose.
```

```markdown
Shaft Fixation Scheme Description:

bilibili video link

https://www.bilibili.com/video/BV1gnbC6SES5/?spm_id_from=333.1387.homepage.video_card.click&vd_source=d0476bc23ee15909b0cea5e7ea9d3f81

Assembly method is here

Note: The bearing must fully fit the upper end of the flange cover.

Improvement Notes:

1. The price of aluminum alloy has increased, causing the current total order price to be around 1350~1400 RMB. Don't doubt that the quotation is wrong.

2. The UP found during actual testing that 1.8 and 0.9 motors have similar accuracy under loads like the "Little Black" (Xiaohei). Therefore, it is recommended to use 1.8 step angle 42 stepper motors with heights of 38mm and 48mm (for RA), which can increase torque at the same price and be safer for large loads.

3. The previous reference image for the 12-tooth timing pulley was wrong, and its specifications are different from ordinary ones. The UP was tricked until the recent re-order when it was discovered, and it is now corrected (Kufan 3D timing pulley link: https://item.taobao.com/item.htm?id=938616088700&mi_id=00007RkqUxnmneNxC_S49enKIOpwBa1LdKcbljlrr5sXSU0&spm=tbpc.boughtlist.suborder_itempic.d938616088700.415d2e8dO3F4iC&sku_properties=382185442%3A38250351).

5. The break-in period is about 1~2 nights (calculated as 7h per night). It doesn't matter if the guiding is not ideal at the beginning; with the guiding assistant, the accuracy will gradually improve.

4. A well broken-in machine (accuracy can be maintained in the 0.6~0.7 range for a long time, RA and DEC trend lines are almost horizontal, curves are similar to sine waves, peaks and troughs are evenly spaced and have uniform height) may occasionally have guiding accuracy spike to 1.1~1.2 during actual testing, and it will quickly drop back. This is a normal phenomenon.
```
