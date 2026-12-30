<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Vận Tải Hiểu Lam Đà Nẵng | Thuê Xe Tải, Chuyển Trọ & Chuyển Nhà Trọn Gói</title>
  <meta name="description" content="Vận Tải Hiểu Lam Đà Nẵng - Dịch vụ thuê xe tải chở đồ 500kg, 1 tấn, 1.5 tấn, 2 tấn, chuyển trọ trọn gói A-Z, chuyển phòng trọ sinh viên giá rẻ, chuyển nhà chung cư, văn phòng. Hotline: 0389.541.259.">
  <meta name="keywords" content="vận tải hiểu lam, thuê xe tải đà nẵng, chuyển trọ trọn gói đà nẵng, chuyển phòng trọ sinh viên đà nẵng, chuyển nhà đà nẵng, vantaihieulam.com">

  <!-- Thumbnail Logo khi chia sẻ liên kết trang web (Open Graph & Twitter Card) -->
  <meta property="og:type" content="website">
  <meta property="og:url" content="https://vantaihieulam.com/">
  <meta property="og:site_name" content="Vận Tải Hiểu Lam - vantaihieulam.com">
  <meta property="og:title" content="Vận Tải Hiểu Lam Đà Nẵng - Thuê Xe Tải & Chuyển Trọ Trọn Gói Uy Tín">
  <meta property="og:description" content="Dịch vụ thuê xe tải chở đồ, chuyển trọ trọn gói A-Z, chuyển trọ sinh viên giá rẻ, chuyển nhà chung cư tại Đà Nẵng. Gọi ngay 0389.541.259.">
  <meta property="og:image" content="https://drive.google.com/thumbnail?id=1NnVDVD9BZof8kiDHMmGwB9MamECL0cxV&sz=w1000">
  <meta property="og:image:width" content="1000">
  <meta property="og:image:height" content="1000">
  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:title" content="Vận Tải Hiểu Lam Đà Nẵng - vantaihieulam.com">
  <meta name="twitter:description" content="Thuê xe tải chở đồ, chuyển trọ trọn gói, chuyển nhà tại Đà Nẵng. Hotline: 0389.541.259.">
  <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1NnVDVD9BZof8kiDHMmGwB9MamECL0cxV&sz=w1000">
  <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1NnVDVD9BZof8kiDHMmGwB9MamECL0cxV&sz=w256">

  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            brand: {
              primary: '#0B3D91',     /* Xanh dương đậm vận tải đồng bộ logo */
              dark: '#07275E',        /* Xanh navy đậm */
              light: '#EBF3FF',       /* Nền xanh nhạt */
              accent: '#E65100',      /* Cam vận tải nổi bật cho giá & nút CTA */
              accentHover: '#C84300',
              gold: '#FFB300'
            }
          }
        }
      }
    }
  </script>

  <style>
    /* Thiết lập chuẩn chống tràn viền & lệch phải trên mọi thiết bị */
    *, *::before, *::after {
      box-sizing: border-box;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      font-family: 'Inter', sans-serif;
      background-color: #F7F9FC;
      color: #222222;
      scroll-behavior: smooth;
      -webkit-font-smoothing: antialiased;
    }

    /* Chiều ngang giao diện trên máy tính bằng 98% màn hình, điện thoại 100% gọn gàng */
    .fl-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 10px;
      padding-right: 10px;
    }

    @media (min-width: 1024px) {
      .fl-container {
        width: 98%;
        max-width: 98%;
        padding-left: 12px;
        padding-right: 12px;
      }
    }

    /* Quy chuẩn kích thước Banner: Mobile 300x250 px (tỷ lệ 6:5), Desktop 1920x1000 px (tỷ lệ 48:25) */
    .hero-slider-viewport {
      position: relative;
      width: 100%;
      overflow: hidden;
      background-color: #072047;
      aspect-ratio: 300 / 250;
      min-height: 250px;
      border-radius: 8px;
    }

    @media (min-width: 768px) {
      .hero-slider-viewport {
        aspect-ratio: 1920 / 1000;
        min-height: 360px;
        max-height: 680px;
        border-radius: 10px;
      }
    }

    /* Hiệu ứng trượt ngang sang phải mượt mà */
    .hero-slide {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      display: flex;
      align-items: center;
      justify-content: flex-start;
      will-change: transform;
      transform: translateX(-100%);
      z-index: 1;
    }

    .hero-slide.is-active {
      transform: translateX(0%);
      z-index: 3;
    }

    .hero-slide.is-leaving-right {
      transform: translateX(100%);
      z-index: 2;
    }

    .hero-slide.is-leaving-left {
      transform: translateX(-100%);
      z-index: 2;
    }

    .hero-slide.animate-slide {
      transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
    }

    /* Dropdown chuẩn Flatsome cho Desktop */
    .nav-dropdown-parent {
      position: relative;
    }

    .nav-dropdown-menu {
      position: absolute;
      top: 100%;
      left: 0;
      min-width: 260px;
      background: #FFFFFF;
      border: 1px solid #E5E7EB;
      border-top: 2px solid #0B3D91;
      border-radius: 0 0 8px 8px;
      box-shadow: 0 10px 25px rgba(7, 39, 94, 0.14);
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: all 0.2s ease;
      z-index: 60;
    }

    .nav-dropdown-parent:hover > .nav-dropdown-menu,
    .nav-dropdown-parent.open > .nav-dropdown-menu {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    /* Tiêu đề phân mục phong cách Flatsome */
    .fl-section-title {
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid #E2E8F0;
      margin-bottom: 16px;
      padding-bottom: 8px;
      gap: 8px;
    }

    .fl-section-title h2 {
      position: relative;
      display: inline-block;
      font-weight: 700;
      color: #0B3D91;
      text-transform: uppercase;
      margin: 0;
      padding-bottom: 8px;
      margin-bottom: -10px;
      border-bottom: 2px solid #E65100;
    }

    /* Nút % giảm giá góc trái bên trên chuẩn Flatsome */
    .fl-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 10;
      background-color: #E65100;
      color: #FFFFFF;
      font-size: 11px;
      font-weight: 700;
      line-height: 1;
      padding: 6px 7px;
      border-radius: 9999px;
      box-shadow: 0 2px 6px rgba(230, 81, 0, 0.35);
    }

    /* Card sản phẩm / dịch vụ chuẩn Flatsome */
    .fl-product-card {
      background: #FFFFFF;
      border: 1px solid #E5E9F0;
      border-radius: 8px;
      overflow: hidden;
      transition: transform 0.2s ease, box-shadow 0.2s ease;
      display: flex;
      flex-direction: column;
      height: 100%;
    }

    .fl-product-card:hover {
      transform: translateY(-2px);
      box-shadow: 0 8px 20px rgba(11, 61, 145, 0.10);
      border-color: #CBD7EB;
    }

    /* Hiệu ứng rung nhẹ cho nút Hotline nổi */
    @keyframes softPulse {
      0%, 100% { box-shadow: 0 0 0 0 rgba(230, 81, 0, 0.5); }
      50% { box-shadow: 0 0 0 10px rgba(230, 81, 0, 0); }
    }

    .hotline-pulse {
      animation: softPulse 2s infinite;
    }

    /* Ẩn thanh cuộn phụ nhưng vẫn cuộn được mượt */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>

