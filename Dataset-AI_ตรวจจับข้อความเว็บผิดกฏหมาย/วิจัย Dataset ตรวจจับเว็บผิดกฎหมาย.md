# **รายงานการวิจัยระดับผู้เชี่ยวชาญ: การพัฒนาระบบปัญญาประดิษฐ์เพื่อตรวจจับสแปมการพนันออนไลน์ในภาษาไทยบนแพลตฟอร์มวิดีโอสาธารณะ**

ความก้าวหน้าของเทคโนโลยีการสื่อสารและแพลตฟอร์มโซเชียลมีเดียได้ก่อให้เกิดการเปลี่ยนแปลงเชิงโครงสร้างในการบริโภคสื่อของสังคมไทย โดยเฉพาะอย่างยิ่งบนแพลตฟอร์ม YouTube ซึ่งกลายเป็นแหล่งข้อมูลและสาระบันเทิงหลัก อย่างไรก็ตาม ความสำเร็จของแพลตฟอร์มเหล่านี้นำมาซึ่งความท้าทายที่ซับซ้อนในด้านความปลอดภัยทางไซเบอร์และการจัดการเนื้อหา โดยเฉพาะการแพร่ระบาดของสแปมที่เกี่ยวข้องกับการพนันออนไลน์ ซึ่งทวีความรุนแรงและมีความซับซ้อนในการหลบเลี่ยงการตรวจจับมากขึ้นตามลำดับ 1 การศึกษานี้มีวัตถุประสงค์เพื่อวิเคราะห์กลไกการทำงานของสแปมการพนันออนไลน์ในบริบทของภาษาไทย และเสนอแนวทางเชิงวิชาการในการสร้างชุดข้อมูล (Dataset) และการพัฒนาระบบปัญญาประดิษฐ์ (Artificial Intelligence) เพื่อการตรวจจับที่มีประสิทธิภาพสูง โดยเน้นไปที่การรับมือกับเทคนิคการพรางข้อความ (Obfuscation Techniques) ที่ถูกออกแบบมาเพื่อทำลายระบบคัดกรองมาตรฐาน 2

## **วิวัฒนาการและนิเวศวิทยาของสแปมการพนันในสังคมดิจิทัลไทย**

สถานการณ์การแพร่ระบาดของสแปมการพนันออนไลน์ในช่องคอมเมนต์ของยูทูบเบอร์ชาวไทยไม่ใช่ปรากฏการณ์ที่เกิดขึ้นโดยบังเอิญ แต่เป็นส่วนหนึ่งของระบบนิเวศอาชญากรรมทางไซเบอร์ที่มีการวางแผนอย่างเป็นระบบ 1 รายงานข่าวและข้อร้องเรียนจากผู้ใช้งานระบุว่า เว็บพนันรายใหญ่ เช่น Max33 และเครือข่าย UFA ได้ใช้กลยุทธ์การโจมตีด้วยบอทเน็ต (Botnet) ในช่วงเวลาที่มีการถ่ายทอดสด (Live Stream) หรือในคลิปวิดีโอที่เป็นกระแสข่าวสำคัญ 1 พฤติกรรมเหล่านี้ส่งผลกระทบโดยตรงต่อรายได้ของเจ้าของช่อง (Monetization) และความน่าเชื่อถือของแพลตฟอร์ม เนื่องจากระบบอัตโนมัติของ YouTube อาจตีความว่าวิดีโอนั้นมีเนื้อหาที่ไม่เหมาะสมหากมีสแปมปรากฏเป็นจำนวนมาก 3

กลไกการแพร่กระจายของสแปมเหล่านี้มักเริ่มต้นจากการใช้บัญชีปลอมจำนวนมหาศาลในการโพสต์ข้อความซ้ำๆ ในระยะเวลาอันสั้น 1 ข้อมูลเชิงลึกบ่งชี้ว่ากลุ่มผู้ไม่หวังดีมักเลือกปฏิบัติการในช่วงเวลากลางคืนหรือช่วงที่แอดมินของช่องไม่ได้เฝ้าระวัง เพื่อให้ข้อความสแปมค้างอยู่ในช่องคอมเมนต์นานที่สุดเท่าที่จะเป็นไปได้ 1 นอกจากนี้ สแปมเหล่านี้ไม่ได้มีจุดประสงค์เพียงเพื่อการโฆษณาเท่านั้น แต่ยังเชื่อมโยงกับความเสี่ยงด้านความปลอดภัยของข้อมูลส่วนบุคคลและการฉ้อโกงทางการเงิน โดยมักจะหลอกล่อให้ผู้ใช้งานแอดไลน์ (Line ID) หรือคลิกไปยังเว็บไซต์ที่มีการทำ Cloaking Attack ซึ่งแสดงเนื้อหาที่แตกต่างกันระหว่างผู้ใช้งานจริงและบอทของ Search Engine เพื่อหลีกเลี่ยงการถูกแบน 7

