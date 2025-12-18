<!DOCTYPE html><html lang="th">
<head>
  <meta charset="UTF-8" />
  <title>เว็บเรียนรู้ ป.1 – ม.3</title>
  <style>
    body { font-family: Tahoma, sans-serif; background:#f4f6f8; margin:0; }
    header { background:#1e88e5; color:white; padding:20px; text-align:center; }
    nav { background:#1565c0; padding:10px; text-align:center; }
    nav button { margin:5px; padding:10px 15px; border:none; border-radius:8px; cursor:pointer; }
    main { padding:20px; }
    .card { background:white; padding:20px; border-radius:12px; margin-bottom:20px; box-shadow:0 2px 6px rgba(0,0,0,0.1); }
    h2 { color:#1565c0; }
    footer { text-align:center; padding:15px; background:#e0e0e0; }
  </style>
  <script>
    function showContent(id) {
      const sections = document.querySelectorAll('.content');
      sections.forEach(sec => sec.style.display = 'none');
      document.getElementById(id).style.display = 'block';
    }
  </script>
</head>
<body>
  <header>
    <h1>📘 เว็บเรียนรู้ครบทุกวิชา</h1>
    <p>ตั้งแต่ชั้น ป.1 ถึง ม.3 | เรียนเองได้ ค่อยเป็นค่อยไป</p>
  </header>  <nav>
    <button onclick="showContent('p1')">ป.1–ป.3</button>
    <button onclick="showContent('p4')">ป.4–ป.6</button>
    <button onclick="showContent('m1')">ม.1–ม.3</button>
  </nav>  <main>
    <div id="p1" class="content card" style="display:none">
      <h2>ระดับประถมต้น (ป.1–ป.3)</h2>
      <ul>
        <li>📖 ภาษาไทย: อ่านออก เขียนได้ สะกดคำ</li>
        <li>🧮 คณิตศาสตร์: บวก ลบ คูณ หาร</li>
        <li>🌱 วิทยาศาสตร์: สิ่งมีชีวิต รอบตัว</li>
        <li>🌍 สังคมศึกษา: ครอบครัว โรงเรียน ชุมชน</li>
      </ul>
      <p><b>ตัวอย่าง:</b> 2 + 3 = 5</p>
    </div><div id="p4" class="content card" style="display:none">
  <h2>ระดับประถมปลาย (ป.4–ป.6)</h2>
  <ul>
    <li>📖 ภาษาไทย: คำซ้อน คำสมาส การเขียนย่อหน้า</li>
    <li>🧮 คณิตศาสตร์: เศษส่วน ทศนิยม พื้นที่</li>
    <li>🔬 วิทยาศาสตร์: พลังงาน ร่างกายมนุษย์</li>
    <li>🌏 สังคมศึกษา: หน้าที่พลเมือง ภูมิศาสตร์</li>
    <li>🇬🇧 ภาษาอังกฤษ: ประโยคพื้นฐาน</li>
  </ul>
  <p><b>ตัวอย่าง:</b> 1/2 + 1/4 = 3/4</p>
</div>

<div id="m1" class="content card" style="display:none">
  <h2>ระดับมัธยมต้น (ม.1–ม.3)</h2>
  <ul>
    <li>📖 ภาษาไทย: การอ่านจับใจความ การเขียนเรียงความ</li>
    <li>🧮 คณิตศาสตร์: สมการ ร้อยละ กราฟ</li>
    <li>🧪 วิทยาศาสตร์: แรง พลังงาน ระบบร่างกาย</li>
    <li>🏛️ สังคมศึกษา: ประชาธิปไตย เศรษฐกิจ</li>
    <li>🇬🇧 ภาษาอังกฤษ: Tense พื้นฐาน บทสนทนา</li>
  </ul>
  <p><b>ตัวอย่าง:</b> x + 5 = 12 ⇒ x = 7</p>
</div>

  </main>  <footer>
    <p>สร้างเพื่อการเรียนรู้ | เรียนช้าได้ ไม่กดดัน ❤️</p>
  </footer>
</body>
</html>