<body class="bg-[#F7F9FC] text-gray-800">

  <!-- ===================================================================== -->
  <!-- UX BUILDER HEADER: HÀNG 1 (LOGO - TÌM KIẾM - GIỎ DỊCH VỤ) & HÀNG 2 (DANH MỤC) -->
  <!-- Lưu ý: Không đặt nút Gọi Ngay trên Header để tránh tràn viền          -->
  <!-- ===================================================================== -->
  <header id="site-header" class="sticky top-0 z-50 bg-white shadow-sm border-b border-gray-200 w-full">

    <!-- HÀNG TRÊN: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng -->
    <div class="border-b border-gray-100">
      <div class="fl-container py-2 sm:py-2.5">
        <div class="flex items-center justify-between gap-2 sm:gap-4">

          <!-- Nút mở danh mục Mobile -->
          <button
            type="button"
            id="mobileMenuToggle"
            aria-label="Mở danh mục"
            class="lg:hidden flex items-center justify-center w-10 h-10 rounded-lg border border-gray-200 text-brand-primary hover:bg-brand-light transition shrink-0"
          >
            <i class="fa-solid fa-bars text-base"></i>
          </button>

          <!-- Logo Vận Tải Hiểu Lam (Chỉnh gọn nhỏ chuẩn Flatsome) -->
          <a href="#trang-chu" class="flex items-center gap-2 shrink-0 min-w-0">
            <img
              src="https://drive.google.com/thumbnail?id=1NnVDVD9BZof8kiDHMmGwB9MamECL0cxV&sz=w400"
              data-drive-id="1NnVDVD9BZof8kiDHMmGwB9MamECL0cxV"
              data-fallback-text="HIEU LAM"
              alt="Logo Vận Tải Hiểu Lam"
              onerror="handleDriveImgError(this)"
              class="h-9 sm:h-11 w-auto max-w-[110px] sm:max-w-[140px] object-contain rounded"
            >
            <div class="hidden sm:flex flex-col leading-tight">
              <span class="text-sm md:text-base font-extrabold text-brand-primary tracking-tight whitespace-nowrap">VẬN TẢI HIỂU LAM</span>
              <span class="text-[11px] text-gray-500 font-medium whitespace-nowrap">vantaihieulam.com • Đà Nẵng</span>
            </div>
          </a>

          <!-- Ô tìm kiếm (Hàng trên) -->
          <form id="headerSearchForm" class="flex-1 max-w-xl mx-1 sm:mx-3" onsubmit="handleSearchSubmit(event)">
            <div class="relative flex items-center w-full">
              <input
                type="text"
                id="searchInput"
                placeholder="Tìm xe tải, chuyển trọ, chuyển nhà..."
                class="w-full h-9 sm:h-10 pl-3 pr-10 text-xs sm:text-sm bg-gray-50 border border-gray-300 rounded-full focus:outline-none focus:border-brand-primary focus:bg-white transition"
              >
              <button
                type="submit"
                aria-label="Tìm kiếm"
                class="absolute right-1 top-1/2 -translate-y-1/2 w-8 h-8 flex items-center justify-center rounded-full bg-brand-primary text-white hover:bg-brand-dark transition"
              >
                <i class="fa-solid fa-magnifying-glass text-xs"></i>
              </button>
            </div>
          </form>

          <!-- Giỏ hàng / Dự toán dịch vụ (Hàng trên) -->
          <button
            type="button"
            onclick="toggleCartDrawer(true)"
            class="relative flex items-center gap-2 px-2.5 sm:px-3.5 h-9 sm:h-10 rounded-lg border border-brand-primary/25 bg-brand-light/60 hover:bg-brand-light text-brand-primary transition shrink-0"
            aria-label="Giỏ dịch vụ"
          >
            <i class="fa-solid fa-cart-shopping text-sm sm:text-base"></i>
            <span class="hidden md:inline text-xs font-semibold whitespace-nowrap">Giỏ dịch vụ</span>
            <span
              id="cartCountBadge"
              class="inline-flex items-center justify-center min-w-[20px] h-5 px-1 text-[11px] font-bold text-white bg-brand-accent rounded-full"
            >0</span>
          </button>

        </div>
      </div>
    </div>

    <!-- HÀNG DƯỚI: Thanh Danh Mục Desktop (Chữ nhỏ gọn, viết liền trên 1 hàng, không xuống dòng tên danh mục, có nút Dropdown) -->
    <nav class="hidden lg:block bg-brand-primary text-white w-full" aria-label="Danh mục chính">
      <div class="fl-container">
        <ul class="flex flex-wrap items-center justify-start gap-x-1 xl:gap-x-2 py-0 m-0 list-none">

          <!-- 1. TRANG CHỦ -->
          <li class="shrink-0">
            <a href="#trang-chu" class="flex items-center gap-1.5 px-3 py-2.5 text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-dark transition rounded-t">
              <i class="fa-solid fa-house text-[11px]"></i>
              <span>TRANG CHỦ</span>
            </a>
          </li>

          <!-- 2. DỊCH VỤ (Dropdown) -->
          <li class="nav-dropdown-parent shrink-0">
            <div class="flex items-center">
              <a href="#dich-vu" class="flex items-center gap-1 px-3 py-2.5 text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-dark transition">
                <span>DỊCH VỤ</span>
              </a>
              <button
                type="button"
                onclick="toggleDesktopDropdown(this)"
                aria-label="Mở danh mục con Dịch vụ"
                class="pr-2.5 pl-0.5 py-2.5 text-white/90 hover:text-brand-gold transition"
              >
                <i class="fa-solid fa-chevron-down text-[10px]"></i>
              </button>
            </div>
            <ul class="nav-dropdown-menu py-1.5 list-none m-0 text-gray-700">
              <li><a href="#dich-vu" onclick="filterByServiceKey('thue-xe-tai')" class="block px-4 py-2 text-[13px] hover:bg-brand-light hover:text-brand-primary transition">Thuê xe tải chở đồ</a></li>
              <li><a href="#dich-vu" onclick="filterByServiceKey('chuyen-tro-tron-goi')" class="block px-4 py-2 text-[13px] hover:bg-brand-light hover:text-brand-primary transition">Chuyển trọ trọn gói (A-Z)</a></li>
              <li><a href="#dich-vu" onclick="filterByServiceKey('chuyen-tro-sinh-vien')" class="block px-4 py-2 text-[13px] hover:bg-brand-light hover:text-brand-primary transition">Chuyển phòng trọ sinh viên (Giá rẻ)</a></li>
              <li><a href="#dich-vu" onclick="filterByServiceKey('chuyen-nha-chung-cu')" class="block px-4 py-2 text-[13px] hover:bg-brand-light hover:text-brand-primary transition">Chuyển nhà / Căn hộ chung cư</a></li>
              <li><a href="#dich-vu" onclick="filterByServiceKey('chuyen-van-phong')" class="block px-4 py-2 text-[13px] hover:bg-brand-light hover:text-brand-primary transition">Chuyển văn phòng nhỏ</a></li>
              <li><a href="#dich-vu" onclick="filterByServiceKey('boc-xep-thao-lap')" class="block px-4 py-2 text-[13px] hover:bg-brand-light hover:text-brand-primary transition">Dịch vụ bốc xếp / Tháo lắp nội thất</a></li>
            </ul>
          </li>

          <!-- 3. BẢNG GIÁ (Dropdown) -->
          <li class="nav-dropdown-parent shrink-0">
            <div class="flex items-center">
              <a href="#bang-gia" class="flex items-center gap-1 px-3 py-2.5 text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-dark transition">
                <span>BẢNG GIÁ</span>
              </a>
              <button
                type="button"
                onclick="toggleDesktopDropdown(this)"
                aria-label="Mở danh mục con Bảng giá"
                class="pr-2.5 pl-0.5 py-2.5 text-white/90 hover:text-brand-gold transition"
              >
                <i class="fa-solid fa-chevron-down text-[10px]"></i>
              </button>
            </div>
            <ul class="nav-dropdown-menu py-1.5 list-none m-0 text-gray-700" style="min-width: 295px;">
              <li><a href="#bang-gia" onclick="switchPriceTab('xe-tai')" class="block px-4 py-2 text-[13px] hover:bg-brand-light hover:text-brand-primary transition">Bảng giá thuê xe theo tải trọng (500kg, 1T, 1.5T, 2T...)</a></li>
              <li><a href="#bang-gia" onclick="switchPriceTab('tron-goi')" class="block px-4 py-2 text-[13px] hover:bg-brand-light hover:text-brand-primary transition">Bảng giá gói chuyển trọ trọn gói</a></li>
              <li><a href="#bang-gia" onclick="switchPriceTab('phu-phi')" class="block px-4 py-2 text-[13px] hover:bg-brand-light hover:text-brand-primary transition">Phụ phí (phí chờ, phí đi tỉnh, phí bưng bê lên lầu)</a></li>
            </ul>
          </li>

          <!-- 4. QUY TRÌNH -->
          <li class="shrink-0">
            <a href="#quy-trinh" class="flex items-center px-3 py-2.5 text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-dark transition">
              <span>QUY TRÌNH</span>
            </a>
          </li>

          <!-- 5. TIN TỨC -->
          <li class="shrink-0">
            <a href="#tin-tuc" class="flex items-center px-3 py-2.5 text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-dark transition">
              <span>TIN TỨC</span>
            </a>
          </li>

          <!-- 6. LIÊN HỆ -->
          <li class="shrink-0">
            <a href="#lien-he" class="flex items-center px-3 py-2.5 text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-dark transition">
              <span>LIÊN HỆ</span>
            </a>
          </li>

        </ul>
      </div>
    </nav>

    <!-- HÀNG DƯỚI MOBILE: Thanh danh mục nhanh gọn (không tràn viền) -->
    <div class="lg:hidden bg-brand-primary text-white">
      <div class="fl-container py-1.5 flex items-center justify-between gap-2">
        <div class="flex items-center gap-3 overflow-x-auto no-scrollbar py-0.5">
          <a href="#trang-chu" class="text-[11px] font-semibold uppercase whitespace-nowrap hover:text-brand-gold">Trang chủ</a>
          <a href="#dich-vu" class="text-[11px] font-semibold uppercase whitespace-nowrap hover:text-brand-gold">Dịch vụ</a>
          <a href="#bang-gia" class="text-[11px] font-semibold uppercase whitespace-nowrap hover:text-brand-gold">Bảng giá</a>
          <a href="#quy-trinh" class="text-[11px] font-semibold uppercase whitespace-nowrap hover:text-brand-gold">Quy trình</a>
          <a href="#tin-tuc" class="text-[11px] font-semibold uppercase whitespace-nowrap hover:text-brand-gold">Tin tức</a>
          <a href="#lien-he" class="text-[11px] font-semibold uppercase whitespace-nowrap hover:text-brand-gold">Liên hệ</a>
        </div>
        <button
          type="button"
          onclick="toggleMobileDrawer(true)"
          class="shrink-0 inline-flex items-center gap-1 bg-white/15 px-2 py-1 rounded text-[11px] font-semibold whitespace-nowrap"
        >
          <span>Danh mục</span>
          <i class="fa-solid fa-chevron-down text-[9px]"></i>
        </button>
      </div>
    </div>

  </header>

  <!-- ===================================================================== -->
  <!-- MOBILE DROPDOWN DRAWER MENU (Gọn đẹp, có nút Dropdown từng mục)        -->
  <!-- ===================================================================== -->
  <div id="mobileMenuOverlay" class="fixed inset-0 bg-black/50 z-50 hidden lg:hidden" onclick="toggleMobileDrawer(false)"></div>
  <aside id="mobileMenuDrawer" class="fixed top-0 left-0 h-full w-[84%] max-w-[320px] bg-white z-50 shadow-2xl transform -translate-x-full transition-transform duration-300 lg:hidden flex flex-col">
    <div class="flex items-center justify-between px-4 py-3 bg-brand-primary text-white">
      <span class="text-sm font-bold uppercase tracking-wide">Danh Mục Hiểu Lam</span>
      <button type="button" onclick="toggleMobileDrawer(false)" aria-label="Đóng danh mục" class="w-8 h-8 flex items-center justify-center rounded-full bg-white/15">
        <i class="fa-solid fa-xmark text-sm"></i>
      </button>
    </div>

    <div class="flex-1 overflow-y-auto divide-y divide-gray-100">
      <a href="#trang-chu" onclick="toggleMobileDrawer(false)" class="flex items-center gap-2.5 px-4 py-3 text-xs font-bold uppercase text-gray-800 hover:bg-brand-light">
        <i class="fa-solid fa-house text-brand-primary w-4"></i> TRANG CHỦ
      </a>

      <!-- Mobile Dropdown: DỊCH VỤ -->
      <div>
        <div class="flex items-center justify-between">
          <a href="#dich-vu" onclick="toggleMobileDrawer(false)" class="flex-1 flex items-center gap-2.5 px-4 py-3 text-xs font-bold uppercase text-gray-800 hover:bg-brand-light">
            <i class="fa-solid fa-truck-fast text-brand-primary w-4"></i> DỊCH VỤ
          </a>
          <button type="button" onclick="toggleMobileSubmenu('mobileSubDichVu', this)" aria-label="Mở mục con Dịch vụ" class="w-11 h-11 flex items-center justify-center border-l border-gray-100 text-gray-600">
            <i class="fa-solid fa-chevron-down text-xs transition-transform duration-200"></i>
          </button>
        </div>
        <div id="mobileSubDichVu" class="hidden bg-gray-50 border-t border-gray-100">
          <a href="#dich-vu" onclick="filterByServiceKey('thue-xe-tai'); toggleMobileDrawer(false);" class="block pl-10 pr-4 py-2.5 text-xs text-gray-700 hover:text-brand-primary border-b border-gray-100">Thuê xe tải chở đồ</a>
          <a href="#dich-vu" onclick="filterByServiceKey('chuyen-tro-tron-goi'); toggleMobileDrawer(false);" class="block pl-10 pr-4 py-2.5 text-xs text-gray-700 hover:text-brand-primary border-b border-gray-100">Chuyển trọ trọn gói (A-Z)</a>
          <a href="#dich-vu" onclick="filterByServiceKey('chuyen-tro-sinh-vien'); toggleMobileDrawer(false);" class="block pl-10 pr-4 py-2.5 text-xs text-gray-700 hover:text-brand-primary border-b border-gray-100">Chuyển phòng trọ sinh viên (Giá rẻ)</a>
          <a href="#dich-vu" onclick="filterByServiceKey('chuyen-nha-chung-cu'); toggleMobileDrawer(false);" class="block pl-10 pr-4 py-2.5 text-xs text-gray-700 hover:text-brand-primary border-b border-gray-100">Chuyển nhà / Căn hộ chung cư</a>
          <a href="#dich-vu" onclick="filterByServiceKey('chuyen-van-phong'); toggleMobileDrawer(false);" class="block pl-10 pr-4 py-2.5 text-xs text-gray-700 hover:text-brand-primary border-b border-gray-100">Chuyển văn phòng nhỏ</a>
          <a href="#dich-vu" onclick="filterByServiceKey('boc-xep-thao-lap'); toggleMobileDrawer(false);" class="block pl-10 pr-4 py-2.5 text-xs text-gray-700 hover:text-brand-primary">Dịch vụ bốc xếp / Tháo lắp nội thất</a>
        </div>
      </div>

      <!-- Mobile Dropdown: BẢNG GIÁ -->
      <div>
        <div class="flex items-center justify-between">
          <a href="#bang-gia" onclick="toggleMobileDrawer(false)" class="flex-1 flex items-center gap-2.5 px-4 py-3 text-xs font-bold uppercase text-gray-800 hover:bg-brand-light">
            <i class="fa-solid fa-file-invoice-dollar text-brand-primary w-4"></i> BẢNG GIÁ
          </a>
          <button type="button" onclick="toggleMobileSubmenu('mobileSubBangGia', this)" aria-label="Mở mục con Bảng giá" class="w-11 h-11 flex items-center justify-center border-l border-gray-100 text-gray-600">
            <i class="fa-solid fa-chevron-down text-xs transition-transform duration-200"></i>
          </button>
        </div>
        <div id="mobileSubBangGia" class="hidden bg-gray-50 border-t border-gray-100">
          <a href="#bang-gia" onclick="switchPriceTab('xe-tai'); toggleMobileDrawer(false);" class="block pl-10 pr-4 py-2.5 text-xs text-gray-700 hover:text-brand-primary border-b border-gray-100">Bảng giá thuê xe theo tải trọng (500kg, 1T, 1.5T, 2T...)</a>
          <a href="#bang-gia" onclick="switchPriceTab('tron-goi'); toggleMobileDrawer(false);" class="block pl-10 pr-4 py-2.5 text-xs text-gray-700 hover:text-brand-primary border-b border-gray-100">Bảng giá gói chuyển trọ trọn gói</a>
          <a href="#bang-gia" onclick="switchPriceTab('phu-phi'); toggleMobileDrawer(false);" class="block pl-10 pr-4 py-2.5 text-xs text-gray-700 hover:text-brand-primary">Phụ phí (phí chờ, phí đi tỉnh, phí bưng bê lên lầu)</a>
        </div>
      </div>

      <a href="#quy-trinh" onclick="toggleMobileDrawer(false)" class="flex items-center gap-2.5 px-4 py-3 text-xs font-bold uppercase text-gray-800 hover:bg-brand-light">
        <i class="fa-solid fa-list-check text-brand-primary w-4"></i> QUY TRÌNH
      </a>
      <a href="#tin-tuc" onclick="toggleMobileDrawer(false)" class="flex items-center gap-2.5 px-4 py-3 text-xs font-bold uppercase text-gray-800 hover:bg-brand-light">
        <i class="fa-solid fa-newspaper text-brand-primary w-4"></i> TIN TỨC
      </a>
      <a href="#lien-he" onclick="toggleMobileDrawer(false)" class="flex items-center gap-2.5 px-4 py-3 text-xs font-bold uppercase text-gray-800 hover:bg-brand-light">
        <i class="fa-solid fa-phone-volume text-brand-primary w-4"></i> LIÊN HỆ
      </a>
    </div>

    <div class="p-4 bg-gray-50 border-t border-gray-200 text-xs text-gray-600 space-y-1">
      <p class="font-bold text-brand-primary">Vận Tải Hiểu Lam - Đà Nẵng</p>
      <p><i class="fa-solid fa-phone text-brand-accent mr-1"></i> 0389.541.259</p>
      <p><i class="fa-solid fa-globe text-brand-primary mr-1"></i> vantaihieulam.com</p>
    </div>
  </aside>

  <!-- ===================================================================== -->
  <!-- MAIN CONTENT                                                          -->
  <!-- ===================================================================== -->
  <main id="trang-chu" class="w-full pb-12">

    <!-- =================================================================== -->
    <!-- UX BUILDER SECTION 1: 2 BANNER TỰ TRƯỢT SANG PHẢI 3 GIÂY            -->
    <!-- Desktop: 1920 × 1000 px | Mobile: 300 × 250 px                      -->
    <!-- Màu nền đậm đọc rõ chữ, chữ cách xa viền, không bị thiếu chữ        -->
    <!-- =================================================================== -->
    <section class="fl-container pt-3 pb-4 sm:pt-4 sm:pb-6">
      <div class="hero-slider-viewport shadow-md" id="heroSlider">

        <!-- BANNER 1 -->
        <div class="hero-slide is-active" data-slide-index="0">
          <!-- Ảnh nền xe tải thực tế -->
          <img
            src="https://drive.google.com/thumbnail?id=1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I&sz=w1600"
            data-drive-id="1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I"
            data-fallback-text="Van Tai Hieu Lam"
            alt="Vận Tải Hiểu Lam Đà Nẵng"
            onerror="handleDriveImgError(this)"
            class="absolute inset-0 w-full h-full object-cover object-center"
          >
          <!-- Lớp phủ màu nền đậm giúp chữ cực kỳ nổi bật và dễ đọc -->
          <div class="absolute inset-0" style="background: linear-gradient(105deg, rgba(6, 26, 62, 0.93) 0%, rgba(11, 51, 114, 0.85) 58%, rgba(7, 32, 74, 0.72) 100%);"></div>

          <!-- Nội dung chữ cách xa viền banner ở cả mobile & desktop -->
          <div class="relative z-10 w-full h-full flex items-center px-8 py-6 sm:px-14 sm:py-10 lg:px-24 lg:py-14">
            <div class="max-w-full sm:max-w-2xl lg:max-w-3xl text-white">
              <p class="text-[10px] sm:text-sm lg:text-base font-bold uppercase tracking-widest text-brand-gold mb-1.5 sm:mb-3">
                VẬN TẢI HIỂU LAM • ĐÀ NẴNG
              </p>
              <h1 class="text-[16px] leading-snug sm:text-3xl md:text-4xl lg:text-5xl font-extrabold text-white drop-shadow mb-2 sm:mb-4">
                THUÊ XE TẢI CHỞ ĐỒ &amp; CHUYỂN TRỌ TRỌN GÓI A-Z
              </h1>
              <p class="text-[11px] leading-relaxed sm:text-base lg:text-lg text-blue-100 mb-3 sm:mb-6 max-w-xl">
                Đầy đủ xe tải 500kg, 1 tấn, 1.5 tấn, 2 tấn. Đúng giờ, bốc xếp cẩn thận, báo giá minh bạch không phát sinh.
              </p>
              <div class="flex flex-wrap items-center gap-2 sm:gap-3">
                <a href="#form-bao-gia" class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-[11px] sm:text-sm lg:text-base shadow-lg transition">
                  <i class="fa-solid fa-paper-plane text-[10px] sm:text-xs"></i>
                  <span>Nhận Báo Giá Nhanh</span>
                </a>
                <a href="tel:0389541259" class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg bg-white text-brand-primary hover:bg-gray-100 font-bold text-[11px] sm:text-sm lg:text-base shadow transition">
                  <i class="fa-solid fa-phone text-[10px] sm:text-xs text-brand-accent"></i>
                  <span>0389.541.259</span>
                </a>
              </div>
            </div>
          </div>
        </div>

        <!-- BANNER 2 -->
        <div class="hero-slide" data-slide-index="1">
          <!-- Ảnh nền chuyển nhà / căn hộ thực tế -->
          <img
            src="https://drive.google.com/thumbnail?id=1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n&sz=w1600"
            data-drive-id="1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n"
            data-fallback-text="Chuyen Nha Da Nang"
            alt="Chuyển nhà chuyển trọ sinh viên Đà Nẵng"
            onerror="handleDriveImgError(this)"
            class="absolute inset-0 w-full h-full object-cover object-center"
          >
          <!-- Lớp phủ nền đậm đồng bộ màu thương hiệu -->
          <div class="absolute inset-0" style="background: linear-gradient(105deg, rgba(12, 24, 52, 0.94) 0%, rgba(16, 48, 96, 0.86) 58%, rgba(18, 35, 68, 0.74) 100%);"></div>

          <!-- Nội dung chữ cách xa viền banner ở cả mobile & desktop -->
          <div class="relative z-10 w-full h-full flex items-center px-8 py-6 sm:px-14 sm:py-10 lg:px-24 lg:py-14">
            <div class="max-w-full sm:max-w-2xl lg:max-w-3xl text-white">
              <p class="text-[10px] sm:text-sm lg:text-base font-bold uppercase tracking-widest text-brand-gold mb-1.5 sm:mb-3">
                ƯU ĐÃI SINH VIÊN &amp; GIA ĐÌNH TẠI ĐÀ NẴNG
              </p>
              <h2 class="text-[16px] leading-snug sm:text-3xl md:text-4xl lg:text-5xl font-extrabold text-white drop-shadow mb-2 sm:mb-4">
                CHUYỂN NHÀ, CHUNG CƯ &amp; PHÒNG TRỌ GIÁ RẺ
              </h2>
              <p class="text-[11px] leading-relaxed sm:text-base lg:text-lg text-blue-100 mb-3 sm:mb-6 max-w-xl">
                Hỗ trợ đóng gói, tháo lắp nội thất chuyên nghiệp, phục vụ 24/7 khắp các quận Hải Châu, Thanh Khê, Sơn Trà, Liên Chiểu, Cẩm Lệ, Ngũ Hành Sơn.
              </p>
              <div class="flex flex-wrap items-center gap-2 sm:gap-3">
                <a href="#bang-gia" class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-[11px] sm:text-sm lg:text-base shadow-lg transition">
                  <i class="fa-solid fa-tags text-[10px] sm:text-xs"></i>
                  <span>Xem Bảng Giá Ưu Đãi</span>
                </a>
                <a href="#dich-vu" class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg bg-white/15 border border-white/40 hover:bg-white/25 text-white font-bold text-[11px] sm:text-sm lg:text-base transition">
                  <span>Xem Dịch Vụ</span>
                </a>
              </div>
            </div>
          </div>
        </div>

        <!-- Nút điều khiển trái / phải gọn nhẹ sát mép -->
        <button
          type="button"
          onclick="manualSlide('prev')"
          aria-label="Banner trước"
          class="absolute left-2 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition"
        >
          <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
        </button>
        <button
          type="button"
          onclick="manualSlide('next')"
          aria-label="Banner tiếp theo"
          class="absolute right-2 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition"
        >
          <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
        </button>

        <!-- Dấu chấm chỉ báo Banner -->
        <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
          <button type="button" onclick="goToSlide(0)" class="hero-dot w-5 sm:w-7 h-1.5 sm:h-2 rounded-full bg-brand-gold transition-all" aria-label="Banner 1"></button>
          <button type="button" onclick="goToSlide(1)" class="hero-dot w-2 sm:w-2.5 h-1.5 sm:h-2 rounded-full bg-white/50 hover:bg-white transition-all" aria-label="Banner 2"></button>
        </div>

      </div>
    </section>

    <!-- =================================================================== -->
    <!-- UX BUILDER SECTION 2: DANH MỤC DỊCH VỤ CHÍNH (CHUẨN FLATSOME)        -->
    <!-- Mobile: 2 cột | Desktop: 3 cột hoặc 4 cột | Tên chữ nhỏ chuẩn Flatsome -->
    <!-- % giảm giá góc trái trên | Không nhãn dán thừa                      -->
    <!-- =================================================================== -->
    <section id="dich-vu" class="fl-container py-4 sm:py-6">
      <div class="fl-section-title">
        <h2 class="text-sm sm:text-base lg:text-lg">Dịch Vụ Vận Tải &amp; Chuyển Trọ</h2>
        <div class="flex items-center gap-2">
          <button
            type="button"
            id="resetFilterBtn"
            onclick="filterByServiceKey('all')"
            class="hidden text-xs font-semibold text-brand-accent hover:underline"
          >
            Xem tất cả
          </button>
          <a href="#form-bao-gia" class="text-xs font-medium text-brand-primary hover:underline whitespace-nowrap">Đặt xe ngay &raquo;</a>
        </div>
      </div>

      <!-- Thanh lọc nhanh danh mục nhỏ gọn tại trang chủ -->
      <div class="flex items-center gap-1.5 sm:gap-2 overflow-x-auto no-scrollbar pb-3 mb-2">
        <button type="button" onclick="filterByServiceKey('all')" data-filter="all" class="service-filter-btn px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-brand-primary text-white border border-brand-primary transition">Tất cả dịch vụ</button>
        <button type="button" onclick="filterByServiceKey('thue-xe-tai')" data-filter="thue-xe-tai" class="service-filter-btn px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-medium whitespace-nowrap bg-white text-gray-700 border border-gray-200 hover:border-brand-primary transition">Thuê xe tải</button>
        <button type="button" onclick="filterByServiceKey('chuyen-tro-tron-goi')" data-filter="chuyen-tro-tron-goi" class="service-filter-btn px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-medium whitespace-nowrap bg-white text-gray-700 border border-gray-200 hover:border-brand-primary transition">Chuyển trọ A-Z</button>
        <button type="button" onclick="filterByServiceKey('chuyen-tro-sinh-vien')" data-filter="chuyen-tro-sinh-vien" class="service-filter-btn px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-medium whitespace-nowrap bg-white text-gray-700 border border-gray-200 hover:border-brand-primary transition">Trọ sinh viên</button>
        <button type="button" onclick="filterByServiceKey('chuyen-nha-chung-cu')" data-filter="chuyen-nha-chung-cu" class="service-filter-btn px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-medium whitespace-nowrap bg-white text-gray-700 border border-gray-200 hover:border-brand-primary transition">Nhà &amp; Chung cư</button>
        <button type="button" onclick="filterByServiceKey('chuyen-van-phong')" data-filter="chuyen-van-phong" class="service-filter-btn px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-medium whitespace-nowrap bg-white text-gray-700 border border-gray-200 hover:border-brand-primary transition">Văn phòng nhỏ</button>
        <button type="button" onclick="filterByServiceKey('boc-xep-thao-lap')" data-filter="boc-xep-thao-lap" class="service-filter-btn px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-medium whitespace-nowrap bg-white text-gray-700 border border-gray-200 hover:border-brand-primary transition">Bốc xếp &amp; Tháo lắp</button>
      </div>

      <!-- Lưới sản phẩm/dịch vụ: 2 cột Mobile, 3 cột Tablet/Desktop -->
      <div id="servicesGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-6 gap-2.5 sm:gap-4">
        <!-- Nội dung render bằng JS để đồng bộ tìm kiếm, lọc và giỏ hàng -->
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- UX BUILDER SECTION 3: GÓI THUÊ XE TẢI THEO TẢI TRỌNG (FLATSOME GRID) -->
    <!-- =================================================================== -->
    <section class="fl-container py-4 sm:py-6">
      <div class="fl-section-title">
        <h2 class="text-sm sm:text-base lg:text-lg">Gói Thuê Xe Tải Theo Tải Trọng</h2>
        <a href="#bang-gia" class="text-xs font-medium text-brand-primary hover:underline whitespace-nowrap">Chi tiết bảng giá &raquo;</a>
      </div>

      <!-- 2 cột Mobile, 4 cột Desktop -->
      <div id="trucksGrid" class="grid grid-cols-2 lg:grid-cols-4 gap-2.5 sm:gap-4">
        <!-- Render tự động bằng JS -->
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- UX BUILDER SECTION 4: BẢNG GIÁ CÔNG KHAI & MINH BẠCH                 -->
    <!-- =================================================================== -->
    <section id="bang-gia" class="fl-container py-4 sm:py-6">
      <div class="bg-white rounded-xl border border-gray-200 p-3.5 sm:p-6 shadow-sm">
        <div class="fl-section-title">
          <h2 class="text-sm sm:text-base lg:text-lg">Bảng Giá Dịch Vụ Tại Đà Nẵng</h2>
          <span class="text-[11px] sm:text-xs text-gray-500 whitespace-nowrap">Cập nhật mới nhất</span>
        </div>

        <!-- Tabs chuyển bảng giá gọn đẹp -->
        <div class="flex flex-wrap gap-1.5 sm:gap-2 mb-4">
          <button type="button" onclick="switchPriceTab('xe-tai')" data-price-tab="xe-tai" class="price-tab-btn px-3 py-2 rounded-lg text-[11px] sm:text-xs font-semibold bg-brand-primary text-white transition">
            Thuê xe theo tải trọng
          </button>
          <button type="button" onclick="switchPriceTab('tron-goi')" data-price-tab="tron-goi" class="price-tab-btn px-3 py-2 rounded-lg text-[11px] sm:text-xs font-semibold bg-gray-100 text-gray-700 hover:bg-brand-light hover:text-brand-primary transition">
            Gói chuyển trọ trọn gói
          </button>
          <button type="button" onclick="switchPriceTab('phu-phi')" data-price-tab="phu-phi" class="price-tab-btn px-3 py-2 rounded-lg text-[11px] sm:text-xs font-semibold bg-gray-100 text-gray-700 hover:bg-brand-light hover:text-brand-primary transition">
            Phụ phí (chờ, đi tỉnh, lên lầu)
          </button>
        </div>

        <!-- Tab 1: Bảng giá thuê xe tải theo tải trọng -->
        <div id="pricePanel-xe-tai" class="price-panel overflow-x-auto">
          <table class="w-full min-w-[540px] text-left border-collapse text-xs sm:text-sm">
            <thead>
              <tr class="bg-brand-primary text-white">
                <th class="py-2.5 px-3 rounded-tl-lg font-semibold">Loại xe tải</th>
                <th class="py-2.5 px-3 font-semibold">Kích thước thùng (D×R×C)</th>
                <th class="py-2.5 px-3 font-semibold">Mở cửa (4km đầu)</th>
                <th class="py-2.5 px-3 font-semibold">Km tiếp theo</th>
                <th class="py-2.5 px-3 rounded-tr-lg font-semibold">Phù hợp</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-gray-200">
              <tr class="hover:bg-blue-50/40">
                <td class="py-2.5 px-3 font-semibold text-brand-primary">Xe tải 500kg</td>
                <td class="py-2.5 px-3 text-gray-600">2.0m × 1.3m × 1.3m</td>
                <td class="py-2.5 px-3 font-bold text-brand-accent">200.000đ</td>
                <td class="py-2.5 px-3 text-gray-700">12.000đ/km</td>
                <td class="py-2.5 px-3 text-gray-600">Phòng trọ sinh viên, đồ ít, kiệt nhỏ</td>
              </tr>
              <tr class="hover:bg-blue-50/40">
                <td class="py-2.5 px-3 font-semibold text-brand-primary">Xe tải 1 tấn</td>
                <td class="py-2.5 px-3 text-gray-600">3.0m × 1.6m × 1.6m</td>
                <td class="py-2.5 px-3 font-bold text-brand-accent">280.000đ</td>
                <td class="py-2.5 px-3 text-gray-700">14.000đ/km</td>
                <td class="py-2.5 px-3 text-gray-600">Phòng trọ đủ đồ (tủ lạnh, máy giặt)</td>
              </tr>
              <tr class="hover:bg-blue-50/40">
                <td class="py-2.5 px-3 font-semibold text-brand-primary">Xe tải 1.5 tấn</td>
                <td class="py-2.5 px-3 text-gray-600">3.5m × 1.7m × 1.7m</td>
                <td class="py-2.5 px-3 font-bold text-brand-accent">350.000đ</td>
                <td class="py-2.5 px-3 text-gray-700">16.000đ/km</td>
                <td class="py-2.5 px-3 text-gray-600">Căn hộ 1-2PN, nhà cấp 4, hàng hóa</td>
              </tr>
              <tr class="hover:bg-blue-50/40">
                <td class="py-2.5 px-3 font-semibold text-brand-primary">Xe tải 2 tấn</td>
                <td class="py-2.5 px-3 text-gray-600">4.3m × 1.8m × 1.8m</td>
                <td class="py-2.5 px-3 font-bold text-brand-accent">450.000đ</td>
                <td class="py-2.5 px-3 text-gray-700">18.000đ/km</td>
                <td class="py-2.5 px-3 text-gray-600">Nhà nguyên căn, văn phòng, chở hàng lớn</td>
              </tr>
            </tbody>
          </table>
        </div>

        <!-- Tab 2: Bảng giá gói chuyển trọ trọn gói -->
        <div id="pricePanel-tron-goi" class="price-panel hidden overflow-x-auto">
          <table class="w-full min-w-[540px] text-left border-collapse text-xs sm:text-sm">
            <thead>
              <tr class="bg-brand-primary text-white">
                <th class="py-2.5 px-3 rounded-tl-lg font-semibold">Gói dịch vụ trọn gói</th>
                <th class="py-2.5 px-3 font-semibold">Hạng mục bao gồm</th>
                <th class="py-2.5 px-3 font-semibold">Giá gốc</th>
                <th class="py-2.5 px-3 rounded-tr-lg font-semibold">Giá ưu đãi</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-gray-200">
              <tr class="hover:bg-blue-50/40">
                <td class="py-2.5 px-3 font-semibold text-brand-primary">Chuyển trọ sinh viên (Giá rẻ)</td>
                <td class="py-2.5 px-3 text-gray-600">Xe 500kg + Tài xế phụ xếp đồ nội thành (&lt; 7km)</td>
                <td class="py-2.5 px-3 line-through text-gray-400">350.000đ</td>
                <td class="py-2.5 px-3 font-bold text-brand-accent">290.000đ</td>
              </tr>
              <tr class="hover:bg-blue-50/40">
                <td class="py-2.5 px-3 font-semibold text-brand-primary">Chuyển trọ trọn gói A-Z</td>
                <td class="py-2.5 px-3 text-gray-600">Xe 1 tấn + 2 nhân công bốc xếp + Thùng carton cơ bản</td>
                <td class="py-2.5 px-3 line-through text-gray-400">750.000đ</td>
                <td class="py-2.5 px-3 font-bold text-brand-accent">620.000đ</td>
              </tr>
              <tr class="hover:bg-blue-50/40">
                <td class="py-2.5 px-3 font-semibold text-brand-primary">Chuyển căn hộ chung cư / Nhà nhỏ</td>
                <td class="py-2.5 px-3 text-gray-600">Xe 1.5 tấn + 2-3 nhân công + Bọc màng PE bảo vệ đồ</td>
                <td class="py-2.5 px-3 line-through text-gray-400">1.350.000đ</td>
                <td class="py-2.5 px-3 font-bold text-brand-accent">1.150.000đ</td>
              </tr>
              <tr class="hover:bg-blue-50/40">
                <td class="py-2.5 px-3 font-semibold text-brand-primary">Chuyển văn phòng nhỏ trọn gói</td>
                <td class="py-2.5 px-3 text-gray-600">Xe 1.5 - 2 tấn + Tháo lắp bàn ghế, tủ hồ sơ, máy tính</td>
                <td class="py-2.5 px-3 line-through text-gray-400">1.800.000đ</td>
                <td class="py-2.5 px-3 font-bold text-brand-accent">1.490.000đ</td>
              </tr>
            </tbody>
          </table>
        </div>

        <!-- Tab 3: Phụ phí minh bạch -->
        <div id="pricePanel-phu-phi" class="price-panel hidden overflow-x-auto">
          <table class="w-full min-w-[500px] text-left border-collapse text-xs sm:text-sm">
            <thead>
              <tr class="bg-brand-primary text-white">
                <th class="py-2.5 px-3 rounded-tl-lg font-semibold">Loại phụ phí</th>
                <th class="py-2.5 px-3 font-semibold">Mức phí áp dụng</th>
                <th class="py-2.5 px-3 rounded-tr-lg font-semibold">Ghi chú áp dụng</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-gray-200">
              <tr class="hover:bg-blue-50/40">
                <td class="py-2.5 px-3 font-semibold text-brand-primary">Phí chờ xe</td>
                <td class="py-2.5 px-3 font-bold text-brand-accent">80.000đ / giờ</td>
                <td class="py-2.5 px-3 text-gray-600">Miễn phí 30 phút đầu bốc xếp hàng</td>
              </tr>
              <tr class="hover:bg-blue-50/40">
                <td class="py-2.5 px-3 font-semibold text-brand-primary">Phí đi tỉnh (Quảng Nam, Huế, Quảng Ngãi...)</td>
                <td class="py-2.5 px-3 font-bold text-brand-accent">11.000đ – 15.000đ/km</td>
                <td class="py-2.5 px-3 text-gray-600">Giảm giá chiều về lên đến 40% khi đi 2 chiều trong ngày</td>
              </tr>
              <tr class="hover:bg-blue-50/40">
                <td class="py-2.5 px-3 font-semibold text-brand-primary">Phí bưng bê lên lầu (cầu thang bộ)</td>
                <td class="py-2.5 px-3 font-bold text-brand-accent">50.000đ – 80.000đ / tầng</td>
                <td class="py-2.5 px-3 text-gray-600">Áp dụng từ tầng 2 trở lên khi không có thang máy</td>
              </tr>
              <tr class="hover:bg-blue-50/40">
                <td class="py-2.5 px-3 font-semibold text-brand-primary">Tháo lắp giường, tủ, máy giặt, điều hòa</td>
                <td class="py-2.5 px-3 font-bold text-brand-accent">Từ 100.000đ / món</td>
                <td class="py-2.5 px-3 text-gray-600">Báo giá trọn gói trước khi thực hiện, không phát sinh</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="mt-3 text-[11px] sm:text-xs text-gray-500">
          * Lưu ý: Giá trên mang tính tham khảo cho khu vực nội thành Đà Nẵng. Quý khách vui lòng gửi yêu cầu hoặc gọi <a href="tel:0389541259" class="font-bold text-brand-primary hover:underline">0389.541.259</a> để nhận báo giá trọn gói chính xác nhất.
        </p>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- UX BUILDER SECTION 5: QUY TRÌNH ĐẶT XE & VẬN CHUYỂN                  -->
    <!-- =================================================================== -->
    <section id="quy-trinh" class="fl-container py-4 sm:py-6">
      <div class="fl-section-title">
        <h2 class="text-sm sm:text-base lg:text-lg">Quy Trình Đặt Xe &amp; Vận Chuyển</h2>
      </div>

      <div class="grid grid-cols-2 lg:grid-cols-4 gap-2.5 sm:gap-4">
        <div class="bg-white rounded-xl border border-gray-200 p-3.5 sm:p-5 text-center shadow-sm">
          <div class="w-11 h-11 sm:w-12 sm:h-12 mx-auto mb-3 rounded-full bg-brand-light text-brand-primary flex items-center justify-center font-extrabold text-base sm:text-lg">
            01
          </div>
          <h3 class="text-xs sm:text-sm font-bold text-gray-800 mb-1.5">Tiếp Nhận Yêu Cầu</h3>
          <p class="text-[11px] sm:text-xs text-gray-600 leading-relaxed">Khách hàng liên hệ qua Hotline/Zalo 0389.541.259 hoặc điền form báo giá trên website.</p>
        </div>

        <div class="bg-white rounded-xl border border-gray-200 p-3.5 sm:p-5 text-center shadow-sm">
          <div class="w-11 h-11 sm:w-12 sm:h-12 mx-auto mb-3 rounded-full bg-brand-light text-brand-primary flex items-center justify-center font-extrabold text-base sm:text-lg">
            02
          </div>
          <h3 class="text-xs sm:text-sm font-bold text-gray-800 mb-1.5">Tư Vấn &amp; Báo Giá</h3>
          <p class="text-[11px] sm:text-xs text-gray-600 leading-relaxed">Chọn tải trọng xe phù hợp lượng đồ đạc, báo giá trọn gói công khai, chốt lịch xe chạy.</p>
        </div>

        <div class="bg-white rounded-xl border border-gray-200 p-3.5 sm:p-5 text-center shadow-sm">
          <div class="w-11 h-11 sm:w-12 sm:h-12 mx-auto mb-3 rounded-full bg-brand-light text-brand-primary flex items-center justify-center font-extrabold text-base sm:text-lg">
            03
          </div>
          <h3 class="text-xs sm:text-sm font-bold text-gray-800 mb-1.5">Bốc Xếp &amp; Vận Chuyển</h3>
          <p class="text-[11px] sm:text-xs text-gray-600 leading-relaxed">Xe đến đúng giờ, hỗ trợ tháo lắp, bọc lót, bốc xếp cẩn thận và vận chuyển an toàn đến nơi mới.</p>
        </div>

        <div class="bg-white rounded-xl border border-gray-200 p-3.5 sm:p-5 text-center shadow-sm">
          <div class="w-11 h-11 sm:w-12 sm:h-12 mx-auto mb-3 rounded-full bg-brand-light text-brand-primary flex items-center justify-center font-extrabold text-base sm:text-lg">
            04
          </div>
          <h3 class="text-xs sm:text-sm font-bold text-gray-800 mb-1.5">Nghiệm Thu &amp; Thanh Toán</h3>
          <p class="text-[11px] sm:text-xs text-gray-600 leading-relaxed">Kiểm tra nguyên vẹn toàn bộ tài sản, sắp xếp theo yêu cầu rồi mới tiến hành thanh toán.</p>
        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- UX BUILDER SECTION 6: DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ     -->
    <!-- Sử dụng đúng 3 hình ảnh Google Drive cho mục TIN TỨC                -->
    <!-- =================================================================== -->
    <section id="tin-tuc" class="fl-container py-4 sm:py-6">
      <div class="fl-section-title">
        <h2 class="text-sm sm:text-base lg:text-lg">Tin Tức &amp; Kinh Nghiệm Vận Chuyển</h2>
      </div>

      <div id="newsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
        <!-- Render bằng JS với modal đọc chi tiết bài viết -->
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- UX BUILDER SECTION 7: FORM YÊU CẦU & BÁO GIÁ TẠI TRANG CHỦ          -->
    <!-- =================================================================== -->
    <section id="form-bao-gia" class="fl-container py-4 sm:py-6">
      <div class="bg-white rounded-xl border border-gray-200 shadow-sm overflow-hidden">
        <div class="grid grid-cols-1 lg:grid-cols-12">

          <!-- Cột thông tin hỗ trợ bên trái -->
          <div class="lg:col-span-5 bg-brand-primary text-white p-5 sm:p-8 flex flex-col justify-center">
            <h2 class="text-lg sm:text-2xl font-extrabold uppercase mb-2">Yêu Cầu Tư Vấn &amp; Báo Giá</h2>
            <p class="text-xs sm:text-sm text-blue-100 leading-relaxed mb-5">
              Để lại thông tin lịch trình vận chuyển, đội ngũ <strong>Vận Tải Hiểu Lam</strong> sẽ gọi lại tư vấn loại xe tiết kiệm nhất và gửi báo giá chi tiết trong 5 phút.
            </p>
            <div class="space-y-3 text-xs sm:text-sm">
              <div class="flex items-start gap-3">
                <i class="fa-solid fa-phone-volume text-brand-gold mt-0.5"></i>
                <div>
                  <span class="block text-blue-200 text-[11px]">Hotline / Zalo 24/7:</span>
                  <a href="tel:0389541259" class="font-bold text-base text-white hover:text-brand-gold">0389.541.259</a>
                </div>
              </div>
              <div class="flex items-start gap-3">
                <i class="fa-solid fa-location-dot text-brand-gold mt-0.5"></i>
                <div>
                  <span class="block text-blue-200 text-[11px]">Địa chỉ hoạt động:</span>
                  <span class="font-medium">Bình Minh 7, Hòa Cường, Hải Châu, Đà Nẵng</span>
                </div>
              </div>
              <div class="flex items-start gap-3">
                <i class="fa-solid fa-globe text-brand-gold mt-0.5"></i>
                <div>
                  <span class="block text-blue-200 text-[11px]">Website chính thức:</span>
                  <span class="font-medium">vantaihieulam.com</span>
                </div>
              </div>
            </div>
          </div>

          <!-- Cột form điền yêu cầu bên phải -->
          <div class="lg:col-span-7 p-5 sm:p-8">
            <form id="quoteForm" onsubmit="handleQuoteSubmit(event)" class="space-y-3.5">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                <div>
                  <label for="qName" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
                  <input type="text" id="qName" required placeholder="Nhập họ tên của bạn" class="w-full px-3.5 py-2.5 text-xs sm:text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary">
                </div>
                <div>
                  <label for="qPhone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                  <input type="tel" id="qPhone" required placeholder="VD: 0389.541.259" class="w-full px-3.5 py-2.5 text-xs sm:text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary">
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                <div>
                  <label for="qService" class="block text-xs font-semibold text-gray-700 mb-1">Dịch vụ cần báo giá *</label>
                  <select id="qService" class="w-full px-3.5 py-2.5 text-xs sm:text-sm border border-gray-300 rounded-lg bg-white focus:outline-none focus:border-brand-primary">
                    <option value="Thuê xe tải chở đồ">Thuê xe tải chở đồ (500kg - 2 tấn)</option>
                    <option value="Chuyển trọ trọn gói (A-Z)">Chuyển trọ trọn gói (A-Z)</option>
                    <option value="Chuyển phòng trọ sinh viên (Giá rẻ)">Chuyển phòng trọ sinh viên (Giá rẻ)</option>
                    <option value="Chuyển nhà / Căn hộ chung cư">Chuyển nhà / Căn hộ chung cư</option>
                    <option value="Chuyển văn phòng nhỏ">Chuyển văn phòng nhỏ</option>
                    <option value="Dịch vụ bốc xếp / Tháo lắp nội thất">Dịch vụ bốc xếp / Tháo lắp nội thất</option>
                  </select>
                </div>
                <div>
                  <label for="qDate" class="block text-xs font-semibold text-gray-700 mb-1">Ngày dự kiến vận chuyển</label>
                  <input type="date" id="qDate" class="w-full px-3.5 py-2.5 text-xs sm:text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary">
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                <div>
                  <label for="qFrom" class="block text-xs font-semibold text-gray-700 mb-1">Địa chỉ đi (Đà Nẵng)</label>
                  <input type="text" id="qFrom" placeholder="VD: Hòa Khánh, Liên Chiểu" class="w-full px-3.5 py-2.5 text-xs sm:text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary">
                </div>
                <div>
                  <label for="qTo" class="block text-xs font-semibold text-gray-700 mb-1">Địa chỉ đến</label>
                  <input type="text" id="qTo" placeholder="VD: Hải Châu / Sơn Trà / Đi tỉnh" class="w-full px-3.5 py-2.5 text-xs sm:text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary">
                </div>
              </div>

              <div>
                <label for="qNote" class="block text-xs font-semibold text-gray-700 mb-1">Mô tả đồ đạc / Yêu cầu thêm</label>
                <textarea id="qNote" rows="2" placeholder="VD: Có 1 tủ lạnh, 1 máy giặt, cầu thang lầu 2, cần 2 người bốc xếp..." class="w-full px-3.5 py-2 text-xs sm:text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary"></textarea>
              </div>

              <div class="flex flex-wrap items-center gap-3 pt-1">
                <button type="submit" class="px-6 py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-xs sm:text-sm shadow transition">
                  <i class="fa-solid fa-paper-plane mr-1.5"></i>Gửi Yêu Cầu Báo Giá
                </button>
                <span class="text-[11px] text-gray-500">Hỗ trợ khảo sát &amp; tư vấn miễn phí 100%</span>
              </div>

              <!-- Thông báo gửi thành công (Thay thế alert) -->
              <div id="quoteFeedback" class="hidden p-3 rounded-lg bg-green-50 border border-green-200 text-green-800 text-xs sm:text-sm"></div>
            </form>
          </div>

        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- UX BUILDER SECTION 8: GOOGLE MAPS & FANPAGE FACEBOOK NGOÀI TRANG CHỦ -->
    <!-- =================================================================== -->
    <section id="lien-he" class="fl-container py-4 sm:py-6">
      <div class="fl-section-title">
        <h2 class="text-sm sm:text-base lg:text-lg">Bản Đồ Google Maps &amp; Fanpage Facebook</h2>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">

        <!-- Khung Google Map Đà Nẵng -->
        <div class="bg-white rounded-xl border border-gray-200 p-3.5 sm:p-4 shadow-sm flex flex-col">
          <div class="flex items-center justify-between gap-2 mb-3">
            <h3 class="text-xs sm:text-sm font-bold text-brand-primary flex items-center gap-2">
              <i class="fa-solid fa-map-location-dot text-brand-accent"></i>
              <span>Bản Đồ Vận Tải Hiểu Lam - Đà Nẵng</span>
            </h3>
            <a
              href="https://www.google.com/maps/search/?api=1&query=V%E1%BA%ADn+T%E1%BA%A3i+Hi%E1%BB%83u+Lam+%C4%90%C3%A0+N%E1%BA%B5ng"
              target="_blank"
              rel="noopener noreferrer"
              class="text-[11px] sm:text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap"
            >
              Mở Google Maps &rarr;
            </a>
          </div>
          <div class="w-full h-[300px] sm:h-[340px] rounded-lg overflow-hidden border border-gray-200 bg-gray-100">
            <iframe
              title="Bản đồ Vận Tải Hiểu Lam Đà Nẵng"
              src="https://maps.google.com/maps?q=V%E1%BA%ADn%20T%E1%BA%A3i%20Hi%E1%BB%83u%20Lam%20B%C3%ACnh%20Minh%207%20H%C3%B2a%20C%C6%B0%E1%BB%9Dng%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=15&ie=UTF8&iwloc=&output=embed"
              width="100%"
              height="100%"
              style="border:0;"
              allowfullscreen=""
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
          </div>
        </div>

        <!-- Khung Fanpage Facebook Vận Tải Hiểu Lam -->
        <div class="bg-white rounded-xl border border-gray-200 p-3.5 sm:p-4 shadow-sm flex flex-col">
          <div class="flex items-center justify-between gap-2 mb-3">
            <h3 class="text-xs sm:text-sm font-bold text-brand-primary flex items-center gap-2">
              <i class="fa-brands fa-facebook text-[#1877F2]"></i>
              <span>Fanpage Chính Thức Vận Tải Hiểu Lam</span>
            </h3>
            <a
              href="https://www.facebook.com/profile.php?id=61558416192468"
              target="_blank"
              rel="noopener noreferrer"
              class="text-[11px] sm:text-xs font-semibold text-[#1877F2] hover:underline whitespace-nowrap"
            >
              Theo dõi Fanpage &rarr;
            </a>
          </div>

          <!-- Thẻ nhận diện Fanpage luôn hiển thị đẹp kể cả khi trình duyệt chặn iframe mạng xã hội -->
          <div class="flex items-center justify-between gap-3 p-3 mb-3 rounded-lg bg-brand-light/60 border border-blue-100">
            <div class="flex items-center gap-3 min-w-0">
              <img
                src="https://drive.google.com/thumbnail?id=1NnVDVD9BZof8kiDHMmGwB9MamECL0cxV&sz=w200"
                data-drive-id="1NnVDVD9BZof8kiDHMmGwB9MamECL0cxV"
                data-fallback-text="HL"
                alt="Avatar Fanpage Vận Tải Hiểu Lam"
                onerror="handleDriveImgError(this)"
                class="w-11 h-11 rounded-full object-contain bg-white border border-gray-200 p-0.5 shrink-0"
              >
              <div class="min-w-0">
                <p class="text-xs sm:text-sm font-bold text-brand-primary truncate">Vận Tải Hiểu Lam - Đà Nẵng</p>
                <p class="text-[11px] text-gray-600 truncate">Xe tải chở hàng • Chuyển nhà • Chuyển trọ trọn gói</p>
              </div>
            </div>
            <a
              href="https://www.facebook.com/profile.php?id=61558416192468"
              target="_blank"
              rel="noopener noreferrer"
              class="shrink-0 inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-semibold transition"
            >
              <i class="fa-brands fa-facebook-f"></i>
              <span>Nhắn tin</span>
            </a>
          </div>

          <!-- Nhúng trực tiếp Facebook Page Plugin -->
          <div class="w-full h-[225px] sm:h-[260px] rounded-lg overflow-hidden border border-gray-200 bg-gray-50 flex items-center justify-center">
            <iframe
              title="Fanpage Facebook Vận Tải Hiểu Lam"
              src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D61558416192468&tabs=timeline&width=500&height=260&small_header=true&adapt_container_width=true&hide_cover=false&show_facepile=true"
              width="100%"
              height="100%"
              style="border:none;overflow:hidden;"
              scrolling="no"
              frameborder="0"
              allowfullscreen="true"
              allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
            ></iframe>
          </div>
        </div>

      </div>
    </section>

  </main>

  <!-- ===================================================================== -->
  <!-- UX BUILDER FOOTER                                                     -->
  <!-- ===================================================================== -->
  <footer class="bg-brand-dark text-blue-100 w-full">
    <div class="fl-container py-8 sm:py-10">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">

        <!-- Cột 1: Thông tin thương hiệu -->
        <div>
          <div class="flex items-center gap-2.5 mb-3">
            <img
              src="https://drive.google.com/thumbnail?id=1NnVDVD9BZof8kiDHMmGwB9MamECL0cxV&sz=w300"
              data-drive-id="1NnVDVD9BZof8kiDHMmGwB9MamECL0cxV"
              data-fallback-text="HIEU LAM"
              alt="Logo Vận Tải Hiểu Lam"
              onerror="handleDriveImgError(this)"
              class="h-10 w-auto bg-white rounded p-1 object-contain"
            >
            <div>
              <h4 class="text-sm font-extrabold text-white uppercase">Vận Tải Hiểu Lam</h4>
              <p class="text-[11px] text-blue-200">vantaihieulam.com</p>
            </div>
          </div>
          <p class="text-xs text-blue-100/90 leading-relaxed mb-3">
            Đơn vị chuyên cho thuê xe tải chở đồ, chuyển phòng trọ sinh viên, chuyển nhà trọn gói A-Z và bốc xếp tháo lắp nội thất uy tín tại Đà Nẵng.
          </p>
          <p class="text-xs"><i class="fa-solid fa-location-dot text-brand-gold mr-1.5"></i>Bình Minh 7, Hòa Cường, Đà Nẵng</p>
          <p class="text-xs mt-1"><i class="fa-solid fa-phone text-brand-gold mr-1.5"></i>Hotline: <a href="tel:0389541259" class="font-bold text-white hover:text-brand-gold">0389.541.259</a></p>
        </div>

        <!-- Cột 2: Dịch vụ chính -->
        <div>
          <h4 class="text-xs sm:text-sm font-bold text-white uppercase mb-3 border-b border-white/15 pb-2">Dịch Vụ Chính</h4>
          <ul class="space-y-2 text-xs list-none p-0 m-0">
            <li><a href="#dich-vu" onclick="filterByServiceKey('thue-xe-tai')" class="hover:text-brand-gold transition">Thuê xe tải chở đồ</a></li>
            <li><a href="#dich-vu" onclick="filterByServiceKey('chuyen-tro-tron-goi')" class="hover:text-brand-gold transition">Chuyển trọ trọn gói (A-Z)</a></li>
            <li><a href="#dich-vu" onclick="filterByServiceKey('chuyen-tro-sinh-vien')" class="hover:text-brand-gold transition">Chuyển phòng trọ sinh viên (Giá rẻ)</a></li>
            <li><a href="#dich-vu" onclick="filterByServiceKey('chuyen-nha-chung-cu')" class="hover:text-brand-gold transition">Chuyển nhà / Căn hộ chung cư</a></li>
            <li><a href="#dich-vu" onclick="filterByServiceKey('chuyen-van-phong')" class="hover:text-brand-gold transition">Chuyển văn phòng nhỏ</a></li>
            <li><a href="#dich-vu" onclick="filterByServiceKey('boc-xep-thao-lap')" class="hover:text-brand-gold transition">Bốc xếp / Tháo lắp nội thất</a></li>
          </ul>
        </div>

        <!-- Cột 3: Bảng giá & Quy trình -->
        <div>
          <h4 class="text-xs sm:text-sm font-bold text-white uppercase mb-3 border-b border-white/15 pb-2">Hỗ Trợ Khách Hàng</h4>
          <ul class="space-y-2 text-xs list-none p-0 m-0">
            <li><a href="#bang-gia" onclick="switchPriceTab('xe-tai')" class="hover:text-brand-gold transition">Bảng giá xe tải 500kg – 2 tấn</a></li>
            <li><a href="#bang-gia" onclick="switchPriceTab('tron-goi')" class="hover:text-brand-gold transition">Bảng giá gói chuyển trọ trọn gói</a></li>
            <li><a href="#bang-gia" onclick="switchPriceTab('phu-phi')" class="hover:text-brand-gold transition">Bảng phụ phí vận chuyển</a></li>
            <li><a href="#quy-trinh" class="hover:text-brand-gold transition">Quy trình đặt xe &amp; giao nhận</a></li>
            <li><a href="#tin-tuc" class="hover:text-brand-gold transition">Tin tức &amp; kinh nghiệm chuyển nhà</a></li>
            <li><a href="#form-bao-gia" class="hover:text-brand-gold transition">Đăng ký báo giá trực tuyến</a></li>
          </ul>
        </div>

        <!-- Cột 4: Kết nối trực tiếp -->
        <div>
          <h4 class="text-xs sm:text-sm font-bold text-white uppercase mb-3 border-b border-white/15 pb-2">Kết Nối Với Chúng Tôi</h4>
          <p class="text-xs text-blue-100/90 mb-3">Phục vụ nhanh 24/7 tất cả các ngày trong tuần, kể cả ngày lễ &amp; cuối tuần tại Đà Nẵng và các tỉnh lân cận.</p>
          <div class="flex flex-wrap gap-2">
            <a href="tel:0389541259" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white text-xs font-bold transition">
              <i class="fa-solid fa-phone"></i> 0389.541.259
            </a>
            <a href="https://zalo.me/0389541259" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-lg bg-[#0068FF] hover:bg-blue-600 text-white text-xs font-bold transition">
              <span>Zalo</span>
            </a>
            <a href="https://www.facebook.com/profile.php?id=61558416192468" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-lg bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-bold transition">
              <i class="fa-brands fa-facebook-f"></i> Facebook
            </a>
          </div>
        </div>

      </div>
    </div>

    <div class="border-t border-white/10 bg-[#051B42]">
      <div class="fl-container py-3 text-center text-[11px] sm:text-xs text-blue-200/80">
        &copy; 2026 <strong>Vận Tải Hiểu Lam</strong> (vantaihieulam.com) – Đà Nẵng. Thiết kế tối ưu chuẩn Flatsome UX Builder.
      </div>
    </div>
  </footer>

  <!-- ===================================================================== -->
  <!-- CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (Tương thích Mobile & PC) -->
  <!-- ===================================================================== -->
  <div class="fixed right-3 bottom-4 z-40 flex flex-col items-end gap-2.5">
    <!-- Zalo -->
    <a
      href="https://zalo.me/0389541259"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Nhắn tin Zalo Vận Tải Hiểu Lam"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0055D4] text-white rounded-full shadow-lg p-1.5 sm:pr-3.5 transition"
    >
      <span class="w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-white text-[#0068FF] font-extrabold text-xs flex items-center justify-center shrink-0">Zalo</span>
      <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Chat Zalo</span>
    </a>

    <!-- Facebook -->
    <a
      href="https://www.facebook.com/profile.php?id=61558416192468"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Fanpage Facebook Vận Tải Hiểu Lam"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#1360C7] text-white rounded-full shadow-lg p-1.5 sm:pr-3.5 transition"
    >
      <span class="w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-white text-[#1877F2] flex items-center justify-center shrink-0">
        <i class="fa-brands fa-facebook-f text-base"></i>
      </span>
      <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Facebook</span>
    </a>

    <!-- Hotline -->
    <a
      href="tel:0389541259"
      aria-label="Gọi Hotline 0389.541.259"
      class="hotline-pulse flex items-center gap-2 bg-brand-accent hover:bg-brand-accentHover text-white rounded-full shadow-xl p-1.5 pr-3 sm:pr-4 transition"
    >
      <span class="w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-white text-brand-accent flex items-center justify-center shrink-0">
        <i class="fa-solid fa-phone-volume text-sm sm:text-base"></i>
      </span>
      <span class="text-xs sm:text-sm font-extrabold whitespace-nowrap">0389.541.259</span>
    </a>
  </div>

  <!-- ===================================================================== -->
  <!-- GIỎ DỊCH VỤ / DỰ TOÁN CHI PHÍ (FLATSOME CART DRAWER)                   -->
  <!-- ===================================================================== -->
  <div id="cartOverlay" class="fixed inset-0 bg-black/50 z-50 hidden" onclick="toggleCartDrawer(false)"></div>
  <aside id="cartDrawer" class="fixed top-0 right-0 h-full w-[90%] max-w-[360px] bg-white z-50 shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
    <div class="flex items-center justify-between px-4 py-3.5 bg-brand-primary text-white">
      <h3 class="text-sm font-bold uppercase flex items-center gap-2">
        <i class="fa-solid fa-cart-shopping"></i> Giỏ Dịch Vụ Dự Toán
      </h3>
      <button type="button" onclick="toggleCartDrawer(false)" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-full bg-white/15 flex items-center justify-center">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>

    <div id="cartItemsList" class="flex-1 overflow-y-auto p-4 space-y-3">
      <!-- Render bằng JS -->
    </div>

    <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
      <div class="flex items-center justify-between text-sm">
        <span class="font-semibold text-gray-700">Tạm tính dự kiến:</span>
        <span id="cartTotalText" class="font-extrabold text-brand-accent text-base">0đ</span>
      </div>
      <button
        type="button"
        onclick="proceedCartToQuote()"
        class="w-full py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-xs sm:text-sm transition"
      >
        Chuyển Sang Form Đặt Xe &amp; Báo Giá
      </button>
    </div>
  </aside>

  <!-- ===================================================================== -->
  <!-- MODAL XEM CHI TIẾT DỊCH VỤ / BÀI VIẾT TIN TỨC                         -->
  <!-- ===================================================================== -->
  <div id="detailModal" class="fixed inset-0 bg-black/60 z-50 hidden items-center justify-center p-3 sm:p-5" onclick="closeDetailModal(event)">
    <div class="bg-white rounded-xl max-w-xl w-full max-h-[88vh] overflow-y-auto shadow-2xl" onclick="event.stopPropagation()">
      <div class="flex items-center justify-between px-4 py-3 border-b border-gray-200 sticky top-0 bg-white z-10">
        <h3 id="modalTitle" class="text-sm sm:text-base font-bold text-brand-primary pr-4">Chi tiết</h3>
        <button type="button" onclick="hideDetailModal()" aria-label="Đóng" class="w-8 h-8 rounded-full bg-gray-100 hover:bg-gray-200 text-gray-700 flex items-center justify-center shrink-0">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div id="modalBody" class="p-4 sm:p-5 text-xs sm:text-sm text-gray-700 space-y-3"></div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- THÔNG BÁO TOAST GỌN NHẸ (KHÔNG DÙNG ALERT)                            -->
  <!-- ===================================================================== -->
  <div id="toastBox" class="fixed bottom-4 left-1/2 -translate-x-1/2 z-50 hidden px-4 py-2.5 rounded-lg bg-brand-dark text-white text-xs sm:text-sm font-medium shadow-xl whitespace-nowrap"></div>

  <!-- ===================================================================== -->
  <!-- JAVASCRIPT XỬ LÝ TƯƠNG TÁC, BANNER TRƯỢT PHẢI 3 GIÂY & DỮ LIỆU        -->
  <!-- ===================================================================== -->
  <script>
    // =========================================================================
    // 1. HÀM XỬ LÝ FALLBACK ẢNH GOOGLE DRIVE (Tự động chuyển URL dự phòng nếu lỗi)
    // =========================================================================
    function handleDriveImgError(img) {
      const step = parseInt(img.dataset.fallbackStep || '0', 10);
      const driveId = img.dataset.driveId || '';
      const label = img.dataset.fallbackText || 'Van Tai Hieu Lam';

      if (step === 0 && driveId) {
        img.dataset.fallbackStep = '1';
        img.src = 'https://lh3.googleusercontent.com/d/' + driveId + '=w1000';
      } else if (step === 1) {
        img.dataset.fallbackStep = '2';
        img.src = 'https://placehold.co/600x450/0B3D91/FFFFFF?text=' + encodeURIComponent(label);
      }
    }

    // =========================================================================
    // 2. DỮ LIỆU DỊCH VỤ CHÍNH (Đúng 6 danh mục & đúng 6 link ảnh Google Drive)
    // =========================================================================
    const mainServices = [
      {
        id: 'sv-1',
        key: 'thue-xe-tai',
        category: 'Thuê xe tải',
        name: 'Thuê xe tải chở đồ (500kg – 2 tấn)',
        driveId: '1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I',
        originalPrice: 250000,
        salePrice: 200000,
        discount: 20,
        unit: '/chuyến',
        description: 'Cho thuê xe tải chở đồ nội thành Đà Nẵng và đi tỉnh với đầy đủ tải trọng 500kg, 1 tấn, 1.5 tấn, 2 tấn. Xe thùng kín sạch sẽ, chống mưa nắng tuyệt đối, có mặt sau 15-20 phút gọi.'
      },
      {
        id: 'sv-2',
        key: 'chuyen-tro-tron-goi',
        category: 'Chuyển trọ A-Z',
        name: 'Chuyển trọ trọn gói (A-Z)',
        driveId: '1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0',
        originalPrice: 750000,
        salePrice: 620000,
        discount: 17,
        unit: '/gói',
        description: 'Dịch vụ chuyển trọ trọn gói từ A-Z gồm xe tải phù hợp, đội ngũ bốc xếp nhanh nhẹn, hỗ trợ tháo lắp cơ bản, đóng gói đồ đạc gọn gàng và sắp xếp tận phòng mới.'
      },
      {
        id: 'sv-3',
        key: 'chuyen-tro-sinh-vien',
        category: 'Trọ sinh viên',
        name: 'Chuyển phòng trọ sinh viên (Giá rẻ)',
        driveId: '1wVJURAIBSqDqaTltm5w27VGSk_c0__Zt',
        originalPrice: 350000,
        salePrice: 290000,
        discount: 17,
        unit: '/chuyến',
        description: 'Gói ưu đãi đặc biệt dành riêng cho các bạn sinh viên các trường Đại học tại Đà Nẵng. Tiết kiệm tối đa chi phí, tài xế nhiệt tình hỗ trợ bưng bê lên xuống xe.'
      },
      {
        id: 'sv-4',
        key: 'chuyen-nha-chung-cu',
        category: 'Nhà & Chung cư',
        name: 'Chuyển nhà / Căn hộ chung cư',
        driveId: '1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n',
        originalPrice: 1350000,
        salePrice: 1150000,
        discount: 15,
        unit: '/gói',
        description: 'Chuyển nhà nguyên căn và căn hộ chung cư chuyên nghiệp tại Đà Nẵng. Bọc lót cẩn thận tủ lạnh, máy giặt, tivi, sofa, giường tủ gỗ bằng màng PE và chăn nỉ bảo vệ.'
      },
      {
        id: 'sv-5',
        key: 'chuyen-van-phong',
        category: 'Văn phòng nhỏ',
        name: 'Chuyển văn phòng nhỏ',
        driveId: '14bYOmXe7wOl4GHeUJvYHZzbIewwdfkeN',
        originalPrice: 1800000,
        salePrice: 1490000,
        discount: 17,
        unit: '/gói',
        description: 'Hỗ trợ chuyển văn phòng nhỏ, cửa hàng, spa, quán ăn nhanh gọn trong ngày hoặc ngoài giờ hành chính. Phân loại hồ sơ, thiết bị máy tính khoa học, lắp đặt lại bàn ghế chuẩn xác.'
      },
      {
        id: 'sv-6',
        key: 'boc-xep-thao-lap',
        category: 'Bốc xếp & Tháo lắp',
        name: 'Dịch vụ bốc xếp / Tháo lắp nội thất',
        driveId: '1WmhFO-N9owwlmwGlJu7yyVgqdJyw8k3D',
        originalPrice: 300000,
        salePrice: 250000,
        discount: 16,
        unit: '/nhân công',
        description: 'Cung cấp nhân công bốc xếp khỏe mạnh, cẩn thận, có kinh nghiệm tháo lắp giường gỗ, tủ quần áo, kệ bếp, bàn làm việc, máy giặt và bưng bê đồ nặng cầu thang bộ.'
      }
    ];

    // =========================================================================
    // 3. DỮ LIỆU GÓI THUÊ XE TẢI THEO TẢI TRỌNG (500kg, 1T, 1.5T, 2T)
    // =========================================================================
    const truckPackages = [
      {
        id: 'tr-500',
        name: 'Thuê xe tải 500kg thùng kín Đà Nẵng',
        driveId: '1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I',
        originalPrice: 250000,
        salePrice: 200000,
        discount: 20,
        unit: '/4km đầu',
        description: 'Kích thước thùng 2.0m × 1.3m × 1.3m. Dễ dàng đi vào các tuyến đường nhỏ, kiệt hẻm tại Đà Nẵng. Rất phù hợp chở đồ trọ sinh viên và giao hàng nội thành.'
      },
      {
        id: 'tr-1000',
        name: 'Thuê xe tải 1 tấn chở đồ trọn chuyến',
        driveId: '1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0',
        originalPrice: 330000,
        salePrice: 280000,
        discount: 15,
        unit: '/4km đầu',
        description: 'Kích thước thùng 3.0m × 1.6m × 1.6m. Sức chứa thoải mái cho phòng trọ gia đình có đầy đủ tủ lạnh, máy giặt, nệm, kệ tủ và xe máy.'
      },
      {
        id: 'tr-1500',
        name: 'Thuê xe tải 1.5 tấn chuyển nhà & hàng hóa',
        driveId: '1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n',
        originalPrice: 420000,
        salePrice: 350000,
        discount: 17,
        unit: '/4km đầu',
        description: 'Kích thước thùng 3.5m × 1.7m × 1.7m. Phù hợp chuyển căn hộ chung cư 1-2 phòng ngủ, chở hàng kinh doanh nội thành Đà Nẵng hoặc đi tỉnh.'
      },
      {
        id: 'tr-2000',
        name: 'Thuê xe tải 2 tấn thùng dài 4.3m',
        driveId: '14bYOmXe7wOl4GHeUJvYHZzbIewwdfkeN',
        originalPrice: 550000,
        salePrice: 450000,
        discount: 18,
        unit: '/4km đầu',
        description: 'Kích thước thùng 4.3m × 1.8m × 1.8m. Chuyên chuyển nhà nguyên căn nhiều nội thất cồng kềnh, văn phòng công ty và chở hàng tuyến Đà Nẵng – Quảng Nam – Huế.'
      }
    ];

    // =========================================================================
    // 4. DỮ LIỆU TIN TỨC TRANG CHỦ (Đúng 3 hình ảnh Google Drive)
    // =========================================================================
    const newsPosts = [
      {
        id: 'news-1',
        title: 'Kinh nghiệm chuyển phòng trọ sinh viên giá rẻ tại Đà Nẵng không phát sinh chi phí',
        date: '20/12/2026',
        driveId: '1jYpAHLvOQwCXmjZDAGpvbT0TvMxIvr76',
        excerpt: 'Mẹo đóng gói đồ gọn nhẹ, chọn đúng khung giờ đặt xe tải 500kg và cách chia sẻ danh sách đồ đạc để được báo giá trọn gói tiết kiệm nhất.',
        content: 'Để chuyển phòng trọ tại Đà Nẵng tiết kiệm và nhanh gọn, các bạn sinh viên nên phân loại quần áo vào bao tải hoặc thùng carton trước 1 ngày, chụp ảnh toàn bộ đồ đạc gửi qua Zalo 0389.541.259 để Vận Tải Hiểu Lam tư vấn đúng loại xe 500kg hay 1 tấn. Đặt lịch trước giúp xe đến đúng giờ và chốt giá cố định không phát sinh.'
      },
      {
        id: 'news-2',
        title: 'Cách chọn xe tải 500kg, 1 tấn, 1.5 tấn hay 2 tấn phù hợp khi chuyển nhà',
        date: '15/12/2026',
        driveId: '1ZxESJj2puuNI7S6QaaI9rb2q1Pep5d_0',
        excerpt: 'Hướng dẫn ước lượng khối lượng đồ đạc, kích thước thùng xe và đường kiệt tại Đà Nẵng để không bị thiếu chỗ hoặc lãng phí cước xe.',
        content: 'Chọn đúng tải trọng xe giúp bạn chỉ cần vận chuyển 1 chuyến duy nhất. Phòng trọ ít đồ nên chọn xe 500kg; phòng trọ gia đình có tủ lạnh, máy giặt chọn xe 1 tấn; căn hộ 2 phòng ngủ chọn xe 1.5 tấn; còn nhà nguyên căn hoặc văn phòng có nhiều bàn ghế dài nên ưu tiên xe 2 tấn thùng 4.3m.'
      },
      {
        id: 'news-3',
        title: 'Lưu ý quan trọng khi bốc xếp, tháo lắp nội thất và đồ điện tử an toàn',
        date: '10/12/2026',
        driveId: '1ZE7jS4g09LBQeNh3lzlClqg_kW9xxaHt',
        excerpt: 'Những bước cần làm trước khi vận chuyển tủ lạnh, máy giặt, tivi và giường tủ gỗ để đảm bảo nguyên vẹn 100% khi đến nhà mới.',
        content: 'Trước khi vận chuyển 4-6 tiếng, hãy rút điện và xả sạch nước trong tủ lạnh, máy giặt. Các góc cạnh tủ gỗ, kính và màn hình tivi cần được bọc xốp nổ hoặc màng PE nhiều lớp. Đội ngũ bốc xếp của Vận Tải Hiểu Lam luôn trang bị đầy đủ dụng cụ tháo lắp và dây chằng buộc an toàn trên xe.'
      }
    ];

    // Trạng thái lọc & giỏ dịch vụ
    let currentFilter = 'all';
    let currentSearch = '';
    let cartItems = [];

    function formatVND(num) {
      return num.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + 'đ';
    }

    // =========================================================================
    // 5. RENDER CARD DỊCH VỤ & XE TẢI CHUẨN FLATSOME
    // Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn/không cắt chữ, % giảm giá góc trái trên
    // =========================================================================
    function createFlatsomeCardHTML(item) {
      const imgUrl = 'https://drive.google.com/thumbnail?id=' + item.driveId + '&sz=w800';
      return `
        <article class="fl-product-card">
          <div class="relative w-full aspect-[4/3] bg-gray-100 overflow-hidden cursor-pointer" onclick="openServiceDetail('${item.id}')">
            <span class="fl-sale-badge">-${item.discount}%</span>
            <img
              src="${imgUrl}"
              data-drive-id="${item.driveId}"
              data-fallback-text="${item.name}"
              alt="${item.name}"
              onerror="handleDriveImgError(this)"
              loading="lazy"
              class="w-full h-full object-cover transition-transform duration-300 hover:scale-105"
            >
          </div>
          <div class="p-2.5 sm:p-3 flex flex-col flex-1 justify-between">
            <div>
              <h3
                onclick="openServiceDetail('${item.id}')"
                class="text-[12px] sm:text-[13px] font-medium text-gray-800 hover:text-brand-primary leading-snug break-words cursor-pointer mb-1.5"
              >
                ${item.name}
              </h3>
            </div>
            <div>
              <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 mb-2">
                <span class="text-[11px] text-gray-400 line-through">${formatVND(item.originalPrice)}</span>
                <span class="text-[13px] sm:text-[14px] font-bold text-brand-accent">${formatVND(item.salePrice)}</span>
              </div>
              <div class="grid grid-cols-2 gap-1.5">
                <button
                  type="button"
                  onclick="addToCart('${item.id}')"
                  class="py-1.5 px-1.5 rounded bg-brand-primary hover:bg-brand-dark text-white text-[11px] font-semibold text-center transition"
                >
                  + Giỏ hàng
                </button>
                <button
                  type="button"
                  onclick="quickSelectQuote('${item.name.replace(/'/g, "\\'")}')"
                  class="py-1.5 px-1.5 rounded border border-brand-primary text-brand-primary hover:bg-brand-light text-[11px] font-semibold text-center transition"
                >
                  Báo giá
                </button>
              </div>
            </div>
          </div>
        </article>
      `;
    }

    function renderServices() {
      const grid = document.getElementById('servicesGrid');
      const filtered = mainServices.filter(item => {
        const matchCat = currentFilter === 'all' || item.key === currentFilter;
        const matchQuery = !currentSearch ||
          item.name.toLowerCase().includes(currentSearch) ||
          item.description.toLowerCase().includes(currentSearch);
        return matchCat && matchQuery;
      });

      const resetBtn = document.getElementById('resetFilterBtn');
      if (currentFilter !== 'all' || currentSearch) {
        resetBtn.classList.remove('hidden');
      } else {
        resetBtn.classList.add('hidden');
      }

      if (filtered.length === 0) {
        grid.innerHTML = `
          <div class="col-span-full bg-white border border-gray-200 rounded-xl p-6 text-center text-xs sm:text-sm text-gray-600">
            Không tìm thấy dịch vụ phù hợp với từ khóa "<strong>${currentSearch}</strong>".
            <button type="button" onclick="resetAllFilters()" class="ml-2 text-brand-primary font-bold underline">Hiển thị lại tất cả</button>
          </div>
        `;
        return;
      }

      grid.innerHTML = filtered.map(createFlatsomeCardHTML).join('');
    }

    function renderTrucks() {
      const grid = document.getElementById('trucksGrid');
      grid.innerHTML = truckPackages.map(createFlatsomeCardHTML).join('');
    }

    function renderNews() {
      const grid = document.getElementById('newsGrid');
      grid.innerHTML = newsPosts.map(post => {
        const imgUrl = 'https://drive.google.com/thumbnail?id=' + post.driveId + '&sz=w800';
        return `
          <article class="bg-white rounded-xl border border-gray-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
            <div class="w-full aspect-[16/10] bg-gray-100 overflow-hidden cursor-pointer" onclick="openNewsDetail('${post.id}')">
              <img
                src="${imgUrl}"
                data-drive-id="${post.driveId}"
                data-fallback-text="Tin Tuc Van Tai"
                alt="${post.title}"
                onerror="handleDriveImgError(this)"
                loading="lazy"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
              >
            </div>
            <div class="p-3.5 sm:p-4 flex flex-col flex-1 justify-between">
              <div>
                <p class="text-[11px] text-gray-400 mb-1"><i class="fa-regular fa-calendar mr-1"></i>${post.date}</p>
                <h3 onclick="openNewsDetail('${post.id}')" class="text-[13px] sm:text-sm font-bold text-gray-800 hover:text-brand-primary leading-snug mb-2 cursor-pointer">
                  ${post.title}
                </h3>
                <p class="text-xs text-gray-600 leading-relaxed mb-3">${post.excerpt}</p>
              </div>
              <button type="button" onclick="openNewsDetail('${post.id}')" class="self-start text-xs font-semibold text-brand-primary hover:text-brand-accent transition">
                Đọc chi tiết &rarr;
              </button>
            </div>
          </article>
        `;
      }).join('');
    }

    // =========================================================================
    // 6. HERO SLIDER: 2 BANNER TỰ TRƯỢT SANG PHẢI MỖI 3 GIÂY
    // =========================================================================
    let activeSlideIdx = 0;
    let isSliding = false;
    let sliderTimer = null;

    function updateSlideDots(index) {
      const dots = document.querySelectorAll('.hero-dot');
      dots.forEach((dot, i) => {
        if (i === index) {
          dot.classList.remove('w-2', 'sm:w-2.5', 'bg-white/50');
          dot.classList.add('w-5', 'sm:w-7', 'bg-brand-gold');
        } else {
          dot.classList.remove('w-5', 'sm:w-7', 'bg-brand-gold');
          dot.classList.add('w-2', 'sm:w-2.5', 'bg-white/50');
        }
      });
    }

    function runSlideTransition(targetIdx, direction) {
      const slides = document.querySelectorAll('.hero-slide');
      if (isSliding || targetIdx === activeSlideIdx || slides.length < 2) return;
      isSliding = true;

      const currentSlide = slides[activeSlideIdx];
      const nextSlide = slides[targetIdx];

      // Reset classes
      slides.forEach(s => s.classList.remove('animate-slide', 'is-leaving-right', 'is-leaving-left'));

      // Đặt vị trí bắt đầu của slide tiếp theo:
      // Trượt sang phải => slide mới từ bên trái (-100%) đi vào 0%, slide cũ từ 0% trượt sang phải (+100%)
      if (direction === 'right') {
        nextSlide.style.transform = 'translateX(-100%)';
      } else {
        nextSlide.style.transform = 'translateX(100%)';
      }

      // Buộc trình duyệt cập nhật layout trước khi chạy transition
      void nextSlide.offsetWidth;

      currentSlide.classList.add('animate-slide');
      nextSlide.classList.add('animate-slide');

      if (direction === 'right') {
        currentSlide.style.transform = 'translateX(100%)';
      } else {
        currentSlide.style.transform = 'translateX(-100%)';
      }
      nextSlide.style.transform = 'translateX(0%)';
      nextSlide.classList.add('is-active');
      currentSlide.classList.remove('is-active');

      activeSlideIdx = targetIdx;
      updateSlideDots(activeSlideIdx);

      setTimeout(() => {
        slides.forEach((s, idx) => {
          s.classList.remove('animate-slide');
          s.style.transform = idx === activeSlideIdx ? 'translateX(0%)' : 'translateX(-100%)';
        });
        isSliding = false;
      }, 670);
    }

    function startAutoSlideRight() {
      stopAutoSlide();
      // Tự động trượt sang phải đúng mỗi 3 giây (3000ms)
      sliderTimer = setInterval(() => {
        const slides = document.querySelectorAll('.hero-slide');
        const nextIdx = (activeSlideIdx + 1) % slides.length;
        runSlideTransition(nextIdx, 'right');
      }, 3000);
    }

    function stopAutoSlide() {
      if (sliderTimer) {
        clearInterval(sliderTimer);
        sliderTimer = null;
      }
    }

    function manualSlide(dir) {
      const slides = document.querySelectorAll('.hero-slide');
      if (dir === 'next') {
        const nextIdx = (activeSlideIdx + 1) % slides.length;
        runSlideTransition(nextIdx, 'right');
      } else {
        const prevIdx = (activeSlideIdx - 1 + slides.length) % slides.length;
        runSlideTransition(prevIdx, 'left');
      }
      startAutoSlideRight();
    }

    function goToSlide(idx) {
      if (idx === activeSlideIdx) return;
      runSlideTransition(idx, 'right');
      startAutoSlideRight();
    }

    // =========================================================================
    // 7. LỌC DANH MỤC, TÌM KIẾM, DROPDOWN & BẢNG GIÁ
    // =========================================================================
    function filterByServiceKey(key) {
      currentFilter = key;
      document.querySelectorAll('.service-filter-btn').forEach(btn => {
        if (btn.dataset.filter === key) {
          btn.classList.remove('bg-white', 'text-gray-700', 'border-gray-200');
          btn.classList.add('bg-brand-primary', 'text-white', 'border-brand-primary');
        } else {
          btn.classList.remove('bg-brand-primary', 'text-white', 'border-brand-primary');
          btn.classList.add('bg-white', 'text-gray-700', 'border-gray-200');
        }
      });
      renderServices();
    }

    function resetAllFilters() {
      currentSearch = '';
      document.getElementById('searchInput').value = '';
      filterByServiceKey('all');
    }

    function handleSearchSubmit(e) {
      e.preventDefault();
      currentSearch = document.getElementById('searchInput').value.trim().toLowerCase();
      currentFilter = 'all';
      renderServices();
      const target = document.getElementById('dich-vu');
      if (target) target.scrollIntoView({ behavior: 'smooth' });
    }

    function switchPriceTab(tabKey) {
      document.querySelectorAll('.price-panel').forEach(p => p.classList.add('hidden'));
      const activePanel = document.getElementById('pricePanel-' + tabKey);
      if (activePanel) activePanel.classList.remove('hidden');

      document.querySelectorAll('.price-tab-btn').forEach(btn => {
        if (btn.dataset.priceTab === tabKey) {
          btn.classList.remove('bg-gray-100', 'text-gray-700');
          btn.classList.add('bg-brand-primary', 'text-white');
        } else {
          btn.classList.remove('bg-brand-primary', 'text-white');
          btn.classList.add('bg-gray-100', 'text-gray-700');
        }
      });
    }

    function toggleDesktopDropdown(btn) {
      const parent = btn.closest('.nav-dropdown-parent');
      document.querySelectorAll('.nav-dropdown-parent').forEach(item => {
        if (item !== parent) item.classList.remove('open');
      });
      parent.classList.toggle('open');
    }

    document.addEventListener('click', (e) => {
      if (!e.target.closest('.nav-dropdown-parent')) {
        document.querySelectorAll('.nav-dropdown-parent').forEach(item => item.classList.remove('open'));
      }
    });

    // Mobile Drawer & Mobile Dropdown Submenu
    function toggleMobileDrawer(show) {
      const overlay = document.getElementById('mobileMenuOverlay');
      const drawer = document.getElementById('mobileMenuDrawer');
      if (show) {
        overlay.classList.remove('hidden');
        drawer.classList.remove('-translate-x-full');
      } else {
        overlay.classList.add('hidden');
        drawer.classList.add('-translate-x-full');
      }
    }

    document.getElementById('mobileMenuToggle').addEventListener('click', () => toggleMobileDrawer(true));

    function toggleMobileSubmenu(id, btn) {
      const el = document.getElementById(id);
      const icon = btn.querySelector('i');
      if (el.classList.contains('hidden')) {
        el.classList.remove('hidden');
        icon.style.transform = 'rotate(180deg)';
      } else {
        el.classList.add('hidden');
        icon.style.transform = 'rotate(0deg)';
      }
    }

    // =========================================================================
    // 8. GIỎ DỊCH VỤ, MODAL CHI TIẾT & FORM BÁO GIÁ
    // =========================================================================
    function findItemById(id) {
      return [...mainServices, ...truckPackages].find(item => item.id === id);
    }

    function addToCart(id) {
      const item = findItemById(id);
      if (!item) return;
      const existing = cartItems.find(c => c.id === id);
      if (existing) {
        existing.qty += 1;
      } else {
        cartItems.push({ ...item, qty: 1 });
      }
      updateCartUI();
      showToast('Đã thêm "' + item.name + '" vào giỏ dịch vụ');
    }

    function removeFromCart(id) {
      cartItems = cartItems.filter(c => c.id !== id);
      updateCartUI();
    }

    function updateCartUI() {
      const totalQty = cartItems.reduce((sum, c) => sum + c.qty, 0);
      const totalAmount = cartItems.reduce((sum, c) => sum + (c.salePrice * c.qty), 0);
      document.getElementById('cartCountBadge').textContent = totalQty;
      document.getElementById('cartTotalText').textContent = formatVND(totalAmount);

      const listEl = document.getElementById('cartItemsList');
      if (cartItems.length === 0) {
        listEl.innerHTML = `
          <div class="text-center py-10 text-xs text-gray-500">
            <i class="fa-solid fa-truck text-3xl text-gray-300 mb-2 block"></i>
            Chưa có dịch vụ nào trong giỏ dự toán.
          </div>
        `;
        return;
      }

      listEl.innerHTML = cartItems.map(c => `
        <div class="flex items-start justify-between gap-2.5 p-2.5 bg-gray-50 rounded-lg border border-gray-200">
          <div class="min-w-0">
            <p class="text-xs font-semibold text-gray-800 leading-snug">${c.name}</p>
            <p class="text-xs text-brand-accent font-bold mt-1">${formatVND(c.salePrice)} × ${c.qty}</p>
          </div>
          <button type="button" onclick="removeFromCart('${c.id}')" aria-label="Xóa" class="text-gray-400 hover:text-red-500 p-1">
            <i class="fa-solid fa-trash-can text-xs"></i>
          </button>
        </div>
      `).join('');
    }

    function toggleCartDrawer(show) {
      const overlay = document.getElementById('cartOverlay');
      const drawer = document.getElementById('cartDrawer');
      if (show) {
        overlay.classList.remove('hidden');
        drawer.classList.remove('translate-x-full');
      } else {
        overlay.classList.add('hidden');
        drawer.classList.add('translate-x-full');
      }
    }

    function proceedCartToQuote() {
      if (cartItems.length > 0) {
        const summary = cartItems.map(c => `${c.name} (x${c.qty})`).join(', ');
        document.getElementById('qNote').value = 'Dịch vụ đã chọn: ' + summary;
      }
      toggleCartDrawer(false);
      document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
    }

    function quickSelectQuote(serviceName) {
      const selectEl = document.getElementById('qService');
      let matched = false;
      for (let i = 0; i < selectEl.options.length; i++) {
        if (serviceName.toLowerCase().includes(selectEl.options[i].value.toLowerCase().slice(0, 12))) {
          selectEl.selectedIndex = i;
          matched = true;
          break;
        }
      }
      if (!matched) {
        document.getElementById('qNote').value = 'Quan tâm gói: ' + serviceName;
      }
      document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
    }

    function openServiceDetail(id) {
      const item = findItemById(id);
      if (!item) return;
      const imgUrl = 'https://drive.google.com/thumbnail?id=' + item.driveId + '&sz=w900';
      document.getElementById('modalTitle').textContent = item.name;
      document.getElementById('modalBody').innerHTML = `
        <img src="${imgUrl}" data-drive-id="${item.driveId}" data-fallback-text="${item.name}" onerror="handleDriveImgError(this)" alt="${item.name}" class="w-full max-h-64 object-cover rounded-lg border border-gray-200">
        <div class="flex items-center gap-3">
          <span class="text-sm text-gray-400 line-through">${formatVND(item.originalPrice)}</span>
          <span class="text-lg font-extrabold text-brand-accent">${formatVND(item.salePrice)} ${item.unit}</span>
          <span class="px-2 py-0.5 rounded-full bg-brand-accent text-white text-xs font-bold">-${item.discount}%</span>
        </div>
        <p class="leading-relaxed text-gray-700">${item.description}</p>
        <div class="flex flex-wrap gap-2 pt-2">
          <button type="button" onclick="addToCart('${item.id}'); hideDetailModal();" class="px-4 py-2 rounded-lg bg-brand-primary text-white text-xs font-bold hover:bg-brand-dark transition">+ Thêm vào giỏ dự toán</button>
          <a href="tel:0389541259" class="px-4 py-2 rounded-lg bg-brand-accent text-white text-xs font-bold hover:bg-brand-accentHover transition"><i class="fa-solid fa-phone mr-1"></i>Gọi 0389.541.259</a>
        </div>
      `;
      const modal = document.getElementById('detailModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function openNewsDetail(id) {
      const post = newsPosts.find(p => p.id === id);
      if (!post) return;
      const imgUrl = 'https://drive.google.com/thumbnail?id=' + post.driveId + '&sz=w900';
      document.getElementById('modalTitle').textContent = post.title;
      document.getElementById('modalBody').innerHTML = `
        <p class="text-[11px] text-gray-400"><i class="fa-regular fa-calendar mr-1"></i>Đăng ngày ${post.date} • Vận Tải Hiểu Lam Đà Nẵng</p>
        <img src="${imgUrl}" data-drive-id="${post.driveId}" data-fallback-text="Tin Tuc" onerror="handleDriveImgError(this)" alt="${post.title}" class="w-full max-h-64 object-cover rounded-lg border border-gray-200">
        <p class="leading-relaxed text-gray-700">${post.content}</p>
        <div class="p-3 rounded-lg bg-brand-light text-brand-primary text-xs font-medium">
          Cần thuê xe tải hoặc chuyển trọ trọn gói tại Đà Nẵng? Gọi ngay <strong>0389.541.259</strong> để được phục vụ nhanh chóng.
        </div>
      `;
      const modal = document.getElementById('detailModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function hideDetailModal() {
      const modal = document.getElementById('detailModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function closeDetailModal(e) {
      if (e.target.id === 'detailModal') hideDetailModal();
    }

    function handleQuoteSubmit(e) {
      e.preventDefault();
      const name = document.getElementById('qName').value.trim();
      const phone = document.getElementById('qPhone').value.trim();
      const service = document.getElementById('qService').value;
      const feedback = document.getElementById('quoteFeedback');

      feedback.innerHTML = `
        <i class="fa-solid fa-circle-check mr-1.5 text-green-600"></i>
        Cảm ơn <strong>${name}</strong>! Yêu cầu báo giá dịch vụ <strong>${service}</strong> (SĐT: <strong>${phone}</strong>) đã được tiếp nhận. Vận Tải Hiểu Lam sẽ liên hệ lại trong ít phút!
      `;
      feedback.classList.remove('hidden');
      document.getElementById('quoteForm').reset();
      showToast('Đã gửi yêu cầu báo giá thành công!');
    }

    let toastTimer = null;
    function showToast(msg) {
      const box = document.getElementById('toastBox');
      box.textContent = msg;
      box.classList.remove('hidden');
      if (toastTimer) clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        box.classList.add('hidden');
      }, 2800);
    }

    // Khởi tạo toàn bộ giao diện khi tải trang
    window.addEventListener('DOMContentLoaded', () => {
      renderServices();
      renderTrucks();
      renderNews();
      updateCartUI();
      startAutoSlideRight();

      // Hỗ trợ vuốt cảm ứng trên điện thoại cho Banner
      const sliderEl = document.getElementById('heroSlider');
      let touchStartX = 0;
      sliderEl.addEventListener('touchstart', (e) => {
        touchStartX = e.changedTouches[0].screenX;
      }, { passive: true });
      sliderEl.addEventListener('touchend', (e) => {
        const touchEndX = e.changedTouches[0].screenX;
        if (touchEndX - touchStartX > 40) {
          manualSlide('next');
        } else if (touchStartX - touchEndX > 40) {
          manualSlide('prev');
        }
      }, { passive: true });
    });
  </script>
</body>
</html>