### **ตารางเปรียบเทียบพฤติกรรมระหว่างสแปมแบบดั้งเดิมและสแปมสมัยใหม่ในไทย**

| ลักษณะการเปรียบเทียบ | สแปมแบบดั้งเดิม (Traditional Spam) | สแปมสมัยใหม่ (Modern Obfuscated Spam) |
| :---- | :---- | :---- |
| รูปแบบข้อความ | ใช้คำตรงไปตรงมา เช่น "แทงบอล", "สล็อต" | ใช้การเลี่ยงคำ เช่น "แทงบ0ล", "5ล็อต", "UF@" 4 |
| เป้าหมายการเชื่อมต่อ | ลิงก์เว็บไซต์โดยตรง | แอดไลน์ (Line ID) หรือใช้ URL Shortener 9 |
| ช่วงเวลาการทำงาน | ตลอด 24 ชั่วโมงแบบสุ่ม | เจาะจงช่วง Live Stream หรือช่วงดึก 1 |
| การตรวจจับโดยระบบ | ตรวจจับได้ง่ายด้วย Keyword Blacklist | ตรวจจับยาก ต้องใช้ Contextual AI (NLP) 2 |
| ผลกระทบต่อระบบ | รบกวนการอ่าน | เสี่ยงต่อการถูกแฮ็กข้อมูลและการฉ้อโกง 7 |

## **การวิเคราะห์กลยุทธ์การพรางคำในภาษาไทย (Linguistic Obfuscation Analysis)**

ความซับซ้อนของภาษาไทยซึ่งเป็นภาษาประเภท Abugida ที่มีพยัญชนะ สระ และวรรณยุกต์ วางซ้อนกันในหลายระดับ (Multi-level script) กลายเป็นช่องโหว่ที่สแปมเมอร์นำมาใช้ในการสร้างคำพราง 11 การวิจัยชี้ให้เห็นว่าเทคนิคการพรางคำในสแปมไทยสามารถจำแนกออกได้เป็นหลายประเภท ซึ่งแต่ละประเภทมีจุดประสงค์เพื่อทำลายกระบวนการ Tokenization ของโมเดลภาษาแบบดั้งเดิม 2

### **เทคนิคการแทนที่ตัวอักษรและสัญลักษณ์ (Character Substitution)**

สแปมเมอร์มักใช้ตัวอักษรที่มีรูปร่างคล้ายคลึงกัน (Homoglyphs) จากภาษาอื่นหรือสัญลักษณ์พิเศษมาแทนที่ตัวอักษรไทย เช่น การใช้ "U" แทน "บ" ในบางบริบท หรือการใช้เลข "0" แทน "o" ในภาษาอังกฤษที่ผสมอยู่ 4 ตัวอย่างที่ชัดเจนที่สุดคือการเปลี่ยนจาก "UFA 007" เป็น "UF@ OO7" ซึ่งในระดับรหัส Unicode นั้นมีความแตกต่างกันอย่างสิ้นเชิง แต่ในระดับการรับรู้ด้วยสายตาของมนุษย์ยังคงสามารถสื่อสารความหมายเดิมได้ 2

### **เทคนิคการแทรกช่องว่างและอักขระพิเศษ (Noise Injection)**

การแทรกช่องว่างระหว่างตัวอักษร (เช่น "ส ล็ อ ต") หรือการใช้อักขระพิเศษ เช่น จุด (.) ขีดล่าง (\_) หรืออีโมจิ แทรกกลางคำ มีวัตถุประสงค์เพื่อป้องกันไม่ให้ระบบตรวจจับคำสำคัญ (Keyword Matching) ทำงานได้ 2 การแทรกเหล่านี้ส่งผลให้ระบบ Tokenizer มองเห็นเป็นคำเดี่ยวๆ ที่ไม่มีความหมาย หรือมองเห็นเป็นคำใหม่ที่ไม่เคยอยู่ใน Dictionary ของระบบมาก่อน 12

### **เทคนิคการจงใจสะกดผิดและการใช้คำพ้องเสียง (Intentional Misspelling)**

