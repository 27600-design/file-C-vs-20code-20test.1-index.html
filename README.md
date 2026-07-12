<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>เว็บสอน HTML สำหรับมือใหม่</title>
    <style>
        :root {
            --bg: #f4f7ff;
            --card: #ffffff;
            --primary: #1d4ed8;
            --secondary: #0f766e;
            --text: #0f172a;
            --muted: #475569;
            --border: #dbeafe;
            --accent: #2563eb;
            --code-bg: #0f172a;
            --code-text: #e2e8f0;
            --shadow: 0 18px 50px rgba(15, 23, 42, 0.08);
        }

        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            font-family: "Inter", "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
            background: var(--bg);
            color: var(--text);
            line-height: 1.75;
        }

        header {
            background: linear-gradient(135deg, #2563eb, #0f766e);
            color: white;
            padding: 48px 24px;
            text-align: center;
        }

        header h1 {
            margin: 0;
            font-size: clamp(2.6rem, 5vw, 4rem);
            letter-spacing: -0.04em;
        }

        header p {
            margin: 18px auto 0;
            max-width: 760px;
            color: rgba(255, 255, 255, 0.9);
            font-size: 1.05rem;
        }

        .container {
            max-width: 1180px;
            margin: 0 auto;
            padding: 24px;
        }

        .hero {
            display: grid;
            grid-template-columns: 1.2fr 1fr;
            gap: 24px;
            align-items: center;
            margin-top: -40px;
        }

        .card {
            background: var(--card);
            border: 1px solid var(--border);
            border-radius: 28px;
            padding: 28px;
            box-shadow: var(--shadow);
            margin-bottom: 24px;
        }

        .nav-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
            gap: 16px;
            margin-top: 20px;
        }

        .nav-card {
            background: #eff6ff;
            padding: 18px 20px;
            border-radius: 18px;
            border: 1px solid #dbeafe;
        }

        .nav-card a {
            color: var(--primary);
            font-weight: 700;
            text-decoration: none;
        }

        h2 {
            margin-top: 0;
            font-size: clamp(1.7rem, 2vw, 2.2rem);
        }

        h3 {
            margin-bottom: 12px;
            color: var(--secondary);
        }

        p,
        li,
        dd,
        dt {
            font-size: 1rem;
        }

        .section-list {
            list-style: none;
            padding: 0;
            margin: 0;
            display: grid;
            gap: 16px;
        }

        .section-list li {
            background: #f8fbff;
            border: 1px solid #e2e8f0;
            border-radius: 20px;
            padding: 18px 20px;
        }

        .section-list li strong {
            display: block;
            margin-bottom: 8px;
            color: var(--text);
        }

        .code-block {
            margin: 18px 0;
            overflow-x: auto;
            border-radius: 20px;
            background: var(--code-bg);
            padding: 24px;
            color: var(--code-text);
            font-family: "Courier New", monospace;
            line-height: 1.55;
            border: 1px solid rgba(148, 163, 184, 0.18);
        }
 
        .code-block code {
            white-space: pre;
        }

        .preview {
            background: #eef2ff;
            border: 1px solid #c7d2fe;
            border-radius: 20px;
            padding: 22px;
            margin-top: 12px;
        }

        .preview-title {
            font-weight: 700;
            color: #1d4ed8;
            margin-bottom: 14px;
        }

        .preview-box {
            background: #ffffff;
            border: 1px solid #dbeafe;
            border-radius: 18px;
            padding: 18px;
        }

        .preview-box p,
        .preview-box li,
        .preview-box table,
        .preview-box form {
            margin: 0 0 12px;
        }

        .preview-box table {
            width: auto;
            border-collapse: collapse;
        }

        .preview-box th,
        .preview-box td {
            padding: 10px 12px;
            border: 1px solid #e2e8f0;
        }

        .preview-box input,
        .preview-box select,
        .preview-box textarea,
        .preview-box button {
            margin-top: 8px;
            display: block;
        }

        .preview-box figure {
            margin: 0;
        }

        .preview-box img {
            max-width: 100%;
            border-radius: 14px;
            margin-top: 10px;
        }

        .preview-box button {
            padding: 10px 16px;
            border-radius: 12px;
            border: none;
            background: #2563eb;
            color: #ffffff;
            cursor: pointer;
        }

        .preview-box button:hover {
            background: #1d4ed8;
        }

        .note,
        .tip,
        .warning {
            margin-top: 18px;
            padding: 18px 22px;
            border-radius: 20px;
            border: 1px solid transparent;
        }

        .note {
            background: #eff6ff;
            border-color: #bfdbfe;
        }

        .tip {
            background: #ecfccb;
            border-color: #a3e635;
        }

        .warning {
            background: #fef3c7;
            border-color: #fbbf24;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
        }

        th,
        td {
            padding: 14px 16px;
            border: 1px solid #e2e8f0;
            text-align: left;
        }

        th {
            background: #eff6ff;
        }

        .table-wrapper {
            overflow-x: auto;
        }

        a {
            color: var(--primary);
        }

        .badge {
            display: inline-flex;
            align-items: center;
            padding: 8px 14px;
            border-radius: 999px;
            background: #dbeafe;
            color: #1d4ed8;
            font-weight: 700;
            margin-right: 10px;
            margin-bottom: 10px;
        }

        .button-link {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            padding: 12px 22px;
            border-radius: 999px;
            background: #2563eb;
            color: white;
            text-decoration: none;
            font-weight: 700;
            margin-top: 18px;
            transition: background 0.2s ease;
        }

        .button-link:hover {
            background: #1d4ed8;
        }
 
        .grid-columns {
            display: grid;
            grid-template-columns: repeat(2, minmax(0, 1fr));
            gap: 22px;
            margin-top: 22px;
        }

        .grid-columns .card {
            margin-bottom: 0;
        }

        footer {
            text-align: center;
            color: var(--muted);
            padding: 24px 16px;
        }

        @media (max-width: 960px) {
            .hero,
            .grid-columns {
                grid-template-columns: 1fr;
            }
        }

        @media (max-width: 640px) {
            .nav-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <header id="top">
        <h1>เรียนรู้ HTML สำหรับมือใหม่แบบเต็ม ๆ</h1>
        <p>เว็บนี้ออกแบบเพื่อให้คุณเรียนรู้ HTML ได้อย่างเข้าใจง่าย ตั้งแต่พื้นฐานที่สุด จนถึงการใช้งานจริงในหน้าเว็บเดียว</p>
        <p><a class="button-link" href="file:///C:/vs%20code%20test.1/index.html" target="_blank">เปิดไฟล์นี้</a></p>
    </header>

    <main class="container">
        <section class="hero card">
            <div>
                <span class="badge">เริ่มต้นง่าย ๆ</span>
                <h2>ทำความรู้จักกับ HTML แบบไม่งง</h2>
                <p>HTML (HyperText Markup Language) เป็นภาษาที่ใช้สร้างโครงสร้างของเว็บเพจ โดยเรียงลำดับส่วนต่าง ๆ ของหน้าเว็บ เช่น หัวข้อ ย่อหน้า รูปภาพ ตาราง และฟอร์ม</p>
                <p>การเรียน HTML คือการเรียนรู้วิธี “บอก” เบราว์เซอร์ว่าควรแสดงข้อมูลอย่างไร โดยไม่ต้องเขียน logic เหมือนภาษาโปรแกรมทั่วไป</p>
                <a class="button-link" href="https://www.w3schools.com/html/" target="_blank" rel="noopener">ตัวอย่างเว็บไซต์ HTML</a>
            </div>
            <div class="table-wrapper">
                <table>
                    <thead>
                        <tr>
                            <th>คำถามที่มือใหม่ถามบ่อย</th>
                            <th>คำตอบสั้น ๆ</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td>HTML คืออะไร?</td>
                            <td>เป็นภาษามาร์กอัปสำหรับสร้างโครงสร้างและเนื้อหาของเว็บ</td>
                        </tr>
                        <tr>
                            <td>ต้องใช้โปรแกรมอะไรเขียน?</td>
                            <td>ใช้โปรแกรมแก้ไขข้อความ เช่น Notepad, VS Code, Sublime Text</td>
                        </tr>
                        <tr>
                            <td>ผลลัพธ์ดูอย่างไร?</td>
                            <td>บันทึกเป็นไฟล์ .html แล้วเปิดด้วยเบราว์เซอร์</td>
                        </tr>
                        <tr>
                            <td>ต้องเรียน CSS ด้วยหรือไม่?</td>
                            <td>HTML สร้างโครงสร้าง ส่วน CSS ใช้ตกแต่ง เมื่อเข้าใจ HTML แล้วเรียน CSS ต่อได้ง่ายขึ้น</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </section>

        <section class="card">
            <h2>สารบัญบทเรียน</h2>
            <div class="nav-grid">
                <div class="nav-card"><a href="#structure">โครงสร้าง HTML</a></div>
                <div class="nav-card"><a href="#tag-types">แท็กต่าง ๆ</a></div>
                <div class="nav-card"><a href="#attributes">attribute สำคัญ</a></div>
                <div class="nav-card"><a href="#examples">ตัวอย่างโค้ด</a></div>
                <div class="nav-card"><a href="#file-link">ลิงก์ไฟล์</a></div>
                <div class="nav-card"><a href="file:///C:/vs%20code%20test.1/index.html" target="_blank">เปิดไฟล์นี้</a></div>
                <div class="nav-card"><a href="#website-link">ลิงก์เว็บไซต์</a></div>
                <div class="nav-card"><a href="#semantics">แท็ก semantically</a></div>
                <div class="nav-card"><a href="#accessibility">การเข้าถึง</a></div>
                <div class="nav-card"><a href="#practice">ฝึกเขียน</a></div>
                <div class="nav-card"><a href="#tips">เคล็ดลับ</a></div>
                <div class="nav-card"><a href="#faq">ถาม-ตอบ</a></div>
            </div>
        </section>

        <section id="structure" class="card">
            <h2>1. โครงสร้างพื้นฐานของ HTML</h2>
            <p>ทุกหน้า HTML ที่ถูกต้องควรมีโครงสร้างหลัก 4 ส่วน ดังนี้</p>
            <ul class="section-list">
                <li><strong>&lt;!DOCTYPE html&gt;</strong> บอกเบราว์เซอร์ว่าเอกสารนี้เป็น HTML5</li>
                <li><strong>&lt;html&gt;</strong> แท็กหลักที่ครอบเนื้อหาทั้งหมด</li>
                <li><strong>&lt;head&gt;</strong> ส่วนเก็บข้อมูลเมตา เช่น ชุดอักขระ, ชื่อหน้า, และการตั้งค่าการแสดงผล</li>
                <li><strong>&lt;body&gt;</strong> ส่วนเนื้อหาที่ปรากฏบนหน้าเว็บ เช่น ข้อความ, รูปภาพ, ตาราง</li>
            </ul>

            <div class="code-block">
<code>&lt;!DOCTYPE html&gt;
&lt;html lang="th"&gt;
  &lt;head&gt;
    &lt;meta charset="UTF-8"&gt;
    &lt;meta name="viewport" content="width=device-width, initial-scale=1.0"&gt;
    &lt;title&gt;หน้าตัวอย่าง&lt;/title&gt;
  &lt;/head&gt;
  &lt;body&gt;
    &lt;h1&gt;สวัสดี HTML&lt;/h1&gt;
    &lt;p&gt;นี่คือหน้าเว็บแรกของคุณ&lt;/p&gt;
  &lt;/body&gt;
&lt;/html&gt;</code>
            </div>

            <div class="note">
                <strong>มือใหม่ต้องจำ:</strong> &lt;head&gt; ไม่ใช่ส่วนที่เห็นบนเว็บ แต่วิธีตั้งชื่อหน้าและส่งคำสั่งให้เบราว์เซอร์ ส่วน &lt;body&gt; คือสิ่งที่ผู้ชมเห็น</div>
        </section>

        <section id="tag-types" class="card">
            <h2>2. แท็ก HTML ที่ควรรู้</h2>
            <p>แท็ก HTML แบ่งเป็นหลายประเภทตามหน้าที่ เราจะเริ่มจากกลุ่มที่ใช้บ่อยที่สุด</p>

            <div class="grid-columns">
                <div class="card">
                    <h3>ข้อความ</h3>
                    <ul class="section-list">
                        <li><strong>&lt;h1&gt;-&lt;h6&gt;</strong> หัวข้อจัดลำดับจากใหญ่สุดไปเล็กสุด</li>
                        <li><strong>&lt;p&gt;</strong> ย่อหน้าข้อความ</li>
                        <li><strong>&lt;strong&gt;</strong> ทำให้ข้อความเด่น</li>
                        <li><strong>&lt;em&gt;</strong> เน้นเสียง หรือข้อความสำคัญ</li>
                    </ul>
                </div>

                <div class="card">
                    <h3>รายการ</h3>
                    <ul class="section-list">
                        <li><strong>&lt;ul&gt;</strong> รายการแบบไม่มีลำดับ</li>
                        <li><strong>&lt;ol&gt;</strong> รายการแบบมีลำดับ</li>
                        <li><strong>&lt;li&gt;</strong> แต่ละรายการใน &lt;ul&gt; หรือ &lt;ol&gt;</li>
                    </ul>
                </div>

                <div class="card">
                    <h3>ลิงก์และสื่อ</h3>
                    <ul class="section-list">
                        <li><strong>&lt;a href="..."&gt;</strong> สร้างลิงก์</li>
                        <li><strong>&lt;img src="..." alt="..."&gt;</strong> แสดงรูปภาพพร้อมคำอธิบาย</li>
                        <li><strong>&lt;video&gt;</strong> ฝังวิดีโอ</li>
                        <li><strong>&lt;audio&gt;</strong> ฝังไฟล์เสียง</li>
                    </ul>
                </div>

                <div class="card">
                    <h3>ตารางและฟอร์ม</h3>
                    <ul class="section-list">
                        <li><strong>&lt;table&gt;</strong> โครงสร้างตาราง</li>
                        <li><strong>&lt;tr&gt;</strong> แถวในตาราง</li>
                        <li><strong>&lt;td&gt;</strong> เซลล์ข้อมูล</li>
                        <li><strong>&lt;form&gt;</strong> แบบฟอร์มส่งข้อมูล</li>
                        <li><strong>&lt;input&gt;</strong> ช่องกรอกข้อมูลแบบต่าง ๆ</li>
                        <li><strong>&lt;button&gt;</strong> ปุ่มกด</li>
                    </ul>
                </div>
            </div>

            <div class="tip">
                <strong>เคล็ดลับ:</strong> ถ้าคุณยังไม่แน่ใจว่าแท็กไหนใช้ทำอะไร ให้ลองสร้างตัวอย่างเล็ก ๆ แล้วเปิดในเบราว์เซอร์ดูผล</div>
        </section>

        <section id="attributes" class="card">
            <h2>3. attribute สำคัญใน HTML</h2>
            <p>attribute เป็นค่าที่เพิ่มไปยังแท็ก HTML เพื่อบอกรายละเอียดเพิ่มเติม เช่น ที่มา สี ขนาด หรือการทำงาน</p>
            <div class="table-wrapper">
                <table>
                    <thead>
                        <tr>
                            <th>attribute</th>
                            <th>ใช้กับแท็ก</th>
                            <th>ความหมาย</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td>lang</td>
                            <td>&lt;html&gt;</td>
                            <td>กำหนดภาษาของเอกสาร เช่น th, en</td>
                        </tr>
                        <tr>
                            <td>charset</td>
                            <td>&lt;meta&gt;</td>
                            <td>กำหนดชุดตัวอักษร เช่น UTF-8</td>
                        </tr>
                        <tr>
                            <td>href</td>
                            <td>&lt;a&gt;</td>
                            <td>ที่อยู่ลิงก์ไปยังหน้าอื่น</td>
                        </tr>
                        <tr>
                            <td>src</td>
                            <td>&lt;img&gt;, &lt;script&gt;</td>
                            <td>ที่มาของรูปภาพหรือไฟล์</td>
                        </tr>
                        <tr>
                            <td>alt</td>
                            <td>&lt;img&gt;</td>
                            <td>คำอธิบายรูปภาพสำหรับผู้ใช้ที่มองไม่เห็น</td>
                        </tr>
                        <tr>
                            <td>type</td>
                            <td>&lt;input&gt;</td>
                            <td>ชนิดข้อมูลของช่องกรอก (text, email, number)</td>
                        </tr>
                        <tr>
                            <td>name</td>
                            <td>&lt;input&gt;</td>
                            <td>ชื่อช่องข้อมูลเมื่อต้องส่งไปเซิร์ฟเวอร์</td>
                        </tr>
                        <tr>
                            <td>placeholder</td>
                            <td>&lt;input&gt;</td>
                            <td>ข้อความแนะนำภายในช่องกรอก</td>
                        </tr>
                        <tr>
                            <td>id</td>
                            <td>ทุกแท็ก</td>
                            <td>ระบุชื่อเฉพาะขององค์ประกอบ เพื่อเชื่อมไปยัง CSS หรือ JavaScript</td>
                        </tr>
                        <tr>
                            <td>class</td>
                            <td>ทุกแท็ก</td>
                            <td>กลุ่มคำอธิบายสำหรับจัดกลุ่มองค์ประกอบเดียวกัน</td>
                        </tr>
                        <tr>
                            <td>title</td>
                            <td>ทุกแท็ก</td>
                            <td>ข้อความชี้แจงเพิ่มเติมเมื่อเอาเมาส์วางเหนือองค์ประกอบ</td>
                        </tr>
                        <tr>
                            <td>target</td>
                            <td>&lt;a&gt;</td>
                            <td>ระบุว่าจะเปิดลิงก์ในแท็บเดียวกัน หรือแท็บใหม่ เช่น <code>_blank</code></td>
                        </tr>
                        <tr>
                            <td>rel</td>
                            <td>&lt;a&gt;</td>
                            <td>บอกความสัมพันธ์ของลิงก์ เช่น <code>noopener</code> หรือ <code>nofollow</code></td>
                        </tr>
                        <tr>
                            <td>action</td>
                            <td>&lt;form&gt;</td>
                            <td>ที่อยู่ปลายทางเมื่อส่งฟอร์ม</td>
                        </tr>
                        <tr>
                            <td>method</td>
                            <td>&lt;form&gt;</td>
                            <td>วิธีส่งข้อมูล เช่น <code>GET</code> หรือ <code>POST</code></td>
                        </tr>
                        <tr>
                            <td>disabled</td>
                            <td>&lt;input&gt;, &lt;button&gt;</td>
                            <td>ปิดการใช้งานช่องกรอกหรือปุ่ม ไม่ให้ผู้ใช้คลิกได้</td>
                        </tr>
                        <tr>
                            <td>value</td>
                            <td>&lt;input&gt;, &lt;option&gt;</td>
                            <td>ค่าที่ถูกส่งไปเมื่อฟอร์มถูกส่ง หรือค่าของตัวเลือกในเมนู</td>
                        </tr>
                        <tr>
                            <td>required</td>
                            <td>&lt;input&gt;, &lt;select&gt;, &lt;textarea&gt;</td>
                            <td>ทำให้ช่องกรอกต้องกรอกก่อนส่งฟอร์ม</td>
                        </tr>
                    </tbody>
                </table>
            </div>
 
            <div class="note">
                <strong>สำคัญมาก:</strong> attribute บางตัวเช่น <code>alt</code> และ <code>title</code> ช่วยให้เว็บของคุณเป็นมิตรกับผู้ใช้และเครื่องมือค้นหา</div>
        </section>

        <section id="examples" class="card">
            <h2>4. ตัวอย่างโค้ด HTML ที่เข้าใจง่าย</h2>
            <p>ต่อไปนี้เป็นตัวอย่างโค้ดเล็ก ๆ สำหรับแต่ละประเภทของแท็ก เพื่อให้คุณเห็นวิธีใช้งานจริง</p>

            <h3>4.1 ข้อความและหัวข้อ</h3>
            <p>แท็กสำหรับข้อความช่วยจัดระเบียบเนื้อหาให้ชัดเจน</p>
            <div class="code-block">
<code>&lt;h1&gt;หัวข้อใหญ่&lt;/h1&gt;
&lt;h2&gt;หัวข้อรอง&lt;/h2&gt;
&lt;h3&gt;หัวข้อย่อย&lt;/h3&gt;
&lt;p&gt;นี่คือย่อหน้าข้อความหนึ่งที่อธิบายเนื้อหาของหัวข้อนี้&lt;/p&gt;
&lt;p&gt;คุณสามารถใช้ &lt;strong&gt;ข้อความหนา&lt;/strong&gt; เพื่อเน้นประเด็นสำคัญ และใช้ &lt;em&gt;ข้อความเอียง&lt;/em&gt; เมื่อต้องการเน้นนุ่มนวล&lt;/p&gt;</code>
            </div>
            <div class="preview">
                <div class="preview-title">ผลลัพธ์ที่ได้จากโค้ด</div>
                <div class="preview-box">
                    <h1>หัวข้อใหญ่</h1>
                    <h2>หัวข้อรอง</h2>
                    <h3>หัวข้อย่อย</h3>
                    <p>นี่คือย่อหน้าข้อความหนึ่งที่อธิบายเนื้อหาของหัวข้อนี้</p>
                    <p>คุณสามารถใช้ <strong>ข้อความหนา</strong> เพื่อเน้นประเด็นสำคัญ และใช้ <em>ข้อความเอียง</em> เมื่อต้องการเน้นนุ่มนวล</p>
                </div>
            </div>

            <h3>4.2 รายการ</h3>
            <p>รายการมีสองแบบหลัก คือ รายการไม่มีลำดับ และรายการมีลำดับ</p>
            <div class="code-block">
<code>&lt;h2&gt;รายการแบบไม่มีลำดับ&lt;/h2&gt;
&lt;ul&gt;
  &lt;li&gt;ชื่อ&lt;/li&gt;
  &lt;li&gt;อีเมล&lt;/li&gt;
  &lt;li&gt;เว็บไซต์&lt;/li&gt;
&lt;/ul&gt;

&lt;h2&gt;รายการแบบมีลำดับ&lt;/h2&gt;
&lt;ol&gt;
  &lt;li&gt;เปิดโปรแกรมแก้ไขข้อความ&lt;/li&gt;
  &lt;li&gt;สร้างไฟล์ใหม่&lt;/li&gt;
  &lt;li&gt;บันทึกไฟล์เป็น .html&lt;/li>
&lt;/ol&gt;</code>
            </div>
            <div class="preview">
                <div class="preview-title">ผลลัพธ์ที่ได้จากโค้ด</div>
                <div class="preview-box">
                    <h2>รายการแบบไม่มีลำดับ</h2>
                    <ul>
                        <li>ชื่อ</li>
                        <li>อีเมล</li>
                        <li>เว็บไซต์</li>
                    </ul>
                    <h2>รายการแบบมีลำดับ</h2>
                    <ol>
                        <li>เปิดโปรแกรมแก้ไขข้อความ</li>
                        <li>สร้างไฟล์ใหม่</li>
                        <li>บันทึกไฟล์เป็น .html</li>
                    </ol>
                </div>
            </div>

            <h3 id="website-link">4.3 ลิงก์เว็บไซต์และรูปภาพ</h3>
            <p>ลิงก์ทีทำให้ผู้ชมคลิกไปยังเว็บไซต์จริง หรือหน้าเว็บอื่น ๆ ได้ ส่วนรูปภาพช่วยสื่อความหมาย</p>
            <div class="code-block">
<code>&lt;a href="https://www.w3schools.com/html/" target="_blank" rel="noopener"&gt;ไปยัง W3Schools HTML&lt;/a&gt;

&lt;img src="https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=800&q=80" alt="ตัวอย่างโค้ด HTML บนหน้าจอคอมพิวเตอร์" width="600"&gt;</code>
            </div>
            <div class="preview">
                <div class="preview-title">ผลลัพธ์ที่ได้จากโค้ด</div>
                <div class="preview-box">
                    <a href="https://www.w3schools.com/html/" target="_blank" rel="noopener">ไปยัง W3Schools HTML</a>
                    <figure>
                        <img src="https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=800&q=80" alt="ตัวอย่างโค้ด HTML บนหน้าจอคอมพิวเตอร์">
                        <figcaption>ตัวอย่างรูปภาพที่แสดงโค้ด HTML บนหน้าจอ</figcaption>
                    </figure>
                </div>
            </div>

            <h3>4.4 ตาราง</h3>
            <p>ตารางช่วยจัดข้อมูลเป็นแถวและคอลัมน์ ทำให้อ่านง่าย</p>
            <div class="code-block">
<code>&lt;table&gt;
  &lt;caption&gt;ตารางตัวอย่างข้อมูล&lt;/caption&gt;
  &lt;thead&gt;
    &lt;tr&gt;
      &lt;th&gt;หัวข้อ&lt;/th&gt;
      &lt;th&gt;คำอธิบาย&lt;/th&gt;
    &lt;/tr&gt;
  &lt;/thead&gt;
  &lt;tbody&gt;
    &lt;tr&gt;
      &lt;td&gt;HTML&lt;/td&gt;
      &lt;td&gt;ใช้สร้างโครงสร้างเว็บ&lt;/td&gt;
    &lt;/tr&gt;
    &lt;tr&gt;
      &lt;td&gt;CSS&lt;/td&gt;
      &lt;td&gt;ใช้ตกแต่งสไตล์และสี&lt;/td&gt;
    &lt;/tr&gt;
  &lt;/tbody&gt;
&lt;/table&gt;</code>
            </div>
            <div class="preview">
                <div class="preview-title">ผลลัพธ์ที่ได้จากโค้ด</div>
                <div class="preview-box">
                    <table>
                        <caption>ตารางตัวอย่างข้อมูล</caption>
                        <thead>
                            <tr>
                                <th>หัวข้อ</th>
                                <th>คำอธิบาย</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr>
                                <td>HTML</td>
                                <td>ใช้สร้างโครงสร้างเว็บ</td>
                            </tr>
                            <tr>
                                <td>CSS</td>
                                <td>ใช้ตกแต่งสไตล์และสี</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>

            <h3>4.5 ฟอร์ม</h3>
            <p>ฟอร์มใช้รับข้อมูลจากผู้ใช้ เช่น ข้อความ หมายเลข หรือเลือกคำตอบ</p>
            <div class="code-block">
<code>&lt;form action="/submit" method="post"&gt;
  &lt;label for="name"&gt;ชื่อ:&lt;/label&gt;
  &lt;input type="text" id="name" name="name" placeholder="กรอกชื่อของคุณ" required&gt;

  &lt;label for="email"&gt;อีเมล:&lt;/label&gt;
  &lt;input type="email" id="email" name="email" placeholder="example@mail.com" required&gt;

  &lt;label for="age"&gt;อายุ:&lt;/label&gt;
  &lt;input type="number" id="age" name="age" min="1" max="120" placeholder="ตัวอย่าง: 20"&gt;

  &lt;fieldset&gt;
    &lt;legend&gt;เพศ&lt;/legend&gt;
    &lt;label&gt;&lt;input type="radio" name="gender" value="male"&gt; ชาย&lt;/label&gt;
    &lt;label&gt;&lt;input type="radio" name="gender" value="female"&gt; หญิง&lt;/label&gt;
  &lt;/fieldset&gt;

  &lt;label&gt;&lt;input type="checkbox" name="newsletter"&gt; ต้องการรับอีเมลข่าวสาร&lt;/label&gt;

  &lt;label for="message"&gt;ข้อความของคุณ:&lt;/label&gt;
  &lt;textarea id="message" name="message" rows="4" placeholder="พิมพ์ข้อความที่นี่..."&gt;&lt;/textarea&gt;

  &lt;label for="topic"&gt;หัวข้อสนใจ:&lt;/label&gt;
  &lt;select id="topic" name="topic"&gt;
    &lt;option value="html"&gt;HTML&lt;/option&gt;
    &lt;option value="css"&gt;CSS&lt;/option&gt;
    &lt;option value="javascript"&gt;JavaScript&lt;/option&gt;
  &lt;/select&gt;

  &lt;button type="submit"&gt;ส่งข้อมูล&lt;/button&gt;
&lt;/form&gt;</code>
            </div>
            <div class="preview">
                <div class="preview-title">ผลลัพธ์ที่ได้จากโค้ด</div>
                <div class="preview-box">
                    <form>
                        <label for="name">ชื่อ:</label>
                        <input type="text" id="name" name="name" placeholder="กรอกชื่อของคุณ" required>

                        <label for="email">อีเมล:</label>
                        <input type="email" id="email" name="email" placeholder="example@mail.com" required>

                        <label for="age">อายุ:</label>
                        <input type="number" id="age" name="age" min="1" max="120" placeholder="ตัวอย่าง: 20">

                        <fieldset>
                            <legend>เพศ</legend>
                            <label><input type="radio" name="gender" value="male"> ชาย</label>
                            <label><input type="radio" name="gender" value="female"> หญิง</label>
                        </fieldset>

                        <label><input type="checkbox" name="newsletter"> ต้องการรับอีเมลข่าวสาร</label>

                        <label for="message">ข้อความของคุณ:</label>
                        <textarea id="message" name="message" rows="4" placeholder="พิมพ์ข้อความที่นี่..."></textarea>

                        <label for="topic">หัวข้อสนใจ:</label>
                        <select id="topic" name="topic">
                            <option value="html">HTML</option>
                            <option value="css">CSS</option>
                            <option value="javascript">JavaScript</option>
                        </select>

                        <button type="submit">ส่งข้อมูล</button>
                    </form>
                </div>
            </div>

            <h3>4.6 คอมเมนต์ HTML</h3>
            <p>คอมเมนต์ใช้เขียนบันทึกไว้ในโค้ด โดยไม่แสดงผลบนหน้าเว็บ</p>
            <div class="code-block">
<code>&lt;!-- นี่คือคอมเมนต์ --&gt;
&lt;h2&gt;หัวข้อหลัก&lt;/h2&gt;
&lt;p&gt;ย่อหน้านี้จะแสดงบนเว็บ แต่คอมเมนต์จะไม่ปรากฏ&lt;/p&gt;</code>
            </div>
            <div class="preview">
                <div class="preview-title">ผลลัพธ์ที่ได้จากโค้ด</div>
                <div class="preview-box">
                    <h2>หัวข้อหลัก</h2>
                    <p>ย่อหน้านี้จะแสดงบนเว็บ แต่คอมเมนต์จะไม่ปรากฏ</p>
                    <div class="note">
                        <strong>หมายเหตุ:</strong> ข้อความที่เขียนในคอมเมนต์ <code>&lt;!-- --&gt;</code> จะไม่แสดงในหน้าเว็บ</div>
                </div>
            </div>

            <div class="tip">
                <strong>ฝึกปฏิบัติ:</strong> คัดลอกโค้ดทุกส่วนนี้ไปวางในไฟล์ <code>index.html</code> แล้วเปิดดูในเบราว์เซอร์ จะช่วยให้เข้าใจการทำงานของแต่ละแท็กได้ดียิ่งขึ้น</div>
        </section>

        <section id="semantics" class="card">
            <h2>5. แท็ก semantically และโครงสร้างที่ดี</h2>
            <p>แท็ก semantically คือแท็กที่มีความหมายช่วยให้โค้ดอ่านง่ายและเข้าใจโครงสร้างได้ เช่น</p>

            <div class="grid-columns">
                <div class="card">
                    <h3>&lt;header&gt;</h3>
                    <p>ส่วนหัวของหน้า มักใช้กับชื่อเว็บ หัวข้อหลัก หรือเมนูนำทาง</p>
                </div>
                <div class="card">
                    <h3>&lt;nav&gt;</h3>
                    <p>เก็บลิงก์นำทาง เช่น เมนูที่เชื่อมไปยังส่วนต่าง ๆ ของเว็บ</p>
                </div>
                <div class="card">
                    <h3>&lt;main&gt;</h3>
                    <p>เนื้อหาหลักของหน้าเว็บ ควรมีคำเดียวต่อหน้า</p>
                </div>
                <div class="card">
                    <h3>&lt;article&gt;</h3>
                    <p>ใช้สำหรับเนื้อหาที่เป็นหน่วยเดียว เช่น บทความ บล็อก หรือข่าว</p>
                </div>
                <div class="card">
                    <h3>&lt;section&gt;</h3>
                    <p>แบ่งหน้าเว็บเป็นส่วน ๆ ตามหัวข้อ เพื่อให้โครงสร้างชัดเจน</p>
                </div>
                <div class="card">
                    <h3>&lt;aside&gt;</h3>
                    <p>ข้อมูลด้านข้าง เช่น ลิงก์ที่เกี่ยวข้อง หรือไอเดียเสริมนอกเนื้อหาหลัก</p>
                </div>
                <div class="card">
                    <h3>&lt;figure&gt; &amp; &lt;figcaption&gt;</h3>
                    <p>ใช้รวมรูปภาพและคำอธิบายรูป เพื่อให้ข้อมูลชัดเจน</p>
                </div>
                <div class="card">
                    <h3>&lt;footer&gt;</h3>
                    <p>ส่วนท้ายเว็บ ใช้ใส่ข้อมูลลิขสิทธิ์, ติดต่อ, หรือคำอธิบายเล็ก ๆ</p>
                </div>
            </div>
            <div class="code-block">
<code>&lt;article&gt;
  &lt;h2&gt;หัวข้อบทความ&lt;/h2&gt;
  &lt;p&gt;บทความนี้อธิบายการใช้แท็ก semantic เพื่อให้อ่านง่ายทั้งคนและเครื่อง&lt;/p&gt;
  &lt;figure&gt;
    &lt;img src="https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=800&q=80" alt="ตัวอย่างหน้าจอคอมพิวเตอร์" width="100%"&gt;
    &lt;figcaption&gt;ภาพตัวอย่างที่แสดงคอมพิวเตอร์และโค้ด HTML&lt;/figcaption&gt;
  &lt;/figure&gt;
&lt;/article&gt;</code>
            </div>

            <h3>5.1 เทียบแท็กบล็อกและแท็กอินไลน์</h3>
            <p>แท็กบล็อกจะขึ้นบรรทัดใหม่และครอบพื้นที่กว้าง ส่วนแท็กอินไลน์จะวางต่อกันในบรรทัดเดียว</p>
            <div class="code-block">
<code>&lt;div&gt;นี่คือแท็กบล็อก&lt;/div&gt;
&lt;span&gt;นี่คือแท็กอินไลน์&lt;/span&gt;
&lt;p&gt;ย่อหน้านี้ในแท็ก &lt;code&gt;&lt;p&gt;&lt;/code&gt; เป็นแท็กบล็อก ที่แสดงผลเริ่มบรรทัดใหม่เสมอ&lt;/p&gt;</code>
            </div>
            <div class="note">
                <strong>สรุปง่าย ๆ:</strong> ใช้แท็กบล็อกสำหรับโครงสร้างใหญ่ เช่น &lt;section&gt; &lt;article&gt; &lt;div&gt; และใช้แท็กอินไลน์สำหรับคำหรือวลีในบรรทัดเดียว เช่น &lt;strong&gt; &lt;em&gt; &lt;a&gt;</div>
            <div class="note">
                <strong>ข้อดี:</strong> ใช้แท็ก semantically ทำให้โค้ดสะอาดและเป็นมิตรกับเครื่องมือค้นหา (SEO) และผู้ใช้ที่ใช้เทคโนโลยีช่วยเหลือ</div>
        </section>

        <section id="accessibility" class="card">
            <h2>6. การทำเว็บให้เข้าถึงได้ง่าย (Accessibility)</h2>
            <p>การเขียน HTML ที่ดีต้องคำนึงถึงผู้ใช้ทุกคน รวมถึงผู้ที่ใช้หน้าจออ่านออกเสียงหรือผู้มีความบกพร่อง</p>

            <ul class="section-list">
                <li><strong>ใช้ alt สำหรับรูปภาพ:</strong> ทุก &lt;img&gt; ควรมี attribute <code>alt</code> เพื่อบอกว่าเป็นรูปอะไร</li>
                <li><strong>ใช้ heading ให้ถูกลำดับ:</strong> หลีกเลี่ยงการข้ามจาก &lt;h1&gt; ไป &lt;h3&gt; โดยตรง</li>
                <li><strong>เพิ่ม label ให้ฟอร์ม:</strong> เพื่อให้ผู้ใช้รู้ว่าช่องกรอกข้อมูลคืออะไร</li>
                <li><strong>ใช้ aria-label หรือ title เมื่อจำเป็น:</strong> ช่วยให้ผู้ใช้ที่ใช้หน้าจออ่านเข้าใจรายละเอียดได้ชัดเจนขึ้น</li>
                <li><strong>ใช้ลิงก์ที่อ่านเข้าใจได้:</strong> แทนที่จะเขียนลิงก์ว่า "คลิกที่นี่" ให้เขียนว่า "อ่านเพิ่มเติมเกี่ยวกับ HTML"</li>
            </ul>

            <div class="code-block">
<code>&lt;img src="computer.jpg" alt="คอมพิวเตอร์ที่กำลังแสดงโค้ด HTML"&gt;
&lt;label for="email"&gt;อีเมล:&lt;/label&gt;
&lt;input type="email" id="email" name="email" aria-label="อีเมล"&gt;
&lt;a href="https://developer.mozilla.org/th/docs/Web/HTML" target="_blank" rel="noopener" title="อ่านเพิ่มเติมเกี่ยวกับ HTML"&gt;เรียนรู้ HTML เพิ่มเติม&lt;/a&gt;</code>
            </div>
        </section>

        <section id="practice" class="card">
            <h2>7. ฝึกเขียน HTML ด้วยตัวเอง</h2>
            <p>การเรียนรู้ที่ดีที่สุดคือการลงมือทำ ลองฝึกตามขั้นตอนด้านล่าง</p>

            <ol class="section-list">
                <li><strong>สร้างไฟล์ใหม่:</strong> ตั้งชื่อว่า <code>index.html</code> และบันทึกไว้ในโฟลเดอร์ที่ค้นหาได้ง่าย</li>
                <li><strong>เขียนโครงสร้างพื้นฐาน:</strong> เพิ่ม &lt;!DOCTYPE html&gt;, &lt;html&gt;, &lt;head&gt;, และ &lt;body&gt;</li>
                <li><strong>เพิ่มเนื้อหา:</strong> ลองใส่หัวข้อด้วย &lt;h1&gt;, ย่อหน้าด้วย &lt;p&gt;, และรายการด้วย &lt;ul&gt; หรือ &lt;ol&gt;</li>
                <li><strong>ลองใช้ลิงก์และรูปภาพ:</strong> เพิ่ม &lt;a href="..."&gt; และ &lt;img src="..." alt="..."&gt;</li>
                <li><strong>เขียนฟอร์มง่าย ๆ:</strong> ใส่ &lt;form&gt;, &lt;label&gt;, &lt;input&gt;, &lt;textarea&gt;, และ &lt;button&gt;</li>
                <li><strong>บันทึกไฟล์และเปิดเบราว์เซอร์:</strong> ดูผลทันที และแก้ไขเมื่อพบข้อผิดพลาด</li>
                <li><strong>ปรับปรุง:</strong> เพิ่มตาราง, เพิ่มส่วน &lt;footer&gt;, หรือทำเมนูนำทางด้วย &lt;nav&gt;</li>
            </ol>

            <div class="warning">
                <strong>อย่ากลัวผิด:</strong> HTML ไม่มีการคอมไพล์ เช่นภาษาโปรแกรม ถ้าโค้ดผิด แค่แก้ไขแล้วรีเฟรชหน้าเว็บก็เห็นผลแล้ว</div>
        </section>

        <section id="tips" class="card">
            <h2>8. เคล็ดลับเขียน HTML ให้เก่งเร็ว</h2>
            <ul class="section-list">
                <li><strong>อ่านโค้ดตัวอย่าง:</strong> ดูโค้ดคนอื่นแล้วลองทำความเข้าใจ</li>
                <li><strong>ทดสอบทันที:</strong> เขียนนิดเดียวแล้วเปิดดูในเบราว์เซอร์</li>
                <li><strong>จัด indentation ให้ดี:</strong> โค้ดอ่านง่าย แก้ไขง่าย</li>
                <li><strong>รู้ว่าแท็กไหนควรซ้อนในแท็กไหน:</strong> เช่น &lt;li&gt; ต้องอยู่ใน &lt;ul&gt; หรือ &lt;ol&gt;</li>
                <li><strong>เรียนรู้แท็กบล็อกกับแท็กอินไลน์:</strong> เช่น &lt;div&gt; กับ &lt;span&gt;, &lt;p&gt; กับ &lt;strong&gt;</li>
                <li><strong>ใช้คอมเมนต์:</strong> เขียนบันทึกง่าย ๆ ในโค้ดด้วย &lt;!-- --&gt;</li>
                <li><strong>ตรวจสอบด้วย Validator:</strong> ใช้เครื่องมือตรวจ HTML เช่น W3C Validator เพื่อช่วยหาข้อผิดพลาด</li>
                <li><strong>ไม่ต้องกลัวผิด:</strong> โค้ด HTML ไม่ต้องคอมไพล์ แก้ไขแล้วรีเฟรชทันที</li>
            </ul>
        </section>

        <section id="faq" class="card">
            <h2>9. ถาม-ตอบสำหรับมือใหม่</h2>
            <div class="section-list">
                <li>
                    <strong>Q: HTML ต่างจาก CSS ยังไง?</strong>
                    <p>A: HTML สร้างโครงสร้างและเนื้อหา ส่วน CSS ใช้ตกแต่ง เช่น สี ขนาด และตำแหน่ง</p>
                </li>
                <li>
                    <strong>Q: ต้องเขียน JavaScript หรือไม่?</strong>
                    <p>A: ไม่จำเป็นสำหรับหน้าเว็บพื้นฐาน แต่ถ้าต้องการให้เว็บตอบสนอง หรือมีลูกเล่น จะเพิ่ม JavaScript ได้</p>
                </li>
                <li>
                    <strong>Q: ถ้าโค้ดไม่ทำงานต้องทำยังไง?</strong>
                    <p>A: ตรวจดูว่าปิดแท็กครบไหม, คำสะกดถูกหรือไม่, และเปิด Developer Tools ในเบราว์เซอร์ดูข้อผิดพลาด</p>
                </li>
                <li>
                    <strong>Q: ต้องใช้โปรแกรมแก้ไขไหน?</strong>
                    <p>A: ใช้ได้ทั้ง Notepad, VS Code, Atom, Sublime Text, หรือโปรแกรมอื่น ๆ ตามถนัด</p>
                </li>
                <li>
                    <strong>Q: ถ้าส่งลิงก์ <code>file:///</code> ให้คนอื่น แล้วเปิดไม่ได้?</strong>
                    <p>A: ลิงก์ file:/// จะเปิดได้เฉพาะบนเครื่องที่มีไฟล์นั้นอยู่จริง คนอื่นจะต้องมีไฟล์ index.html ในเครื่องของเขา หรือใช้การแชร์ผ่านบริการออนไลน์แทน</p>
                </li>
            </div>
        </section>

        <section class="card">
            <h2>10. สรุปสำหรับมือใหม่</h2>
            <p>HTML เป็นพื้นฐานสำคัญของการสร้างเว็บไซต์ การเข้าใจแท็กและโครงสร้าง HTML จะช่วยให้คุณสามารถสร้างหน้าเว็บง่าย ๆ ด้วยตัวเอง</p>
            <div class="feature-list">
                <li><strong>จำให้ขึ้นใจ:</strong> &lt;head&gt; สำหรับข้อมูลเว็บ, &lt;body&gt; สำหรับเนื้อหาที่เห็น</li>
                <li><strong>ใช้แท็กให้ตรงความหมาย:</strong> หลีกเลี่ยงการใช้ &lt;div&gt; ทุกอย่าง ถ้ามีแท็กที่เหมาะสมให้ใช้แท็กนั้น</li>
                <li><strong>เขียนอย่างเป็นระบบ:</strong> หัวข้อ > ย่อหน้า > รายการ > ตาราง > ฟอร์ม</li>
                <li><strong>ฝึกทุกวัน:</strong> ทำเว็บเล็ก ๆ จะช่วยให้เก่งเร็วขึ้น</li>
            </div>
        </section>

        <section class="card">
            <h2>11. แหล่งเรียนรู้เพิ่มเติม</h2>
            <ul class="section-list">
                <li><strong>MDN Web Docs</strong> - <a href="https://developer.mozilla.org/th/docs/Web/HTML" target="_blank" rel="noopener">คู่มือ HTML ภาษาไทย</a></li>
                <li><strong>W3Schools</strong> - <a href="https://www.w3schools.com/html/" target="_blank" rel="noopener">ตัวอย่างโค้ดและแบบฝึกหัด</a></li>
                <li><strong>CodePen</strong> - <a href="https://codepen.io/" target="_blank" rel="noopener">ลองเขียนโค้ด HTML/CSS ออนไลน์</a></li>
                <li><strong>YouTube</strong> - <a href="https://www.youtube.com/results?search_query=HTML+beginner" target="_blank" rel="noopener">ค้นหาวิดีโอสอน HTML</a></li>
            </ul>
            <div class="tip">
                <strong>คลิกที่ลิงก์ด้านบน</strong> เพื่อไปยังแหล่งข้อมูลจริงและเริ่มเรียนรู้ทันที</div>
        </section>
        <section id="file-link" class="card">
            <h2>ลิงก์ไฟล์เว็บไซต์นี้</h2>
            <p>นี่คือที่อยู่ของไฟล์ HTML ที่คุณกำลังเขียน:</p>
            <div class="code-block">
<code>file:///C:/vs%20code%20test.1/index.html</code>
            </div>
            <p>ลิงก์ <code>file:///</code> จะเปิดได้เฉพาะบนเครื่องที่มีไฟล์นี้อยู่จริง ถ้าคุณส่งลิงก์เดียวกันให้คนอื่น แต่ไฟล์ไม่ได้อยู่ในเครื่องของเขา เว็บจะไม่ขึ้น</p>
            <div class="note">
                <strong>ข้อจำกัด:</strong> <code>file:///</code> ไม่ได้เป็นลิงก์เว็บไซต์บนอินเทอร์เน็ต มันเป็นลิงก์ไฟล์ภายในเครื่อง</div>
            <p>ถ้าต้องการให้คนอื่นเข้ามาอ่านจากโทรศัพท์หรือคอมพิวเตอร์เครื่องอื่น มีวิธีแก้ดังนี้:</p>
            <ul class="section-list">
                <li>ส่งไฟล์ <code>index.html</code> ให้คนอื่น แล้วให้เขาเปิดไฟล์นั้นในเบราว์เซอร์ของตัวเอง</li>
                <li>อัปโหลดไฟล์ไปยังบริการเก็บไฟล์ เช่น Google Drive, OneDrive, Dropbox แล้วแชร์ลิงก์ให้คนอื่น</li>
                <li>อัปโหลดไฟล์ไปยังเว็บโฮสต์ เช่น GitHub Pages, Netlify, หรือบริการเว็บโฮสติ้งอื่น ๆ เพื่อให้ใครก็เข้าดูได้ผ่าน <code>http://</code> หรือ <code>https://</code></li>
                <li>ถ้าต้องการทดสอบเองบนคอมพิวเตอร์ ให้ตั้งเว็บเซิร์ฟเวอร์ในเครื่อง (เช่นใช้โปรแกรม Local Server) แล้วเข้าด้วยลิงก์ <code>http://localhost:...</code></li>
            </ul>
            <p>สรุปคือ: ลิงก์ <code>file:///C:/vs%20code%20test.1/index.html</code> ไม่มีวิธีทำให้คนอื่นเปิดได้โดยตรง ถ้าไฟล์ไม่ได้อยู่ในเครื่องของเขาเอง</p>
        </section>

        <section class="card">
            <h2>12. คำศัพท์สำคัญใน HTML</h2>
            <ul class="section-list">
                <li><strong>Markup:</strong> รูปแบบการเขียนโค้ดที่ใช้แท็กบอกโครงสร้าง ข้อความ และองค์ประกอบของเอกสาร</li>
                <li><strong>Tag:</strong> คำสั่งที่อยู่ระหว่างเครื่องหมาย &lt; และ &gt; เช่น &lt;p&gt; หรือ &lt;img&gt;</li>
                <li><strong>Element:</strong> แท็กพร้อมเนื้อหากลางของมัน เช่น &lt;p&gt;สวัสดี&lt;/p&gt;</li>
                <li><strong>Attribute:</strong> ข้อมูลเพิ่มเติมในแท็ก เช่น src, href, alt</li>
                <li><strong>Document Object Model (DOM):</strong> โครงสร้างต้นไม้ของ HTML ที่เบราว์เซอร์สร้างขึ้นเพื่อจัดการหน้าเว็บ</li>
            </ul>
        </section>

        <section class="card">
            <h2>13. แบบฝึกหัดง่าย ๆ สำหรับมือใหม่</h2>
            <p>ลองทำแบบฝึกหัดเหล่านี้ เพื่อพัฒนาทักษะ HTML ของคุณ</p>
            <ol class="section-list">
                <li><strong>สร้างหน้าเว็บไซต์ส่วนตัว:</strong> ใช้ &lt;h1&gt;, &lt;p&gt;, &lt;img&gt;, และลิงก์</li>
                <li><strong>ทำตารางข้อมูล:</strong> สร้างตาราง 3 คอลัมน์ และเติมข้อมูลที่คุณสนใจ</li>
                <li><strong>สร้างฟอร์มสมัครสมาชิก:</strong> ใช้ &lt;input type="text"&gt;, &lt;input type="email"&gt;, และ &lt;textarea&gt;</li>
                <li><strong>ใช้ลิงก์ภายในหน้า:</strong> สร้างเมนูที่เลื่อนไปยังส่วนต่าง ๆ ของหน้าเดียวกัน</li>
                <li><strong>เพิ่มคำอธิบายภาพ:</strong> ใส่ <code>alt</code> ให้กับรูปภาพทุกภาพ</li>
            </ol>
            <div class="tip">
                <strong>ทดลองเพิ่มเติม:</strong> เมื่อทำแบบฝึกหัดเสร็จ ลองเพิ่ม CSS เล็ก ๆ เพื่อทำให้เว็บสวยขึ้น</div>
        </section>
    </main>

    <footer>
        <p>เว็บไซต์สอน HTML ฉบับมือใหม่ | เริ่มเรียนได้ทันทีในหน้าเว็บเดียว</p>
    </footer>
</body>
</html>
