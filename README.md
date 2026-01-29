<!DOCTYPE html>
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Chủ tịch Hồ Chí Minh – Cuộc đời & Sự nghiệp</title>

  <!-- Google Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500;700&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">

  <!-- AOS Animation -->
  <link href="https://unpkg.com/aos@2.3.1/dist/aos.css" rel="stylesheet">

  <style>
    :root {
      --primary: #c62828; /* đỏ quốc kỳ */
      --accent: #facc15;  /* vàng sao */
      --secondary: #1f4f2e; /* xanh Việt Nam */
      --bg: #fffdf7;
      --card: #ffffff;
      --text: #0f172a;
      --muted: #475569;
      --glass: rgba(255,255,255,0.75);
    }
    * { box-sizing: border-box; }
    html,body { height: 100%; }
    body {
      margin: 0;
      font-family: 'Inter', sans-serif;
      background: linear-gradient(180deg,#fbfaf7 0%, #fff 100%);
      color: var(--text);
      line-height: 1.6;
      -webkit-font-smoothing:antialiased;
    }

    /* Icon badges */
    .icon-badge{display:inline-flex;align-items:center;gap:6px;padding:6px 10px;border-radius:999px;background:rgba(198,40,40,.08);color:var(--primary);font-weight:600;font-size:13px}
    .icon-badge img{width:18px;height:18px}

    /* Top bar / nav */
    .topbar { display:flex; justify-content:space-between; align-items:center; padding:14px 24px; background:rgba(127,29,29,0.06); position:sticky; top:0; z-index:999; backdrop-filter: blur(4px); }
    .logo { display:flex; align-items:center; gap:12px; }
    .logo img { width:52px; height:52px; border-radius:8px; object-fit:cover; box-shadow:0 6px 18px rgba(0,0,0,0.08); }
    .logo h1 { margin:0; font-family:'Playfair Display', serif; font-size:1.05rem; color:var(--secondary); }
    nav.main { display:flex; gap:18px; align-items:center; }
    nav.main a { color:var(--secondary); text-decoration:none; font-weight:600; padding:8px 10px; border-radius:8px; }
    nav.main a:hover{ background:rgba(185,28,28,0.08); }
    .search { padding:6px 10px; border-radius:10px; border:1px solid #eee; }

    /* Hero */
    .hero { display:grid; grid-template-columns: 1fr 420px; gap:30px; align-items:center; padding:48px 24px; max-width:1200px; margin:28px auto; }
    .hero-card { background:linear-gradient(180deg, rgba(255,255,255,0.9), rgba(255,255,255,0.85)); padding:36px; border-radius:18px; box-shadow:0 18px 40px rgba(15,23,42,0.06); }
    .hero h2 { font-family:'Playfair Display', serif; font-size:2.2rem; margin:0 0 12px; color:var(--secondary); }
    .hero p.lead { margin:0 0 18px; color:var(--muted); }
    .cta { display:flex; gap:12px; }
    .cta .btn { background:var(--primary); color:#fff; padding:10px 16px; border-radius:10px; border:none; cursor:pointer; font-weight:600; }
    .cta .outline { background:transparent; border:2px solid var(--primary); color:var(--primary); padding:8px 14px; border-radius:10px; cursor:pointer; }

    .hero-media { border-radius:14px; overflow:hidden; box-shadow:0 12px 30px rgba(0,0,0,0.08); }
    .hero-media img { width:100%; height:100%; display:block; object-fit:cover; }

    /* Sections */
    section { max-width:1200px; margin:36px auto; padding:0 18px; }
    h2.section-title { font-family:'Playfair Display', serif; font-size:1.7rem; color:var(--secondary); margin-bottom:12px; }
    .intro-card { display:flex; gap:20px; align-items:flex-start; }
    .intro-card .date { font-weight:700; color:var(--primary); background:linear-gradient(90deg,#fff0f0,#fff); padding:8px 12px; border-radius:8px; }

    .card { background:var(--card); border-radius:14px; padding:20px; box-shadow:0 10px 24px rgba(2,6,23,0.04); }

    /* Video grid – ngang như ban đầu */
    .videos{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:18px}
    .video-thumb{cursor:pointer;border-radius:12px;overflow:hidden;background:#000;box-shadow:0 10px 24px rgba(0,0,0,.12);transition:.25s}
    .video-thumb:hover{transform:translateY(-4px)}
    .video-thumb img{width:100%;aspect-ratio:16/9;object-fit:cover;display:block}
    .video-thumb .meta{padding:10px 12px;background:#fff;font-weight:600;color:var(--secondary);font-size:14px}

    /* Timeline professional */
    .timeline-wrap { display:grid; grid-template-columns: 1fr 320px; gap:28px; align-items:start; }
    .timeline { position:relative; padding-left:28px; }
    .timeline::before { content:''; position:absolute; left:6px; top:0; bottom:0; width:4px; background:linear-gradient(180deg,var(--primary),var(--secondary)); border-radius:6px; }
    .tl-item { position:relative; margin-bottom:28px; padding-left:18px; }
    .tl-item .dot { position:absolute; left:-10px; top:6px; width:20px; height:20px; border-radius:50%; background:var(--card); border:4px solid var(--primary); box-shadow:0 6px 18px rgba(0,0,0,0.06); }
    .tl-item h3 { margin:0 0 6px; font-size:1.05rem; color:var(--secondary); }
    .tl-item p { margin:0; color:var(--muted); }
    .tl-media { border-radius:10px; overflow:hidden; margin-top:10px; }
    .tl-media img { width:100%; height:160px; object-fit:cover; display:block; }

    /* Footer */
    footer { max-width:1200px; margin:40px auto; padding:22px; text-align:center; color:var(--muted); }

    /* Modal */
    .modal { position:fixed; inset:0; display:none; align-items:center; justify-content:center; background:rgba(2,6,23,0.6); z-index:2000; }
    .modal .modal-card { width:90%; max-width:960px; background:#000; border-radius:12px; overflow:hidden; }
    .modal iframe, .modal img { width:100%; height:560px; display:block; }
    .modal .close { position:absolute; right:14px; top:14px; background:rgba(255,255,255,0.9); border-radius:8px; padding:6px 8px; cursor:pointer; }

    @media (max-width:980px) {
      .hero { grid-template-columns:1fr; }
      .timeline-wrap { grid-template-columns:1fr; }
      .modal iframe, .modal img { height:320px; }
    }
  </style>
</head>
<body>

  <!-- Topbar & Nav -->
  <div class="topbar">
    <div class="logo">
      <img src="https://upload.wikimedia.org/wikipedia/commons/2/21/Flag_of_Vietnam.svg" alt="Cờ Việt Nam" style="border-radius:6px">
      <img src="https://upload.wikimedia.org/wikipedia/commons/2/2e/Ho_Chi_Minh_1946.jpg" alt="Hồ Chí Minh">
      <div>
        <h1>Chủ tịch Hồ Chí Minh</h1>
        <div style="font-size:12px;color:var(--muted)">Cuộc đời • Tư tưởng • Di sản</div>
      </div>
    </div>
      </div>
    </div>
    <nav class="main" aria-label="Main navigation">
      <a href="#tieusu">Tiểu sử</a>
      <a href="#hanhtrinh">Hành trình</a>
      <a href="#videos">Tư liệu</a>
      <a href="#phongcach">Phong cách</a>
      <a href="#baibai">Bài học</a>
      <input class="search" placeholder="Tìm kiếm...">
    </nav>
  </div>

  <!-- Hero -->
  <div class="hero">
    <div class="hero-card" data-aos="fade-up">
      <h2>Nguyễn Sinh Cung (Hồ Chí Minh) — Một hành trình tìm đường cứu nước</h2>
      <p class="lead">Từ Bến Nhà Rồng đến ngày đọc Tuyên ngôn Độc lập, trang web này tóm tắt hành trình, tư tưởng, phong cách sống và những bài học dành cho thế hệ trẻ.</p>
      <div class="cta">
        <button class="btn" onclick="document.getElementById('hanhtrinh').scrollIntoView({behavior:'smooth'})">Khám phá hành trình</button>
        <button class="outline" onclick="document.getElementById('videos').scrollIntoView({behavior:'smooth'})">Xem tư liệu</button>
      </div>
      <div style="margin-top:18px;color:var(--muted);font-size:13px">Nguồn ảnh & video: tư liệu công cộng, Wikimedia, YouTube (kênh chính thức tư liệu lịch sử)</div>
    </div>

    <div class="hero-media" data-aos="fade-left">
      <img src="https://upload.wikimedia.org/wikipedia/commons/5/5b/Ho_Chi_Minh_1945.jpg" alt="Hồ Chí Minh 1945">
    </div>
  </div>

  <!-- Tiểu sử -->
  <section id="tieusu" data-aos="fade-up">
    <h2 class="section-title">Tiểu sử</h2>
    <div class="card intro-card">
      <div style="flex:1">
        <p><strong>Nguyễn Sinh Cung</strong> (19/5/1890 – 2/9/1969), quê Kim Liên, Nam Đàn, Nghệ An. Lãnh tụ cách mạng, người sáng lập Đảng Cộng sản Việt Nam, Chủ tịch nước Việt Nam Dân chủ Cộng hòa.</p>
        <p>Trong đời hoạt động, Người sử dụng nhiều bí danh: Nguyễn Tất Thành, Nguyễn Ái Quốc, Lý Thụy, Hồ Quang, Thầu Chín…</p>
      </div>
      <div style="width:180px;text-align:center">
        <div class="date">19.5.1890</div>
        <div style="margin-top:10px;color:var(--muted);font-size:13px">Kim Liên, Nghệ An</div>
      </div>
    </div>
  </section>

  <!-- Hành trình -->
  <section id="hanhtrinh" data-aos="fade-up">
    <h2 class="section-title">Hành trình tìm đường cứu nước</h2>
    <div class="timeline-wrap">
      <div class="timeline card">
        <div class="tl-item">
          <div class="dot"></div>
          <h3>5/6/1911 — Rời Bến Nhà Rồng</h3>
          <p>Khởi đầu hành trình bôn ba đi tìm con đường cứu nước. Rời Sài Gòn, lên tàu Amiral Latouche-Tréville.</p>
          <div class="tl-media" style="margin-top:10px"><img src="https://upload.wikimedia.org/wikipedia/commons/0/0f/Ho_Chi_Minh_young.jpg" alt="Hồ Chí Minh trẻ"></div>
        </div>

        <div class="tl-item">
          <div class="dot"></div>
          <h3>1911–1917 — Pháp, Anh, Mỹ</h3>
          <p>Người lao động, tìm hiểu phong trào công nhân và tiếp thu tư tưởng tiến bộ.</p>
          <div class="tl-media"><img src="https://upload.wikimedia.org/wikipedia/commons/2/2e/Ho_Chi_Minh_1946.jpg" alt="Hồ Chí Minh ở nước ngoài"></div>
        </div>

        <div class="tl-item">
          <div class="dot"></div>
          <h3>1919 – Bản yêu sách gửi Hội nghị Versailles</h3>
          <p>Đưa tiếng nói của nhân dân An Nam ra trước dư luận quốc tế.</p>
        </div>

        <div class="tl-item">
          <div class="dot"></div>
          <h3>12/1920 – Đại hội Tours</h3>
          <p>Quyết định theo chủ nghĩa Mác-Lênin, bước ngoặt hướng tới cách mạng vô sản.</p>
        </div>

        <div class="tl-item">
          <div class="dot"></div>
          <h3>3/2/1930 – Thành lập Đảng Cộng sản Việt Nam</h3>
          <p>Hợp nhất các tổ chức và đặt nền tảng cho phong trào cách mạng trong nước.</p>
        </div>

        <div class="tl-item">
          <div class="dot"></div>
          <h3>1941 – Trở về nước (Pác Bó)</h3>
          <p>Chuẩn bị lực lượng, xây dựng căn cứ địa, trực tiếp lãnh đạo cách mạng trong nước.</p>
        </div>

        <div class="tl-item">
          <div class="dot"></div>
          <h3>8/1945 – Tổng khởi nghĩa Tháng Tám</h3>
          <p>Vận dụng thời cơ, dẫn đến thành công của cách mạng và giành chính quyền trong toàn quốc.</p>
        </div>

        <div class="tl-item">
          <div class="dot"></div>
          <h3>2/9/1945 – Tuyên ngôn Độc lập</h3>
          <p>Đọc bản Tuyên ngôn độc lập, khai sinh nước Việt Nam Dân chủ Cộng hòa.</p>
        </div>
      </div>

      <aside class="tl-side">
        <div class="card">
          <h4>Gợi ý tài liệu & video</h4>
          <ul>
            <li>Chủ tịch Hồ Chí Minh ở Pháp (video tư liệu)</li>
            <li>Hành trình 30 năm bôn ba (toàn bộ)</li>
            <li>Tổng khởi nghĩa Tháng Tám – Tóm tắt</li>
          </ul>
          <div style="margin-top:12px">
            <button onclick="openVideo('Qo4G0ejsB8U')">Xem video hành trình</button>
            <button style="margin-left:8px" onclick="openVideo('zgR6nH84wsQ')">Xem video Tuyên ngôn</button>
          </div>
        </div>
      </aside>
    </div>
  </section>

  <!-- Videos / tư liệu -->
  <section id="videos" data-aos="fade-up">
    <h2 class="section-title">Tư liệu video & phim ngắn</h2>
    <div class="card videos">
      <div class="video-thumb" onclick="openVideo('aBO6KlXyxWA')">
        <img src="https://img.youtube.com/vi/aBO6KlXyxWA/mqdefault.jpg" alt="Hồ Chí Minh ở Pháp">
        <div class="meta">Chủ tịch Hồ Chí Minh ở Pháp</div>
      </div>

      <div class="video-thumb" onclick="openVideo('As0Ttj_xcSw')">
        <img src="https://img.youtube.com/vi/As0Ttj_xcSw/mqdefault.jpg" alt="Hồ Chí Minh ở Mỹ">
        <div class="meta">Hồ Chí Minh ở Mỹ</div>
      </div>

      <div class="video-thumb" onclick="openVideo('tbkXUxWqFzU')">
        <img src="https://img.youtube.com/vi/tbkXUxWqFzU/mqdefault.jpg" alt="Hồ Chí Minh ở Anh">
        <div class="meta">Hồ Chí Minh ở Anh</div>
      </div>

      <div class="video-thumb" onclick="openVideo('Iw05Yn9yZ0k')">
        <img src="https://img.youtube.com/vi/iw05Yn9yZ0k/mqdefault.jpg" alt="Tư liệu khác">
        <div class="meta">Tư liệu tổng hợp</div>
      </div>
    </div>
  </section>

  <!-- Gallery -->
  <section id="gallery" data-aos="fade-up">
    <h2 class="section-title">Thư viện ảnh</h2>
    <div class="card gallery">
      <img src="https://upload.wikimedia.org/wikipedia/commons/2/2e/Ho_Chi_Minh_1946.jpg" alt="Hồ Chí Minh 1946" onclick="openImage(this.src)">
      <img src="https://upload.wikimedia.org/wikipedia/commons/5/5b/Ho_Chi_Minh_1945.jpg" alt="Hồ Chí Minh 1945" onclick="openImage(this.src)">
      <img src="https://upload.wikimedia.org/wikipedia/commons/0/0f/Ho_Chi_Minh_young.jpg" alt="Hồ Chí Minh trẻ" onclick="openImage(this.src)">
      <img src="https://upload.wikimedia.org/wikipedia/commons/1/11/Ho_Chi_Minh_visit.jpg" alt="Hồ Chí Minh với nhân dân" onclick="openImage(this.src)">
    </div>
  </section>

  <!-- Phong cách sống -->
  <section id="phongcach" data-aos="fade-up">
    <h2 class="section-title">Phong cách sống của Bác</h2>
    <div class="card grid">
      <div>
        <h3>Giản dị & gần gũi</h3>
        <p style="color:var(--muted)">Từ quần áo đến nơi ở, Bác luôn thể hiện lối sống giản dị, hòa đồng với quần chúng.</p>
      </div>
      <div>
        <h3>Rèn luyện & lao động</h3>
        <p style="color:var(--muted)">Tích cực rèn luyện sức khỏe, khuyến khích phong trào thể dục thể thao.</p>
      </div>
      <div>
        <h3>Tinh thần học hỏi</h3>
        <p style="color:var(--muted)">Ham đọc, trau dồi tri thức và vận dụng vào thực tiễn.</p>
      </div>
      <div>
        <h3>Dân chủ & lắng nghe</h3>
        <p style="color:var(--muted)">Thường xuyên tiếp xúc, lắng nghe tiếng nói của nhân dân.</p>
      </div>
    </div>
  </section>

  <!-- Bài học cho thế hệ trẻ -->
  <section id="baibai" data-aos="fade-up">
    <h2 class="section-title">Bài học cho thế hệ trẻ</h2>
    <div class="card">
      <ol>
        <li>Nuôi dưỡng lý tưởng và hoài bão.</li>
        <li>Giữ lối sống giản dị, tránh thực dụng.</li>
        <li>Tự học và rèn luyện không ngừng.</li>
        <li>Gắn bó với cộng đồng, đóng góp xã hội.</li>
      </ol>
    </div>
  </section>

  <footer>
    <div style="max-width:1200px;margin:auto;">
      <div style="display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap">
        <div style="display:flex;align-items:center;gap:10px;color:var(--muted)">
          <img src="https://upload.wikimedia.org/wikipedia/commons/2/21/Flag_of_Vietnam.svg" width="28" alt="VN">
          © 2026 | Trang thông tin giáo dục về Chủ tịch Hồ Chí Minh
        </div>
        <div style="color:var(--muted)">Tư liệu: Wikimedia • YouTube • Lưu trữ lịch sử Việt Nam</div>
      </div>
    </div>
  </footer>

  <!-- Modal for image & video -->
  <div id="lightbox" class="modal" role="dialog" aria-hidden="true">
    <div class="modal-card">
      <button class="close" onclick="closeLightbox()">✕</button>
      <div id="lightbox-inner"></div>
    </div>
  </div>

  <script src="https://unpkg.com/aos@2.3.1/dist/aos.js"></script>
  <script>
    AOS.init({duration:600, once:true});

    function openImage(src){
      const inner = document.getElementById('lightbox-inner');
      inner.innerHTML = `<img src="${src}" alt="Ảnh lịch sử">`;
      document.getElementById('lightbox').style.display = 'flex';
      document.getElementById('lightbox').setAttribute('aria-hidden','false');
    }

    function openVideo(id){
      const inner = document.getElementById('lightbox-inner');
      inner.innerHTML = `<iframe src="https://www.youtube.com/embed/${id}?autoplay=1" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>`;
      document.getElementById('lightbox').style.display = 'flex';
      document.getElementById('lightbox').setAttribute('aria-hidden','false');
    }

    function closeLightbox(){
      const inner = document.getElementById('lightbox-inner');
      inner.innerHTML = '';
      document.getElementById('lightbox').style.display = 'none';
      document.getElementById('lightbox').setAttribute('aria-hidden','true');
    }

    // close modal on ESC
    document.addEventListener('keyup', (e)=>{ if(e.key==='Escape') closeLightbox(); });
  </script>

</body>
</html>
