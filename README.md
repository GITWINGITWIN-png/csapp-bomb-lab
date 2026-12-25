CS:APP Bomb Lab 204437 ความปลอดภัยระบบคอมพิวเตอร์

Phase 1

ขั้นตอนและแนวคิด: phase_1 ส่ง input และ string ที่แอดเดรส 0x402400 ให้ strings_not_equal ถ้าคืนค่า 0 จะข้าม explode_bomb  
เงื่อนไข: input ต้องเหมือน string ที่ 0x402400

คำสั่ง GDB: x/s 0x402400  
ผลลัพธ์: 0x402400: "Border relations with Canada have never been better."  
นำผลมาใช้: string นี้คือค่าที่ใช้เทียบกับ input

คำตอบ: Border relations with Canada have never been better.  
เหตุผล: input ตรงกับ string ที่เทียบ strings_not_equal จึงคืน 0  
ผลการทดสอบ: Phase 1 defused. How about the next one?

Phase 2

ขั้นตอนและแนวคิด: read_six_numbers อ่านเลข 6 ตัวเก็บที่ rsp จากนั้น cmpl $0x1,(%rsp) เช็กตัวแรก แล้ววนลูปโดย rbx เริ่มที่ rsp+4 ถึง rsp+0x18 เทียบ (%rbx) กับ 2 เท่าของ -0x4(%rbx)  
เงื่อนไข: ตัวแรกต้องเป็น 1 และแต่ละตัวต้องเป็น 2 เท่าของตัวก่อนหน้า

คำสั่ง GDB: break *0x400f0a แล้ว x/6dw $rsp  
ผลลัพธ์: 1 2 4 8 16 32  
นำผลมาใช้: ยืนยันว่าเลขที่อ่านเข้าไปเก็บที่ rsp ตามลำดับ

คำตอบ: 1 2 4 8 16 32  
เหตุผล: ตัวแรกเป็น 1 และแต่ละตัวเป็น 2 เท่าของตัวก่อนหน้า  
ผลการทดสอบ: That's number 2. Keep going!

Phase 3

ขั้นตอนและแนวคิด: sscanf อ่านเลข 2 ตัว x และ y ต้องได้มากกว่า 1 ค่า cmpl $0x7 กับ ja ทำให้ x ต้องอยู่ระหว่าง 0 ถึง 7 จากนั้น jmp ผ่าน jump table ที่ 0x402470 ตามค่า x แต่ละ case ตั้งค่า eax แล้วเทียบ eax กับ y  
เงื่อนไข: 0 <= x <= 7 และ y เท่ากับค่า eax ของ case x

คำสั่ง GDB: x/s 0x4025cf  
ผลลัพธ์: "%d %d"  
คำสั่ง GDB: x/8gx 0x402470  
ผลลัพธ์: ช่องแรก (x = 0) คือ 0x400f7c ซึ่งเป็นคำสั่ง mov $0xcf,%eax  
คำสั่ง GDB: p 0xcf  
ผลลัพธ์: 207  
คำสั่ง GDB: break *0x400fbe แล้ว p $eax  
ผลลัพธ์: 207  
นำผลมาใช้: ได้รูปแบบ input และค่า y ที่ต้องใช้เมื่อ x = 0

คำตอบ: 0 207  
เหตุผล: x = 0 ไปที่ case ที่ตั้ง eax = 207 ซึ่งเท่ากับ y  
ผลการทดสอบ: Halfway there!

Phase 4

ขั้นตอนและแนวคิด: sscanf อ่านเลข 2 ตัวต้องได้ 2 ค่า cmpl $0xe กับ jbe ทำให้ x อยู่ระหว่าง 0 ถึง 14 เรียก func4(x, 0, 14) แล้วผลต้องเป็น 0 และ y ต้องเป็น 0 func4 เป็น binary search ที่คืน 0 เมื่อ x เท่ากับ mid และไม่เคยค้นทางขวา  
เงื่อนไข: func4(x, 0, 14) = 0 และ y = 0