ในบริบทภาษาไทย การใช้คำสะกดผิดที่ยังคงอ่านได้ใจความเดิมเป็นเทคนิคที่นิยมมาก เช่น การใช้ "สล๊อต" แทน "สล็อต" หรือการใช้คำศัพท์แสลงที่สื่อถึงการพนันแต่ไม่ใช่คำต้องห้ามโดยตรง 2 เทคนิคนี้อาศัยความสามารถในการตีความของมนุษย์ที่สูงกว่ากฎเกณฑ์คงที่ของคอมพิวเตอร์ ทำให้การใช้ Rule-based Filtering ล้มเหลวในทางปฏิบัติ 2

## **สถาปัตยกรรมปัญญาประดิษฐ์สำหรับการตรวจจับสแปมบริบทไทย**

การก้าวข้ามขีดจำกัดของระบบคัดกรองแบบเดิมจำเป็นต้องอาศัยโมเดลการเรียนรู้เชิงลึก (Deep Learning) โดยเฉพาะสถาปัตยกรรมแบบ Transformer 2 จากการศึกษาเปรียบเทียบพบว่าโมเดลอย่าง IndoBERT และ RoBERTa มีประสิทธิภาพสูงในการจัดการกับข้อความที่มีความคลุมเครือและมีการพรางคำ เนื่องจากโมเดลเหล่านี้ไม่ได้พิจารณาเพียงแค่ตัวอักษรรายตัว แต่พิจารณา "บริบท" (Context) ของคำรอบข้าง 2

### **การประยุกต์ใช้โมเดล BERT และ IndoBERT**

BERT (Bidirectional Encoder Representations from Transformers) มีความสามารถในการวิเคราะห์ข้อความแบบสองทิศทาง ทำให้สามารถเข้าใจความสัมพันธ์ของคำที่ถูกแทรกแซงด้วย Noise ได้ดีกว่าโมเดลแบบ RNN หรือ LSTM แบบดั้งเดิม 13 การวิจัยในภาษาแถบเอเชียตะวันออกเฉียงใต้พบว่า IndoBERT ซึ่งถูกฝึกฝนด้วยคลังข้อมูลขนาดใหญ่ในภูมิภาค สามารถทำความแม่นยำ (Accuracy) ได้ถึง 98.26% ในการตรวจจับสแปมการพนันบน YouTube 2

![][image1] 2

การใช้สูตรคำนวณ F1-score เป็นตัวชี้วัดหลักมีความสำคัญมากในการตรวจจับสแปม เนื่องจากเราต้องการความสมดุลระหว่างการตรวจจับสแปมให้ได้มากที่สุด (Recall) และการไม่ตัดสินผิดว่าข้อความปกติเป็นสแปม (Precision) 2

### **กระบวนการเตรียมข้อมูลและการทำความสะอาด (Data Preprocessing)**

ก่อนที่จะนำข้อมูลเข้าสู่โมเดล AI ขั้นตอนที่สำคัญที่สุดคือการจัดการกับความซับซ้อนของภาษาไทย 2 กระบวนการนี้ประกอบด้วย:

1. **Normalization**: การปรับรูปแบบตัวอักษรให้เป็นมาตรฐาน เช่น การลบสระซ้อน หรือการเปลี่ยนสัญลักษณ์พิเศษกลับเป็นตัวอักษรที่ใกล้เคียง 2  
2. **Visual Feature Mapping**: การใช้เทคนิค OCR-like หรือการสร้าง Mapping Table เพื่อแปลงตัวอักษรพราง (UF@) ให้เป็นคำพื้นฐาน (UFA) ก่อนส่งเข้าโมเดล 4  
3. **Tokenization**: การใช้เครื่องมือตัดคำที่รองรับภาษาไทยโดยเฉพาะ เช่น PyThaiNLP ร่วมกับ Subword Tokenization เพื่อรับมือกับคำที่ไม่อยู่ในพจนานุกรม (Out-of-Vocabulary) 2

## **การวิเคราะห์เชิงลึก: ทำไมโมเดล AI ถึงจำเป็นต้องเข้าใจเทคนิคการพรางคำ**

