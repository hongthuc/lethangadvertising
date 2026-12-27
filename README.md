<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>LÊ THẮNG ADVERTISING - Thiết Kế & Thi Công Bảng Hiệu Quảng Cáo Đà Nẵng</title>
    <meta name="description" content="Lê Thắng Advertising - Chuyên thiết kế, gia công và thi công bảng hiệu chữ nổi Mica, Inox, hộp đèn, LED, mặt dựng Alu tại 90 Hoàng Hoa Thám, Thanh Khê, Đà Nẵng. Hotline: 0934.746.421.">

    <!-- Open Graph / Thumbnail chia sẻ link là Logo trang web -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://lethangadvertising.com/">
    <meta property="og:title" content="LÊ THẮNG ADVERTISING - Thiết Kế & Thi Công Bảng Hiệu Quảng Cáo">
    <meta property="og:description" content="Chuyên thi công bảng hiệu chữ nổi, hộp đèn, đèn LED, mặt dựng Alu uy tín tại 90 Hoàng Hoa Thám, Thanh Khê, Đà Nẵng. Hotline: 0934.746.421">
    <meta property="og:image" content="https://drive.google.com/thumbnail?id=18H63LlNnefkBUSh3vSuhFBNi9UNBmb8t&sz=w1200">
    <meta property="og:image:width" content="1200">
    <meta property="og:image:height" content="630">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="LÊ THẮNG ADVERTISING - lethangadvertising.com">
    <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=18H63LlNnefkBUSh3vSuhFBNi9UNBmb8t&sz=w1200">
    <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=18H63LlNnefkBUSh3vSuhFBNi9UNBmb8t&sz=w256">

    <!-- Fonts chuẩn Flatsome (Inter / Roboto) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            primary: 'var(--brand-primary)',
                            dark: 'var(--brand-primary-dark)',
                            light: 'var(--brand-primary-light)',
                            accent: 'var(--brand-accent)',
                            navy: 'var(--brand-navy)',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* =========================================================
           BIẾN MÀU THƯƠNG HIỆU (Tự động đồng bộ màu Logo)
           Mặc định theo tông Đỏ Đô - Đen Xám - Vàng Kim sang trọng
           ========================================================= */
        :root {
            --brand-primary: #C4161C;
            --brand-primary-dark: #9B1116;
            --brand-primary-light: #FEF2F2;
            --brand-accent: #D97706;
            --brand-navy: #141B29;
        }

        /* Đảm bảo bố cục chuẩn, tuyệt đối không tràn viền / lệch phải */
        *, *::before, *::after {
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
            font-size: 16px;
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
        }

        body {
            margin: 0;
            padding: 0;
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            font-family: 'Inter', system-ui, -apple-system, sans-serif;
            background-color: #ffffff;
            color: #222222;
            line-height: 1.5;
            -webkit-font-smoothing: antialiased;
        }

        /* Chiều ngang giao diện trên máy tính bằng 98% màn hình */
        .container-98 {
            width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }

        @media (min-width: 1024px) {
            .container-98 {
                width: 98%;
                max-width: 98%;
                padding-left: 12px;
                padding-right: 12px;
            }
        }

        /* Tỷ lệ 2 ảnh banner chuyên nghiệp:
           - Điện thoại: 300 x 250 px (tỷ lệ 6/5)
           - Máy tính: 1920 x 1000 px (tỷ lệ 48/25) */
        .hero-banner-box {
            position: relative;
            width: 100%;
            aspect-ratio: 300 / 250;
            overflow: hidden;
        }

        @media (min-width: 768px) {
            .hero-banner-box {
                aspect-ratio: 1920 / 1000;
            }
        }

        /* Slider Track */
        .banner-track {
            display: flex;
            width: 100%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .banner-slide {
            flex: 0 0 100%;
            width: 100%;
            height: 100%;
            position: relative;
            overflow: hidden;
        }

        /* Menu danh mục 1 hàng trên máy tính - tuyệt đối không xuống dòng trong tên danh mục */
        .nav-item-link {
            white-space: nowrap;
            display: inline-flex;
            align-items: center;
            gap: 4px;
            transition: background-color 0.2s ease, color 0.2s ease;
        }

        /* Dropdown menu chuẩn Flatsome */
        .has-dropdown {
            position: relative;
        }

        .dropdown-panel {
            opacity: 0;
            visibility: hidden;
            transform: translateY(8px);
            transition: all 0.2s ease;
            pointer-events: none;
        }

        .has-dropdown:hover > .dropdown-panel,
        .has-dropdown:focus-within > .dropdown-panel {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
            pointer-events: auto;
        }

        /* Tiêu đề section chuẩn Flatsome (Section Title Normal / Center) */
        .flatsome-title-wrap {
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid #ececec;
            margin-bottom: 18px;
            padding-bottom: 8px;
            gap: 10px;
        }

        .flatsome-title-text {
            position: relative;
            font-weight: 700;
            text-transform: uppercase;
            color: #1f2937;
            letter-spacing: 0.02em;
            padding-bottom: 8px;
            margin-bottom: -10px;
            border-bottom: 2px solid var(--brand-primary);
            font-size: 14px;
        }

        @media (min-width: 768px) {
            .flatsome-title-text {
                font-size: 16px;
            }
        }

        /* Thẻ sản phẩm chuẩn Flatsome */
        .flatsome-product-card {
            background: #ffffff;
            border: 1px solid #eeeeee;
            border-radius: 8px;
            overflow: hidden;
            transition: box-shadow 0.25s ease, transform 0.25s ease, border-color 0.25s ease;
            display: flex;
            flex-direction: column;
            height: 100%;
        }

        .flatsome-product-card:hover {
            box-shadow: 0 8px 22px rgba(0, 0, 0, 0.08);
            border-color: #dddddd;
        }

        .flatsome-product-card:hover .product-img-zoom {
            transform: scale(1.05);
        }

        .product-img-zoom {
            transition: transform 0.4s ease;
        }

        /* Nhãn % giảm giá chuẩn Flatsome góc trái bên trên */
        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 10;
            width: 38px;
            height: 38px;
            border-radius: 9999px;
            background-color: var(--brand-primary);
            color: #ffffff;
            font-size: 11px;
            font-weight: 700;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 2px 6px rgba(0, 0, 0, 0.18);
            pointer-events: none;
        }

        @media (min-width: 640px) {
            .flatsome-sale-badge {
                width: 42px;
                height: 42px;
                font-size: 12px;
                top: 10px;
                left: 10px;
            }
        }

        /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, không bị tràn hoặc cắt mất chữ */
        .flatsome-product-title {
            font-size: 12.5px;
            line-height: 1.4;
            font-weight: 500;
            color: #1f2937;
            word-break: break-word;
            overflow-wrap: anywhere;
        }

        @media (min-width: 640px) {
            .flatsome-product-title {
                font-size: 13.5px;
            }
        }

        /* Hiệu ứng nhịp thở cho cụm nút liên hệ nổi */
        @keyframes softPulse {
            0% { box-shadow: 0 0 0 0 rgba(196, 22, 28, 0.45); }
            70% { box-shadow: 0 0 0 11px rgba(196, 22, 28, 0); }
            100% { box-shadow: 0 0 0 0 rgba(196, 22, 28, 0); }
        }

        @keyframes softPulseBlue {
            0% { box-shadow: 0 0 0 0 rgba(0, 104, 255, 0.45); }
            70% { box-shadow: 0 0 0 11px rgba(0, 104, 255, 0); }
            100% { box-shadow: 0 0 0 0 rgba(0, 104, 255, 0); }
        }

        .pulse-hotline {
            animation: softPulse 2s infinite;
        }

        .pulse-zalo {
            animation: softPulseBlue 2.4s infinite;
        }

        /* Ẩn thanh cuộn phụ nhưng vẫn cuộn mượt trên mobile */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="bg-white text-gray-800">

    <!-- =========================================================
         HEADER 2 HÀNG CHUẨN FLATSOME
         Hàng trên: Logo gọn nhỏ, Tìm kiếm, Giỏ hàng (Không có nút Gọi ngay)
         Hàng dưới: Thanh Danh mục 1 hàng gọn đẹp không xuống dòng
         ========================================================= -->
    <header id="site-header" class="sticky top-0 z-40 bg-white shadow-sm border-b border-gray-100 w-full">

        <!-- HÀNG TRÊN: LOGO - TÌM KIẾM - GIỎ HÀNG -->
        <div class="w-full bg-white">
            <div class="container-98 py-2 md:py-2.5 flex items-center justify-between gap-2 md:gap-6">

                <!-- Nút mở menu trên điện thoại + Logo chỉnh gọn nhỏ -->
                <div class="flex items-center gap-2 shrink-0">
                    <button id="mobile-menu-btn" type="button" aria-label="Mở danh mục"
                        class="lg:hidden inline-flex items-center justify-center w-9 h-9 rounded-lg border border-gray-200 text-gray-700 hover:bg-gray-50 active:scale-95 transition">
                        <i class="fa-solid fa-bars text-base"></i>
                    </button>

                    <a href="#trang-chu" class="flex items-center gap-2 shrink-0" title="LÊ THẮNG ADVERTISING">
                        <img id="site-logo-img"
                             src="https://drive.google.com/thumbnail?id=18H63LlNnefkBUSh3vSuhFBNi9UNBmb8t&sz=w400"
                             alt="Logo Lê Thắng Advertising"
                             crossorigin="anonymous"
                             onerror="handleLogoError(this)"
                             class="h-8 sm:h-9 md:h-11 w-auto max-w-[130px] sm:max-w-[165px] object-contain rounded">
                        <div class="hidden sm:flex flex-col leading-tight">
                            <span class="font-extrabold text-[13px] md:text-[15px] tracking-tight text-brand-primary">LÊ THẮNG</span>
                            <span class="text-[9.5px] md:text-[10.5px] font-semibold tracking-widest text-gray-500 uppercase">ADVERTISING</span>
                        </div>
                    </a>
                </div>

                <!-- Thanh tìm kiếm trên máy tính (hàng trên) -->
                <div class="hidden md:block flex-1 max-w-2xl relative">
                    <div class="flex items-center w-full border border-gray-300 rounded-full overflow-hidden bg-gray-50 focus-within:bg-white focus-within:border-brand-primary transition">
                        <input id="desktop-search-input" type="text"
                               placeholder="Tìm bảng hiệu chữ nổi, hộp đèn, LED, mặt dựng Alu..."
                               autocomplete="off"
                               class="w-full bg-transparent px-4 py-2 text-[13px] text-gray-800 placeholder-gray-400 focus:outline-none">
                        <button id="desktop-search-btn" type="button" aria-label="Tìm kiếm"
                                class="px-4 py-2 bg-brand-primary text-white hover:bg-brand-dark transition shrink-0 text-sm">
                            <i class="fa-solid fa-magnifying-glass"></i>
                        </button>
                    </div>
                    <!-- Kết quả tìm kiếm nhanh -->
                    <div id="desktop-search-results" class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white border border-gray-200 rounded-xl shadow-xl z-50 max-h-80 overflow-y-auto"></div>
                </div>

                <!-- Cụm Nút Tìm Kiếm (Mobile) + Giỏ Hàng (Desktop & Mobile) -->
                <div class="flex items-center gap-2 shrink-0">
                    <!-- Nút tìm kiếm trên điện thoại ở hàng trên -->
                    <button id="mobile-search-toggle" type="button" aria-label="Tìm kiếm sản phẩm"
                            class="md:hidden inline-flex items-center justify-center w-9 h-9 rounded-full bg-gray-100 text-gray-700 hover:bg-gray-200 transition">
                        <i class="fa-solid fa-magnifying-glass text-sm"></i>
                    </button>

                    <!-- Nút giỏ hàng chuẩn Flatsome -->
                    <button id="cart-open-btn" type="button" aria-label="Giỏ hàng"
                            class="inline-flex items-center gap-2 px-3 py-2 rounded-full border border-gray-200 hover:border-brand-primary hover:text-brand-primary transition bg-white">
                        <span class="hidden sm:inline text-xs font-semibold uppercase tracking-wide">Giỏ hàng</span>
                        <span class="relative inline-flex items-center">
                            <i class="fa-solid fa-bag-shopping text-base text-brand-primary"></i>
                            <span id="cart-count-badge"
                                  class="absolute -top-2 -right-2.5 min-w-[18px] h-[18px] px-1 rounded-full bg-brand-primary text-white text-[10px] font-bold flex items-center justify-center">0</span>
                        </span>
                    </button>
                </div>
            </div>

            <!-- Ô nhập tìm kiếm xổ xuống trên điện thoại -->
            <div id="mobile-search-bar" class="hidden md:hidden border-t border-gray-100 px-3 py-2 bg-gray-50 relative">
                <div class="flex items-center bg-white border border-gray-300 rounded-full overflow-hidden">
                    <input id="mobile-search-input" type="text"
                           placeholder="Tìm bảng hiệu, hộp đèn, chữ nổi..."
                           autocomplete="off"
                           class="w-full px-3.5 py-2 text-[13px] text-gray-800 focus:outline-none">
                    <button id="mobile-search-clear" type="button" class="px-3 text-gray-400 hover:text-gray-600">
                        <i class="fa-solid fa-magnifying-glass text-brand-primary"></i>
                    </button>
                </div>
                <div id="mobile-search-results" class="hidden absolute left-3 right-3 top-full mt-1 bg-white border border-gray-200 rounded-xl shadow-xl z-50 max-h-72 overflow-y-auto"></div>
            </div>
        </div>

        <!-- HÀNG DƯỚI: DANH MỤC CHÍNH (TỐI ƯU 1 HÀNG TRÊN MÁY TÍNH, KHÔNG XUỐNG DÒNG TÊN DANH MỤC) -->
        <nav aria-label="Danh mục chính" class="w-full bg-brand-primary text-white">
            <div class="container-98">
                <!-- Thanh menu trên máy tính (Desktop): viết liền 1 hàng chữ nhỏ gọn, tuyệt đối không gãy dòng tên danh mục -->
                <ul class="hidden lg:flex flex-wrap items-center justify-center gap-x-1 xl:gap-x-3 py-0.5 text-[12px] xl:text-[12.5px] font-semibold uppercase tracking-wide">
                    <li>
                        <a href="#trang-chu" class="nav-item-link px-3 py-2.5 rounded hover:bg-black/15">TRANG CHỦ</a>
                    </li>
                    <li>
                        <a href="#gioi-thieu" class="nav-item-link px-3 py-2.5 rounded hover:bg-black/15">GIỚI THIỆU</a>
                    </li>

                    <!-- Dropdown: DỊCH VỤ / LOẠI BẢNG HIỆU -->
                    <li class="has-dropdown">
                        <a href="#dich-vu" class="nav-item-link px-3 py-2.5 rounded hover:bg-black/15">
                            DỊCH VỤ / LOẠI BẢNG HIỆU
                            <i class="fa-solid fa-chevron-down text-[9px] ml-0.5 opacity-85"></i>
                        </a>
                        <!-- Mega menu gọn gàng dễ nhìn -->
                        <div class="dropdown-panel absolute left-1/2 -translate-x-1/2 top-full pt-1 w-[820px] xl:w-[920px] z-50">
                            <div class="bg-white text-gray-800 rounded-xl shadow-2xl border border-gray-100 p-5 grid grid-cols-3 gap-5 normal-case">
                                <div>
                                    <a href="#cat-chu-noi" class="block font-bold text-[12.5px] uppercase text-brand-primary border-b border-gray-100 pb-1.5 mb-2 hover:underline">
                                        Bảng hiệu chữ nổi
                                    </a>
                                    <ul class="space-y-1.5 text-[12.5px] font-normal text-gray-600">
                                        <li><a href="#cat-chu-noi" onclick="highlightProduct('p1')" class="hover:text-brand-primary block">• Chữ nổi Mica (có đèn / không đèn)</a></li>
                                        <li><a href="#cat-chu-noi" onclick="highlightProduct('p2')" class="hover:text-brand-primary block">• Chữ nổi Inox (vàng gương, trắng xước, đồng...)</a></li>
                                        <li><a href="#cat-chu-noi" onclick="highlightProduct('p3')" class="hover:text-brand-primary block">• Chữ nổi Tôn sơn tĩnh điện</a></li>
                                        <li><a href="#cat-chu-noi" onclick="highlightProduct('p4')" class="hover:text-brand-primary block">• Chữ nổi Alu</a></li>
                                    </ul>

                                    <a href="#cat-den-led" class="block font-bold text-[12.5px] uppercase text-brand-primary border-b border-gray-100 pb-1.5 mt-4 mb-2 hover:underline">
                                        Bảng hiệu đèn LED & Điện tử
                                    </a>
                                    <ul class="space-y-1.5 text-[12.5px] font-normal text-gray-600">
                                        <li><a href="#cat-den-led" onclick="highlightProduct('p9')" class="hover:text-brand-primary block">• Bảng hiệu LED ma trận (chạy chữ)</a></li>
                                        <li><a href="#cat-den-led" onclick="highlightProduct('p10')" class="hover:text-brand-primary block">• Đèn LED Neon Sign (uốn chữ nghệ thuật)</a></li>
                                        <li><a href="#cat-den-led" onclick="highlightProduct('p11')" class="hover:text-brand-primary block">• Màn hình LED quảng cáo</a></li>
                                    </ul>
                                </div>

                                <div>
                                    <a href="#cat-hop-den" class="block font-bold text-[12.5px] uppercase text-brand-primary border-b border-gray-100 pb-1.5 mb-2 hover:underline">
                                        Bảng hiệu hộp đèn
                                    </a>
                                    <ul class="space-y-1.5 text-[12.5px] font-normal text-gray-600">
                                        <li><a href="#cat-hop-den" onclick="highlightProduct('p5')" class="hover:text-brand-primary block">• Hộp đèn bạt Hiflex / bạt 3M</a></li>
                                        <li><a href="#cat-hop-den" onclick="highlightProduct('p6')" class="hover:text-brand-primary block">• Hộp đèn Mica hút nổi (tròn, vuông, elip)</a></li>
                                        <li><a href="#cat-hop-den" onclick="highlightProduct('p7')" class="hover:text-brand-primary block">• Hộp đèn siêu mỏng (tranh điện)</a></li>
                                        <li><a href="#cat-hop-den" onclick="highlightProduct('p8')" class="hover:text-brand-primary block">• Hộp đèn LED vẫy</a></li>
                                    </ul>

                                    <a href="#cat-mat-dung" class="block font-bold text-[12.5px] uppercase text-brand-primary border-b border-gray-100 pb-1.5 mt-4 mb-2 hover:underline">
                                        Mặt dựng & Trang trí nội ngoại thất
                                    </a>
                                    <ul class="space-y-1.5 text-[12.5px] font-normal text-gray-600">
                                        <li><a href="#cat-mat-dung" onclick="highlightProduct('p12')" class="hover:text-brand-primary block">• Ốp mặt dựng Alu (Aluminium)</a></li>
                                        <li><a href="#cat-mat-dung" onclick="highlightProduct('p13')" class="hover:text-brand-primary block">• Vách ngăn CNC / Cắt khắc Laser</a></li>
                                        <li><a href="#cat-mat-dung" onclick="highlightProduct('p14')" class="hover:text-brand-primary block">• Tranh dán tường, decal kính văn phòng</a></li>
                                    </ul>
                                </div>

                                <div>
                                    <a href="#cat-nganh-nghe" class="block font-bold text-[12.5px] uppercase text-brand-primary border-b border-gray-100 pb-1.5 mb-2 hover:underline">
                                        Dịch vụ theo ngành nghề
                                    </a>
                                    <ul class="space-y-1.5 text-[12.5px] font-normal text-gray-600">
                                        <li><a href="#cat-nganh-nghe" onclick="highlightProduct('p15')" class="hover:text-brand-primary block">• Bảng hiệu Spa / Thẩm mỹ viện</a></li>
                                        <li><a href="#cat-nganh-nghe" onclick="highlightProduct('p16')" class="hover:text-brand-primary block">• Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng</a></li>
                                        <li><a href="#cat-nganh-nghe" onclick="highlightProduct('p17')" class="hover:text-brand-primary block">• Bảng hiệu Shop thời trang / Showroom</a></li>
                                        <li><a href="#cat-nganh-nghe" onclick="highlightProduct('p18')" class="hover:text-brand-primary block">• Bảng hiệu Công ty / Văn phòng / Nhà xưởng</a></li>
                                    </ul>
                                    <div class="mt-4 p-3 rounded-lg bg-gray-50 border border-gray-100">
                                        <p class="text-[11.5px] text-gray-600 mb-2">Khảo sát đo đạc & tư vấn chất liệu miễn phí tại Đà Nẵng.</p>
                                        <a href="#form-bao-gia" class="inline-block text-[11.5px] font-semibold text-white bg-brand-primary px-3 py-1.5 rounded hover:bg-brand-dark transition">
                                            Nhận báo giá nhanh
                                        </a>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </li>

                    <!-- Dropdown: DỰ ÁN ĐÃ LÀM -->
                    <li class="has-dropdown">
                        <a href="#du-an" class="nav-item-link px-3 py-2.5 rounded hover:bg-black/15">
                            DỰ ÁN ĐÃ LÀM
                            <i class="fa-solid fa-chevron-down text-[9px] ml-0.5 opacity-85"></i>
                        </a>
                        <div class="dropdown-panel absolute left-0 top-full pt-1 w-72 z-50">
                            <div class="bg-white text-gray-800 rounded-xl shadow-2xl border border-gray-100 py-2 normal-case text-[12.5px] font-normal">
                                <a href="#du-an" onclick="openProjectModal('pr1')" class="block px-4 py-2 hover:bg-gray-50 hover:text-brand-primary">Bảng hiệu mặt tiền / Mặt dựng Alu</a>
                                <a href="#du-an" onclick="openProjectModal('pr2')" class="block px-4 py-2 hover:bg-gray-50 hover:text-brand-primary">Hộp đèn / LED vẫy</a>
                                <a href="#du-an" onclick="openProjectModal('pr3')" class="block px-4 py-2 hover:bg-gray-50 hover:text-brand-primary">Backdrop lễ tân / Văn phòng</a>
                                <a href="#du-an" onclick="openProjectModal('pr4')" class="block px-4 py-2 hover:bg-gray-50 hover:text-brand-primary">Chữ nổi nghệ thuật / Neon Sign</a>
                            </div>
                        </div>
                    </li>

                    <li>
                        <a href="#bang-gia" class="nav-item-link px-3 py-2.5 rounded hover:bg-black/15">BẢNG GIÁ</a>
                    </li>
                    <li>
                        <a href="#tin-tuc" class="nav-item-link px-3 py-2.5 rounded hover:bg-black/15">TIN TỨC</a>
                    </li>
                    <li>
                        <a href="#lien-he" class="nav-item-link px-3 py-2.5 rounded hover:bg-black/15">LIÊN HỆ</a>
                    </li>
                </ul>

                <!-- Thanh danh mục nhanh gọn trên điện thoại (cuộn ngang mượt, không tràn trang) -->
                <div class="flex lg:hidden items-center gap-1.5 overflow-x-auto no-scrollbar py-2 text-[11px] font-semibold uppercase tracking-tight">
                    <a href="#trang-chu" class="whitespace-nowrap px-2.5 py-1 rounded bg-white/15 hover:bg-white/25">Trang chủ</a>
                    <a href="#gioi-thieu" class="whitespace-nowrap px-2.5 py-1 rounded hover:bg-white/15">Giới thiệu</a>
                    <a href="#dich-vu" class="whitespace-nowrap px-2.5 py-1 rounded hover:bg-white/15">Dịch vụ / Bảng hiệu</a>
                    <a href="#du-an" class="whitespace-nowrap px-2.5 py-1 rounded hover:bg-white/15">Dự án đã làm</a>
                    <a href="#bang-gia" class="whitespace-nowrap px-2.5 py-1 rounded hover:bg-white/15">Bảng giá</a>
                    <a href="#tin-tuc" class="whitespace-nowrap px-2.5 py-1 rounded hover:bg-white/15">Tin tức</a>
                    <a href="#lien-he" class="whitespace-nowrap px-2.5 py-1 rounded hover:bg-white/15">Liên hệ</a>
                </div>
            </div>
        </nav>
    </header>

    <!-- =========================================================
         MENU TRƯỢT TRÊN ĐIỆN THOẠI (MOBILE DRAWER)
         ========================================================= -->
    <div id="mobile-drawer-overlay" class="fixed inset-0 bg-black/50 z-50 hidden transition-opacity"></div>
    <aside id="mobile-drawer" class="fixed top-0 left-0 bottom-0 w-[84%] max-w-[320px] bg-white z-50 -translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
        <div class="flex items-center justify-between px-4 py-3 border-b border-gray-100 bg-gray-50">
            <div class="flex items-center gap-2">
                <img src="https://drive.google.com/thumbnail?id=18H63LlNnefkBUSh3vSuhFBNi9UNBmb8t&sz=w256"
                     alt="Logo Lê Thắng"
                     onerror="handleLogoError(this)"
                     class="h-8 w-auto object-contain rounded">
                <span class="font-bold text-xs text-brand-primary uppercase">Lê Thắng Advertising</span>
            </div>
            <button id="mobile-drawer-close" type="button" aria-label="Đóng menu" class="w-8 h-8 rounded-full flex items-center justify-center text-gray-500 hover:bg-gray-200">
                <i class="fa-solid fa-xmark text-lg"></i>
            </button>
        </div>

        <div class="flex-1 overflow-y-auto p-3 text-[13px]">
            <ul class="space-y-1 font-medium text-gray-800">
                <li><a href="#trang-chu" onclick="closeMobileDrawer()" class="block px-3 py-2.5 rounded-lg hover:bg-gray-100 font-semibold">TRANG CHỦ</a></li>
                <li><a href="#gioi-thieu" onclick="closeMobileDrawer()" class="block px-3 py-2.5 rounded-lg hover:bg-gray-100 font-semibold">GIỚI THIỆU</a></li>

                <!-- Accordion Dịch vụ -->
                <li>
                    <button type="button" onclick="toggleMobileSub('sub-dich-vu', this)"
                            class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg hover:bg-gray-100 font-semibold text-left">
                        <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
                        <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
                    </button>
                    <ul id="sub-dich-vu" class="hidden pl-4 pr-2 py-1 space-y-1 text-[12.5px] text-gray-600 border-l-2 border-brand-primary/30 ml-3 mt-1">
                        <li><a href="#cat-chu-noi" onclick="closeMobileDrawer()" class="block py-1.5 hover:text-brand-primary">Bảng hiệu chữ nổi</a></li>
                        <li><a href="#cat-hop-den" onclick="closeMobileDrawer()" class="block py-1.5 hover:text-brand-primary">Bảng hiệu hộp đèn</a></li>
                        <li><a href="#cat-den-led" onclick="closeMobileDrawer()" class="block py-1.5 hover:text-brand-primary">Bảng hiệu đèn LED & Điện tử</a></li>
                        <li><a href="#cat-mat-dung" onclick="closeMobileDrawer()" class="block py-1.5 hover:text-brand-primary">Mặt dựng & Trang trí nội ngoại thất</a></li>
                        <li><a href="#cat-nganh-nghe" onclick="closeMobileDrawer()" class="block py-1.5 hover:text-brand-primary">Dịch vụ theo ngành nghề</a></li>
                    </ul>
                </li>

                <!-- Accordion Dự án -->
                <li>
                    <button type="button" onclick="toggleMobileSub('sub-du-an', this)"
                            class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg hover:bg-gray-100 font-semibold text-left">
                        <span>DỰ ÁN ĐÃ LÀM</span>
                        <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
                    </button>
                    <ul id="sub-du-an" class="hidden pl-4 pr-2 py-1 space-y-1 text-[12.5px] text-gray-600 border-l-2 border-brand-primary/30 ml-3 mt-1">
                        <li><a href="#du-an" onclick="closeMobileDrawer()" class="block py-1.5 hover:text-brand-primary">Bảng hiệu mặt tiền / Mặt dựng Alu</a></li>
                        <li><a href="#du-an" onclick="closeMobileDrawer()" class="block py-1.5 hover:text-brand-primary">Hộp đèn / LED vẫy</a></li>
                        <li><a href="#du-an" onclick="closeMobileDrawer()" class="block py-1.5 hover:text-brand-primary">Backdrop lễ tân / Văn phòng</a></li>
                        <li><a href="#du-an" onclick="closeMobileDrawer()" class="block py-1.5 hover:text-brand-primary">Chữ nổi nghệ thuật / Neon Sign</a></li>
                    </ul>
                </li>

                <li><a href="#bang-gia" onclick="closeMobileDrawer()" class="block px-3 py-2.5 rounded-lg hover:bg-gray-100 font-semibold">BẢNG GIÁ</a></li>
                <li><a href="#tin-tuc" onclick="closeMobileDrawer()" class="block px-3 py-2.5 rounded-lg hover:bg-gray-100 font-semibold">TIN TỨC</a></li>
                <li><a href="#lien-he" onclick="closeMobileDrawer()" class="block px-3 py-2.5 rounded-lg hover:bg-gray-100 font-semibold">LIÊN HỆ</a></li>
            </ul>
        </div>

        <div class="p-4 border-t border-gray-100 bg-gray-50 text-xs text-gray-600 space-y-1.5">
            <p class="font-semibold text-gray-800"><i class="fa-solid fa-location-dot text-brand-primary mr-1.5"></i>90 Hoàng Hoa Thám, Thanh Khê, Đà Nẵng</p>
            <p><i class="fa-solid fa-phone text-brand-primary mr-1.5"></i>Hotline / Zalo: <a href="tel:0934746421" class="font-bold text-brand-primary">0934.746.421</a></p>
        </div>
    </aside>

    <!-- =========================================================
         NỘI DUNG CHÍNH
         ========================================================= -->
    <main id="trang-chu" class="w-full">

        <!-- =====================================================
             SECTION 1: 2 BANNER TỰ TRƯỢT 3 GIÂY
             Desktop: 1920 x 1000 px | Mobile: 300 x 250 px
             Chữ nổi bật, cách xa viền, nằm gọn trong khung banner
             ===================================================== -->
        <section class="w-full pt-2 md:pt-3 pb-4">
            <div class="container-98">
                <div id="hero-slider" class="hero-banner-box rounded-xl shadow-md bg-brand-navy select-none">
                    <div id="banner-track" class="banner-track">

                        <!-- BANNER 1 -->
                        <div class="banner-slide bg-gradient-to-br from-[#121826] via-[#1c2436] to-[#3b0c10]">
                            <!-- Ảnh nền thực tế mờ dịu để tôn nổi chữ -->
                            <img src="https://drive.google.com/thumbnail?id=1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy&sz=w1600"
                                 alt="Thi công bảng hiệu chữ nổi Lê Thắng Advertising"
                                 onerror="handleImgError(this, '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy', 'Le+Thang+Advertising')"
                                 class="absolute inset-0 w-full h-full object-cover opacity-25 mix-blend-luminosity">
                            <div class="absolute inset-0 bg-gradient-to-r from-[#0e1420]/95 via-[#0e1420]/80 to-[#0e1420]/45"></div>

                            <!-- Khung nội dung an toàn: cách xa viền banner ở cả Mobile và Desktop -->
                            <div class="relative z-10 w-full h-full flex items-center px-9 py-6 sm:px-14 sm:py-10 md:px-16 lg:px-24 xl:px-32">
                                <div class="grid grid-cols-1 md:grid-cols-12 items-center gap-4 md:gap-10 w-full">
                                    <!-- Khối chữ nổi bật -->
                                    <div class="md:col-span-7 text-left space-y-2 sm:space-y-3 md:space-y-5">
                                        <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-[0.18em] text-amber-400">
                                            LÊ THẮNG ADVERTISING • ĐÀ NẴNG
                                        </p>
                                        <h1 class="text-[17px] sm:text-2xl md:text-3xl lg:text-5xl font-extrabold text-white leading-tight drop-shadow">
                                            THIẾT KẾ & THI CÔNG<br>
                                            <span class="text-amber-400">BẢNG HIỆU QUẢNG CÁO</span> CHUYÊN NGHIỆP
                                        </h1>
                                        <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-gray-200 max-w-xl leading-relaxed">
                                            Chữ nổi Inox, Mica, Hộp đèn LED, Mặt dựng Alu trọn gói — Gia công trực tiếp tại xưởng, thiết kế 3D miễn phí & bảo hành dài hạn.
                                        </p>
                                        <div class="flex flex-wrap items-center gap-2 sm:gap-3 pt-1 sm:pt-2">
                                            <a href="#form-bao-gia"
                                               class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-brand-primary hover:bg-brand-dark text-white font-bold text-[11px] sm:text-xs md:text-sm shadow-lg transition">
                                                <span>NHẬN BÁO GIÁ NGAY</span>
                                                <i class="fa-solid fa-arrow-right text-[10px]"></i>
                                            </a>
                                            <a href="#dich-vu"
                                               class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-white/10 hover:bg-white/20 border border-white/30 text-white font-semibold text-[11px] sm:text-xs md:text-sm backdrop-blur-sm transition">
                                                <span>XEM DỊCH VỤ</span>
                                            </a>
                                        </div>
                                    </div>

                                    <!-- Khối ảnh sản phẩm thực tế lồng khung trên máy tính -->
                                    <div class="hidden md:flex md:col-span-5 justify-end">
                                        <div class="w-full max-w-[440px] aspect-[4/3] rounded-2xl overflow-hidden border-2 border-white/20 shadow-2xl bg-black/30">
                                            <img src="https://drive.google.com/thumbnail?id=1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut&sz=w1000"
                                                 alt="Chữ nổi mica vàng viền inox vàng gương"
                                                 onerror="handleImgError(this, '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut', 'Chu+Noi+Mica')"
                                                 class="w-full h-full object-cover">
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- BANNER 2 -->
                        <div class="banner-slide bg-gradient-to-br from-[#1b1113] via-[#2b1216] to-[#111827]">
                            <img src="https://drive.google.com/thumbnail?id=1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc&sz=w1600"
                                 alt="Thi công mặt dựng Alu & bảng hiệu quán Cafe, Spa"
                                 onerror="handleImgError(this, '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc', 'Mat+Dung+Alu')"
                                 class="absolute inset-0 w-full h-full object-cover opacity-25 mix-blend-luminosity">
                            <div class="absolute inset-0 bg-gradient-to-r from-[#140d10]/95 via-[#18121a]/82 to-[#140d10]/45"></div>

                            <!-- Khung nội dung an toàn: cách xa viền banner ở cả Mobile và Desktop -->
                            <div class="relative z-10 w-full h-full flex items-center px-9 py-6 sm:px-14 sm:py-10 md:px-16 lg:px-24 xl:px-32">
                                <div class="grid grid-cols-1 md:grid-cols-12 items-center gap-4 md:gap-10 w-full">
                                    <!-- Khối chữ nổi bật -->
                                    <div class="md:col-span-7 text-left space-y-2 sm:space-y-3 md:space-y-5">
                                        <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-[0.18em] text-amber-400">
                                            GIẢI PHÁP NHẬN DIỆN THƯƠNG HIỆU TRỌN GÓI
                                        </p>
                                        <h2 class="text-[17px] sm:text-2xl md:text-3xl lg:text-5xl font-extrabold text-white leading-tight drop-shadow">
                                            NÂNG TẦM MẶT TIỀN<br>
                                            <span class="text-amber-400">SPA • CAFE • SHOWROOM • CÔNG TY</span>
                                        </h2>
                                        <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-gray-200 max-w-xl leading-relaxed">
                                            Ốp mặt dựng Alu, Đèn LED Neon Sign, Hộp đèn hút nổi & Backdrop lễ tân ấn tượng — Thi công nhanh gọn, đúng tiến độ tại Đà Nẵng.
                                        </p>
                                        <div class="flex flex-wrap items-center gap-2 sm:gap-3 pt-1 sm:pt-2">
                                            <a href="#du-an"
                                               class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-brand-primary hover:bg-brand-dark text-white font-bold text-[11px] sm:text-xs md:text-sm shadow-lg transition">
                                                <span>DỰ ÁN ĐÃ THI CÔNG</span>
                                                <i class="fa-solid fa-arrow-right text-[10px]"></i>
                                            </a>
                                            <a href="tel:0934746421"
                                               class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-white/10 hover:bg-white/20 border border-white/30 text-white font-semibold text-[11px] sm:text-xs md:text-sm backdrop-blur-sm transition">
                                                <i class="fa-solid fa-phone text-[11px]"></i>
                                                <span>0934.746.421</span>
                                            </a>
                                        </div>
                                    </div>

                                    <!-- Khối ảnh dự án thực tế lồng khung trên máy tính -->
                                    <div class="hidden md:flex md:col-span-5 justify-end">
                                        <div class="w-full max-w-[440px] aspect-[4/3] rounded-2xl overflow-hidden border-2 border-white/20 shadow-2xl bg-black/30">
                                            <img src="https://drive.google.com/thumbnail?id=1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z&sz=w1000"
                                                 alt="Thi công đèn Neon Sign LED và bảng hiệu nghệ thuật"
                                                 onerror="handleImgError(this, '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z', 'Neon+Sign+LED')"
                                                 class="w-full h-full object-cover">
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>

                    </div>

                    <!-- Nút chuyển trái / phải gọn gàng sát mép ngoài vùng chữ -->
                    <button id="banner-prev" type="button" aria-label="Banner trước"
                            class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-9 sm:h-9 md:w-10 md:h-10 rounded-full bg-black/35 hover:bg-brand-primary text-white flex items-center justify-center transition">
                        <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
                    </button>
                    <button id="banner-next" type="button" aria-label="Banner sau"
                            class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-9 sm:h-9 md:w-10 md:h-10 rounded-full bg-black/35 hover:bg-brand-primary text-white flex items-center justify-center transition">
                        <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
                    </button>

                    <!-- Chấm chỉ báo Slide -->
                    <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                        <button type="button" onclick="goToSlide(0)" aria-label="Banner 1" class="banner-dot w-6 h-1.5 rounded-full bg-white transition-all"></button>
                        <button type="button" onclick="goToSlide(1)" aria-label="Banner 2" class="banner-dot w-2.5 h-1.5 rounded-full bg-white/45 transition-all"></button>
                    </div>
                </div>
            </div>
        </section>

        <!-- =====================================================
             SECTION 2: GIỚI THIỆU LÊ THẮNG ADVERTISING
             ===================================================== -->
        <section id="gioi-thieu" class="py-7 md:py-10 bg-gray-50 border-y border-gray-100">
            <div class="container-98">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 md:gap-8 items-center">
                    <div class="lg:col-span-7 space-y-3">
                        <div class="flatsome-title-wrap">
                            <h2 class="flatsome-title-text">GIỚI THIỆU LÊ THẮNG ADVERTISING</h2>
                        </div>
                        <p class="text-[13.5px] md:text-[14.5px] text-gray-700 leading-relaxed">
                            <strong>Lê Thắng Advertising</strong> (<span class="text-brand-primary font-semibold">lethangadvertising.com</span>) là đơn vị chuyên thiết kế, gia công và thi công bảng hiệu quảng cáo uy tín hàng đầu tại <strong>Đà Nẵng</strong>. Với đội ngũ kỹ thuật viên lành nghề cùng hệ thống máy cắt CNC, Laser và xưởng gia công trực tiếp tại <strong>90 Hoàng Hoa Thám, Thanh Khê, Đà Nẵng</strong>, chúng tôi cam kết mang đến những công trình sắc nét, bền đẹp theo thời gian với mức giá xưởng cạnh tranh nhất.
                        </p>
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 pt-2">
                            <div class="bg-white border border-gray-200 rounded-lg p-3 text-center">
                                <div class="text-lg md:text-xl font-extrabold text-brand-primary">500+</div>
                                <div class="text-[11.5px] text-gray-600 mt-0.5">Công trình hoàn thiện</div>
                            </div>
                            <div class="bg-white border border-gray-200 rounded-lg p-3 text-center">
                                <div class="text-lg md:text-xl font-extrabold text-brand-primary">100%</div>
                                <div class="text-[11.5px] text-gray-600 mt-0.5">Gia công tại xưởng</div>
                            </div>
                            <div class="bg-white border border-gray-200 rounded-lg p-3 text-center">
                                <div class="text-lg md:text-xl font-extrabold text-brand-primary">0đ</div>
                                <div class="text-[11.5px] text-gray-600 mt-0.5">Khảo sát & Thiết kế 3D</div>
                            </div>
                            <div class="bg-white border border-gray-200 rounded-lg p-3 text-center">
                                <div class="text-lg md:text-xl font-extrabold text-brand-primary">24 Tháng</div>
                                <div class="text-[11.5px] text-gray-600 mt-0.5">Bảo hành chu đáo</div>
                            </div>
                        </div>
                    </div>

                    <div class="lg:col-span-5">
                        <div class="rounded-xl overflow-hidden border border-gray-200 shadow-sm bg-white">
                            <img src="https://drive.google.com/thumbnail?id=1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6&sz=w1000"
                                 alt="Thi công bảng hiệu và backdrop chuyên nghiệp Lê Thắng Advertising"
                                 onerror="handleImgError(this, '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6', 'Le+Thang+Advertising')"
                                 class="w-full h-56 sm:h-64 md:h-72 object-cover">
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- =====================================================
             SECTION 3: DỊCH VỤ / LOẠI BẢNG HIỆU (CHUẨN FLATSOME)
             Hiển thị 2 cột trên điện thoại, 4 cột trên máy tính
             ===================================================== -->
        <section id="dich-vu" class="py-8 md:py-10 bg-white">
            <div class="container-98 space-y-10">

                <!-- Thanh lọc nhanh danh mục gọn gàng -->
                <div class="flex flex-wrap items-center justify-between gap-3 pb-2 border-b border-gray-100">
                    <div>
                        <h2 class="text-base md:text-lg font-extrabold uppercase text-gray-900">DỊCH VỤ / LOẠI BẢNG HIỆU</h2>
                        <p class="text-xs text-gray-500 mt-0.5">Chọn danh mục bên dưới để xem nhanh sản phẩm thi công thực tế</p>
                    </div>
                    <div id="category-filter-bar" class="flex flex-wrap gap-1.5 text-[11.5px] sm:text-xs font-medium">
                        <button type="button" onclick="filterCategory('all', this)" class="cat-filter-btn px-3 py-1.5 rounded-full bg-brand-primary text-white transition">Tất cả</button>
                        <button type="button" onclick="filterCategory('chu-noi', this)" class="cat-filter-btn px-3 py-1.5 rounded-full bg-gray-100 text-gray-700 hover:bg-gray-200 transition">Chữ nổi</button>
                        <button type="button" onclick="filterCategory('hop-den', this)" class="cat-filter-btn px-3 py-1.5 rounded-full bg-gray-100 text-gray-700 hover:bg-gray-200 transition">Hộp đèn</button>
                        <button type="button" onclick="filterCategory('den-led', this)" class="cat-filter-btn px-3 py-1.5 rounded-full bg-gray-100 text-gray-700 hover:bg-gray-200 transition">LED & Điện tử</button>
                        <button type="button" onclick="filterCategory('mat-dung', this)" class="cat-filter-btn px-3 py-1.5 rounded-full bg-gray-100 text-gray-700 hover:bg-gray-200 transition">Mặt dựng & Nội thất</button>
                        <button type="button" onclick="filterCategory('nganh-nghe', this)" class="cat-filter-btn px-3 py-1.5 rounded-full bg-gray-100 text-gray-700 hover:bg-gray-200 transition">Theo ngành nghề</button>
                    </div>
                </div>

                <!-- 1. BẢNG HIỆU CHỮ NỔI -->
                <div id="cat-chu-noi" data-cat-section="chu-noi" class="product-section-block">
                    <div class="flatsome-title-wrap">
                        <h3 class="flatsome-title-text">BẢNG HIỆU CHỮ NỔI</h3>
                        <a href="#form-bao-gia" class="text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap">Tư vấn báo giá <i class="fa-solid fa-angle-right"></i></a>
                    </div>
                    <div id="grid-chu-noi" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4 md:gap-5"></div>
                </div>

                <!-- 2. BẢNG HIỆU HỘP ĐÈN -->
                <div id="cat-hop-den" data-cat-section="hop-den" class="product-section-block">
                    <div class="flatsome-title-wrap">
                        <h3 class="flatsome-title-text">BẢNG HIỆU HỘP ĐÈN</h3>
                        <a href="#form-bao-gia" class="text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap">Tư vấn báo giá <i class="fa-solid fa-angle-right"></i></a>
                    </div>
                    <div id="grid-hop-den" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4 md:gap-5"></div>
                </div>

                <!-- 3. BẢNG HIỆU ĐÈN LED & ĐIỆN TỬ -->
                <div id="cat-den-led" data-cat-section="den-led" class="product-section-block">
                    <div class="flatsome-title-wrap">
                        <h3 class="flatsome-title-text">BẢNG HIỆU ĐÈN LED & ĐIỆN TỬ</h3>
                        <a href="#form-bao-gia" class="text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap">Tư vấn báo giá <i class="fa-solid fa-angle-right"></i></a>
                    </div>
                    <div id="grid-den-led" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-3 gap-2.5 sm:gap-4 md:gap-5"></div>
                </div>

                <!-- 4. MẶT DỰNG & TRANG TRÍ NỘI NGOẠI THẤT -->
                <div id="cat-mat-dung" data-cat-section="mat-dung" class="product-section-block">
                    <div class="flatsome-title-wrap">
                        <h3 class="flatsome-title-text">MẶT DỰNG & TRANG TRÍ NỘI NGOẠI THẤT</h3>
                        <a href="#form-bao-gia" class="text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap">Tư vấn báo giá <i class="fa-solid fa-angle-right"></i></a>
                    </div>
                    <div id="grid-mat-dung" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-3 gap-2.5 sm:gap-4 md:gap-5"></div>
                </div>

                <!-- 5. DỊCH VỤ THEO NGÀNH NGHỀ -->
                <div id="cat-nganh-nghe" data-cat-section="nganh-nghe" class="product-section-block">
                    <div class="flatsome-title-wrap">
                        <h3 class="flatsome-title-text">DỊCH VỤ THEO NGÀNH NGHỀ</h3>
                        <a href="#form-bao-gia" class="text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap">Tư vấn báo giá <i class="fa-solid fa-angle-right"></i></a>
                    </div>
                    <div id="grid-nganh-nghe" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4 md:gap-5"></div>
                </div>

            </div>
        </section>

        <!-- =====================================================
             SECTION 4: DỰ ÁN ĐÃ LÀM
             ===================================================== -->
        <section id="du-an" class="py-8 md:py-10 bg-gray-50 border-t border-gray-100">
            <div class="container-98">
                <div class="flatsome-title-wrap">
                    <h2 class="flatsome-title-text">DỰ ÁN ĐÃ LÀM</h2>
                    <a href="#form-bao-gia" class="text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap">Đặt thi công <i class="fa-solid fa-angle-right"></i></a>
                </div>
                <div id="grid-du-an" class="grid grid-cols-2 lg:grid-cols-4 gap-2.5 sm:gap-4 md:gap-5"></div>
            </div>
        </section>

        <!-- =====================================================
             SECTION 5: BẢNG GIÁ THAM KHẢO
             ===================================================== -->
        <section id="bang-gia" class="py-8 md:py-10 bg-white border-t border-gray-100">
            <div class="container-98">
                <div class="flatsome-title-wrap">
                    <h2 class="flatsome-title-text">BẢNG GIÁ THI CÔNG THAM KHẢO</h2>
                    <span class="text-xs text-gray-500 hidden sm:inline">Giá xưởng trực tiếp — Khảo sát & báo giá chi tiết miễn phí</span>
                </div>

                <div class="overflow-x-auto rounded-xl border border-gray-200 shadow-sm">
                    <table class="w-full text-left border-collapse text-[12.5px] sm:text-[13.5px]">
                        <thead>
                            <tr class="bg-brand-primary text-white uppercase text-[11.5px] sm:text-xs">
                                <th class="py-3 px-3 sm:px-4 font-bold">Hạng mục thi công</th>
                                <th class="py-3 px-3 sm:px-4 font-bold">Quy cách / Chất liệu</th>
                                <th class="py-3 px-3 sm:px-4 font-bold whitespace-nowrap">Đơn giá tham khảo</th>
                                <th class="py-3 px-3 sm:px-4 font-bold text-center whitespace-nowrap">Hành động</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-gray-100 text-gray-700 bg-white">
                            <tr class="hover:bg-gray-50 transition">
                                <td class="py-3 px-3 sm:px-4 font-semibold text-gray-900">Chữ nổi Mica / Viền Inox</td>
                                <td class="py-3 px-3 sm:px-4">Mica Đài Loan 2-5mm, uốn nổi chân, LED Hàn Quốc</td>
                                <td class="py-3 px-3 sm:px-4 font-bold text-brand-primary whitespace-nowrap">1.150.000₫ - 2.600.000₫/m²</td>
                                <td class="py-3 px-3 sm:px-4 text-center">
                                    <button type="button" onclick="selectQuoteService('Bảng hiệu chữ nổi Mica / Inox')" class="px-3 py-1.5 rounded bg-brand-primary text-white text-xs font-semibold hover:bg-brand-dark whitespace-nowrap">Báo giá</button>
                                </td>
                            </tr>
                            <tr class="hover:bg-gray-50 transition">
                                <td class="py-3 px-3 sm:px-4 font-semibold text-gray-900">Chữ nổi Inox 304 (Vàng/Trắng)</td>
                                <td class="py-3 px-3 sm:px-4">Inox 304 dày 1mm, chống gỉ sét, hắt sáng chân</td>
                                <td class="py-3 px-3 sm:px-4 font-bold text-brand-primary whitespace-nowrap">2.800.000₫ - 4.500.000₫/m²</td>
                                <td class="py-3 px-3 sm:px-4 text-center">
                                    <button type="button" onclick="selectQuoteService('Chữ nổi Inox 304')" class="px-3 py-1.5 rounded bg-brand-primary text-white text-xs font-semibold hover:bg-brand-dark whitespace-nowrap">Báo giá</button>
                                </td>
                            </tr>
                            <tr class="hover:bg-gray-50 transition">
                                <td class="py-3 px-3 sm:px-4 font-semibold text-gray-900">Hộp đèn Hiflex / Mica hút nổi</td>
                                <td class="py-3 px-3 sm:px-4">Khung sắt mạ kẽm, mặt bạt 3M / Mica hút nổi LED</td>
                                <td class="py-3 px-3 sm:px-4 font-bold text-brand-primary whitespace-nowrap">650.000₫ - 1.850.000₫</td>
                                <td class="py-3 px-3 sm:px-4 text-center">
                                    <button type="button" onclick="selectQuoteService('Bảng hiệu hộp đèn / Hút nổi')" class="px-3 py-1.5 rounded bg-brand-primary text-white text-xs font-semibold hover:bg-brand-dark whitespace-nowrap">Báo giá</button>
                                </td>
                            </tr>
                            <tr class="hover:bg-gray-50 transition">
                                <td class="py-3 px-3 sm:px-4 font-semibold text-gray-900">Ốp mặt dựng Alu ngoài trời</td>
                                <td class="py-3 px-3 sm:px-4">Tấm Alu Alcorest/Triều Chen dày 3mm, khung thép</td>
                                <td class="py-3 px-3 sm:px-4 font-bold text-brand-primary whitespace-nowrap">580.000₫ - 1.250.000₫/m²</td>
                                <td class="py-3 px-3 sm:px-4 text-center">
                                    <button type="button" onclick="selectQuoteService('Ốp mặt dựng Alu')" class="px-3 py-1.5 rounded bg-brand-primary text-white text-xs font-semibold hover:bg-brand-dark whitespace-nowrap">Báo giá</button>
                                </td>
                            </tr>
                            <tr class="hover:bg-gray-50 transition">
                                <td class="py-3 px-3 sm:px-4 font-semibold text-gray-900">Đèn LED Ma Trận / Neon Sign</td>
                                <td class="py-3 px-3 sm:px-4">Module LED P10 / Neon Silicon 12V uốn theo thiết kế</td>
                                <td class="py-3 px-3 sm:px-4 font-bold text-brand-primary whitespace-nowrap">1.450.000₫ - 6.500.000₫</td>
                                <td class="py-3 px-3 sm:px-4 text-center">
                                    <button type="button" onclick="selectQuoteService('Bảng hiệu LED / Neon Sign')" class="px-3 py-1.5 rounded bg-brand-primary text-white text-xs font-semibold hover:bg-brand-dark whitespace-nowrap">Báo giá</button>
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </section>

        <!-- =====================================================
             SECTION 6: DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ
             ===================================================== -->
        <section id="tin-tuc" class="py-8 md:py-10 bg-gray-50 border-t border-gray-100">
            <div class="container-98">
                <div class="flatsome-title-wrap flex-wrap">
                    <h2 class="flatsome-title-text">TIN TỨC & KINH NGHIỆM LÀM BẢNG HIỆU</h2>
                    <div class="flex flex-wrap gap-1.5 text-[11.5px] font-medium">
                        <button type="button" onclick="filterArticles('all', this)" class="art-filter-btn px-2.5 py-1 rounded bg-brand-primary text-white">Tất cả</button>
                        <button type="button" onclick="filterArticles('tu-van', this)" class="art-filter-btn px-2.5 py-1 rounded bg-white border border-gray-200 text-gray-700 hover:bg-gray-100">Tư vấn chọn bảng</button>
                        <button type="button" onclick="filterArticles('thi-cong', this)" class="art-filter-btn px-2.5 py-1 rounded bg-white border border-gray-200 text-gray-700 hover:bg-gray-100">Kỹ thuật thi công</button>
                        <button type="button" onclick="filterArticles('xu-huong', this)" class="art-filter-btn px-2.5 py-1 rounded bg-white border border-gray-200 text-gray-700 hover:bg-gray-100">Xu hướng 2026</button>
                    </div>
                </div>

                <div id="grid-articles" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 md:gap-5"></div>
            </div>
        </section>

        <!-- =====================================================
             SECTION 7: FORM YÊU CẦU & BÁO GIÁ + FANPAGE + GOOGLE MAP
             ===================================================== -->
        <section id="lien-he" class="py-8 md:py-12 bg-white border-t border-gray-100">
            <div class="container-98 space-y-8">

                <!-- Hàng 1: Form yêu cầu báo giá + Fanpage Facebook ngoài trang chủ -->
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">

                    <!-- Form yêu cầu & báo giá -->
                    <div id="form-bao-gia" class="lg:col-span-7 bg-gray-50 border border-gray-200 rounded-xl p-5 sm:p-6 md:p-7">
                        <div class="flatsome-title-wrap">
                            <h2 class="flatsome-title-text">GỬI YÊU CẦU TƯ VẤN & BÁO GIÁ</h2>
                        </div>
                        <p class="text-xs sm:text-[13px] text-gray-600 mb-4">
                            Điền thông tin bên dưới, kỹ thuật viên <strong>Lê Thắng Advertising</strong> sẽ liên hệ khảo sát và gửi báo giá chi tiết trong vòng 15 phút.
                        </p>

                        <form id="quote-form" class="space-y-3.5">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                                <div>
                                    <label for="q-name" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên <span class="text-brand-primary">*</span></label>
                                    <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn"
                                           class="w-full px-3.5 py-2.5 text-[13px] bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                </div>
                                <div>
                                    <label for="q-phone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo <span class="text-brand-primary">*</span></label>
                                    <input id="q-phone" type="tel" required placeholder="Ví dụ: 0934 746 421"
                                           class="w-full px-3.5 py-2.5 text-[13px] bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                                <div>
                                    <label for="q-service" class="block text-xs font-semibold text-gray-700 mb-1">Loại bảng hiệu / Dịch vụ quan tâm</label>
                                    <select id="q-service" class="w-full px-3.5 py-2.5 text-[13px] bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                        <option value="Bảng hiệu chữ nổi Mica / Inox">Bảng hiệu chữ nổi Mica / Inox / Tôn / Alu</option>
                                        <option value="Bảng hiệu hộp đèn / Hút nổi">Bảng hiệu hộp đèn / Mica hút nổi / LED vẫy</option>
                                        <option value="Bảng hiệu LED / Neon Sign">Bảng hiệu LED ma trận / Neon Sign / Màn hình LED</option>
                                        <option value="Ốp mặt dựng Alu / Vách CNC">Ốp mặt dựng Alu / Vách ngăn CNC / Tranh 3D</option>
                                        <option value="Bảng hiệu Spa / Cafe / Shop / Công ty">Bảng hiệu Spa / Cafe / Shop / Công ty</option>
                                        <option value="Backdrop lễ tân / Văn phòng">Backdrop lễ tân / Văn phòng</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="q-size" class="block text-xs font-semibold text-gray-700 mb-1">Kích thước dự kiến (nếu có)</label>
                                    <input id="q-size" type="text" placeholder="Ví dụ: Ngang 4m x Cao 1.2m"
                                           class="w-full px-3.5 py-2.5 text-[13px] bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                </div>
                            </div>

                            <div>
                                <label for="q-note" class="block text-xs font-semibold text-gray-700 mb-1">Nội dung yêu cầu & Địa chỉ thi công</label>
                                <textarea id="q-note" rows="3" placeholder="Mô tả ý tưởng bảng hiệu, địa chỉ lắp đặt tại Đà Nẵng..."
                                          class="w-full px-3.5 py-2.5 text-[13px] bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary"></textarea>
                            </div>

                            <div id="quote-feedback" class="hidden rounded-lg p-3 text-xs font-medium"></div>

                            <div class="flex flex-wrap items-center gap-3 pt-1">
                                <button type="submit"
                                        class="px-6 py-2.5 rounded-lg bg-brand-primary hover:bg-brand-dark text-white font-bold text-xs sm:text-[13px] uppercase tracking-wide shadow transition">
                                    <i class="fa-solid fa-paper-plane mr-1.5"></i>Gửi yêu cầu báo giá
                                </button>
                                <a href="https://zalo.me/0934746421" target="_blank" rel="noopener"
                                   class="px-5 py-2.5 rounded-lg bg-[#0068FF] hover:bg-[#0054cc] text-white font-semibold text-xs sm:text-[13px] transition">
                                    <i class="fa-solid fa-comments mr-1.5"></i>Chat Zalo: 0934.746.421
                                </a>
                            </div>
                        </form>
                    </div>

                    <!-- Fanpage Facebook ngoài trang chủ -->
                    <div class="lg:col-span-5 bg-gray-50 border border-gray-200 rounded-xl p-5 sm:p-6 flex flex-col justify-between">
                        <div>
                            <div class="flatsome-title-wrap">
                                <h2 class="flatsome-title-text">FANPAGE FACEBOOK CHÍNH THỨC</h2>
                            </div>

                            <!-- Thẻ nhận diện Fanpage luôn hiển thị đẹp kể cả khi trình duyệt chặn iframe Facebook -->
                            <div class="bg-white rounded-xl border border-gray-200 overflow-hidden shadow-sm mb-4">
                                <div class="h-24 bg-gradient-to-r from-[#141B29] via-[#7f1d1d] to-[#C4161C] relative p-3 flex items-end">
                                    <div class="flex items-center gap-3">
                                        <img src="https://drive.google.com/thumbnail?id=18H63LlNnefkBUSh3vSuhFBNi9UNBmb8t&sz=w256"
                                             alt="Fanpage Lê Thắng Advertising"
                                             onerror="handleLogoError(this)"
                                             class="w-14 h-14 rounded-lg bg-white p-1 object-contain border border-white shadow">
                                        <div class="text-white">
                                            <h3 class="font-bold text-sm leading-tight">Lê Thắng Advertising</h3>
                                            <p class="text-[11px] text-gray-200">@lethangadvertising</p>
                                        </div>
                                    </div>
                                </div>
                                <div class="p-3.5 space-y-2.5 text-xs text-gray-600">
                                    <p>Cập nhật hàng ngày các công trình bảng hiệu, chữ nổi Inox, hộp đèn LED, mặt dựng Alu thực tế tại Đà Nẵng.</p>
                                    <div class="flex items-center gap-2">
                                        <a href="https://www.facebook.com/lethangadvertising" target="_blank" rel="noopener"
                                           class="flex-1 inline-flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-[#1877F2] hover:bg-[#1462c9] text-white font-semibold transition">
                                            <i class="fa-brands fa-facebook-f"></i>
                                            <span>Theo dõi Fanpage</span>
                                        </a>
                                        <a href="https://m.me/lethangadvertising" target="_blank" rel="noopener"
                                           class="inline-flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-gray-100 hover:bg-gray-200 text-gray-800 font-semibold transition">
                                            <i class="fa-brands fa-facebook-messenger text-[#0084FF]"></i>
                                            <span>Nhắn tin</span>
                                        </a>
                                    </div>
                                </div>
                            </div>

                            <!-- Nhúng Facebook Page Plugin trực tiếp -->
                            <div class="w-full overflow-hidden rounded-xl border border-gray-200 bg-white">
                                <iframe title="Fanpage Lê Thắng Advertising"
                                        src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Flethangadvertising&tabs=timeline&width=480&height=215&small_header=true&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                        class="w-full h-[215px] border-0 overflow-hidden"
                                        scrolling="no" frameborder="0" allowfullscreen="true"
                                        allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"></iframe>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Hàng 2: Bản đồ Google Map ngoài trang chủ (90 Hoàng Hoa Thám, Thanh Khê, Đà Nẵng) -->
                <div class="bg-gray-50 border border-gray-200 rounded-xl p-4 sm:p-6">
                    <div class="flatsome-title-wrap">
                        <h2 class="flatsome-title-text">BẢN ĐỒ CHỈ ĐƯỜNG — 90 HOÀNG HOA THÁM, THANH KHÊ, ĐÀ NẴNG</h2>
                        <a href="https://www.google.com/maps/search/?api=1&query=90+Ho%C3%A0ng+Hoa+Th%C3%A1m,+Thanh+Kh%C3%AA,+%C4%90%C3%A0+N%E1%BA%B5ng"
                           target="_blank" rel="noopener"
                           class="text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap">
                            Mở Google Maps <i class="fa-solid fa-up-right-from-square text-[10px]"></i>
                        </a>
                    </div>
                    <div class="w-full h-[280px] sm:h-[340px] md:h-[380px] rounded-xl overflow-hidden border border-gray-200 bg-white shadow-inner">
                        <iframe title="Bản đồ 90 Hoàng Hoa Thám, Thanh Khê, Đà Nẵng"
                                src="https://maps.google.com/maps?q=90%20Ho%C3%A0ng%20Hoa%20Th%C3%A1m,%20Thanh%20Kh%C3%AA,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full border-0"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade"></iframe>
                    </div>
                </div>

            </div>
        </section>

    </main>

    <!-- =========================================================
         FOOTER CHUẨN FLATSOME
         ========================================================= -->
    <footer class="bg-[#141B29] text-gray-300 pt-10 pb-20 md:pb-8 text-[13px]">
        <div class="container-98">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-7 pb-8 border-b border-white/10">

                <!-- Cột 1: Thông tin thương hiệu -->
                <div class="space-y-3">
                    <div class="flex items-center gap-2.5">
                        <img src="https://drive.google.com/thumbnail?id=18H63LlNnefkBUSh3vSuhFBNi9UNBmb8t&sz=w256"
                             alt="Logo Lê Thắng Advertising"
                             onerror="handleLogoError(this)"
                             class="h-10 w-auto bg-white p-1 rounded object-contain">
                        <div>
                            <div class="font-extrabold text-white text-sm tracking-wide">LÊ THẮNG ADVERTISING</div>
                            <div class="text-[11px] text-amber-400">lethangadvertising.com</div>
                        </div>
                    </div>
                    <p class="text-xs text-gray-400 leading-relaxed">
                        Chuyên tư vấn, thiết kế, gia công và thi công trọn gói bảng hiệu quảng cáo, chữ nổi, hộp đèn LED, mặt dựng Alu và nội thất quảng cáo tại Đà Nẵng.
                    </p>
                    <ul class="space-y-1.5 text-xs">
                        <li><i class="fa-solid fa-location-dot text-amber-400 w-4"></i>90 Hoàng Hoa Thám, Thanh Khê, Đà Nẵng</li>
                        <li><i class="fa-solid fa-phone text-amber-400 w-4"></i>Hotline / Zalo: <a href="tel:0934746421" class="text-white font-semibold hover:text-amber-400">0934.746.421</a></li>
                        <li><i class="fa-solid fa-globe text-amber-400 w-4"></i>Website: <a href="https://lethangadvertising.com" class="text-white hover:text-amber-400">lethangadvertising.com</a></li>
                    </ul>
                </div>

                <!-- Cột 2: Dịch vụ chính -->
                <div>
                    <h4 class="font-bold text-white uppercase text-xs tracking-wider mb-3 pb-1.5 border-b border-white/15">Dịch vụ / Loại bảng hiệu</h4>
                    <ul class="space-y-2 text-xs text-gray-400">
                        <li><a href="#cat-chu-noi" class="hover:text-white transition">• Bảng hiệu chữ nổi Mica, Inox, Tôn, Alu</a></li>
                        <li><a href="#cat-hop-den" class="hover:text-white transition">• Hộp đèn Hiflex, Mica hút nổi, Siêu mỏng, LED vẫy</a></li>
                        <li><a href="#cat-den-led" class="hover:text-white transition">• LED Ma trận, Neon Sign, Màn hình LED</a></li>
                        <li><a href="#cat-mat-dung" class="hover:text-white transition">• Ốp mặt dựng Alu, Vách ngăn CNC, Tranh 3D</a></li>
                        <li><a href="#cat-nganh-nghe" class="hover:text-white transition">• Bảng hiệu Spa, Cafe, Shop, Công ty</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Hỗ trợ khách hàng -->
                <div>
                    <h4 class="font-bold text-white uppercase text-xs tracking-wider mb-3 pb-1.5 border-b border-white/15">Chính sách & Hỗ trợ</h4>
                    <ul class="space-y-2 text-xs text-gray-400">
                        <li><a href="#form-bao-gia" class="hover:text-white transition">• Khảo sát & đo đạc tận nơi miễn phí</a></li>
                        <li><a href="#form-bao-gia" class="hover:text-white transition">• Lên phối cảnh 3D duyệt trước khi làm</a></li>
                        <li><a href="#bang-gia" class="hover:text-white transition">• Báo giá minh bạch, giá xưởng trực tiếp</a></li>
                        <li><a href="#du-an" class="hover:text-white transition">• Bảo hành đèn LED & kết cấu 12 - 24 tháng</a></li>
                        <li><a href="#tin-tuc" class="hover:text-white transition">• Kinh nghiệm chọn chất liệu bảng hiệu</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Kết nối mạng xã hội -->
                <div>
                    <h4 class="font-bold text-white uppercase text-xs tracking-wider mb-3 pb-1.5 border-b border-white/15">Kết nối nhanh</h4>
                    <p class="text-xs text-gray-400 mb-3">Liên hệ trực tiếp để nhận mẫu thiết kế đẹp và báo giá ưu đãi trong ngày.</p>
                    <div class="flex items-center gap-2.5 mb-4">
                        <a href="https://www.facebook.com/lethangadvertising" target="_blank" rel="noopener" aria-label="Facebook"
                           class="w-9 h-9 rounded-full bg-[#1877F2] text-white flex items-center justify-center hover:scale-105 transition">
                            <i class="fa-brands fa-facebook-f"></i>
                        </a>
                        <a href="https://zalo.me/0934746421" target="_blank" rel="noopener" aria-label="Zalo"
                           class="w-9 h-9 rounded-full bg-[#0068FF] text-white flex items-center justify-center font-extrabold text-[11px] hover:scale-105 transition">
                            Zalo
                        </a>
                        <a href="tel:0934746421" aria-label="Gọi Hotline"
                           class="w-9 h-9 rounded-full bg-brand-primary text-white flex items-center justify-center hover:scale-105 transition">
                            <i class="fa-solid fa-phone"></i>
                        </a>
                    </div>
                    <p class="text-[11.5px] text-gray-400">Giờ làm việc: 07:30 – 18:00 (Thứ 2 – Thứ 7)</p>
                </div>

            </div>

            <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11.5px] text-gray-400">
                <p>© 2026 <strong>LÊ THẮNG ADVERTISING</strong> (lethangadvertising.com). All rights reserved.</p>
                <p>Địa chỉ: 90 Hoàng Hoa Thám, Thanh Khê, Đà Nẵng • SĐT: 0934.746.421</p>
            </div>
        </div>
    </footer>

    <!-- =========================================================
         CỤM NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
         Tương thích tối ưu cả máy tính và điện thoại
         ========================================================= -->
    <!-- Trên Máy tính (Desktop): Cụm nút nổi góc phải bên dưới -->
    <div class="hidden md:flex fixed right-4 bottom-6 z-40 flex-col items-end gap-2.5">
        <a href="https://www.facebook.com/lethangadvertising" target="_blank" rel="noopener"
           class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#1360c7] text-white pl-3.5 pr-4 py-2.5 rounded-full shadow-lg transition-all">
            <i class="fa-brands fa-facebook-f text-base w-5 text-center"></i>
            <span class="text-xs font-bold whitespace-nowrap">Facebook</span>
        </a>
        <a href="https://zalo.me/0934746421" target="_blank" rel="noopener"
           class="pulse-zalo flex items-center gap-2 bg-[#0068FF] hover:bg-[#0052cc] text-white pl-3.5 pr-4 py-2.5 rounded-full shadow-lg transition-all">
            <span class="font-extrabold text-[11px] bg-white text-[#0068FF] px-1.5 py-0.5 rounded-full leading-none">Zalo</span>
            <span class="text-xs font-bold whitespace-nowrap">Chat Zalo</span>
        </a>
        <a href="tel:0934746421"
           class="pulse-hotline flex items-center gap-2 bg-brand-primary hover:bg-brand-dark text-white pl-3.5 pr-4 py-2.5 rounded-full shadow-xl transition-all">
            <i class="fa-solid fa-phone-volume text-base w-5 text-center"></i>
            <span class="text-xs font-extrabold whitespace-nowrap">0934.746.421</span>
        </a>
    </div>

    <!-- Trên Điện thoại (Mobile): Thanh liên hệ nổi cố định dưới cùng gọn đẹp, không che nội dung -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-gray-200 shadow-[0_-4px_14px_rgba(0,0,0,0.08)] px-2 py-1.5">
        <div class="grid grid-cols-3 gap-1.5">
            <a href="tel:0934746421"
               class="flex items-center justify-center gap-1.5 py-2 rounded-lg bg-brand-primary text-white font-bold text-xs shadow-sm active:scale-95 transition">
                <i class="fa-solid fa-phone-volume"></i>
                <span>Hotline</span>
            </a>
            <a href="https://zalo.me/0934746421" target="_blank" rel="noopener"
               class="flex items-center justify-center gap-1.5 py-2 rounded-lg bg-[#0068FF] text-white font-bold text-xs shadow-sm active:scale-95 transition">
                <span class="font-extrabold text-[10px] bg-white text-[#0068FF] px-1 rounded">Zalo</span>
                <span>Chat Zalo</span>
            </a>
            <a href="https://www.facebook.com/lethangadvertising" target="_blank" rel="noopener"
               class="flex items-center justify-center gap-1.5 py-2 rounded-lg bg-[#1877F2] text-white font-bold text-xs shadow-sm active:scale-95 transition">
                <i class="fa-brands fa-facebook-f"></i>
                <span>Facebook</span>
            </a>
        </div>
    </div>

    <!-- =========================================================
         GIỎ HÀNG SLIDE-OUT DRAWER (FLATSOME STYLE)
         ========================================================= -->
    <div id="cart-overlay" class="fixed inset-0 bg-black/50 z-50 hidden"></div>
    <aside id="cart-drawer" class="fixed top-0 right-0 bottom-0 w-[90%] max-w-[380px] bg-white z-50 translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
        <div class="flex items-center justify-between px-4 py-3.5 border-b border-gray-200">
            <h3 class="font-bold text-sm uppercase tracking-wide text-gray-900">Giỏ hàng dự toán</h3>
            <button id="cart-close-btn" type="button" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-full flex items-center justify-center text-gray-500 hover:bg-gray-100">
                <i class="fa-solid fa-xmark text-lg"></i>
            </button>
        </div>

        <div id="cart-items-list" class="flex-1 overflow-y-auto p-4 space-y-3"></div>

        <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="font-semibold text-gray-600">Tạm tính:</span>
                <span id="cart-subtotal" class="font-extrabold text-base text-brand-primary">0₫</span>
            </div>
            <div class="grid grid-cols-2 gap-2">
                <button type="button" onclick="checkoutToQuoteForm()"
                        class="w-full py-2.5 rounded-lg bg-brand-primary hover:bg-brand-dark text-white font-bold text-xs uppercase transition">
                    Gửi yêu cầu báo giá
                </button>
                <a href="https://zalo.me/0934746421" target="_blank" rel="noopener"
                   class="w-full py-2.5 rounded-lg bg-[#0068FF] hover:bg-[#0052cc] text-white font-bold text-xs uppercase text-center transition">
                    Gửi qua Zalo
                </a>
            </div>
        </div>
    </aside>

    <!-- =========================================================
         MODAL CHI TIẾT SẢN PHẨM / DỰ ÁN / BÀI VIẾT
         ========================================================= -->
    <div id="detail-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/60 p-3 sm:p-5">
        <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
            <button id="detail-modal-close" type="button" aria-label="Đóng hộp thoại"
                    class="sticky top-3 float-right mr-3 z-10 w-8 h-8 rounded-full bg-white/90 border border-gray-200 text-gray-600 hover:bg-gray-100 flex items-center justify-center shadow">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="detail-modal-body" class="p-4 sm:p-6 clear-both"></div>
        </div>
    </div>

    <!-- Thông báo Toast gọn gàng (Thay thế hoàn toàn alert) -->
    <div id="toast-box" class="fixed top-20 right-4 z-50 hidden bg-[#141B29] text-white text-xs sm:text-[13px] font-medium px-4 py-3 rounded-xl shadow-xl border border-white/10 max-w-xs"></div>

    <!-- =========================================================
         JAVASCRIPT XỬ LÝ DỮ LIỆU, SLIDER, GIỎ HÀNG, TÌM KIẾM & MÀU LOGO
         ========================================================= -->
    <script>
        /* -------------------------------------------------------
           1. HỖ TRỢ TẢI ẢNH GOOGLE DRIVE CÓ FALLBACK AN TOÀN
           ------------------------------------------------------- */
        function gdUrl(id, size) {
            return 'https://drive.google.com/thumbnail?id=' + id + '&sz=w' + (size || 800);
        }

        function handleImgError(img, id, label) {
            if (!img.dataset.fallbackStep) {
                img.dataset.fallbackStep = '1';
                img.src = 'https://lh3.googleusercontent.com/d/' + id;
            } else if (img.dataset.fallbackStep === '1') {
                img.dataset.fallbackStep = '2';
                img.src = 'https://placehold.co/600x600/141B29/FFFFFF?text=' + encodeURIComponent(label || 'Le Thang');
            }
        }

        function handleLogoError(img) {
            if (!img.dataset.fallbackStep) {
                img.dataset.fallbackStep = '1';
                img.src = 'https://lh3.googleusercontent.com/d/18H63LlNnefkBUSh3vSuhFBNi9UNBmb8t';
            } else if (img.dataset.fallbackStep === '1') {
                img.dataset.fallbackStep = '2';
                img.src = 'https://placehold.co/220x80/C4161C/FFFFFF?text=LE+THANG';
            }
        }

        function formatVND(num) {
            return num.toLocaleString('vi-VN') + '₫';
        }

        /* -------------------------------------------------------
           2. TỰ ĐỘNG ĐỒNG BỘ MÀU TRANG WEB THEO MÀU LOGO (NẾU CORS CHO PHÉP)
           ------------------------------------------------------- */
        function syncThemeWithLogo() {
            try {
                const logoImg = document.getElementById('site-logo-img');
                if (!logoImg || !logoImg.complete || logoImg.naturalWidth === 0) return;
                const canvas = document.createElement('canvas');
                const ctx = canvas.getContext('2d');
                const w = 48, h = 48;
                canvas.width = w;
                canvas.height = h;
                ctx.drawImage(logoImg, 0, 0, w, h);
                const data = ctx.getImageData(0, 0, w, h).data;

                // Tìm màu sắc chủ đạo có độ bão hòa tốt, không phải nền trắng/đen
                let bestColor = null;
                let maxScore = 0;
                const buckets = {};

                for (let i = 0; i < data.length; i += 4) {
                    const r = data[i], g = data[i + 1], b = data[i + 2], a = data[i + 3];
                    if (a < 180) continue;
                    const max = Math.max(r, g, b), min = Math.min(r, g, b);
                    const sat = max === 0 ? 0 : (max - min) / max;
                    const lum = (0.299 * r + 0.587 * g + 0.114 * b) / 255;
                    if (sat < 0.35 || lum > 0.82 || lum < 0.14) continue;

                    const key = (Math.round(r / 20) * 20) + ',' + (Math.round(g / 20) * 20) + ',' + (Math.round(b / 20) * 20);
                    buckets[key] = (buckets[key] || 0) + sat;
                    if (buckets[key] > maxScore) {
                        maxScore = buckets[key];
                        bestColor = [r, g, b];
                    }
                }

                if (bestColor) {
                    const [r, g, b] = bestColor;
                    const darkR = Math.max(0, Math.round(r * 0.78));
                    const darkG = Math.max(0, Math.round(g * 0.78));
                    const darkB = Math.max(0, Math.round(b * 0.78));
                    document.documentElement.style.setProperty('--brand-primary', 'rgb(' + r + ',' + g + ',' + b + ')');
                    document.documentElement.style.setProperty('--brand-primary-dark', 'rgb(' + darkR + ',' + darkG + ',' + darkB + ')');
                }
            } catch (e) {
                // Nếu ảnh Google Drive giới hạn CORS pixel, giữ nguyên bảng màu thương hiệu mặc định
            }
        }

        /* -------------------------------------------------------
           3. DỮ LIỆU ĐẦY ĐỦ 18 SẢN PHẨM + 4 DỰ ÁN + 4 BÀI VIẾT
           ------------------------------------------------------- */
        const PRODUCTS = [
            // --- Bảng hiệu chữ nổi ---
            {
                id: 'p1',
                category: 'chu-noi',
                subCategory: 'Chữ nổi Mica (có đèn / không đèn)',
                name: 'Chữ nổi mica vàng, viền inox vàng gương',
                driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                oldPrice: 2400000,
                price: 1950000,
                unit: '/m²',
                desc: 'Chữ nổi mặt Mica vàng Đài Loan xuyên sáng kết hợp viền Inox 304 vàng gương sáng bóng, hắt đèn LED Hàn Quốc siêu bền.'
            },
            {
                id: 'p2',
                category: 'chu-noi',
                subCategory: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
                name: 'Chữ nổi inox vàng đồng 304',
                driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
                oldPrice: 3600000,
                price: 2950000,
                unit: '/m²',
                desc: 'Gia công từ Inox 304 cao cấp chống oxy hóa, uốn chân nổi sắc nét, phù hợp mặt tiền công ty, showroom và khách sạn.'
            },
            {
                id: 'p3',
                category: 'chu-noi',
                subCategory: 'Chữ nổi Tôn sơn tĩnh điện',
                name: 'Chữ Tôn Sơn Tĩnh Điện',
                driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
                oldPrice: 2200000,
                price: 1750000,
                unit: '/m²',
                desc: 'Chữ nổi tôn mạ kẽm sơn tĩnh điện chống gỉ, kết cấu chắc chắn cho bảng hiệu kích thước lớn ngoài trời, tòa nhà, nhà xưởng.'
            },
            {
                id: 'p4',
                category: 'chu-noi',
                subCategory: 'Chữ nổi Alu',
                name: 'Chữ nổi Alu',
                driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
                oldPrice: 1500000,
                price: 1200000,
                unit: '/m²',
                desc: 'Chữ nổi cắt CNC từ tấm hợp kim nhôm Aluminium nhẹ, bền màu, chịu nhiệt tốt và tiết kiệm chi phí đầu tư.'
            },

            // --- Bảng hiệu hộp đèn ---
            {
                id: 'p5',
                category: 'hop-den',
                subCategory: 'Hộp đèn bạt Hiflex / bạt 3M',
                name: 'Hộp đèn in bạt Hiflex',
                driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
                oldPrice: 950000,
                price: 780000,
                unit: '/m²',
                desc: 'Hộp đèn khung sắt mạ kẽm căng bạt Hiflex/3M xuyên sáng in UV sắc nét, chiếu sáng đồng đều vào ban đêm.'
            },
            {
                id: 'p6',
                category: 'hop-den',
                subCategory: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
                name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
                driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
                oldPrice: 1450000,
                price: 1150000,
                unit: '/bộ',
                desc: 'Hộp đèn hút nổi 2 mặt kích thước 40x60cm khung nhôm định hình chắc chắn, in UV nội dung sắc nét, dễ thu hút người đi đường.'
            },
            {
                id: 'p7',
                category: 'hop-den',
                subCategory: 'Hộp đèn siêu mỏng (tranh điện)',
                name: 'Hộp đèn siêu mỏng',
                driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
                oldPrice: 1650000,
                price: 1350000,
                unit: '/bộ',
                desc: 'Tranh điện mica siêu mỏng viền nhôm nắp bật/hít nam châm, thay tranh backlit film dễ dàng cho quán ăn, trà sữa, spa.'
            },
            {
                id: 'p8',
                category: 'hop-den',
                subCategory: 'Hộp đèn LED vẫy',
                name: 'Hộp Đèn LED Vẫy',
                driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
                oldPrice: 2200000,
                price: 1850000,
                unit: '/bộ',
                desc: 'Biển LED vẫy 2 mặt nhấp nháy nổi bật cả ngày lẫn đêm, tiêu thụ điện năng thấp, tăng khả năng nhận diện từ xa.'
            },

            // --- Bảng hiệu đèn LED & Điện tử ---
            {
                id: 'p9',
                category: 'den-led',
                subCategory: 'Bảng hiệu LED ma trận (chạy chữ)',
                name: 'Biển LED ma trận',
                driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
                oldPrice: 6800000,
                price: 5600000,
                unit: '/m²',
                desc: 'Biển điện tử LED ma trận P10 1 màu / 3 màu / Full color, dễ dàng thay đổi nội dung chạy chữ qua điện thoại Wi-Fi.'
            },
            {
                id: 'p10',
                category: 'den-led',
                subCategory: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
                name: 'Thi công đèn Neon Sign LED',
                driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
                oldPrice: 1900000,
                price: 1550000,
                unit: '/bộ',
                desc: 'Uốn chữ và hình ảnh nghệ thuật bằng ống LED Neon Silicon dẻo 12V an toàn, không nóng, tạo điểm nhấn check-in cực đẹp.'
            },
            {
                id: 'p11',
                category: 'den-led',
                subCategory: 'Màn hình LED quảng cáo',
                name: 'Màn hình LED quảng cáo',
                driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
                oldPrice: 14500000,
                price: 12200000,
                unit: '/m²',
                desc: 'Thi công màn hình LED quảng cáo trong nhà và ngoài trời độ phân giải cao, trình chiếu video sống động, chống nước chuẩn IP65.'
            },

            // --- Mặt dựng & Trang trí nội ngoại thất ---
            {
                id: 'p12',
                category: 'mat-dung',
                subCategory: 'Ốp mặt dựng Alu (Aluminium)',
                name: 'Thi công tấm ALu',
                driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                oldPrice: 920000,
                price: 750000,
                unit: '/m²',
                desc: 'Thi công ốp mặt dựng Aluminium chuyên nghiệp, khung xương sắt mạ kẽm chắc chắn, đường ron kín thẩm mỹ và bền bỉ trước thời tiết.'
            },
            {
                id: 'p13',
                category: 'mat-dung',
                subCategory: 'Vách ngăn CNC / Cắt khắc Laser',
                name: 'Vách ngăn CNC',
                driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
                oldPrice: 1450000,
                price: 1180000,
                unit: '/m²',
                desc: 'Cắt khắc hoa văn CNC tinh xảo trên tấm Pima, gỗ MDF, Alu, Mica dùng trang trí văn phòng, spa, nhà hàng và showroom.'
            },
            {
                id: 'p14',
                category: 'mat-dung',
                subCategory: 'Tranh dán tường, decal kính văn phòng',
                name: 'Tranh Dán Tường 3D',
                driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
                oldPrice: 480000,
                price: 380000,
                unit: '/m²',
                desc: 'In UV tranh dán tường 3D vải lụa cao cấp và dán decal mờ kính văn phòng sắc nét, chống ẩm mốc, thi công gọn gàng.'
            },

            // --- Dịch vụ theo ngành nghề ---
            {
                id: 'p15',
                category: 'nganh-nghe',
                subCategory: 'Bảng hiệu Spa / Thẩm mỹ viện',
                name: 'Bảng Quảng Cáo Spa',
                driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
                oldPrice: 6500000,
                price: 5400000,
                unit: '/trọn gói',
                desc: 'Thiết kế và thi công bảng hiệu Spa, Thẩm mỹ viện phong cách sang trọng kết hợp chữ nổi Inox vàng gương và đèn LED hắt sáng.'
            },
            {
                id: 'p16',
                category: 'nganh-nghe',
                subCategory: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
                name: 'Bảng hiệu Quán Cafe',
                driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
                oldPrice: 5200000,
                price: 4300000,
                unit: '/trọn gói',
                desc: 'Bảng hiệu quán Cafe, Trà sữa, Nhà hàng ấn tượng với đa dạng chất liệu gỗ, lam sóng, chữ nổi sáng đèn và hộp đèn hút nổi.'
            },
            {
                id: 'p17',
                category: 'nganh-nghe',
                subCategory: 'Bảng hiệu Shop thời trang / Showroom',
                name: 'Bảng hiệu Shop thời trang',
                driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
                oldPrice: 5800000,
                price: 4750000,
                unit: '/trọn gói',
                desc: 'Thi công bảng hiệu mặt tiền Shop thời trang, Showroom hiện đại, tôn nổi logo thương hiệu và thu hút khách hàng ngay từ cái nhìn đầu tiên.'
            },
            {
                id: 'p18',
                category: 'nganh-nghe',
                subCategory: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
                name: 'Bảng hiệu Công ty',
                driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
                oldPrice: 4200000,
                price: 3450000,
                unit: '/trọn gói',
                desc: 'Bảng hiệu Công ty, Văn phòng, Nhà xưởng chuẩn quy định, bền đẹp từ bảng tên Inox ăn mòn đến bộ chữ nổi mặt tiền cỡ lớn.'
            }
        ];

        const PROJECTS = [
            {
                id: 'pr1',
                category: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
                name: 'Quán sữa chua cô Tây',
                driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
                location: 'Đà Nẵng',
                desc: 'Thi công trọn gói mặt dựng Alu kết hợp bộ chữ nổi Mica phát sáng rực rỡ, nổi bật mặt tiền kinh doanh cả ngày lẫn đêm.'
            },
            {
                id: 'pr2',
                category: 'Hộp đèn / LED vẫy',
                name: 'Văn phòng bảo hiểm nhân thọ Hàn Quốc',
                driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
                location: 'Đà Nẵng',
                desc: 'Gia công lắp đặt hệ thống bảng hộp đèn chiếu sáng chuẩn nhận diện thương hiệu quốc tế, độ hoàn thiện sắc nét.'
            },
            {
                id: 'pr3',
                category: 'Backdrop lễ tân / Văn phòng',
                name: 'Backdrop Quầy Lễ Tân',
                driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
                location: 'Đà Nẵng',
                desc: 'Thiết kế thi công vách Backdrop quầy lễ tân sang trọng, kết hợp logo chữ nổi hắt sáng chân tạo ấn tượng chuyên nghiệp.'
            },
            {
                id: 'pr4',
                category: 'Chữ nổi nghệ thuật / Neon Sign',
                name: 'Chữ nổi nghệ thuật',
                driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
                location: 'Đà Nẵng',
                desc: 'Gia công bộ chữ nổi nghệ thuật kết hợp ánh sáng LED tinh tế, tăng tính thẩm mỹ và điểm nhấn check-in cho không gian.'
            }
        ];

        const ARTICLES = [
            {
                id: 'a1',
                category: 'tu-van',
                categoryName: 'Tư vấn chọn bảng',
                date: '20/12/2026',
                title: 'Nên chọn chữ nổi Mica hay chữ nổi Inox 304 cho bảng hiệu mặt tiền?',
                driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                excerpt: 'So sánh độ bền, khả năng phát sáng ban đêm và chi phí giữa chữ nổi Mica Đài Loan và Inox 304 vàng gương...',
                content: 'Khi làm bảng hiệu mặt tiền tại khu vực khí hậu nắng gió miền Trung như Đà Nẵng, việc chọn chất liệu chữ nổi đóng vai trò quyết định đến tuổi thọ bảng hiệu. Chữ nổi Mica Đài Loan có ưu điểm màu sắc đa dạng, xuyên sáng tốt và chi phí hợp lý. Trong khi đó, chữ nổi Inox 304 vàng gương hoặc trắng xước mang lại vẻ đẳng cấp, không gỉ sét. Giải pháp được ưa chuộng nhất hiện nay là kết hợp mặt Mica xuyên sáng với viền Inox 304 để vừa sang trọng ban ngày vừa rực rỡ ban đêm.'
            },
            {
                id: 'a2',
                category: 'thi-cong',
                categoryName: 'Kỹ thuật thi công',
                date: '14/12/2026',
                title: 'Quy trình ốp mặt dựng Alu chuẩn kỹ thuật, chống thấm và bền màu',
                driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                excerpt: 'Tìm hiểu các bước khảo sát, hàn khung sắt mạ kẽm, phay gấp tấm Alu và đi keo silicon chống thấm...',
                content: 'Một mặt dựng Alu đẹp và bền trên 5-7 năm đòi hỏi hệ khung xương sắt hộp mạ kẽm chống gỉ được tính toán chịu lực gió tốt. Tại Lê Thắng Advertising, các tấm Aluminium ngoài trời (PVDF) được phay rãnh bằng máy CNC chính xác, ghép khít bằng keo chuyên dụng và bắn silicon chống thấm kỹ lưỡng, đảm bảo bề mặt phẳng mịn không cong vênh.'
            },
            {
                id: 'a3',
                category: 'xu-huong',
                categoryName: 'Xu hướng 2026',
                date: '08/12/2026',
                title: 'Top mẫu bảng hiệu Quán Cafe, Spa và Shop thời trang thu hút khách',
                driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
                excerpt: 'Gợi ý kết hợp hộp đèn hút nổi mica, đèn Neon Sign LED và chữ nổi sáng chân giúp cửa hàng nổi bật...',
                content: 'Xu hướng thiết kế bảng hiệu năm 2026 tập trung vào sự tối giản, tinh tế nhưng nổi bật ánh sáng vào buổi tối. Các chủ quán Cafe, Spa và Shop thời trang tại Đà Nẵng thường kết hợp bảng chính ốp Alu hoặc lam sóng với chữ nổi hắt sáng chân, đi kèm 1 hộp đèn Mica hút nổi 40x60cm gắn vuông góc mặt tiền để hút khách từ hai chiều đường.'
            },
            {
                id: 'a4',
                category: 'tu-van',
                categoryName: 'Tư vấn chọn bảng',
                date: '02/12/2026',
                title: 'Kinh nghiệm làm hộp đèn LED vẫy và biển LED ma trận tiết kiệm điện',
                driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
                excerpt: 'Cách chọn nguồn LED 12V chính hãng, module chống nước và hiệu ứng chạy chữ thu hút người qua đường...',
                content: 'Hộp đèn LED vẫy và biển LED ma trận giúp cửa hàng của bạn nổi bật vượt trội trên các tuyến phố đông đúc như Hoàng Hoa Thám, Hàm Nghi, Lê Duẩn... Để biển LED hoạt động ổn định, bạn nên ưu tiên sử dụng chip LED sáng đều, bộ nguồn chuyển đổi có tản nhiệt tốt và khung viền chống nước kín đáo.'
            }
        ];

        /* -------------------------------------------------------
           4. RENDER SẢN PHẨM CHUẨN FLATSOME (2 CỘT MOBILE, 4 CỘT PC)
           ------------------------------------------------------- */
        function createProductCardHTML(p) {
            const discount = Math.round(((p.oldPrice - p.price) / p.oldPrice) * 100);
            return `
                <article id="card-${p.id}" class="flatsome-product-card group">
                    <div class="relative aspect-square w-full bg-gray-100 overflow-hidden cursor-pointer" onclick="openProductModal('${p.id}')">
                        <span class="flatsome-sale-badge">-${discount}%</span>
                        <img src="${gdUrl(p.driveId, 700)}"
                             alt="${p.name}"
                             loading="lazy"
                             onerror="handleImgError(this, '${p.driveId}', '${p.name}')"
                             class="product-img-zoom w-full h-full object-cover">
                    </div>
                    <div class="p-2.5 sm:p-3.5 flex flex-col flex-1 justify-between gap-2">
                        <div class="space-y-1">
                            <p class="text-[10px] sm:text-[11px] text-gray-400 uppercase tracking-tight leading-snug break-words">${p.subCategory}</p>
                            <h4 onclick="openProductModal('${p.id}')"
                                class="flatsome-product-title cursor-pointer hover:text-brand-primary transition">
                                ${p.name}
                            </h4>
                        </div>
                        <div class="space-y-2 pt-1">
                            <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                                <span class="text-[10.5px] sm:text-[11.5px] text-gray-400 line-through">${formatVND(p.oldPrice)}</span>
                                <span class="text-[12.5px] sm:text-[14px] font-bold text-brand-primary">${formatVND(p.price)}<span class="text-[10.5px] font-normal text-gray-500">${p.unit}</span></span>
                            </div>
                            <button type="button" onclick="addToCart('${p.id}')"
                                    class="w-full py-1.5 sm:py-2 px-2 rounded-md border border-brand-primary text-brand-primary hover:bg-brand-primary hover:text-white text-[11px] sm:text-xs font-semibold transition">
                                <i class="fa-solid fa-cart-plus mr-1"></i>Thêm vào giỏ
                            </button>
                        </div>
                    </div>
                </article>
            `;
        }

        function renderAllProducts() {
            const groups = ['chu-noi', 'hop-den', 'den-led', 'mat-dung', 'nganh-nghe'];
            groups.forEach(cat => {
                const container = document.getElementById('grid-' + cat);
                if (!container) return;
                const items = PRODUCTS.filter(p => p.category === cat);
                container.innerHTML = items.map(createProductCardHTML).join('');
            });
        }

        function filterCategory(cat, btn) {
            document.querySelectorAll('.cat-filter-btn').forEach(b => {
                b.classList.remove('bg-brand-primary', 'text-white');
                b.classList.add('bg-gray-100', 'text-gray-700');
            });
            if (btn) {
                btn.classList.remove('bg-gray-100', 'text-gray-700');
                btn.classList.add('bg-brand-primary', 'text-white');
            }
            document.querySelectorAll('.product-section-block').forEach(sec => {
                if (cat === 'all' || sec.dataset.catSection === cat) {
                    sec.classList.remove('hidden');
                } else {
                    sec.classList.add('hidden');
                }
            });
        }

        function highlightProduct(id) {
            // Mở tất cả danh mục để đảm bảo sản phẩm hiển thị
            filterCategory('all', document.querySelector('.cat-filter-btn'));
            setTimeout(() => {
                const card = document.getElementById('card-' + id);
                if (card) {
                    card.scrollIntoView({ behavior: 'smooth', block: 'center' });
                    card.classList.add('ring-2', 'ring-brand-primary');
                    setTimeout(() => card.classList.remove('ring-2', 'ring-brand-primary'), 1800);
                }
            }, 120);
        }

        /* -------------------------------------------------------
           5. RENDER DỰ ÁN ĐÃ LÀM & BÀI VIẾT TIN TỨC
           ------------------------------------------------------- */
        function renderProjects() {
            const container = document.getElementById('grid-du-an');
            container.innerHTML = PROJECTS.map(pr => `
                <article onclick="openProjectModal('${pr.id}')"
                         class="flatsome-product-card cursor-pointer group">
                    <div class="relative aspect-[4/3] w-full bg-gray-100 overflow-hidden">
                        <img src="${gdUrl(pr.driveId, 800)}"
                             alt="${pr.name}"
                             loading="lazy"
                             onerror="handleImgError(this, '${pr.driveId}', '${pr.name}')"
                             class="product-img-zoom w-full h-full object-cover">
                    </div>
                    <div class="p-2.5 sm:p-3.5 space-y-1">
                        <p class="text-[10px] sm:text-[11px] font-semibold uppercase text-brand-primary leading-snug break-words">${pr.category}</p>
                        <h3 class="flatsome-product-title font-semibold text-gray-900 group-hover:text-brand-primary transition">${pr.name}</h3>
                        <p class="text-[11px] text-gray-500"><i class="fa-solid fa-location-dot mr-1"></i>${pr.location}</p>
                    </div>
                </article>
            `).join('');
        }

        function renderArticles(filterCat = 'all') {
            const container = document.getElementById('grid-articles');
            const list = filterCat === 'all' ? ARTICLES : ARTICLES.filter(a => a.category === filterCat);
            container.innerHTML = list.map(a => `
                <article onclick="openArticleModal('${a.id}')"
                         class="bg-white border border-gray-200 rounded-xl overflow-hidden shadow-sm hover:shadow-md transition cursor-pointer flex flex-col">
                    <div class="aspect-[16/10] w-full overflow-hidden bg-gray-100">
                        <img src="${gdUrl(a.driveId, 700)}"
                             alt="${a.title}"
                             loading="lazy"
                             onerror="handleImgError(this, '${a.driveId}', 'Tin+Tuc')"
                             class="w-full h-full object-cover hover:scale-105 transition duration-500">
                    </div>
                    <div class="p-3.5 flex flex-col flex-1 justify-between gap-2">
                        <div class="space-y-1.5">
                            <div class="flex items-center justify-between text-[11px] text-gray-400">
                                <span class="font-semibold text-brand-primary uppercase">${a.categoryName}</span>
                                <span>${a.date}</span>
                            </div>
                            <h3 class="text-[13.5px] font-bold text-gray-900 leading-snug hover:text-brand-primary transition">${a.title}</h3>
                            <p class="text-xs text-gray-600 leading-relaxed">${a.excerpt}</p>
                        </div>
                        <span class="text-xs font-semibold text-brand-primary pt-1 inline-flex items-center gap-1">
                            Đọc chi tiết <i class="fa-solid fa-arrow-right text-[10px]"></i>
                        </span>
                    </div>
                </article>
            `).join('');
        }

        function filterArticles(cat, btn) {
            document.querySelectorAll('.art-filter-btn').forEach(b => {
                b.classList.remove('bg-brand-primary', 'text-white');
                b.classList.add('bg-white', 'text-gray-700', 'border', 'border-gray-200');
            });
            if (btn) {
                btn.classList.remove('bg-white', 'text-gray-700', 'border', 'border-gray-200');
                btn.classList.add('bg-brand-primary', 'text-white');
            }
            renderArticles(cat);
        }

        /* -------------------------------------------------------
           6. SLIDER 2 BANNER TỰ TRƯỢT 3 GIÂY + VUỐT CẢM ỨNG
           ------------------------------------------------------- */
        let currentSlide = 0;
        const totalSlides = 2;
        let bannerTimer = null;

        function updateBannerUI() {
            const track = document.getElementById('banner-track');
            if (track) {
                track.style.transform = 'translateX(-' + (currentSlide * 100) + '%)';
            }
            document.querySelectorAll('.banner-dot').forEach((dot, idx) => {
                if (idx === currentSlide) {
                    dot.classList.remove('w-2.5', 'bg-white/45');
                    dot.classList.add('w-6', 'bg-white');
                } else {
                    dot.classList.remove('w-6', 'bg-white');
                    dot.classList.add('w-2.5', 'bg-white/45');
                }
            });
        }

        function goToSlide(index) {
            currentSlide = (index + totalSlides) % totalSlides;
            updateBannerUI();
            resetBannerTimer();
        }

        function startBannerTimer() {
            bannerTimer = setInterval(() => {
                currentSlide = (currentSlide + 1) % totalSlides;
                updateBannerUI();
            }, 3000); // Tự trượt đúng 3 giây
        }

        function resetBannerTimer() {
            clearInterval(bannerTimer);
            startBannerTimer();
        }

        /* -------------------------------------------------------
           7. GIỎ HÀNG DỰ TOÁN
           ------------------------------------------------------- */
        let cart = [];

        function addToCart(productId) {
            const product = PRODUCTS.find(p => p.id === productId);
            if (!product) return;
            const existing = cart.find(item => item.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...product, qty: 1 });
            }
            renderCart();
            showToast('Đã thêm "' + product.name + '" vào giỏ hàng!');
        }

        function updateCartQty(productId, delta) {
            const idx = cart.findIndex(i => i.id === productId);
            if (idx === -1) return;
            cart[idx].qty += delta;
            if (cart[idx].qty <= 0) {
                cart.splice(idx, 1);
            }
            renderCart();
        }

        function renderCart() {
            const badge = document.getElementById('cart-count-badge');
            const listEl = document.getElementById('cart-items-list');
            const subtotalEl = document.getElementById('cart-subtotal');

            const totalQty = cart.reduce((sum, i) => sum + i.qty, 0);
            const subtotal = cart.reduce((sum, i) => sum + i.price * i.qty, 0);

            badge.textContent = totalQty;
            subtotalEl.textContent = formatVND(subtotal);

            if (cart.length === 0) {
                listEl.innerHTML = `
                    <div class="text-center py-10 text-gray-400 space-y-2">
                        <i class="fa-solid fa-bag-shopping text-4xl opacity-40"></i>
                        <p class="text-xs">Chưa có sản phẩm bảng hiệu nào trong giỏ hàng.</p>
                    </div>`;
                return;
            }

            listEl.innerHTML = cart.map(item => `
                <div class="flex gap-3 p-2.5 rounded-lg border border-gray-100 bg-white">
                    <img src="${gdUrl(item.driveId, 200)}"
                         alt="${item.name}"
                         onerror="handleImgError(this, '${item.driveId}', 'SP')"
                         class="w-16 h-16 rounded object-cover shrink-0 bg-gray-100">
                    <div class="flex-1 min-w-0">
                        <h4 class="text-xs font-semibold text-gray-800 leading-snug break-words">${item.name}</h4>
                        <p class="text-xs font-bold text-brand-primary mt-0.5">${formatVND(item.price)} <span class="text-[10px] font-normal text-gray-400">${item.unit}</span></p>
                        <div class="flex items-center gap-2 mt-1.5">
                            <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-gray-200 text-xs font-bold hover:bg-gray-100">-</button>
                            <span class="text-xs font-semibold w-5 text-center">${item.qty}</span>
                            <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-gray-200 text-xs font-bold hover:bg-gray-100">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function openCart() {
            document.getElementById('cart-overlay').classList.remove('hidden');
            document.getElementById('cart-drawer').classList.remove('translate-x-full');
        }

        function closeCart() {
            document.getElementById('cart-overlay').classList.add('hidden');
            document.getElementById('cart-drawer').classList.add('translate-x-full');
        }

        function checkoutToQuoteForm() {
            closeCart();
            const noteEl = document.getElementById('q-note');
            if (cart.length > 0 && noteEl) {
                const summary = cart.map(i => '- ' + i.name + ' (SL: ' + i.qty + ')').join('\n');
                noteEl.value = 'Yêu cầu báo giá các sản phẩm trong giỏ:\n' + summary;
            }
            document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
            showToast('Đã chuyển danh sách sản phẩm xuống form báo giá!');
        }

        /* -------------------------------------------------------
           8. MODAL CHI TIẾT SẢN PHẨM, DỰ ÁN & BÀI VIẾT
           ------------------------------------------------------- */
        function showModal(html) {
            const modal = document.getElementById('detail-modal');
            document.getElementById('detail-modal-body').innerHTML = html;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeModal() {
            const modal = document.getElementById('detail-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function openProductModal(id) {
            const p = PRODUCTS.find(x => x.id === id);
            if (!p) return;
            const discount = Math.round(((p.oldPrice - p.price) / p.oldPrice) * 100);
            showModal(`
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-start">
                    <div class="relative rounded-xl overflow-hidden bg-gray-100 border border-gray-200 aspect-square">
                        <span class="flatsome-sale-badge">-${discount}%</span>
                        <img src="${gdUrl(p.driveId, 1000)}" alt="${p.name}"
                             onerror="handleImgError(this, '${p.driveId}', '${p.name}')"
                             class="w-full h-full object-cover">
                    </div>
                    <div class="space-y-3">
                        <p class="text-[11px] font-semibold uppercase text-gray-400">${p.subCategory}</p>
                        <h3 class="text-lg font-extrabold text-gray-900 leading-snug">${p.name}</h3>
                        <div class="flex items-baseline gap-2.5 pb-2 border-b border-gray-100">
                            <span class="text-sm text-gray-400 line-through">${formatVND(p.oldPrice)}</span>
                            <span class="text-xl font-extrabold text-brand-primary">${formatVND(p.price)}<span class="text-xs font-normal text-gray-500">${p.unit}</span></span>
                        </div>
                        <p class="text-[13px] text-gray-600 leading-relaxed">${p.desc}</p>
                        <ul class="text-xs text-gray-600 space-y-1 bg-gray-50 p-3 rounded-lg">
                            <li><i class="fa-solid fa-check text-brand-primary mr-1.5"></i>Khảo sát đo đạc & thiết kế 3D miễn phí</li>
                            <li><i class="fa-solid fa-check text-brand-primary mr-1.5"></i>Gia công trực tiếp tại 90 Hoàng Hoa Thám, Đà Nẵng</li>
                            <li><i class="fa-solid fa-check text-brand-primary mr-1.5"></i>Bảo hành kỹ thuật & đèn LED 12 - 24 tháng</li>
                        </ul>
                        <div class="flex flex-wrap gap-2 pt-1">
                            <button type="button" onclick="addToCart('${p.id}'); closeModal(); openCart();"
                                    class="flex-1 py-2.5 px-4 rounded-lg bg-brand-primary hover:bg-brand-dark text-white font-bold text-xs uppercase transition">
                                <i class="fa-solid fa-cart-plus mr-1.5"></i>Thêm vào giỏ
                            </button>
                            <a href="https://zalo.me/0934746421" target="_blank" rel="noopener"
                               class="py-2.5 px-4 rounded-lg bg-[#0068FF] hover:bg-[#0052cc] text-white font-bold text-xs uppercase transition">
                                Tư vấn Zalo
                            </a>
                        </div>
                    </div>
                </div>
            `);
        }

        function openProjectModal(id) {
            const pr = PROJECTS.find(x => x.id === id);
            if (!pr) return;
            showModal(`
                <div class="space-y-4">
                    <div class="rounded-xl overflow-hidden border border-gray-200 bg-gray-100 max-h-[420px]">
                        <img src="${gdUrl(pr.driveId, 1200)}" alt="${pr.name}"
                             onerror="handleImgError(this, '${pr.driveId}', '${pr.name}')"
                             class="w-full h-full object-cover">
                    </div>
                    <div class="space-y-2">
                        <span class="text-xs font-bold uppercase text-brand-primary">${pr.category}</span>
                        <h3 class="text-lg font-extrabold text-gray-900">${pr.name}</h3>
                        <p class="text-sm text-gray-600 leading-relaxed">${pr.desc}</p>
                        <div class="pt-2 flex flex-wrap gap-2">
                            <button type="button" onclick="closeModal(); selectQuoteService('${pr.category} - ${pr.name}');"
                                    class="px-5 py-2.5 rounded-lg bg-brand-primary text-white text-xs font-bold uppercase hover:bg-brand-dark transition">
                                Yêu cầu làm mẫu tương tự
                            </button>
                            <a href="tel:0934746421" class="px-5 py-2.5 rounded-lg border border-gray-300 text-gray-700 text-xs font-bold uppercase hover:bg-gray-50 transition">
                                Hotline: 0934.746.421
                            </a>
                        </div>
                    </div>
                </div>
            `);
        }

        function openArticleModal(id) {
            const a = ARTICLES.find(x => x.id === id);
            if (!a) return;
            showModal(`
                <div class="space-y-4">
                    <div class="space-y-1">
                        <span class="text-xs font-bold uppercase text-brand-primary">${a.categoryName} • ${a.date}</span>
                        <h3 class="text-lg sm:text-xl font-extrabold text-gray-900 leading-snug">${a.title}</h3>
                    </div>
                    <div class="rounded-xl overflow-hidden border border-gray-200 max-h-72">
                        <img src="${gdUrl(a.driveId, 1000)}" alt="${a.title}"
                             onerror="handleImgError(this, '${a.driveId}', 'Bai+Viet')"
                             class="w-full h-full object-cover">
                    </div>
                    <p class="text-[13.5px] sm:text-sm text-gray-700 leading-relaxed">${a.content}</p>
                    <div class="p-3.5 rounded-lg bg-gray-50 border border-gray-200 text-xs text-gray-700 flex flex-wrap items-center justify-between gap-2">
                        <span>Cần tư vấn trực tiếp tại Đà Nẵng? Gọi <strong>0934.746.421</strong></span>
                        <button type="button" onclick="closeModal(); document.getElementById('form-bao-gia').scrollIntoView({behavior:'smooth'});"
                                class="px-3.5 py-1.5 rounded bg-brand-primary text-white font-semibold">Nhận báo giá</button>
                    </div>
                </div>
            `);
        }

        /* -------------------------------------------------------
           9. TÌM KIẾM NHANH SẢN PHẨM & DỰ ÁN
           ------------------------------------------------------- */
        function setupSearch(inputId, resultsId) {
            const input = document.getElementById(inputId);
            const results = document.getElementById(resultsId);
            if (!input || !results) return;

            input.addEventListener('input', () => {
                const q = input.value.trim().toLowerCase();
                if (!q) {
                    results.classList.add('hidden');
                    results.innerHTML = '';
                    return;
                }
                const matched = PRODUCTS.filter(p =>
                    p.name.toLowerCase().includes(q) ||
                    p.subCategory.toLowerCase().includes(q)
                );

                if (matched.length === 0) {
                    results.innerHTML = '<div class="p-3 text-xs text-gray-500">Không tìm thấy bảng hiệu phù hợp với "' + input.value + '".</div>';
                } else {
                    results.innerHTML = matched.slice(0, 7).map(p => `
                        <button type="button" onclick="openProductModal('${p.id}'); document.getElementById('${resultsId}').classList.add('hidden');"
                                class="w-full flex items-center gap-3 p-2.5 hover:bg-gray-50 text-left border-b border-gray-100 last:border-0">
                            <img src="${gdUrl(p.driveId, 160)}" alt="${p.name}"
                                 onerror="handleImgError(this, '${p.driveId}', 'SP')"
                                 class="w-11 h-11 rounded object-cover shrink-0 bg-gray-100">
                            <div class="min-w-0 flex-1">
                                <div class="text-xs font-semibold text-gray-800 truncate">${p.name}</div>
                                <div class="text-[11px] font-bold text-brand-primary">${formatVND(p.price)}${p.unit}</div>
                            </div>
                        </button>
                    `).join('');
                }
                results.classList.remove('hidden');
            });

            document.addEventListener('click', (e) => {
                if (!input.contains(e.target) && !results.contains(e.target)) {
                    results.classList.add('hidden');
                }
            });
        }

        /* -------------------------------------------------------
           10. TIỆN ÍCH MOBILE DRAWER, FORM BÁO GIÁ & TOAST
           ------------------------------------------------------- */
        function openMobileDrawer() {
            document.getElementById('mobile-drawer-overlay').classList.remove('hidden');
            document.getElementById('mobile-drawer').classList.remove('-translate-x-full');
        }

        function closeMobileDrawer() {
            document.getElementById('mobile-drawer-overlay').classList.add('hidden');
            document.getElementById('mobile-drawer').classList.add('-translate-x-full');
        }

        function toggleMobileSub(id, btn) {
            const el = document.getElementById(id);
            const icon = btn.querySelector('i');
            if (el) el.classList.toggle('hidden');
            if (icon) icon.classList.toggle('rotate-180');
        }

        function selectQuoteService(serviceText) {
            const noteEl = document.getElementById('q-note');
            if (noteEl) {
                noteEl.value = 'Tôi muốn tư vấn và nhận báo giá hạng mục: ' + serviceText;
            }
            document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
        }

        let toastTimeout = null;
        function showToast(msg) {
            const box = document.getElementById('toast-box');
            box.textContent = msg;
            box.classList.remove('hidden');
            clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => box.classList.add('hidden'), 3000);
        }

        /* -------------------------------------------------------
           11. KHỞI TẠO KHI TRANG TẢI XONG
           ------------------------------------------------------- */
        window.addEventListener('DOMContentLoaded', () => {
            renderAllProducts();
            renderProjects();
            renderArticles('all');
            renderCart();

            // Khởi chạy Banner tự trượt 3 giây
            updateBannerUI();
            startBannerTimer();

            document.getElementById('banner-prev').addEventListener('click', () => goToSlide(currentSlide - 1));
            document.getElementById('banner-next').addEventListener('click', () => goToSlide(currentSlide + 1));

            // Hỗ trợ vuốt cảm ứng trên điện thoại cho banner
            const heroSlider = document.getElementById('hero-slider');
            let touchStartX = 0;
            heroSlider.addEventListener('touchstart', (e) => {
                touchStartX = e.changedTouches[0].screenX;
            }, { passive: true });
            heroSlider.addEventListener('touchend', (e) => {
                const diff = e.changedTouches[0].screenX - touchStartX;
                if (Math.abs(diff) > 40) {
                    goToSlide(diff < 0 ? currentSlide + 1 : currentSlide - 1);
                }
            }, { passive: true });

            // Sự kiện Menu Mobile & Tìm kiếm Mobile
            document.getElementById('mobile-menu-btn').addEventListener('click', openMobileDrawer);
            document.getElementById('mobile-drawer-close').addEventListener('click', closeMobileDrawer);
            document.getElementById('mobile-drawer-overlay').addEventListener('click', closeMobileDrawer);

            document.getElementById('mobile-search-toggle').addEventListener('click', () => {
                const bar = document.getElementById('mobile-search-bar');
                bar.classList.toggle('hidden');
                if (!bar.classList.contains('hidden')) {
                    document.getElementById('mobile-search-input').focus();
                }
            });

            // Sự kiện Giỏ hàng & Modal
            document.getElementById('cart-open-btn').addEventListener('click', openCart);
            document.getElementById('cart-close-btn').addEventListener('click', closeCart);
            document.getElementById('cart-overlay').addEventListener('click', closeCart);

            document.getElementById('detail-modal-close').addEventListener('click', closeModal);
            document.getElementById('detail-modal').addEventListener('click', (e) => {
                if (e.target.id === 'detail-modal') closeModal();
            });

            // Thiết lập Tìm kiếm nhanh
            setupSearch('desktop-search-input', 'desktop-search-results');
            setupSearch('mobile-search-input', 'mobile-search-results');

            // Xử lý Form yêu cầu báo giá (Không dùng alert)
            document.getElementById('quote-form').addEventListener('submit', (e) => {
                e.preventDefault();
                const name = document.getElementById('q-name').value.trim();
                const phone = document.getElementById('q-phone').value.trim();
                const service = document.getElementById('q-service').value;
                const feedback = document.getElementById('quote-feedback');

                if (!name || !phone) {
                    feedback.className = 'rounded-lg p-3 text-xs font-medium bg-red-50 text-red-700 border border-red-200';
                    feedback.textContent = 'Vui lòng nhập đầy đủ Họ tên và Số điện thoại liên hệ.';
                    feedback.classList.remove('hidden');
                    return;
                }

                feedback.className = 'rounded-lg p-3 text-xs font-medium bg-emerald-50 text-emerald-800 border border-emerald-200';
                feedback.innerHTML = '<i class="fa-solid fa-circle-check mr-1.5"></i>Cảm ơn <strong>' + name + '</strong>! Lê Thắng Advertising đã nhận yêu cầu báo giá mục <strong>' + service + '</strong> và sẽ liên hệ SĐT <strong>' + phone + '</strong> trong ít phút.';
                feedback.classList.remove('hidden');
                e.target.reset();
                showToast('Gửi yêu cầu báo giá thành công!');
            });

            // Đồng bộ màu logo khi logo tải xong
            const logoEl = document.getElementById('site-logo-img');
            if (logoEl) {
                logoEl.addEventListener('load', syncThemeWithLogo);
                if (logoEl.complete) syncThemeWithLogo();
            }
        });
    </script>
</body>
</html>
