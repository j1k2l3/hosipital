<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <!-- [수정 1] 브라우저 탭에 표시될 병원 이름 -->
  <title>신라미소병원 | 따뜻한 진료, 신뢰할 수 있는 의료</title>
  <style>
    /* [수정 2] 전체 색상 테마 (원하는 색상 코드로 바꾸면 사이트 전체 색이 바뀝니다) */
    :root {
      --primary: #1b4b72;        /* 메인 색상 (신뢰감 있는 딥블루) */
      --primary-light: #e8f1f8;  /* 연한 배경 강조색 */
      --accent: #d9534f;         /* 중요 공지 강조색 (붉은색 계열) */
      --text-dark: #222222;      /* 기본 글자색 */
      --text-muted: #555555;     /* 보조 글자색 */
      --bg-light: #f7f9fb;       /* 섹션 교차 배경색 */
      --border: #e1e6ec;         /* 테두리 선 색상 */
      --white: #ffffff;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", "Malgun Gothic", "Noto Sans KR", sans-serif;
      color: var(--text-dark);
      line-height: 1.6;
      background-color: var(--white);
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    .container {
      max-width: 1120px;
      margin: 0 auto;
      padding: 0 20px;
    }

    /* 상단 네비게이션 바 */
    header {
      position: sticky;
      top: 0;
      z-index: 100;
      background: var(--white);
      border-bottom: 1px solid var(--border);
    }

    .header-inner {
      display: flex;
      justify-content: space-between;
      align-items: center;
      height: 70px;
    }

    .logo {
      font-size: 1.4rem;
      font-weight: 800;
      color: var(--primary);
      letter-spacing: -0.5px;
    }

    nav ul {
      display: flex;
      list-style: none;
      gap: 24px;
      font-weight: 600;
      font-size: 0.98rem;
    }

    nav a:hover {
      color: var(--primary);
    }

    /* 메인 비주얼 배너 (Hero) */
    .hero {
      background: linear-gradient(135deg, var(--primary) 0%, #2a6a9e 100%);
      color: var(--white);
      padding: 90px 0 80px;
      text-align: center;
    }

    .hero h1 {
      font-size: 2.4rem;
      margin-bottom: 16px;
      line-height: 1.3;
    }

    .hero p {
      font-size: 1.15rem;
      opacity: 0.92;
      max-width: 640px;
      margin: 0 auto 30px;
    }

    .btn-group {
      display: flex;
      justify-content: center;
      gap: 12px;
      flex-wrap: wrap;
    }

    .btn {
      display: inline-block;
      padding: 13px 26px;
      border-radius: 8px;
      font-weight: 700;
      font-size: 1rem;
      transition: opacity 0.2s;
    }

    .btn:hover {
      opacity: 0.9;
    }

    .btn-white {
      background: var(--white);
      color: var(--primary);
    }

    .btn-outline {
      border: 2px solid var(--white);
      color: var(--white);
    }

    /* 빠른 안내 카드 (진료시간 / 응급·전화 / 위치) */
    .quick-info {
      margin-top: -36px;
      margin-bottom: 50px;
    }

    .info-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 20px;
    }

    .info-card {
      background: var(--white);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 26px;
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.06);
    }

    .info-card h3 {
      color: var(--primary);
      font-size: 1.15rem;
      margin-bottom: 10px;
    }

    .info-card p {
      color: var(--text-muted);
      font-size: 0.96rem;
    }

    .info-card .phone {
      font-size: 1.45rem;
      font-weight: 800;
      color: var(--text-dark);
      margin-top: 4px;
    }

    /* 공통 섹션 스타일 */
    section {
      padding: 70px 0;
    }

    section.alt-bg {
      background-color: var(--bg-light);
    }

    .section-title {
      text-align: center;
      margin-bottom: 42px;
    }

    .section-title h2 {
      font-size: 1.9rem;
      color: var(--text-dark);
      margin-bottom: 8px;
    }

    .section-title p {
      color: var(--text-muted);
    }

    /* 진료과목 / 센터 카드 */
    .dept-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 20px;
    }

    .dept-card {
      background: var(--white);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 24px 20px;
      text-align: center;
    }

    .dept-card h3 {
      font-size: 1.15rem;
      color: var(--primary);
      margin-bottom: 8px;
    }

    .dept-card p {
      font-size: 0.92rem;
      color: var(--text-muted);
    }

    /* 공지사항 리스트 */
    .notice-list {
      max-width: 860px;
      margin: 0 auto;
      background: var(--white);
      border: 1px solid var(--border);
      border-radius: 12px;
      overflow: hidden;
    }

    .notice-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 20px 24px;
      border-bottom: 1px solid var(--border);
      gap: 16px;
    }

    .notice-item:last-child {
      border-bottom: none;
    }

    .notice-badge {
      display: inline-block;
      font-size: 0.78rem;
      font-weight: 700;
      padding: 3px 8px;
      border-radius: 4px;
      background: var(--primary-light);
      color: var(--primary);
      margin-right: 8px;
    }

    .notice-badge.urgent {
      background: #fdecea;
      color: var(--accent);
    }

    .notice-title {
      font-weight: 600;
      font-size: 1rem;
    }

    .notice-date {
      color: var(--text-muted);
      font-size: 0.9rem;
      white-space: nowrap;
    }

    /* 오시는 길 & 진료시간 표 */
    .location-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 30px;
      align-items: start;
    }

    .location-box {
      background: var(--white);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 28px;
    }

    .location-box h3 {
      color: var(--primary);
      margin-bottom: 14px;
      font-size: 1.2rem;
    }

    .time-table {
      width: 100%;
      border-collapse: collapse;
    }

    .time-table th,
    .time-table td {
      padding: 10px 8px;
      border-bottom: 1px solid var(--border);
      text-align: left;
      font-size: 0.96rem;
    }

    .time-table th {
      width: 35%;
      color: var(--text-muted);
      font-weight: 600;
    }

    /* 하단 푸터 */
    footer {
      background: #1f2933;
      color: #cbd2d9;
      padding: 40px 0;
      font-size: 0.92rem;
    }

    footer .footer-logo {
      font-size: 1.2rem;
      font-weight: 700;
      color: var(--white);
      margin-bottom: 10px;
    }

    footer p {
      margin-bottom: 4px;
    }

    /* 모바일 반응형 */
    @media (max-width: 820px) {
      .info-grid,
      .dept-grid,
      .location-grid {
        grid-template-columns: 1fr;
      }

      .hero h1 {
        font-size: 1.85rem;
      }

      nav ul {
        gap: 14px;
        font-size: 0.9rem;
      }

      .notice-item {
        flex-direction: column;
        align-items: flex-start;
      }
    }
  </style>