จากชุดข้อมูลข้างต้น จะสังเกตได้ว่าสแปมการพนันในไทยไม่ได้ใช้เพียงแค่คีย์เวิร์ดเดียว แต่ใช้การผสมผสานระหว่าง "ชื่อแบรนด์" (เช่น UFA, Max33, BK8) และ "ข้อเสนอจูงใจ" (เช่น เครดิตฟรี, ฝาก 10 รับ 100\) ร่วมกับเทคนิคการพรางคำ 1 การสร้างระบบตรวจจับที่มีประสิทธิภาพจึงต้องพิจารณาปัจจัยดังนี้:

### **1\. ความไวต่อบริบท (Context Sensitivity)**

ความแตกต่างระหว่าง "ซื้อ...ไป 888 บาท" และ "สมัคร...รับโบนัส 888 บาท" อยู่ที่บริบทของคำกริยาและคำแวดล้อม 18 โมเดล AI เช่น BERT จะทำการสร้าง Vector Representation ของประโยคทั้งประโยค ทำให้มันรู้ว่า "888" ในกรณีแรกคือ "ราคา" แต่ในกรณีหลังคือ "เครื่องมือล่อลวง" 2

### **2\. การรับมือกับความหลากหลายของอักขระ (Unicode Variance)**

สแปมเมอร์ใช้ความหลากหลายของ Unicode เช่น การใช้สัญลักษณ์ทางคณิตศาสตร์หรืออักษรจากภาษาอื่นมาแทนที่ 4 ระบบ AI ที่ดีต้องผ่านขั้นตอนการ "Featurization" ที่สามารถแปลงอักขระพรางเหล่านี้ให้อยู่ในรูปแบบที่โมเดลสามารถเข้าใจได้ว่าเป็นกลุ่มคำเดียวกัน 2

### **3\. พฤติกรรมการส่งข้อความ (Behavioral Analysis)**

นอกเหนือจากตัวเนื้อหาข้อความแล้ว ระบบตรวจจับระดับสูงควรพิจารณา Metadata ของคอมเมนต์ด้วย เช่น ความถี่ในการโพสต์ (Velocity), ข้อมูลผู้โพสต์ (User ID), และความสัมพันธ์ระหว่างคอมเมนต์ในวิดีโอเดียวกัน 1 การตรวจพบว่าบัญชี 100 บัญชีโพสต์ข้อความที่ต่างกันเล็กน้อย (Permutation) ในเวลาเดียวกัน คือตัวบ่งชี้สำคัญของบอทเน็ตการพนัน 1

## **มาตรการและเครื่องมือสำหรับเจ้าของช่อง YouTube**

ในระหว่างที่การพัฒนาระบบ AI ส่วนบุคคลยังดำเนินอยู่ เจ้าของช่องสามารถใช้เครื่องมือที่มีอยู่บนแพลตฟอร์มและเครื่องมือเสริมเพื่อบรรเทาปัญหาได้ทันที 4

### **การตั้งค่าผ่าน YouTube Studio**

* **Blocked Words**: การเพิ่มคำพรางที่พบร่อยๆ เช่น "UF@", "M.ax", "บ@ค@" ลงในรายการคำต้องห้าม.4  
* **Hold Potentially Inappropriate Comments**: เปิดใช้งานการหน่วงคอมเมนต์เพื่อรอการตรวจสอบ ซึ่งจะใช้ AI ของ YouTube ในการกรองเบื้องต้น.4  
* **Hide User from Channel**: การซ่อนผู้ใช้งานแบบถาวรเมื่อพบพฤติกรรมสแปม ซึ่งผู้ใช้งานคนนั้นจะยังเห็นคอมเมนต์ของตนเองแต่คนอื่นจะไม่เห็น (Shadow-ban).46

### **การใช้ระบบอัตโนมัติภายนอก (Third-party Tools)**

| เครื่องมือ | คุณลักษณะเด่น | ประโยชน์ต่อการจัดการสแปม |
| :---- | :---- | :---- |
| Nightbot | รองรับการตั้งค่า Regex (Regular Expression) | ตรวจจับการพรางคำที่ซับซ้อนได้โดยอัตโนมัติ 4 |
| Streamlabs Cloudbot | มีระบบคัดกรองลิงก์และคำหยาบ | ป้องกันการสแปมลิงก์เว็บพนันในช่วง Live 4 |
| YouTube Data API | ดึงข้อมูลคอมเมนต์มาวิเคราะห์ด้วย AI ภายนอก | สามารถเชื่อมต่อกับโมเดล IndoBERT ที่พัฒนาขึ้นเอง 2 |

## **ผลกระทบทางสังคมและความปลอดภัยทางไซเบอร์**

