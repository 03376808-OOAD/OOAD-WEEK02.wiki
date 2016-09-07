# พื้นฐาน Object Oriented
## Objects
  Object คือวัตถุ จะมีสถานะการทำงาน มีพฤติกรรมที่แน่นอนและมี unique identity
## Class
  Class อธิบายถึงพฤติกรรมและความสามารถ ที่กลุ่มของวัตถุมีร่วมกัน

## Encapsulation (การปกปิด)
* เป็นกฏข้อแรกของ OOP
* ควรปกปิดข้อมูลและการกระทำภายในวัตถุให้มากที่สุด
* เข้าถึง (เขียนและอ่านข้อมูล) ทางฟังก์ชันเฉพาะเท่านั้น (ควรจำกัดจำนวนฟังก์ชัน)

### การควบคุมการเข้าถึงข้อมูล
 * read and write allowed
 * read only
 * write only
 * no access


## Code Reuse - Inheritance
สมชาย เขียน code ทำงานกับ stack ได้อย่างดีเยี่ยม โดยมีฟังก์ชัน push, pop  อยู่มาวันหนึ่งสมชายลาออก  และสมศรีต้องการเพิ่มฟังก์ชัน peek  สมศรีจะทำอย่างไร

### Subclass - Inheritance
 Subclass คือการถ่ายทอดคุณสมบัติและความสามารถจาก superclass ของมัน

เช่นลูกสืบทอดนามสกุล หรือรูปร่างหน้าตาจากพ่อแม่ 
### ศัพท์เฉพาะในการการถ่ายทอดคุณสมบัติ

ชนิดของคลาส | ชื่อเรียกที่แนะนำ | ชื่อเรียกที่ไม่แนะนำให้ใช้ 
-------|-------|--------
คลาสต้นแบบ | Base class|Super class<br>Parent class 
คลาสที่สืบทอด | Derived class|Subclass<br>Child class 

 ## Modularity
* Modularity packages abstractions into discrete units.
 * Classes
 * Packages
 * Domains

## Strong Typing
* Strong typing prevents mixing of abstractions

## Concurrency
* Concurrency allows different objects to act at the same time.

## Persistence

* Persistence ช่วยให้เราสามารถเก็บ Object ทั้งก้อนไว้ใน media ต่างๆ เช่น hard disk เพื่อนำมาใช้ในได้อนาคต
* ถ้า base class มีความสามารถนี้แล้ว จะทำให้ derived class มีความสามารถตามไปด้วย
* เรียกอีกอย่างว่า Object serialization