คำสั่ง GDB: break *0x40104d แล้ว p $eax  
ผลลัพธ์: 0  
คำสั่ง GDB: p (int)func4(0,0,14)  
ผลลัพธ์: 0  
นำผลมาใช้: ยืนยันว่า x = 0 ทำให้ func4 คืน 0

คำตอบ: 0 0  
เหตุผล: func4(0, 0, 14) คืน 0 และ y = 0  
ผลการทดสอบ: So you got that one. Try this one.

Phase 5

ขั้นตอนและแนวคิด: string_length(input) ต้องเท่ากับ 6 จากนั้นวนลูป 6 รอบ นำ 4 bit ล่างของแต่ละตัวอักษร (input[i] & 0xf) ไปเป็น index ของตารางที่ 0x4024b0 ได้ string ใหม่ แล้วเทียบกับ string ที่ 0x40245e  
เงื่อนไข: ตัวอักษรที่แปลงผ่านตารางแล้วต้องได้ string ที่ 0x40245e

คำสั่ง GDB: x/s 0x40245e  
ผลลัพธ์: "flyers"  
คำสั่ง GDB: x/16cb 0x4024b0  
ผลลัพธ์: m a d u i e r s n f o t v b y l (index 0 ถึง 15)  
คำสั่ง GDB: break *0x4010bd แล้ว x/s $rdi  
ผลลัพธ์: "flyers"  
นำผลมาใช้: f l y e r s อยู่ที่ index 9 15 14 5 6 7 ตัวอักษรที่ 4 bit ล่างตรงกันคือ i(0x69) o(0x6f) n(0x6e) e(0x65) f(0x66) g(0x67)

คำตอบ: ionefg  
เหตุผล: เมื่อแปลงผ่านตารางได้ flyers ตรงกับ string เป้าหมาย  
ผลการทดสอบ: Good work! On to the next...

Phase 6

ขั้นตอนและแนวคิด: อ่านเลข 6 ตัว ต้องอยู่ระหว่าง 1 ถึง 6 และไม่ซ้ำกัน แปลงแต่ละตัวเป็น 7 - x ใช้ค่าที่ได้เลือก node ของ linked list ที่ 0x6032d0 (value, id, next) แล้วต่อ list ใหม่ตามลำดับนั้น สุดท้ายเช็กว่า value เรียงจากมากไปน้อย  
เงื่อนไข: ลำดับ node ใหม่ต้องเรียง value จากมากไปน้อย

คำสั่ง GDB: x/24wx 0x6032d0  
ผลลัพธ์: node1 = 0x14c, node2 = 0xa8, node3 = 0x39c, node4 = 0x2b3, node5 = 0x1dd, node6 = 0x1bb  
คำสั่ง GDB: p/d 0x14c, p/d 0xa8, p/d 0x39c, p/d 0x2b3, p/d 0x1dd, p/d 0x1bb  
ผลลัพธ์: 332 168 924 691 477 443  
คำสั่ง GDB: break *0x4011da แล้ว x/dw $rbx  
ผลลัพธ์: 0x6032f0: 924 (หัว list คือ node3)  
คำสั่ง GDB: x/6gx $rsp+0x20  
ผลลัพธ์: 0x6032f0 0x603300 0x603310 0x603320 0x6032d0 0x6032e0 (node3 node4 node5 node6 node1 node2)  
นำผลมาใช้: เรียงจากมากไปน้อยได้ node 3 4 5 6 1 2 นำ 7 ลบแต่ละตัวได้ 4 3 2 1 6 5

คำตอบ: 4 3 2 1 6 5  
เหตุผล: หลังแปลง 7 - x ได้ลำดับ node 3 4 5 6 1 2 ซึ่ง value เรียง 924 691 477 443 332 168  
ผลการทดสอบ: Congratulations! You've defused the bomb!

ผลการทดสอบทั้งหมด: ./bomb answers.txt ผ่านครบ 6 phase