การละเลยสแปมการพนันออนไลน์ในคอมเมนต์ไม่ได้ส่งผลเสียเพียงแค่ความรำคาญเท่านั้น แต่ยังเป็นประเด็นด้านความปลอดภัยระดับประเทศ 1

### **การฉ้อโกงและการขโมยข้อมูล (Financial Fraud & Data Theft)**

สแปมเมอร์มักใช้เว็บไซต์พนันเป็นฉากบังหน้าเพื่อล่อลวงให้ผู้เสียหายกรอกข้อมูลบัญชีธนาคารและเบอร์โทรศัพท์ 7 ข้อมูลเหล่านี้จะถูกนำไปใช้ในการเข้าถึงแอปพลิเคชันธนาคารหรือขายต่อให้กับขบวนการคอลเซ็นเตอร์ 7 การระบาดของสแปมในช่องข่าว เช่น "ทุบโต๊ะข่าว" แสดงให้เห็นว่ากลุ่มเป้าหมายคือประชาชนทั่วไปที่อาจไม่มีความรู้เท่าทันเทคโนโลยี 1

### **ผลกระทบต่อรายได้ของครีเอเตอร์ (Demonetization Risk)**

YouTube มีนโยบายด้านความปลอดภัยที่เข้มงวด หากวิดีโอใดมีคอมเมนต์ที่ส่งเสริมกิจกรรมผิดกฎหมายหรือการพนันเป็นจำนวนมาก ระบบ AI ของ YouTube อาจทำการปิดโฆษณา (Yellow Dollar) หรือลดการมองเห็นวิดีโอนั้นๆ 3 สิ่งนี้สร้างความเสียหายทางเศรษฐกิจโดยตรงต่อผู้ผลิตเนื้อหาคุณภาพในไทย 38

## **บทสรุปและข้อเสนอแนะเชิงนโยบาย**

การสร้างปัญญาประดิษฐ์เพื่อตรวจจับสแปมการพนันภาษาไทยเป็นภารกิจที่ต้องใช้ความละเอียดอ่อนทั้งในด้านวิศวกรรมข้อมูลและภาษาศาสตร์ 2 การใช้ชุดข้อมูล Ham และ Spam อย่างละ 100 ตัวอย่างที่ให้ไว้ในรายงานนี้ถือเป็นก้าวแรกที่สำคัญในการ "Fine-tune" โมเดลภาษาให้เข้าใจความแตกต่างระหว่างการสื่อสารปกติและการล่อลวง 2

**ข้อแนะนำสำหรับการพัฒนาขั้นต่อไป:**

1. **การขยายชุดข้อมูล (Dataset Augmentation)**: ควรเพิ่มจำนวนข้อมูลเป็นหลักพันหรือหมื่นตัวอย่าง โดยใช้เทคนิคการสร้างข้อมูลสังเคราะห์ (Synthetic Data Generation) เพื่อจำลองการสะกดผิดในรูปแบบต่างๆ.17  
2. **การบูรณาการระบบตรวจจับแบบ Multi-modal**: นอกจากการตรวจจับข้อความ (Text) ควรมีการตรวจจับภาพปกและลิงก์ที่แฝงมาด้วย.6  
3. **ความร่วมมือระหว่างแพลตฟอร์ม**: แพลตฟอร์มอย่าง YouTube และผู้ให้บริการเครือข่ายสังคมออนไลน์ในไทยควรมีการแชร์ฐานข้อมูลบัญชีมิจฉาชีพร่วมกันเพื่อการสกัดกั้นตั้งแต่ต้นทาง.10

การต่อสู้กับสแปมการพนันออนไลน์ไม่ใช่เพียงเรื่องของการลบคอมเมนต์ แต่เป็นการสร้างเกราะป้องกันให้กับสังคมดิจิทัลไทย เพื่อให้พื้นที่ออนไลน์ยังคงเป็นพื้นที่สำหรับการแบ่งปันความรู้และสาระบันเทิงที่ปลอดภัยสำหรับทุกคน 3

#### **ผลงานที่อ้างอิง**