</head>
<body>

  <!-- 상단 메뉴 -->
  <header>
    <div class="container header-inner">
      <!-- [수정 3] 상단 병원 로고(이름) -->
      <a href="#" class="logo">신라미소병원</a>
      <nav>
        <ul>
          <li><a href="#departments">진료안내</a></li>
          <li><a href="#notice">공지사항</a></li>
          <li><a href="#location">오시는 길</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <!-- 메인 배너 -->
  <section class="hero">
    <div class="container">
      <!-- [수정 4] 메인 문구와 부제목 -->
      <h1>환자의 하루를 먼저 생각하는<br>따뜻한 병원</h1>
      <p>세심한 돌봄으로 환자분 모두에게 편안한 의료 서비스를 제공합니다.</p>
      <div class="btn-group">
        <a href="#location" class="btn btn-white">진료시간 · 오시는 길</a>
        <a href="#notice" class="btn btn-outline">병원 공지사항 보기</a>
      </div>
    </div>
  </section>

  <!-- 빠른 안내 카드 -->
  <div class="container quick-info">
    <div class="info-grid">
      <!-- [수정 5] 대표 전화번호 -->
      <div class="info-card">
        <h3>대표 전화</h3>
        <p class="phone">054-748-8275</p>
        <p>진료 예약 및 입원·편의 안내</p>
      </div>
      <!-- [수정 6] 진료 시간 요약 -->
      <div class="info-card">
        <h3>외래 진료 시간</h3>
        <p>평일: 08:30 ~ 17:30</p>
        <p>(토일·공휴일 휴진)</p>
      </div>
      <!-- [수정 7] 주소 요약 -->
      <div class="info-card">
        <h3>오시는 길</h3>
        <p>경주시 보문로 465-67, B동</p>
        <p>주차장 완비 / 대중교통 이용 가능</p>
      </div>
    </div>
  </div>


  <!-- 공지사항 -->
  <section id="notice">
    <div class="container">
      <div class="section-title">
        <h2>공지사항</h2>
        <p>입원 환자 및 보호자분들을 위한 주요 안내 사항입니다.</p>
      </div>
      <!-- [수정 9] 공지사항 목록 (필요한 만큼 <div class="notice-item"> 블록을 복사해 추가) -->
      <div class="notice-list">
        <div class="notice-item">
          <div>
            <span class="notice-badge urgent">필독</span>
            <span class="notice-title">12월 18일(금) 저녁 식사 시간 변경 안내 (17:20 → 17:00)</span>
          </div>
          <span class="notice-date">2026.12.17</span>
        </div>
        <div class="notice-item">
          <div>
            <span class="notice-badge">안내</span>
            <span class="notice-title">겨울철 면회 시간 및 병실 출입 수칙 안내</span>
          </div>
          <span class="notice-date">2026.12.01</span>
        </div>
        <div class="notice-item">
          <div>
            <span class="notice-badge">안내</span>
            <span class="notice-title">연말연시 외래 휴진 일정 안내</span>
          </div>
          <span class="notice-date">2026.11.25</span>
        </div>
      </div>
    </div>
  </section>

  <!-- 진료시간 및 오시는 길 -->
  <section id="location" class="alt-bg">
    <div class="container">
      <div class="section-title">
        <h2>진료시간 및 오시는 길</h2>
        <p>방문 전 진료 시간을 확인해 주세요.</p>
      </div>
      <div class="location-grid">
        <div class="location-box">
          <h3>상세 진료시간</h3>
          <!-- [수정 10] 상세 진료시간 및 식사시간 표 -->
          <table class="time-table">
            <tr>
              <th>평일 (월~금)</th>
              <td>08:30 ~ 17:30</td>
            </tr>
            <tr>
              <th>점심시간</th>
              <td>12:00 ~ 13:00</td>
            </tr>
          </table>
        </div>
        <div class="location-box">
          <h3>위치 및 교통편</h3>
          <!-- [수정 11] 주소 및 교통 안내 -->
          <p><strong>주소:</strong> 경주시 보문로 465-67 (B동)</p>
          <p style="margin-top: 8px;"><strong>대표전화:</strong> 054-748-8275</p>
          <p style="margin-top: 8px;"><strong>버스:</strong> 10번, 16번 '힐튼호텔, KT수련원, 하이코' 하차</p>
          <p style="margin-top: 8px;"><strong>주차:</strong> 병원 지상 주차장 이용 가능</p>
        </div>
      </div>
    </div>
  </section>

  <!-- 하단 정보 -->
  <footer>
    <div class="container">
      <!-- [수정 12] 하단 병원 정보 및 저작권 표기 -->
      <div class="footer-logo">신라미소병원</div>
      <p>주소: 경주시 보문로 465-67, B동 | 대표전화: 054-748-8275 | 사업자등록번호: 281-94-01591</p>
      <p>© 2026 신라미소병원. All rights reserved.</p>
    </div>
  </footer>

</body>
</html>