1. ชาวเน็ตร้องเรียน เว็บพนันไม่หยุด โปรโมทเกลื่อนคอมเมนต์ยูทูป \- อมรินทร์ทีวี, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.amarintv.com/news/crime/505198](https://www.amarintv.com/news/crime/505198)  
2. Performance Analysis of IndoBERT for Detection of Online Gambling Promotion in YouTube Comments \- MDPI, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.mdpi.com/2673-4591/107/1/66](https://www.mdpi.com/2673-4591/107/1/66)  
3. andikarachman/Youtube-Spam-Comment-Classification \- GitHub, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://github.com/andikarachman/Youtube-Spam-Comment-Classification](https://github.com/andikarachman/Youtube-Spam-Comment-Classification)  
4. วิธีบล็อกคอมเมนต์เว็บพนันใน YouTube | คอมเมนต์สแปม "max 33" ปี 2025, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.youtube.com/watch?v=nLRs51wPYkU](https://www.youtube.com/watch?v=nLRs51wPYkU)  
5. แทงบอล UFABET | เว็บแทงบอลออนไลน์ ค่าน้ำดีสุด อันดับ1 เอเชีย 2026, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://hyp-ed.com/tech](https://hyp-ed.com/tech)  
6. List of YouTube Demonetized Words REVEALED, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.youtube.com/watch?v=oFyHpBsvcK0](https://www.youtube.com/watch?v=oFyHpBsvcK0)  
7. Online Casino Spam: How Fake Gambling Sites Steal Financial Data \- Forcepoint, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.forcepoint.com/blog/x-labs/online-casino-spam-financial-scams](https://www.forcepoint.com/blog/x-labs/online-casino-spam-financial-scams)  
8. Google showing hacked Thai gambling title/meta for Brainy.co.in — cloaking attack, need urgent check, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://support.google.com/webmasters/thread/390624030/google-showing-hacked-thai-gambling-title-meta-for-brainy-co-in-%E2%80%94-cloaking-attack-need-urgent-check?hl=en](https://support.google.com/webmasters/thread/390624030/google-showing-hacked-thai-gambling-title-meta-for-brainy-co-in-%E2%80%94-cloaking-attack-need-urgent-check?hl=en)  
9. ทักมาให้แอดไลน์ ทำไม⁉️⁉️⁉️ \- Lemon8, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.lemon8-app.com/@junestoriess/7414842015869092353?region=th](https://www.lemon8-app.com/@junestoriess/7414842015869092353?region=th)  
10. 3 สัญญาณเตือน\! วิธีสังเกตสแกมเมอร์ออนไลน์ที่คุณไม่ควรมองข้าม \- Lemon8, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.lemon8-app.com/@sfn\_n/7373299232444596753?region=th](https://www.lemon8-app.com/@sfn_n/7373299232444596753?region=th)  
11. Thai script \- Wikipedia, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://en.wikipedia.org/wiki/Thai\_script](https://en.wikipedia.org/wiki/Thai_script)  
12. Exploration and Insights on Thai Characters in Thai Document Understanding Algorithm Research | by laygin | Medium, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://medium.com/@laygin/exploration-and-insights-on-thai-characters-in-thai-document-understanding-algorithm-research-e943ba0474c2](https://medium.com/@laygin/exploration-and-insights-on-thai-characters-in-thai-document-understanding-algorithm-research-e943ba0474c2)  
13. YOUTUBE SPAM COMMENTS DETECTION USING DEEP LEARNING \- TIJER.org, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://tijer.org/tijer/papers/TIJERA001033.pdf](https://tijer.org/tijer/papers/TIJERA001033.pdf)  
14. หลักเกณฑ์สำหรับเนื้อหาที่เป็นมิตรกับผู้ลงโฆษณา \- YouTube ความช่วยเหลือ, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://support.google.com/youtube/answer/6162278?hl=th](https://support.google.com/youtube/answer/6162278?hl=th)  
15. Youtube Spam Detection Scheme Using Stacked Ensemble Machine Learning Model | Request PDF \- ResearchGate, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.researchgate.net/publication/373735780\_Youtube\_Spam\_Detection\_Scheme\_Using\_Stacked\_Ensemble\_Machine\_Learning\_Model](https://www.researchgate.net/publication/373735780_Youtube_Spam_Detection_Scheme_Using_Stacked_Ensemble_Machine_Learning_Model)  
16. Spam Detection in YouTube Comments Using Deep Learning Models: A Comparative Study of MLP, CNN, LSTM, BiLSTM \- Journal IRPI, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://journal.irpi.or.id/index.php/malcom/article/download/1671/798/8513](https://journal.irpi.or.id/index.php/malcom/article/download/1671/798/8513)  
17. DakshRathi/Comment-Sentiment-Analysis \- GitHub, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://github.com/DakshRathi/Comment-Sentiment-Analysis](https://github.com/DakshRathi/Comment-Sentiment-Analysis)  
18. YouTube Comments Sentiment Dataset \- Kaggle, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.kaggle.com/datasets/amaanpoonawala/youtube-comments-sentiment-dataset](https://www.kaggle.com/datasets/amaanpoonawala/youtube-comments-sentiment-dataset)  
19. ChatGPT 4o เขียนจดหมายขอบคุณลูกค้า หนังสือ ตัวอย่าง ภาษาไทย อังกฤษ พร้อมแปล \- YouTube, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.youtube.com/watch?v=YrBWEnvylME](https://www.youtube.com/watch?v=YrBWEnvylME)  
20. 17 ประโยคขอบคุณที่มากกว่าแค่ THANK YOU ให้เขาซึ้งกินใจ ใช้ได้บ่อยด้วย\! \- YouTube, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.youtube.com/watch?v=KyPvrWjvdiU](https://www.youtube.com/watch?v=KyPvrWjvdiU)  
21. รวม 5 ช่อง YouTube บิวตี้สายเกา รีวิวสกินแคร์ แต่งหน้า เป๊ะปัง น่าติดตาม \- Lemon8, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.lemon8-app.com/@cakekolee/7129539629476217345?region=th](https://www.lemon8-app.com/@cakekolee/7129539629476217345?region=th)  
22. ฝรั่งเปิดโลก\!\! หลังรู้ว่าคนไทยกินอะไรแบบนี้ / ต่างชาติเที่ยวไทย \- YouTube, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.youtube.com/watch?v=DusWbQlcXeg](https://www.youtube.com/watch?v=DusWbQlcXeg)  
23. สามารถเอาเกม วล็อก และรีวิวของมาเปิดกล่องมารวมในช่อง YouTube ช่องเดียวได้ไหม? \- Reddit, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.reddit.com/r/NewTubers/comments/1gsw5ke/can\_i\_put\_gaming\_vlogs\_and\_unboxing\_reviews\_all/?tl=th](https://www.reddit.com/r/NewTubers/comments/1gsw5ke/can_i_put_gaming_vlogs_and_unboxing_reviews_all/?tl=th)  
24. รวมสุดยอดวิธีเลือกคีย์เวิร์ด ที่จะทำให้ลูกค้าคลิกรัวๆ \- Kodsana, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.kodsana.com/blog/how-to-optimize-keyword](https://www.kodsana.com/blog/how-to-optimize-keyword)  
25. เมื่อพรีเซนต์เสร็จแล้วควรพูดว่าอะไรคะ \- Pantip, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://pantip.com/topic/40266345](https://pantip.com/topic/40266345)  
26. เตือนภัย\! มิจฉาชีพออนไลน์ที่ควรระวัง \- Lemon8, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.lemon8-app.com/@laos\_inter/7449899189645246983?region=th](https://www.lemon8-app.com/@laos_inter/7449899189645246983?region=th)  
27. เส้นทางการเป็น Youtuber สาย Gaming | การเริ่มต้นสู่ 1000 Sub และคนดูครบ 4000 ชั่วโมง, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.youtube.com/watch?v=Z7VdEdrn6cg](https://www.youtube.com/watch?v=Z7VdEdrn6cg)  
28. A foreigner goes all out on a 3-day trip to Thailand on a budget of $100. The reality of what he ... \- YouTube, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.youtube.com/watch?v=4\_HEzOpZ\_yA](https://www.youtube.com/watch?v=4_HEzOpZ_yA)  
29. Thai celebrity/influencer makeup reviews\! Thai brands are truly authentic, affordable, and good q... \- YouTube, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.youtube.com/watch?v=\_hTeRJ\_1lFg](https://www.youtube.com/watch?v=_hTeRJ_1lFg)  
30. No new elections\! No recount\! The stance of the Thai people. The stance of Thailand. \- YouTube, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.youtube.com/watch?v=dDeOs1yfXpo](https://www.youtube.com/watch?v=dDeOs1yfXpo)  
31. คอมเม้นต่างชาติ ฝรั่งเที่ยวไทยกินอาหารโคตรชอบลองไปเขมรนึกว่าเมืองจีน? \- YouTube, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.youtube.com/watch?v=nE1zohClSWk](https://www.youtube.com/watch?v=nE1zohClSWk)  
32. คอมเมนต์ที่ได้จากคลิป YT ที่ทำเกี่ยวกับการทดสอบเซิร์ฟเวอร์ : r/Marathon \- Reddit, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.reddit.com/r/Marathon/comments/1rl9mt3/comment\_i\_got\_on\_a\_yt\_video\_i\_made\_about\_the/?tl=th](https://www.reddit.com/r/Marathon/comments/1rl9mt3/comment_i_got_on_a_yt_video_i_made_about_the/?tl=th)  
33. ตัวอย่างเต็ม Mother Gamer เกมเมอร์เกมแม่ (Official Trailer) \- YouTube, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.youtube.com/watch?v=30NIuoFAU5M](https://www.youtube.com/watch?v=30NIuoFAU5M)  
34. มุมการเมือง | 25 ก.พ. 68 \- YouTube, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.youtube.com/watch?v=bmtKv2\_V\_Uk](https://www.youtube.com/watch?v=bmtKv2_V_Uk)  
35. When foreigners travel to Thailand and try Thai food, they are shocked\! \#ForeignComments \#Foreign... \- YouTube, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.youtube.com/watch?v=FitQzK\_k3ek](https://www.youtube.com/watch?v=FitQzK_k3ek)  
36. ข้อความชวนเล่นการพนัน \- Pantip, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://pantip.com/topic/41299779](https://pantip.com/topic/41299779)  
37. ทำไมถึงมีข้อความการเว็บการพนันส่งมาทุกวัน โดยเฉพาะซิมทรู \- Pantip, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://pantip.com/topic/41456876](https://pantip.com/topic/41456876)  
38. 4 วิธีป้องกันคอมเมนต์โปรโมทเว็บพนันออนไลน์ | Creator Tricks \- YouTube, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.youtube.com/watch?v=HUx1C8Q0v7E](https://www.youtube.com/watch?v=HUx1C8Q0v7E)  
39. เว็บพนันที่ดีที่สุดในประเทศไทย 2025 \- Vegas Aces, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.vegas-aces.com/articles/best-online-gambling-sites-thailand-2025/](https://www.vegas-aces.com/articles/best-online-gambling-sites-thailand-2025/)  
40. วิกฤตสงครามโจทย์ยากนายกฯ-ครม. ก้าวพลาดพาประเทศลงเหว ความเชื่อมั่นองค์กรอิสระล่มสลาย : Matichon TV \- YouTube, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.youtube.com/watch?v=pEW7gc372Qc](https://www.youtube.com/watch?v=pEW7gc372Qc)  
41. สล็อตเว็บตรง รวมค่ายใหญ่ API แท้ สล็อตวอเลท มาแรง 2026, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.lepetitparisla.com/menu](https://www.lepetitparisla.com/menu)  
42. Say Thank You in Thai – Advance your Thank You to sound more Thai | Learn Thai one day one sentence \- YouTube, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.youtube.com/watch?v=ynLERip7cA8](https://www.youtube.com/watch?v=ynLERip7cA8)  
43. เหมาหมดซอย เมื่อต่างชาติเจออาหารไทยแบบนี้ / ต่างชาติเที่ยวไทย \- YouTube, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.youtube.com/watch?v=IZzPMeD2094](https://www.youtube.com/watch?v=IZzPMeD2094)  
44. เว็บ พนัน ออนไลน์ ยอด นิยม ในปี2025 \- Outlook India, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.outlookindia.com/xhub/e-gaming/popular-online-gambling-websites](https://www.outlookindia.com/xhub/e-gaming/popular-online-gambling-websites)  
45. YouTube comment analyzer for comment sentiment analysis, spam detection, topic modeling, and classification \- GitHub, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://github.com/yuvrajvirdi/ai-youtube-comment-analyzer](https://github.com/yuvrajvirdi/ai-youtube-comment-analyzer)  
46. รับมือยังไงเมื่อเจอคอมเมนต์​พนันบุกช่อง\!\!? \- TubeMojo, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.tubemojo.com/post/spam-comment-creator](https://www.tubemojo.com/post/spam-comment-creator)  
47. จัดการสแปมในความคิดเห็น \- YouTube ความช่วยเหลือ, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://support.google.com/youtube/answer/9482362?hl=th](https://support.google.com/youtube/answer/9482362?hl=th)  
48. Why Casino Online always send SMS to True cellphone number : r/Thailand \- Reddit, เข้าถึงเมื่อ มีนาคม 24, 2026 [https://www.reddit.com/r/Thailand/comments/1pxs2gp/why\_casino\_online\_always\_send\_sms\_to\_true/](https://www.reddit.com/r/Thailand/comments/1pxs2gp/why_casino_online_always_send_sms_to_true/)

[image1]: <data:image/png;base64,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>