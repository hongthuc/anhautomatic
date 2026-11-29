<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Anh Automatic - Gia Công Cơ Khí, Cửa Cổng, Mái Che & Nhà Thép Đà Nẵng</title>
    <meta name="description" content="Anh Automatic (anhautomatic.com) chuyên thiết kế, gia công và thi công cửa cổng sắt nghệ thuật, mái che, khung nhà xưởng, cầu thang, lan can, hàng rào uy tín tại Đà Nẵng. Hotline: 0905.073.005.">

    <!-- Thumbnail logo khi chia sẻ đường link website lên Zalo, Facebook -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://anhautomatic.com/">
    <meta property="og:title" content="Anh Automatic - Cơ Khí Dân Dụng & Công Nghiệp Đà Nẵng">
    <meta property="og:description" content="Chuyên thi công cửa cổng sắt nghệ thuật, mái tôn chống nóng, nhà thép tiền chế, cầu thang, lan can tại Đà Nẵng. Hotline: 0905.073.005.">
    <meta property="og:image" content="https://drive.google.com/thumbnail?id=1hBO_DcwvDkTUTuiY4mh6oUhlYPPhsVcq&sz=w1000">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Anh Automatic - anhautomatic.com">
    <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1hBO_DcwvDkTUTuiY4mh6oUhlYPPhsVcq&sz=w1000">
    <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1hBO_DcwvDkTUTuiY4mh6oUhlYPPhsVcq&sz=w256">

    <!-- Font Inter & Font Awesome Icons -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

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
                            DEFAULT: '#0B3B60',   // Màu xanh công nghiệp chủ đạo hài hòa logo cơ khí
                            dark: '#072740',
                            light: '#145382',
                            accent: '#D9531E',    // Màu cam đồng điểm nhấn giảm giá / nút hành động
                            accentHover: '#B94214',
                            soft: '#F4F7FA'
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Đảm bảo bố cục chuẩn, tuyệt đối không tràn viền hay lệch phải */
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
            scroll-behavior: smooth;
            background-color: #FFFFFF;
            color: #1F2937;
            -webkit-font-smoothing: antialiased;
        }

        /* Chiều ngang giao diện: trên điện thoại 100% có padding an toàn, trên máy tính bằng đúng 95% màn hình */
        .site-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 12px;
            padding-right: 12px;
        }
        @media (min-width: 1024px) {
            .site-container {
                width: 95%;
                max-width: 95%;
                padding-left: 0;
                padding-right: 0;
            }
        }

        /* Tối ưu thanh danh mục máy tính: không xuống dòng bên trong tên danh mục */
        .nav-link-item {
            white-space: nowrap;
            display: inline-flex;
            align-items: center;
            gap: 4px;
            transition: color 0.2s ease, background-color 0.2s ease;
        }

        /* Dropdown menu Flatsome mượt mà */
        .nav-dropdown {
            position: relative;
        }
        .nav-dropdown-menu {
            opacity: 0;
            visibility: hidden;
            transform: translateY(8px);
            transition: all 0.2s ease;
            pointer-events: none;
        }
        .nav-dropdown:hover .nav-dropdown-menu,
        .nav-dropdown:focus-within .nav-dropdown-menu {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
            pointer-events: auto;
        }

        /* Banner 2 slide bằng kích thước nhau tuyệt đối */
        .banner-track {
            display: flex;
            transition: transform 0.6s cubic-bezier(0.4, 0, 0.2, 1);
            width: 100%;
        }
        .banner-slide {
            flex: 0 0 100%;
            width: 100%;
            min-width: 100%;
        }

        /* Hiệu ứng rung nhẹ cho nút Hotline nổi */
        @keyframes pulseRing {
            0% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(217, 83, 30, 0.55); }
            70% { transform: scale(1); box-shadow: 0 0 0 10px rgba(217, 83, 30, 0); }
            100% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(217, 83, 30, 0); }
        }
        .hotline-pulse {
            animation: pulseRing 2.2s infinite;
        }

        /* Đường kẻ tiêu đề Flatsome đơn giản dễ dựng lại trên UX Builder */
        .flatsome-heading {
            position: relative;
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid #E5E7EB;
            padding-bottom: 10px;
            margin-bottom: 20px;
        }
        .flatsome-heading h2 {
            position: relative;
            margin: 0;
        }
        .flatsome-heading h2::after {
            content: '';
            position: absolute;
            left: 0;
            bottom: -12px;
            width: 100%;
            height: 2px;
            background-color: #0B3B60;
        }
    </style>
</head>
<body class="bg-white text-gray-800">

    <!-- =================================================================== -->
    <!-- UX BUILDER HEADER: HÀNG TRÊN (LOGO + TÌM KIẾM + GIỎ HÀNG)           -->
    <!-- HÀNG DƯỚI (DANH MỤC GỌN 1 HÀNG TRÊN MÁY TÍNH)                       -->
    <!-- =================================================================== -->
    <header class="sticky top-0 z-40 bg-white shadow-sm border-b border-gray-200 w-full">
        <!-- Hàng trên: Logo gọn nhỏ, Ô tìm kiếm, Giỏ hàng (Không có nút Gọi ngay để tránh tràn viền) -->
        <div class="site-container py-2.5 lg:py-3">
            <div class="flex items-center justify-between gap-2 sm:gap-4 w-full">
                <!-- Nút mở menu trên điện thoại -->
                <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục" class="lg:hidden flex items-center justify-center w-10 h-10 rounded-lg border border-gray-200 text-brand hover:bg-gray-100 shrink-0">
                    <i class="fa-solid fa-bars text-lg"></i>
                </button>

                <!-- Logo thương hiệu Anh Automatic (chỉnh gọn nhỏ) -->
                <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group">
                    <img
                        src="https://drive.google.com/thumbnail?id=1hBO_DcwvDkTUTuiY4mh6oUhlYPPhsVcq&sz=w500"
                        data-gdrive="1hBO_DcwvDkTUTuiY4mh6oUhlYPPhsVcq"
                        alt="Logo Anh Automatic"
                        class="h-9 sm:h-11 w-auto max-w-[130px] sm:max-w-[160px] object-contain rounded"
                        onerror="handleDriveImgError(this, 'ANH+AUTOMATIC')"
                    >
                    <div class="hidden sm:flex flex-col leading-tight">
                        <span class="text-sm lg:text-base font-extrabold text-brand tracking-tight uppercase">ANH AUTOMATIC</span>
                        <span class="text-[11px] text-gray-500 font-medium">anhautomatic.com</span>
                    </div>
                </a>

                <!-- Thanh tìm kiếm ở hàng trên -->
                <div class="flex-1 max-w-xl relative">
                    <form id="searchForm" class="flex items-center w-full">
                        <input
                            id="searchInput"
                            type="text"
                            placeholder="Tìm cửa cổng, mái che, cầu thang..."
                            autocomplete="off"
                            class="w-full h-9 sm:h-10 pl-3.5 pr-10 text-xs sm:text-sm bg-gray-50 border border-gray-300 rounded-lg focus:outline-none focus:border-brand focus:bg-white transition"
                        >
                        <button type="submit" aria-label="Tìm kiếm" class="absolute right-1 top-1/2 -translate-y-1/2 w-8 h-8 rounded-md bg-brand text-white hover:bg-brand-dark flex items-center justify-center transition">
                            <i class="fa-solid fa-magnifying-glass text-xs"></i>
                        </button>
                    </form>
                    <!-- Kết quả tìm kiếm nhanh -->
                    <div id="searchResults" class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white border border-gray-200 rounded-xl shadow-xl z-50 max-h-80 overflow-y-auto"></div>
                </div>

                <!-- Nút giỏ hàng ở hàng trên -->
                <button id="cartOpenBtn" type="button" class="relative flex items-center gap-2 h-9 sm:h-10 px-3 sm:px-4 rounded-lg border border-gray-200 bg-brand-soft hover:bg-brand hover:text-white text-brand transition shrink-0">
                    <i class="fa-solid fa-cart-shopping text-sm sm:text-base"></i>
                    <span class="hidden sm:inline text-xs sm:text-sm font-semibold">Giỏ hàng</span>
                    <span id="cartCount" class="inline-flex items-center justify-center min-w-[20px] h-5 px-1.5 text-[11px] font-bold bg-brand-accent text-white rounded-full">0</span>
                </button>
            </div>
        </div>

        <!-- Hàng dưới (Máy tính): Thanh danh mục chữ nhỏ gọn, nằm trên 1 hàng, không xuống dòng tên danh mục -->
        <nav class="hidden lg:block bg-brand text-white w-full border-t border-brand-light/40">
            <div class="site-container">
                <ul class="flex flex-wrap items-center justify-center gap-x-1 xl:gap-x-2 gap-y-0.5 py-1.5 text-[11px] xl:text-[12px] font-semibold tracking-tight">
                    <li>
                        <a href="#trang-chu" class="nav-link-item px-2 py-1.5 rounded hover:bg-brand-light">Trang chủ</a>
                    </li>
                    <li>
                        <a href="#gioi-thieu" class="nav-link-item px-2 py-1.5 rounded hover:bg-brand-light">Giới thiệu</a>
                    </li>

                    <!-- Danh mục 1 -->
                    <li class="nav-dropdown">
                        <a href="#cat-cua-cong" class="nav-link-item px-2 py-1.5 rounded hover:bg-brand-light">
                            <span>Cửa &amp; Cổng Cơ Khí</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <ul class="nav-dropdown-menu absolute left-0 top-full w-64 bg-white text-gray-800 rounded-b-xl shadow-xl border border-gray-100 py-2 z-50 text-xs font-medium">
                            <li><a href="#cat-cua-cong" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand">Cửa cổng sắt nghệ thuật</a></li>
                            <li><a href="#cat-cua-cong" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand">Cửa đi sắt hộp, cửa kính khung thép</a></li>
                            <li><a href="#cat-cua-cong" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand">Cửa cuốn, cửa kéo</a></li>
                        </ul>
                    </li>

                    <!-- Danh mục 2 -->
                    <li class="nav-dropdown">
                        <a href="#cat-mai-che" class="nav-link-item px-2 py-1.5 rounded hover:bg-brand-light">
                            <span>Mái Che &amp; Khung Nhà Xưởng</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <ul class="nav-dropdown-menu absolute left-0 top-full w-72 bg-white text-gray-800 rounded-b-xl shadow-xl border border-gray-100 py-2 z-50 text-xs font-medium">
                            <li><a href="#cat-mai-che" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand">Mái hiên, mái vòm, mái bạt kéo</a></li>
                            <li><a href="#cat-mai-che" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand">Mái tôn chống nóng, mái kính lấy sáng khung sắt/thép</a></li>
                            <li><a href="#cat-mai-che" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand">Thi công nhà khung thép dân dụng, nhà tiền chế nhỏ</a></li>
                        </ul>
                    </li>

                    <!-- Danh mục 3 -->
                    <li class="nav-dropdown">
                        <a href="#cat-cau-thang" class="nav-link-item px-2 py-1.5 rounded hover:bg-brand-light">
                            <span>Cầu Thang &amp; Lan Can</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <ul class="nav-dropdown-menu absolute left-0 top-full w-72 bg-white text-gray-800 rounded-b-xl shadow-xl border border-gray-100 py-2 z-50 text-xs font-medium">
                            <li><a href="#cat-cau-thang" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand">Cầu thang sắt thoát hiểm, cầu thang xương cá</a></li>
                            <li><a href="#cat-cau-thang" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand">Lan can ban công sắt mỹ thuật, lan can kính tay vịn thép/inox</a></li>
                        </ul>
                    </li>

                    <!-- Danh mục 4 -->
                    <li class="nav-dropdown">
                        <a href="#cat-hang-rao" class="nav-link-item px-2 py-1.5 rounded hover:bg-brand-light">
                            <span>Hàng Rào &amp; Khung Bảo Vệ</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <ul class="nav-dropdown-menu absolute left-0 top-full w-72 bg-white text-gray-800 rounded-b-xl shadow-xl border border-gray-100 py-2 z-50 text-xs font-medium">
                            <li><a href="#cat-hang-rao" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand">Hàng rào sắt chống trộm, hàng rào nghệ thuật</a></li>
                            <li><a href="#cat-hang-rao" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand">Khung bảo vệ cửa sổ, chuồng cọp ban công</a></li>
                        </ul>
                    </li>

                    <!-- Danh mục 5 -->
                    <li class="nav-dropdown">
                        <a href="#cat-theo-yeu-cau" class="nav-link-item px-2 py-1.5 rounded hover:bg-brand-light">
                            <span>Cơ Khí Dân Dụng Theo Yêu Cầu</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <ul class="nav-dropdown-menu absolute right-0 top-full w-72 bg-white text-gray-800 rounded-b-xl shadow-xl border border-gray-100 py-2 z-50 text-xs font-medium">
                            <li><a href="#cat-theo-yeu-cau" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand">Gia công kệ sắt, bàn ghế khung sắt mặt gỗ, nội thất công nghiệp</a></li>
                            <li><a href="#cat-theo-yeu-cau" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand">Các hạng mục cơ khí đặc thù khác theo bản vẽ</a></li>
                        </ul>
                    </li>

                    <li><a href="#cong-trinh" class="nav-link-item px-2 py-1.5 rounded hover:bg-brand-light">Công trình</a></li>
                    <li><a href="#bao-gia" class="nav-link-item px-2 py-1.5 rounded hover:bg-brand-light">Báo giá</a></li>
                    <li><a href="#tin-tuc" class="nav-link-item px-2 py-1.5 rounded hover:bg-brand-light">Tin tức</a></li>
                    <li><a href="#lien-he" class="nav-link-item px-2 py-1.5 rounded hover:bg-brand-light">Liên hệ</a></li>
                </ul>
            </div>
        </nav>
    </header>

    <!-- =================================================================== -->
    <!-- MENU DI ĐỘNG (MOBILE OFF-CANVAS DRAWER)                             -->
    <!-- =================================================================== -->
    <div id="mobileMenuOverlay" class="fixed inset-0 bg-black/50 z-50 hidden"></div>
    <aside id="mobileMenuDrawer" class="fixed top-0 left-0 bottom-0 w-[85%] max-w-[320px] bg-white z-50 transform -translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
        <div class="flex items-center justify-between px-4 py-3 bg-brand text-white">
            <span class="font-bold text-sm uppercase tracking-wide">Danh mục Anh Automatic</span>
            <button id="mobileMenuClose" type="button" aria-label="Đóng menu" class="w-8 h-8 rounded-lg hover:bg-brand-light flex items-center justify-center">
                <i class="fa-solid fa-xmark text-lg"></i>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto p-3 space-y-1 text-sm">
            <a href="#trang-chu" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-brand-soft hover:text-brand">Trang chủ</a>
            <a href="#gioi-thieu" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-brand-soft hover:text-brand">Giới thiệu</a>

            <!-- Accordion 1 -->
            <div class="border border-gray-100 rounded-lg overflow-hidden">
                <button type="button" class="mobile-acc-btn w-full flex items-center justify-between px-3 py-2.5 font-semibold text-gray-800 bg-gray-50 hover:text-brand">
                    <span>Cửa &amp; Cổng Cơ Khí</span>
                    <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
                </button>
                <div class="hidden bg-white px-3 py-1.5 space-y-1 text-xs text-gray-600">
                    <a href="#cat-cua-cong" class="mobile-nav-link block py-1.5 hover:text-brand">• Cửa cổng sắt nghệ thuật</a>
                    <a href="#cat-cua-cong" class="mobile-nav-link block py-1.5 hover:text-brand">• Cửa đi sắt hộp, cửa kính khung thép</a>
                    <a href="#cat-cua-cong" class="mobile-nav-link block py-1.5 hover:text-brand">• Cửa cuốn, cửa kéo</a>
                </div>
            </div>

            <!-- Accordion 2 -->
            <div class="border border-gray-100 rounded-lg overflow-hidden">
                <button type="button" class="mobile-acc-btn w-full flex items-center justify-between px-3 py-2.5 font-semibold text-gray-800 bg-gray-50 hover:text-brand">
                    <span>Mái Che &amp; Khung Nhà Xưởng</span>
                    <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
                </button>
                <div class="hidden bg-white px-3 py-1.5 space-y-1 text-xs text-gray-600">
                    <a href="#cat-mai-che" class="mobile-nav-link block py-1.5 hover:text-brand">• Mái hiên, mái vòm, mái bạt kéo</a>
                    <a href="#cat-mai-che" class="mobile-nav-link block py-1.5 hover:text-brand">• Mái tôn chống nóng, mái kính lấy sáng</a>
                    <a href="#cat-mai-che" class="mobile-nav-link block py-1.5 hover:text-brand">• Thi công nhà khung thép dân dụng</a>
                </div>
            </div>

            <!-- Accordion 3 -->
            <div class="border border-gray-100 rounded-lg overflow-hidden">
                <button type="button" class="mobile-acc-btn w-full flex items-center justify-between px-3 py-2.5 font-semibold text-gray-800 bg-gray-50 hover:text-brand">
                    <span>Cầu Thang &amp; Lan Can</span>
                    <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
                </button>
                <div class="hidden bg-white px-3 py-1.5 space-y-1 text-xs text-gray-600">
                    <a href="#cat-cau-thang" class="mobile-nav-link block py-1.5 hover:text-brand">• Cầu thang sắt thoát hiểm, xương cá</a>
                    <a href="#cat-cau-thang" class="mobile-nav-link block py-1.5 hover:text-brand">• Lan can ban công sắt, kính tay vịn thép</a>
                </div>
            </div>

            <!-- Accordion 4 -->
            <div class="border border-gray-100 rounded-lg overflow-hidden">
                <button type="button" class="mobile-acc-btn w-full flex items-center justify-between px-3 py-2.5 font-semibold text-gray-800 bg-gray-50 hover:text-brand">
                    <span>Hàng Rào &amp; Khung Bảo Vệ</span>
                    <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
                </button>
                <div class="hidden bg-white px-3 py-1.5 space-y-1 text-xs text-gray-600">
                    <a href="#cat-hang-rao" class="mobile-nav-link block py-1.5 hover:text-brand">• Hàng rào sắt chống trộm, nghệ thuật</a>
                    <a href="#cat-hang-rao" class="mobile-nav-link block py-1.5 hover:text-brand">• Khung bảo vệ cửa sổ, chuồng cọp</a>
                </div>
            </div>

            <!-- Accordion 5 -->
            <div class="border border-gray-100 rounded-lg overflow-hidden">
                <button type="button" class="mobile-acc-btn w-full flex items-center justify-between px-3 py-2.5 font-semibold text-gray-800 bg-gray-50 hover:text-brand">
                    <span>Cơ Khí Dân Dụng Theo Yêu Cầu</span>
                    <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
                </button>
                <div class="hidden bg-white px-3 py-1.5 space-y-1 text-xs text-gray-600">
                    <a href="#cat-theo-yeu-cau" class="mobile-nav-link block py-1.5 hover:text-brand">• Kệ sắt, bàn ghế khung sắt mặt gỗ</a>
                    <a href="#cat-theo-yeu-cau" class="mobile-nav-link block py-1.5 hover:text-brand">• Gia công cơ khí theo bản vẽ kiến trúc</a>
                </div>
            </div>

            <a href="#cong-trinh" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-brand-soft hover:text-brand">Công trình Đà Nẵng</a>
            <a href="#bao-gia" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-brand-soft hover:text-brand">Báo giá</a>
            <a href="#tin-tuc" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-brand-soft hover:text-brand">Tin tức</a>
            <a href="#lien-he" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-brand-soft hover:text-brand">Liên hệ</a>
        </div>
        <div class="p-4 border-t border-gray-200 bg-brand-soft text-xs text-gray-700 space-y-1">
            <div class="font-bold text-brand">ANH AUTOMATIC - ĐÀ NẴNG</div>
            <div><i class="fa-solid fa-phone text-brand-accent mr-1.5"></i>0905.073.005</div>
            <div><i class="fa-solid fa-location-dot text-brand-accent mr-1.5"></i>Thành phố Đà Nẵng</div>
        </div>
    </aside>

    <!-- =================================================================== -->
    <!-- MAIN CONTENT                                                        -->
    <!-- =================================================================== -->
    <main id="trang-chu" class="w-full">

        <!-- =============================================================== -->
        <!-- UX BUILDER SECTION 1: 2 BANNER TỰ TRƯỢT KÍCH THƯỚC BẰNG NHAU    -->
        <!-- Chữ nằm gọn bên trong, cách xa viền, không mất chữ trên Mobile  -->
        <!-- =============================================================== -->
        <section class="site-container pt-3 pb-5 lg:pt-4 lg:pb-7">
            <div id="heroSlider" class="relative w-full overflow-hidden rounded-xl shadow-md bg-brand-dark">
                <div id="bannerTrack" class="banner-track">

                    <!-- SLIDE 1: Kích thước chuẩn đồng nhất -->
                    <div class="banner-slide relative min-h-[250px] sm:min-h-[340px] lg:min-h-[430px] flex items-center">
                        <!-- Ảnh nền công trình cửa cổng sắt nghệ thuật -->
                        <img
                            src="https://drive.google.com/thumbnail?id=1yQLMmEfLmMn1oeWYh097cYkVDc7hXmwz&sz=w1400"
                            data-gdrive="1yQLMmEfLmMn1oeWYh097cYkVDc7hXmwz"
                            alt="Cửa cổng sắt nghệ thuật Anh Automatic Đà Nẵng"
                            class="absolute inset-0 w-full h-full object-cover object-center"
                            onerror="handleDriveImgError(this, 'ANH+AUTOMATIC+BANNER+1')"
                        >
                        <!-- Lớp phủ tối tạo độ tương phản chữ rõ ràng -->
                        <div class="absolute inset-0 bg-gradient-to-r from-brand-dark/90 via-brand/75 to-brand-dark/50"></div>

                        <!-- Vùng nội dung chữ cách xa 4 viền banner -->
                        <div class="relative z-10 w-full px-10 py-8 sm:px-16 sm:py-12 lg:px-24 lg:py-16">
                            <div class="max-w-2xl space-y-2.5 sm:space-y-4 text-white">
                                <p class="text-[11px] sm:text-xs lg:text-sm font-semibold uppercase tracking-widest text-orange-300">
                                    Anh Automatic • Cơ Khí Xây Dựng Đà Nẵng
                                </p>
                                <h1 class="text-lg sm:text-3xl lg:text-4xl font-extrabold leading-snug sm:leading-tight">
                                    Cửa Cổng Sắt Nghệ Thuật &amp; Gia Công Cơ Khí Chuẩn Kỹ Thuật
                                </h1>
                                <p class="text-xs sm:text-sm lg:text-base text-gray-200 leading-relaxed max-w-xl">
                                    Thiết kế, sản xuất và lắp đặt trọn gói cửa cổng sắt, cửa kính khung thép, cầu thang, lan can bền đẹp theo yêu cầu tại Thành phố Đà Nẵng.
                                </p>
                                <div class="pt-1 sm:pt-2 flex flex-wrap gap-2.5">
                                    <a href="#form-bao-gia" class="inline-flex items-center gap-1.5 px-4 py-2 sm:px-5 sm:py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white text-xs sm:text-sm font-semibold shadow transition">
                                        <span>Nhận báo giá ngay</span>
                                        <i class="fa-solid fa-arrow-right text-[11px]"></i>
                                    </a>
                                    <a href="#cat-cua-cong" class="inline-flex items-center px-4 py-2 sm:px-5 sm:py-2.5 rounded-lg bg-white/15 hover:bg-white/25 border border-white/30 text-white text-xs sm:text-sm font-semibold transition">
                                        Xem sản phẩm
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- SLIDE 2: Kích thước chuẩn bằng tuyệt đối Slide 1 -->
                    <div class="banner-slide relative min-h-[250px] sm:min-h-[340px] lg:min-h-[430px] flex items-center">
                        <!-- Ảnh nền thi công nhà thép tiền chế Đà Nẵng -->
                        <img
                            src="https://drive.google.com/thumbnail?id=1bWMUAfw8sdcM8yeQpxa6OivI0eBCO8HX&sz=w1400"
                            data-gdrive="1bWMUAfw8sdcM8yeQpxa6OivI0eBCO8HX"
                            alt="Nhà thép tiền chế mái che Anh Automatic Đà Nẵng"
                            class="absolute inset-0 w-full h-full object-cover object-center"
                            onerror="handleDriveImgError(this, 'ANH+AUTOMATIC+BANNER+2')"
                        >
                        <div class="absolute inset-0 bg-gradient-to-r from-brand-dark/90 via-brand/75 to-brand-dark/50"></div>

                        <!-- Vùng nội dung chữ cách xa 4 viền banner -->
                        <div class="relative z-10 w-full px-10 py-8 sm:px-16 sm:py-12 lg:px-24 lg:py-16">
                            <div class="max-w-2xl space-y-2.5 sm:space-y-4 text-white">
                                <p class="text-[11px] sm:text-xs lg:text-sm font-semibold uppercase tracking-widest text-orange-300">
                                    Thi Công Trực Tiếp Tại Xưởng • Không Qua Trung Gian
                                </p>
                                <h2 class="text-lg sm:text-3xl lg:text-4xl font-extrabold leading-snug sm:leading-tight">
                                    Mái Che, Mái Tôn Chống Nóng &amp; Nhà Thép Tiền Chế Đà Nẵng
                                </h2>
                                <p class="text-xs sm:text-sm lg:text-base text-gray-200 leading-relaxed max-w-xl">
                                    Giải pháp kết cấu thép tối ưu chi phí cho nhà hàng, quán cafe, nhà phố và nhà xưởng dân dụng. Khảo sát tận nơi, bảo hành kết cấu dài lâu.
                                </p>
                                <div class="pt-1 sm:pt-2 flex flex-wrap gap-2.5">
                                    <a href="#cong-trinh" class="inline-flex items-center gap-1.5 px-4 py-2 sm:px-5 sm:py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white text-xs sm:text-sm font-semibold shadow transition">
                                        <span>Xem công trình thực tế</span>
                                        <i class="fa-solid fa-arrow-right text-[11px]"></i>
                                    </a>
                                    <a href="tel:0905073005" class="inline-flex items-center px-4 py-2 sm:px-5 sm:py-2.5 rounded-lg bg-white/15 hover:bg-white/25 border border-white/30 text-white text-xs sm:text-sm font-semibold transition">
                                        Tư vấn: 0905.073.005
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>

                </div>

                <!-- Nút điều hướng 2 bên banner gọn sát viền, không đè chữ -->
                <button id="prevBanner" type="button" aria-label="Banner trước" class="absolute left-2 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-9 sm:h-9 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition">
                    <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
                </button>
                <button id="nextBanner" type="button" aria-label="Banner tiếp theo" class="absolute right-2 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-9 sm:h-9 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition">
                    <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
                </button>

                <!-- Dấu chấm chuyển slide -->
                <div class="absolute bottom-2.5 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                    <button type="button" data-slide="0" aria-label="Slide 1" class="banner-dot w-6 h-2 rounded-full bg-white transition-all"></button>
                    <button type="button" data-slide="1" aria-label="Slide 2" class="banner-dot w-2 h-2 rounded-full bg-white/50 transition-all"></button>
                </div>
            </div>
        </section>

        <!-- =============================================================== -->
        <!-- UX BUILDER SECTION 2: GIỚI THIỆU NGẮN VỀ ANH AUTOMATIC          -->
        <!-- =============================================================== -->
        <section id="gioi-thieu" class="site-container py-6 lg:py-10">
            <div class="bg-brand-soft rounded-xl p-5 sm:p-8 border border-gray-200/80 grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-8 items-center">
                <div class="lg:col-span-7 space-y-3.5">
                    <h2 class="text-lg sm:text-2xl font-extrabold text-brand uppercase">Về Cơ Khí Anh Automatic</h2>
                    <p class="text-sm text-gray-700 leading-relaxed">
                        <strong>Anh Automatic (anhautomatic.com)</strong> là đơn vị chuyên thiết kế, gia công và thi công cơ khí dân dụng – công nghiệp tại <strong>Thành phố Đà Nẵng</strong>. Chúng tôi nhận thi công trực tiếp từ cửa cổng sắt nghệ thuật, cửa cuốn, mái hiên, mái tôn chống nóng, nhà thép tiền chế cho đến cầu thang, lan can, hàng rào và nội thất khung sắt theo bản vẽ.
                    </p>
                    <p class="text-sm text-gray-700 leading-relaxed">
                        Với xưởng gia công chủ động máy móc cùng đội ngũ thợ cơ khí lành nghề, Anh Automatic cam kết sử dụng vật tư đúng độ dày tiêu chuẩn, đường hàn sắc nét, sơn chống gỉ bền màu với khí hậu biển miền Trung và tiến độ bàn giao đúng hẹn.
                    </p>
                    <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 pt-2">
                        <div class="bg-white rounded-lg p-3 border border-gray-200 text-center">
                            <i class="fa-solid fa-ruler-combined text-brand text-lg mb-1"></i>
                            <div class="text-xs font-bold text-gray-800">Đo đạc tận nơi</div>
                        </div>
                        <div class="bg-white rounded-lg p-3 border border-gray-200 text-center">
                            <i class="fa-solid fa-industry text-brand text-lg mb-1"></i>
                            <div class="text-xs font-bold text-gray-800">Giá gốc tại xưởng</div>
                        </div>
                        <div class="bg-white rounded-lg p-3 border border-gray-200 text-center">
                            <i class="fa-solid fa-shield-halved text-brand text-lg mb-1"></i>
                            <div class="text-xs font-bold text-gray-800">Vật tư chuẩn ly</div>
                        </div>
                        <div class="bg-white rounded-lg p-3 border border-gray-200 text-center">
                            <i class="fa-solid fa-screwdriver-wrench text-brand text-lg mb-1"></i>
                            <div class="text-xs font-bold text-gray-800">Bảo hành tận tâm</div>
                        </div>
                    </div>
                </div>
                <div class="lg:col-span-5">
                    <div class="rounded-xl overflow-hidden shadow-sm border border-gray-200 aspect-[16/10] bg-white">
                        <img
                            src="https://drive.google.com/thumbnail?id=1vnHaHW4ajf3ypCTwAz5WpDGBfQGidnup&sz=w900"
                            data-gdrive="1vnHaHW4ajf3ypCTwAz5WpDGBfQGidnup"
                            alt="Thi công cơ khí Anh Automatic tại Đà Nẵng"
                            class="w-full h-full object-cover"
                            onerror="handleDriveImgError(this, 'CO+KHI+ANH+AUTOMATIC')"
                        >
                    </div>
                </div>
            </div>
        </section>

        <!-- =============================================================== -->
        <!-- UX BUILDER SECTION 3: 5 DANH MỤC SẢN PHẨM CHỦ LỰC               -->
        <!-- Điện thoại: 2 cột | Máy tính: 4 cột | Giảm giá % góc trên trái  -->
        <!-- =============================================================== -->
        <div id="productSectionsContainer" class="site-container space-y-10 lg:space-y-12 py-4">
            <!-- Nội dung 5 danh mục sản phẩm sẽ được render tự động chuẩn xác bằng JavaScript -->
        </div>

        <!-- =============================================================== -->
        <!-- UX BUILDER SECTION 4: DỰ ÁN TIÊU BIỂU TẠI ĐÀ NẴNG               -->
        <!-- =============================================================== -->
        <section id="cong-trinh" class="bg-brand-soft py-10 lg:py-12 mt-8 border-y border-gray-200/80">
            <div class="site-container">
                <div class="flatsome-heading">
                    <h2 class="text-base sm:text-xl font-extrabold text-brand uppercase">Công Trình Đã Thi Công Tại Đà Nẵng</h2>
                    <a href="#form-bao-gia" class="text-xs sm:text-sm font-semibold text-brand-accent hover:underline shrink-0">Đặt lịch khảo sát &rarr;</a>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 lg:gap-5">
                    <!-- Dự án 1 -->
                    <article class="bg-white rounded-xl overflow-hidden border border-gray-200 shadow-sm hover:shadow-md transition flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-gray-100">
                            <img
                                src="https://drive.google.com/thumbnail?id=1bWMUAfw8sdcM8yeQpxa6OivI0eBCO8HX&sz=w900"
                                data-gdrive="1bWMUAfw8sdcM8yeQpxa6OivI0eBCO8HX"
                                alt="Nhà Thép Tiền Chế Cho Nhà Hàng, Quán Cafe Đà Nẵng"
                                class="w-full h-full object-cover hover:scale-105 transition duration-500"
                                onerror="handleDriveImgError(this, 'Nha+Thep+Tien+Che')"
                            >
                        </div>
                        <div class="p-4 flex-1 flex flex-col">
                            <div class="text-[11px] font-semibold text-brand-accent mb-1"><i class="fa-solid fa-location-dot mr-1"></i>Đà Nẵng</div>
                            <h3 class="text-sm font-bold text-gray-900 leading-snug mb-2">Nhà Thép Tiền Chế Cho Nhà Hàng, Quán Cafe</h3>
                            <p class="text-xs text-gray-600 leading-relaxed flex-1">Thi công trọn gói kết cấu khung thép hình chữ I, sàn deck chịu lực và hệ mái thông thoáng giúp tối ưu thời gian khai trương.</p>
                        </div>
                    </article>

                    <!-- Dự án 2 -->
                    <article class="bg-white rounded-xl overflow-hidden border border-gray-200 shadow-sm hover:shadow-md transition flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-gray-100">
                            <img
                                src="https://drive.google.com/thumbnail?id=155nmh-RIM23KN49B03gHr4rgz9HUROuZ&sz=w900"
                                data-gdrive="155nmh-RIM23KN49B03gHr4rgz9HUROuZ"
                                alt="Thi công mái hiên nhà phố Đà Nẵng"
                                class="w-full h-full object-cover hover:scale-105 transition duration-500"
                                onerror="handleDriveImgError(this, 'Thi+Cong+Mai+Hien')"
                            >
                        </div>
                        <div class="p-4 flex-1 flex flex-col">
                            <div class="text-[11px] font-semibold text-brand-accent mb-1"><i class="fa-solid fa-location-dot mr-1"></i>Đà Nẵng</div>
                            <h3 class="text-sm font-bold text-gray-900 leading-snug mb-2">Thi Công Mái Hiên Nhà Phố</h3>
                            <p class="text-xs text-gray-600 leading-relaxed flex-1">Hệ khung sắt hộp mạ kẽm sơn tĩnh điện kết hợp tấm lợp che nắng mưa bền bỉ, giữ nguyên thẩm mỹ mặt tiền nhà phố hiện đại.</p>
                        </div>
                    </article>

                    <!-- Dự án 3 -->
                    <article class="bg-white rounded-xl overflow-hidden border border-gray-200 shadow-sm hover:shadow-md transition flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-gray-100">
                            <img
                                src="https://drive.google.com/thumbnail?id=1CHJ-ykyrYvZTBD0K5igXwrhGhmxxpFy0&sz=w900"
                                data-gdrive="1CHJ-ykyrYvZTBD0K5igXwrhGhmxxpFy0"
                                alt="Thi công đóng tôn chống thấm Đà Nẵng"
                                class="w-full h-full object-cover hover:scale-105 transition duration-500"
                                onerror="handleDriveImgError(this, 'Dong+Ton+Chong+Tham')"
                            >
                        </div>
                        <div class="p-4 flex-1 flex flex-col">
                            <div class="text-[11px] font-semibold text-brand-accent mb-1"><i class="fa-solid fa-location-dot mr-1"></i>Đà Nẵng</div>
                            <h3 class="text-sm font-bold text-gray-900 leading-snug mb-2">Thi Công Đóng Tôn Chống Thấm</h3>
                            <p class="text-xs text-gray-600 leading-relaxed flex-1">Bắn tôn vách chống thấm tường nhà liền kề chịu gió bão Đà Nẵng, xử lý kín khít mí nối bằng keo silicone chuyên dụng ngoài trời.</p>
                        </div>
                    </article>

                    <!-- Dự án 4 -->
                    <article class="bg-white rounded-xl overflow-hidden border border-gray-200 shadow-sm hover:shadow-md transition flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-gray-100">
                            <img
                                src="https://drive.google.com/thumbnail?id=1h5w6T6OysOgf0zCzjgbGemX5mAMXGqEW&sz=w900"
                                data-gdrive="1h5w6T6OysOgf0zCzjgbGemX5mAMXGqEW"
                                alt="Thi công cầu thang sắt Đà Nẵng"
                                class="w-full h-full object-cover hover:scale-105 transition duration-500"
                                onerror="handleDriveImgError(this, 'Thi+Cong+Cau+Thang+Sat')"
                            >
                        </div>
                        <div class="p-4 flex-1 flex flex-col">
                            <div class="text-[11px] font-semibold text-brand-accent mb-1"><i class="fa-solid fa-location-dot mr-1"></i>Đà Nẵng</div>
                            <h3 class="text-sm font-bold text-gray-900 leading-snug mb-2">Thi Công Cầu Thang Sắt</h3>
                            <p class="text-xs text-gray-600 leading-relaxed flex-1">Gia công cầu thang sắt xương cá và cầu thang thoát hiểm chắc chắn, mối hàn mài phẳng thẩm mỹ, tải trọng an toàn tuyệt đối.</p>
                        </div>
                    </article>
                </div>
            </div>
        </section>

        <!-- =============================================================== -->
        <!-- UX BUILDER SECTION 5: BẢNG BÁO GIÁ THAM KHẢO TẠI ĐÀ NẴNG        -->
        <!-- =============================================================== -->
        <section id="bao-gia" class="site-container py-10 lg:py-12">
            <div class="flatsome-heading">
                <h2 class="text-base sm:text-xl font-extrabold text-brand uppercase">Bảng Báo Giá Cơ Khí Tham Khảo Tại Đà Nẵng</h2>
                <a href="#form-bao-gia" class="text-xs sm:text-sm font-semibold text-brand-accent hover:underline shrink-0">Nhận báo giá chi tiết &rarr;</a>
            </div>

            <div class="overflow-x-auto rounded-xl border border-gray-200 shadow-sm">
                <table class="w-full text-left border-collapse text-xs sm:text-sm">
                    <thead>
                        <tr class="bg-brand text-white">
                            <th class="py-3 px-3 sm:px-4 font-semibold">Hạng mục thi công</th>
                            <th class="py-3 px-3 sm:px-4 font-semibold">Quy cách vật tư tiêu chuẩn</th>
                            <th class="py-3 px-3 sm:px-4 font-semibold text-right whitespace-nowrap">Đơn giá tham khảo</th>
                        </tr>
                    </thead>
                    <tbody class="divide-y divide-gray-200 bg-white">
                        <tr class="hover:bg-brand-soft/60">
                            <td class="py-3 px-3 sm:px-4 font-semibold text-gray-900">Cửa cổng sắt hộp mạ kẽm / CNC</td>
                            <td class="py-3 px-3 sm:px-4 text-gray-600">Khung sắt hộp 40x80 dày 1.4mm, sơn chống gỉ 2 lớp hoặc sơn tĩnh điện</td>
                            <td class="py-3 px-3 sm:px-4 text-right font-bold text-brand-accent whitespace-nowrap">1.150.000đ - 1.650.000đ / m²</td>
                        </tr>
                        <tr class="hover:bg-brand-soft/60">
                            <td class="py-3 px-3 sm:px-4 font-semibold text-gray-900">Cửa đi sắt hộp, cửa kính khung thép</td>
                            <td class="py-3 px-3 sm:px-4 text-gray-600">Sắt hộp 30x60 / 40x80 dày 1.4mm, kính cường lực 8mm - 10mm</td>
                            <td class="py-3 px-3 sm:px-4 text-right font-bold text-brand-accent whitespace-nowrap">1.050.000đ - 1.450.000đ / m²</td>
                        </tr>
                        <tr class="hover:bg-brand-soft/60">
                            <td class="py-3 px-3 sm:px-4 font-semibold text-gray-900">Mái tôn chống nóng PU / Mái hiên</td>
                            <td class="py-3 px-3 sm:px-4 text-gray-600">Khung kèo sắt hộp mạ kẽm, tôn lạnh cách nhiệt Hoa Sen / Đông Á 0.45mm</td>
                            <td class="py-3 px-3 sm:px-4 text-right font-bold text-brand-accent whitespace-nowrap">380.000đ - 560.000đ / m²</td>
                        </tr>
                        <tr class="hover:bg-brand-soft/60">
                            <td class="py-3 px-3 sm:px-4 font-semibold text-gray-900">Thi công nhà thép tiền chế dân dụng</td>
                            <td class="py-3 px-3 sm:px-4 text-gray-600">Cột kèo thép hình I/H, xà gồ C mạ kẽm thi công trọn gói theo bản vẽ</td>
                            <td class="py-3 px-3 sm:px-4 text-right font-bold text-brand-accent whitespace-nowrap">1.450.000đ - 1.850.000đ / m²</td>
                        </tr>
                        <tr class="hover:bg-brand-soft/60">
                            <td class="py-3 px-3 sm:px-4 font-semibold text-gray-900">Cầu thang sắt xương cá / Lan can</td>
                            <td class="py-3 px-3 sm:px-4 text-gray-600">Thép tấm CNC dày 8-10mm hoặc hộp 40x80, tay vịn sắt/inox/gỗ</td>
                            <td class="py-3 px-3 sm:px-4 text-right font-bold text-brand-accent whitespace-nowrap">850.000đ - 1.900.000đ / md</td>
                        </tr>
                        <tr class="hover:bg-brand-soft/60">
                            <td class="py-3 px-3 sm:px-4 font-semibold text-gray-900">Hàng rào sắt &amp; Khung bảo vệ cửa sổ</td>
                            <td class="py-3 px-3 sm:px-4 text-gray-600">Sắt hộp vuông 14x14, 20x20 dày 1.2mm - 1.4mm sơn hoàn thiện</td>
                            <td class="py-3 px-3 sm:px-4 text-right font-bold text-brand-accent whitespace-nowrap">420.000đ - 850.000đ / m²</td>
                        </tr>
                    </tbody>
                </table>
            </div>
            <p class="text-xs text-gray-500 mt-2.5">* Ghi chú: Đơn giá trên mang tính chất tham khảo và có thể ưu đãi tốt hơn tùy diện tích thi công thực tế. Liên hệ <strong>0905.073.005</strong> để nhận khảo sát miễn phí tại Đà Nẵng.</p>
        </section>

        <!-- =============================================================== -->
        <!-- UX BUILDER SECTION 6: DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ -->
        <!-- =============================================================== -->
        <section id="tin-tuc" class="bg-brand-soft py-10 lg:py-12 border-t border-gray-200/80">
            <div class="site-container">
                <div class="flatsome-heading">
                    <h2 class="text-base sm:text-xl font-extrabold text-brand uppercase">Tin Tức &amp; Bài Viết Cơ Khí</h2>
                    <div class="hidden sm:flex items-center gap-1.5" id="articleCategoryTabs">
                        <button type="button" data-cat="all" class="article-tab px-3 py-1 rounded-md text-xs font-semibold bg-brand text-white transition">Tất cả</button>
                        <button type="button" data-cat="cong-trinh" class="article-tab px-3 py-1 rounded-md text-xs font-semibold bg-white text-gray-700 border border-gray-200 hover:border-brand transition">Công trình</button>
                        <button type="button" data-cat="ky-thuat" class="article-tab px-3 py-1 rounded-md text-xs font-semibold bg-white text-gray-700 border border-gray-200 hover:border-brand transition">Kinh nghiệm kỹ thuật</button>
                    </div>
                </div>

                <!-- Danh mục bài viết mobile -->
                <div class="flex sm:hidden items-center gap-1.5 mb-4 overflow-x-auto pb-1">
                    <button type="button" data-cat="all" class="article-tab px-3 py-1.5 rounded-md text-xs font-semibold bg-brand text-white whitespace-nowrap">Tất cả</button>
                    <button type="button" data-cat="cong-trinh" class="article-tab px-3 py-1.5 rounded-md text-xs font-semibold bg-white text-gray-700 border border-gray-200 whitespace-nowrap">Công trình</button>
                    <button type="button" data-cat="ky-thuat" class="article-tab px-3 py-1.5 rounded-md text-xs font-semibold bg-white text-gray-700 border border-gray-200 whitespace-nowrap">Kinh nghiệm kỹ thuật</button>
                </div>

                <!-- Lưới 3 bài viết với 3 ảnh bài viết thực tế của Anh Automatic -->
                <div id="articlesGrid" class="grid grid-cols-1 md:grid-cols-3 gap-5">
                    <!-- Được render bằng JavaScript từ dữ liệu bài viết -->
                </div>
            </div>
        </section>

        <!-- =============================================================== -->
        <!-- UX BUILDER SECTION 7: FORM YÊU CẦU VÀ BÁO GIÁ TRANG CHỦ         -->
        <!-- =============================================================== -->
        <section id="form-bao-gia" class="site-container py-10 lg:py-12">
            <div class="bg-white rounded-xl border border-gray-200 shadow-sm overflow-hidden grid grid-cols-1 lg:grid-cols-12">
                <!-- Cột trái: Thông tin tư vấn trực tiếp -->
                <div class="lg:col-span-5 bg-brand text-white p-6 sm:p-8 flex flex-col justify-between space-y-6">
                    <div class="space-y-3">
                        <h2 class="text-lg sm:text-2xl font-extrabold uppercase leading-snug">Gửi Yêu Cầu &amp; Nhận Báo Giá Nhanh</h2>
                        <p class="text-xs sm:text-sm text-gray-200 leading-relaxed">
                            Quý khách cần báo giá thi công cửa cổng, mái tôn, nhà thép tiền chế hay gia công cơ khí theo bản vẽ tại Đà Nẵng? Hãy để lại thông tin, kỹ thuật viên Anh Automatic sẽ liên hệ tư vấn và khảo sát miễn phí ngay trong ngày.
                        </p>
                    </div>
                    <div class="space-y-3 text-xs sm:text-sm border-t border-white/15 pt-5">
                        <div class="flex items-start gap-3">
                            <i class="fa-solid fa-phone-volume text-orange-300 mt-0.5"></i>
                            <div>
                                <div class="text-gray-300 text-xs">Hotline / Zalo kỹ thuật:</div>
                                <a href="tel:0905073005" class="text-base font-bold text-white hover:text-orange-300">0905.073.005</a>
                            </div>
                        </div>
                        <div class="flex items-start gap-3">
                            <i class="fa-solid fa-location-dot text-orange-300 mt-0.5"></i>
                            <div>
                                <div class="text-gray-300 text-xs">Khu vực thi công:</div>
                                <div class="font-semibold">Thành phố Đà Nẵng &amp; các khu vực lân cận</div>
                            </div>
                        </div>
                        <div class="flex items-start gap-3">
                            <i class="fa-solid fa-globe text-orange-300 mt-0.5"></i>
                            <div>
                                <div class="text-gray-300 text-xs">Website chính thức:</div>
                                <div class="font-semibold">anhautomatic.com</div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Cột phải: Form nhập thông tin báo giá -->
                <div class="lg:col-span-7 p-6 sm:p-8">
                    <form id="quoteForm" class="space-y-4">
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label for="qName" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
                                <input id="qName" type="text" required placeholder="Nhập họ tên của bạn" class="w-full h-10 px-3.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand">
                            </div>
                            <div>
                                <label for="qPhone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                                <input id="qPhone" type="tel" required placeholder="Ví dụ: 0905.xxx.xxx" class="w-full h-10 px-3.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand">
                            </div>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label for="qCategory" class="block text-xs font-semibold text-gray-700 mb-1">Hạng mục cần thi công</label>
                                <select id="qCategory" class="w-full h-10 px-3 text-sm border border-gray-300 rounded-lg bg-white focus:outline-none focus:border-brand">
                                    <option value="Cửa & Cổng Cơ Khí">Cửa &amp; Cổng Cơ Khí</option>
                                    <option value="Mái Che & Khung Nhà Xưởng">Mái Che &amp; Khung Nhà Xưởng</option>
                                    <option value="Cầu Thang & Lan Can">Cầu Thang &amp; Lan Can</option>
                                    <option value="Hàng Rào & Khung Bảo Vệ">Hàng Rào &amp; Khung Bảo Vệ</option>
                                    <option value="Cơ Khí Dân Dụng Theo Yêu Cầu">Cơ Khí Dân Dụng Theo Yêu Cầu</option>
                                    <option value="Nhà Thép Tiền Chế Đà Nẵng">Nhà Thép Tiền Chế Đà Nẵng</option>
                                </select>
                            </div>
                            <div>
                                <label for="qAddress" class="block text-xs font-semibold text-gray-700 mb-1">Địa điểm công trình</label>
                                <input id="qAddress" type="text" placeholder="Quận/Huyện tại Đà Nẵng" class="w-full h-10 px-3.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand">
                            </div>
                        </div>

                        <div>
                            <label for="qNote" class="block text-xs font-semibold text-gray-700 mb-1">Yêu cầu chi tiết (kích thước dự kiến, mẫu mã...)</label>
                            <textarea id="qNote" rows="3" placeholder="Mô tả nhu cầu thi công của bạn để nhận báo giá chính xác nhất..." class="w-full p-3 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand"></textarea>
                        </div>

                        <div id="quoteSuccessBox" class="hidden p-3.5 rounded-lg bg-green-50 border border-green-200 text-green-800 text-xs sm:text-sm font-medium">
                            <i class="fa-solid fa-circle-check mr-1.5 text-green-600"></i>
                            Cảm ơn bạn đã gửi yêu cầu! Anh Automatic đã tiếp nhận và sẽ gọi lại tư vấn báo giá trong thời gian sớm nhất.
                        </div>

                        <button type="submit" class="w-full sm:w-auto px-6 py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white text-sm font-bold shadow transition">
                            <i class="fa-solid fa-paper-plane mr-1.5"></i>Gửi Yêu Cầu Báo Giá
                        </button>
                    </form>
                </div>
            </div>
        </section>

        <!-- =============================================================== -->
        <!-- UX BUILDER SECTION 8: BẢN ĐỒ GOOGLE MAPS & FANPAGE TRANG CHỦ    -->
        <!-- =============================================================== -->
        <section id="lien-he" class="bg-brand-soft py-10 lg:py-12 border-t border-gray-200/80">
            <div class="site-container">
                <div class="flatsome-heading">
                    <h2 class="text-base sm:text-xl font-extrabold text-brand uppercase">Bản Đồ Chỉ Đường &amp; Kết Nối Fanpage</h2>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
                    <!-- Cột 1: Bản đồ Google Map Thành phố Đà Nẵng hiển thị trực tiếp ngoài trang chủ -->
                    <div class="lg:col-span-7 bg-white rounded-xl border border-gray-200 shadow-sm overflow-hidden flex flex-col">
                        <div class="px-4 py-3 border-b border-gray-100 flex items-center justify-between">
                            <div class="text-xs sm:text-sm font-bold text-brand">
                                <i class="fa-solid fa-map-location-dot text-brand-accent mr-1.5"></i>Vị Trí Cơ Khí Anh Automatic - Thành Phố Đà Nẵng
                            </div>
                            <a href="https://maps.google.com/?q=Da+Nang,+Vietnam" target="_blank" rel="noopener noreferrer" class="text-xs font-semibold text-brand hover:underline whitespace-nowrap">Mở bản đồ lớn</a>
                        </div>
                        <div class="w-full h-[280px] sm:h-[320px] flex-1 bg-gray-100">
                            <iframe
                                title="Bản đồ Anh Automatic Thành phố Đà Nẵng"
                                src="https://maps.google.com/maps?q=Th%C3%A0nh+ph%E1%BB%91+%C4%90%C3%A0+N%E1%BA%B5ng,+Vi%E1%BB%87t+Nam&t=&z=13&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full border-0"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade"
                            ></iframe>
                        </div>
                    </div>

                    <!-- Cột 2: Fanpage Facebook hiển thị trực tiếp ngoài trang chủ -->
                    <div class="lg:col-span-5 bg-white rounded-xl border border-gray-200 shadow-sm overflow-hidden flex flex-col">
                        <div class="px-4 py-3 border-b border-gray-100 flex items-center justify-between">
                            <div class="text-xs sm:text-sm font-bold text-brand">
                                <i class="fa-brands fa-facebook text-[#1877F2] mr-1.5"></i>Fanpage Facebook Anh Automatic
                            </div>
                            <a href="https://www.facebook.com/" target="_blank" rel="noopener noreferrer" class="text-xs font-semibold text-[#1877F2] hover:underline whitespace-nowrap">Xem trang</a>
                        </div>

                        <!-- Khung hiển thị Fanpage tương thích mọi trình duyệt & UX Builder -->
                        <div class="p-4 flex-1 flex flex-col justify-between space-y-4">
                            <div class="relative rounded-lg overflow-hidden border border-gray-200">
                                <!-- Ảnh bìa Fanpage -->
                                <div class="h-32 w-full relative bg-brand-dark">
                                    <img
                                        src="https://drive.google.com/thumbnail?id=1bWMUAfw8sdcM8yeQpxa6OivI0eBCO8HX&sz=w800"
                                        data-gdrive="1bWMUAfw8sdcM8yeQpxa6OivI0eBCO8HX"
                                        alt="Ảnh bìa Fanpage Anh Automatic"
                                        class="w-full h-full object-cover opacity-80"
                                        onerror="handleDriveImgError(this, 'FANPAGE+ANH+AUTOMATIC')"
                                    >
                                    <div class="absolute inset-0 bg-gradient-to-t from-black/75 via-black/25 to-transparent"></div>
                                    <div class="absolute bottom-2.5 left-3 right-3 flex items-center gap-3">
                                        <img
                                            src="https://drive.google.com/thumbnail?id=1hBO_DcwvDkTUTuiY4mh6oUhlYPPhsVcq&sz=w300"
                                            data-gdrive="1hBO_DcwvDkTUTuiY4mh6oUhlYPPhsVcq"
                                            alt="Avatar Fanpage Anh Automatic"
                                            class="w-12 h-12 rounded-lg bg-white p-1 object-contain border border-white shadow shrink-0"
                                            onerror="handleDriveImgError(this, 'LOGO')"
                                        >
                                        <div class="text-white min-w-0">
                                            <div class="text-sm font-bold truncate">Anh Automatic - Cơ Khí Đà Nẵng</div>
                                            <div class="text-[11px] text-gray-200">Cơ khí xây dựng • 0905.073.005</div>
                                        </div>
                                    </div>
                                </div>
                                <div class="p-3 bg-gray-50 flex items-center justify-between gap-2">
                                    <a href="https://www.facebook.com/" target="_blank" rel="noopener noreferrer" class="flex-1 inline-flex items-center justify-center gap-1.5 py-2 px-3 rounded-md bg-[#1877F2] hover:bg-[#1465CC] text-white text-xs font-semibold transition">
                                        <i class="fa-solid fa-thumbs-up"></i>
                                        <span>Thích Trang</span>
                                    </a>
                                    <a href="https://www.facebook.com/" target="_blank" rel="noopener noreferrer" class="flex-1 inline-flex items-center justify-center gap-1.5 py-2 px-3 rounded-md bg-white hover:bg-gray-100 text-gray-800 border border-gray-300 text-xs font-semibold transition">
                                        <i class="fa-brands fa-facebook-messenger text-[#1877F2]"></i>
                                        <span>Nhắn tin</span>
                                    </a>
                                </div>
                            </div>

                            <!-- Tin nổi bật mới nhất trên Fanpage -->
                            <div class="rounded-lg border border-gray-200 p-3 bg-white space-y-1.5 text-xs text-gray-600">
                                <div class="font-bold text-gray-800">Cập nhật tiến độ thi công hàng ngày tại Đà Nẵng</div>
                                <p class="leading-relaxed">Theo dõi Fanpage Anh Automatic để xem thêm hình ảnh nghiệm thu thực tế các công trình cửa cổng sắt nghệ thuật, mái hiên, nhà thép tiền chế và nhận ưu đãi giảm giá thi công trọn gói.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- =================================================================== -->
    <!-- UX BUILDER FOOTER: 4 CỘT CHUẨN FLATSOME                             -->
    <!-- =================================================================== -->
    <footer class="bg-brand-dark text-gray-300 pt-10 pb-6 border-t-4 border-brand-accent w-full">
        <div class="site-container">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8 pb-8 border-b border-white/10">
                <!-- Cột 1: Thông tin thương hiệu -->
                <div class="space-y-3">
                    <div class="inline-flex items-center gap-2.5 bg-white px-3 py-1.5 rounded-lg">
                        <img
                            src="https://drive.google.com/thumbnail?id=1hBO_DcwvDkTUTuiY4mh6oUhlYPPhsVcq&sz=w400"
                            data-gdrive="1hBO_DcwvDkTUTuiY4mh6oUhlYPPhsVcq"
                            alt="Logo Anh Automatic Footer"
                            class="h-8 w-auto object-contain"
                            onerror="handleDriveImgError(this, 'ANH+AUTOMATIC')"
                        >
                        <span class="text-xs font-extrabold text-brand uppercase">ANH AUTOMATIC</span>
                    </div>
                    <p class="text-xs leading-relaxed text-gray-300">
                        Chuyên gia công cơ khí dân dụng &amp; công nghiệp tại Đà Nẵng: Cửa cổng sắt nghệ thuật, mái tôn chống nóng, nhà thép tiền chế, cầu thang, lan can và gia công theo bản vẽ.
                    </p>
                    <ul class="space-y-1.5 text-xs">
                        <li><i class="fa-solid fa-location-dot text-orange-400 w-4"></i> Địa chỉ: Thành phố Đà Nẵng</li>
                        <li><i class="fa-solid fa-phone text-orange-400 w-4"></i> Hotline / Zalo: <a href="tel:0905073005" class="text-white font-bold hover:text-orange-300">0905.073.005</a></li>
                        <li><i class="fa-solid fa-globe text-orange-400 w-4"></i> Website: anhautomatic.com</li>
                    </ul>
                </div>

                <!-- Cột 2: Danh mục sản phẩm -->
                <div>
                    <h3 class="text-sm font-bold text-white uppercase mb-3">Danh Mục Sản Phẩm</h3>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#cat-cua-cong" class="hover:text-white transition">Cửa &amp; Cổng Cơ Khí</a></li>
                        <li><a href="#cat-mai-che" class="hover:text-white transition">Mái Che &amp; Khung Nhà Xưởng</a></li>
                        <li><a href="#cat-cau-thang" class="hover:text-white transition">Cầu Thang &amp; Lan Can</a></li>
                        <li><a href="#cat-hang-rao" class="hover:text-white transition">Hàng Rào &amp; Khung Bảo Vệ</a></li>
                        <li><a href="#cat-theo-yeu-cau" class="hover:text-white transition">Cơ Khí Dân Dụng Theo Yêu Cầu</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Liên kết nhanh -->
                <div>
                    <h3 class="text-sm font-bold text-white uppercase mb-3">Thông Tin &amp; Dịch Vụ</h3>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#gioi-thieu" class="hover:text-white transition">Giới thiệu Anh Automatic</a></li>
                        <li><a href="#cong-trinh" class="hover:text-white transition">Công trình thực tế tại Đà Nẵng</a></li>
                        <li><a href="#bao-gia" class="hover:text-white transition">Bảng báo giá cơ khí</a></li>
                        <li><a href="#tin-tuc" class="hover:text-white transition">Tin tức &amp; kinh nghiệm thi công</a></li>
                        <li><a href="#form-bao-gia" class="hover:text-white transition">Đăng ký khảo sát &amp; báo giá</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Giờ làm việc & Kết nối -->
                <div>
                    <h3 class="text-sm font-bold text-white uppercase mb-3">Hỗ Trợ Khách Hàng</h3>
                    <p class="text-xs text-gray-300 leading-relaxed mb-3">
                        Thời gian làm việc: 07:30 - 18:00 (Thứ 2 đến Chủ Nhật). Tư vấn báo giá qua Zalo &amp; Hotline 24/7.
                    </p>
                    <div class="flex items-center gap-2.5">
                        <a href="tel:0905073005" class="w-9 h-9 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white flex items-center justify-center transition" aria-label="Gọi Hotline">
                            <i class="fa-solid fa-phone text-sm"></i>
                        </a>
                        <a href="https://zalo.me/0905073005" target="_blank" rel="noopener noreferrer" class="w-9 h-9 rounded-lg bg-[#0068FF] hover:bg-[#0055D4] text-white flex items-center justify-center text-xs font-extrabold transition" aria-label="Chat Zalo">
                            Zalo
                        </a>
                        <a href="https://www.facebook.com/" target="_blank" rel="noopener noreferrer" class="w-9 h-9 rounded-lg bg-[#1877F2] hover:bg-[#1465CC] text-white flex items-center justify-center transition" aria-label="Fanpage Facebook">
                            <i class="fa-brands fa-facebook-f text-sm"></i>
                        </a>
                    </div>
                </div>
            </div>

            <div class="pt-5 text-center text-xs text-gray-400">
                Bản quyền &copy; 2026 <strong>Anh Automatic (anhautomatic.com)</strong> - Cơ Khí Dân Dụng &amp; Công Nghiệp Đà Nẵng.
            </div>
        </div>
    </footer>

    <!-- =================================================================== -->
    <!-- CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (MOBILE & PC)      -->
    <!-- =================================================================== -->
    <div class="fixed right-3 sm:right-5 bottom-4 sm:bottom-6 z-40 flex flex-col items-end gap-2.5">
        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/" target="_blank" rel="noopener noreferrer" aria-label="Facebook Anh Automatic"
           class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#1360C7] text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition">
            <i class="fa-brands fa-facebook-f w-5 h-5 flex items-center justify-center text-sm sm:text-base"></i>
            <span class="hidden sm:inline text-xs font-bold pr-1">Facebook</span>
        </a>

        <!-- Nút Zalo -->
        <a href="https://zalo.me/0905073005" target="_blank" rel="noopener noreferrer" aria-label="Zalo Anh Automatic"
           class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0053CC] text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition">
            <span class="w-5 h-5 flex items-center justify-center text-[11px] font-black leading-none border border-white/80 rounded-full">Z</span>
            <span class="hidden sm:inline text-xs font-bold pr-1">Chat Zalo</span>
        </a>

        <!-- Nút Hotline nổi bật -->
        <a href="tel:0905073005" aria-label="Gọi Hotline 0905.073.005"
           class="hotline-pulse flex items-center gap-2 bg-brand-accent hover:bg-brand-accentHover text-white rounded-full shadow-xl px-3.5 py-2.5 sm:px-4 sm:py-3 transition">
            <i class="fa-solid fa-phone-volume text-sm sm:text-base"></i>
            <span class="text-xs sm:text-sm font-extrabold tracking-tight">0905.073.005</span>
        </a>
    </div>

    <!-- =================================================================== -->
    <!-- NGĂN KÉO GIỎ HÀNG (CART DRAWER)                                     -->
    <!-- =================================================================== -->
    <div id="cartOverlay" class="fixed inset-0 bg-black/50 z-50 hidden"></div>
    <aside id="cartDrawer" class="fixed top-0 right-0 bottom-0 w-[90%] max-w-[380px] bg-white z-50 transform translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
        <div class="flex items-center justify-between px-4 py-3.5 bg-brand text-white">
            <div class="font-bold text-sm uppercase"><i class="fa-solid fa-cart-shopping mr-2"></i>Giỏ hàng của bạn</div>
            <button id="cartCloseBtn" type="button" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-lg hover:bg-brand-light flex items-center justify-center">
                <i class="fa-solid fa-xmark text-lg"></i>
            </button>
        </div>

        <div id="cartItemsList" class="flex-1 overflow-y-auto p-4 space-y-3">
            <!-- Sản phẩm trong giỏ render tại đây -->
        </div>

        <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="font-semibold text-gray-700">Tạm tính ước lượng:</span>
                <span id="cartTotalPrice" class="text-base font-extrabold text-brand-accent">0đ</span>
            </div>
            <button id="cartCheckoutBtn" type="button" class="w-full py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white text-sm font-bold shadow transition">
                Gửi Yêu Cầu Đặt Thi Công
            </button>
        </div>
    </aside>

    <!-- =================================================================== -->
    <!-- MODAL XEM CHI TIẾT SẢN PHẨM / BÀI VIẾT                              -->
    <!-- =================================================================== -->
    <div id="detailModal" class="fixed inset-0 bg-black/60 z-50 hidden items-center justify-center p-3 sm:p-5">
        <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
            <button id="detailModalClose" type="button" aria-label="Đóng cửa sổ" class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-gray-200 text-gray-700 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="detailModalBody" class="p-5 sm:p-6"></div>
        </div>
    </div>

    <!-- Thông báo Toast gọn gàng (Không dùng alert) -->
    <div id="toastBox" class="fixed left-1/2 -translate-x-1/2 bottom-20 z-50 hidden bg-brand-dark text-white text-xs sm:text-sm font-semibold px-4 py-2.5 rounded-full shadow-xl transition"></div>

    <!-- =================================================================== -->
    <!-- JAVASCRIPT: DỮ LIỆU SẢN PHẨM, BÀI VIẾT, SLIDER, GIỎ HÀNG, TÌM KIẾM  -->
    <!-- =================================================================== -->
    <script>
        /**
         * Hàm tạo link ảnh Google Drive ổn định kèm cơ chế dự phòng 2 lớp
         * để đảm bảo hình ảnh luôn hiển thị rõ nét.
         */
        function driveUrl(id, size = 'w900') {
            return `https://drive.google.com/thumbnail?id=${id}&sz=${size}`;
        }

        function handleDriveImgError(img, fallbackText) {
            const step = Number(img.dataset.errStep || 0);
            const driveId = img.dataset.gdrive;
            if (step === 0 && driveId) {
                img.dataset.errStep = 1;
                img.src = `https://lh3.googleusercontent.com/d/${driveId}=w1000`;
            } else {
                img.onerror = null;
                img.src = `https://placehold.co/600x450/0B3B60/FFFFFF?text=${encodeURIComponent(fallbackText || 'Anh Automatic')}`;
            }
        }

        function formatVND(num) {
            return num.toLocaleString('vi-VN') + 'đ';
        }

        function showToast(msg) {
            const box = document.getElementById('toastBox');
            box.textContent = msg;
            box.classList.remove('hidden');
            clearTimeout(window._toastTimer);
            window._toastTimer = setTimeout(() => box.classList.add('hidden'), 2600);
        }

        // =====================================================================
        // DỮ LIỆU 5 DANH MỤC SẢN PHẨM CHUẨN ANH AUTOMATIC (KÈM GIÁ & GIẢM %)
        // =====================================================================
        const productCategories = [
            {
                id: 'cat-cua-cong',
                title: 'Cửa & Cổng Cơ Khí',
                products: [
                    {
                        id: 'p1',
                        name: 'Cửa cổng sắt nghệ thuật CNC hoa văn cổ điển',
                        subcat: 'Cửa cổng sắt nghệ thuật',
                        driveId: '1yQLMmEfLmMn1oeWYh097cYkVDc7hXmwz',
                        price: 1650000,
                        oldPrice: 1950000,
                        discount: 15,
                        unit: '/m²',
                        desc: 'Gia công từ thép tấm cắt CNC sắc nét kết hợp khung sắt hộp mạ kẽm dày 1.8mm, sơn tĩnh điện 2 thành phần chống rỉ sét tuyệt đối tại khu vực ven biển Đà Nẵng.'
                    },
                    {
                        id: 'p2',
                        name: 'Cửa đi sắt hộp 4 cánh kính cường lực khung thép',
                        subcat: 'Cửa đi sắt hộp, cửa kính khung thép',
                        driveId: '1FM2ypKfD6I6fZ99ookG75-Xis7kCjXKQ',
                        price: 1250000,
                        oldPrice: 1450000,
                        discount: 14,
                        unit: '/m²',
                        desc: 'Khung bao sắt hộp 40x80 dày 1.4mm, kính cường lực 8mm-10mm an toàn, bản lề cối xoay êm ái, phù hợp cho nhà phố và cửa hàng kinh doanh.'
                    },
                    {
                        id: 'p3',
                        name: 'Cửa cuốn công nghệ Đức khe thoáng tự động',
                        subcat: 'Cửa cuốn, cửa kéo',
                        driveId: '1ndS5wUl2SjuiKtV_WIeMGa23k0pD7EkU',
                        price: 1380000,
                        oldPrice: 1550000,
                        discount: 11,
                        unit: '/m²',
                        desc: 'Thân cửa hợp kim nhôm sơn tĩnh điện cao cấp, tích hợp motor tự động, bộ lưu điện và cảm biến tự dừng khi gặp vật cản an toàn cho gia đình.'
                    },
                    {
                        id: 'p4',
                        name: 'Cửa kéo sắt Đài Loan có lá chống trộm',
                        subcat: 'Cửa cuốn, cửa kéo',
                        driveId: '1FM2ypKfD6I6fZ99ookG75-Xis7kCjXKQ',
                        price: 720000,
                        oldPrice: 820000,
                        discount: 12,
                        unit: '/m²',
                        desc: 'Thanh U dày 0.8mm, nhíp đặc chắc chắn, ray trượt bi treo vận hành nhẹ nhàng, tiết kiệm diện tích mặt tiền cho nhà ống và ki-ốt.'
                    }
                ]
            },
            {
                id: 'cat-mai-che',
                title: 'Mái Che & Khung Nhà Xưởng',
                products: [
                    {
                        id: 'p5',
                        name: 'Mái hiên nhà phố, mái vòm khung sắt nghệ thuật',
                        subcat: 'Mái hiên, mái vòm, mái bạt kéo',
                        driveId: '13FJRoOSBTj8mIikDrNu6Kw64VEfQUqyN',
                        price: 550000,
                        oldPrice: 650000,
                        discount: 15,
                        unit: '/m²',
                        desc: 'Khung thép hộp uốn vòm thẩm mỹ sơn chống gỉ, che nắng mưa hiệu quả cho sân trước, ban công và mặt tiền kinh doanh tại Đà Nẵng.'
                    },
                    {
                        id: 'p6',
                        name: 'Mái tôn chống nóng PU 3 lớp khung kèo mạ kẽm',
                        subcat: 'Mái tôn chống nóng, mái kính lấy sáng',
                        driveId: '1228KqighTJNGmQ6WS0IxBnCIiKiFbgmP',
                        price: 420000,
                        oldPrice: 480000,
                        discount: 13,
                        unit: '/m²',
                        desc: 'Tôn lạnh cách nhiệt PU giảm nóng và chống ồn mưa hiệu quả, hệ vì kèo sắt hộp mạ kẽm chống gió bão đạt tiêu chuẩn kỹ thuật.'
                    },
                    {
                        id: 'p7',
                        name: 'Thi công nhà khung thép dân dụng & nhà tiền chế nhỏ',
                        subcat: 'Thi công nhà khung thép dân dụng',
                        driveId: '1vnHaHW4ajf3ypCTwAz5WpDGBfQGidnup',
                        price: 1550000,
                        oldPrice: 1750000,
                        discount: 11,
                        unit: '/m²',
                        desc: 'Giải pháp nhà thép tiền chế linh hoạt cho quán cafe, nhà hàng, nhà trọ và kho xưởng nhỏ. Tiến độ thi công nhanh, tối ưu chi phí đầu tư.'
                    },
                    {
                        id: 'p8',
                        name: 'Mái kính lấy sáng cường lực khung thép sơn tĩnh điện',
                        subcat: 'Mái tôn chống nóng, mái kính lấy sáng',
                        driveId: '155nmh-RIM23KN49B03gHr4rgz9HUROuZ',
                        price: 1480000,
                        oldPrice: 1680000,
                        discount: 12,
                        unit: '/m²',
                        desc: 'Sử dụng kính cường lực 10mm-12mm kết hợp khung sắt hộp chịu lực cao, tận dụng ánh sáng tự nhiên cho giếng trời và sân thượng.'
                    }
                ]
            },
            {
                id: 'cat-cau-thang',
                title: 'Cầu Thang & Lan Can',
                products: [
                    {
                        id: 'p9',
                        name: 'Cầu thang sắt xương cá đơn kết hợp bậc gỗ',
                        subcat: 'Cầu thang sắt thoát hiểm, cầu thang xương cá',
                        driveId: '190KtU7NUvP6B141WtCbWIht1Rhx96c-i',
                        price: 1650000,
                        oldPrice: 1880000,
                        discount: 12,
                        unit: '/md',
                        desc: 'Xương thép hộp lớn hoặc thép tấm cắt CNC dày 10mm, kiểu dáng thanh thoát giúp mở rộng không gian cho nhà phố và quán cafe.'
                    },
                    {
                        id: 'p10',
                        name: 'Lan can ban công sắt mỹ thuật tay vịn cao cấp',
                        subcat: 'Lan can ban công sắt mỹ thuật',
                        driveId: '1SAT3NM6dZaZkaQP3x_0yEjbC2m2RgQ_6',
                        price: 1150000,
                        oldPrice: 1350000,
                        discount: 15,
                        unit: '/md',
                        desc: 'Thanh sắt đặc uốn hoa văn tinh xảo, sơn phủ 2 lớp chống oxy hóa ngoài trời, tạo điểm nhấn sang trọng cho mặt tiền biệt thự và nhà phố.'
                    },
                    {
                        id: 'p11',
                        name: 'Cầu thang sắt thoát hiểm ngoài trời đạt chuẩn an toàn',
                        subcat: 'Cầu thang sắt thoát hiểm, cầu thang xương cá',
                        driveId: '1h5w6T6OysOgf0zCzjgbGemX5mAMXGqEW',
                        price: 1350000,
                        oldPrice: 1520000,
                        discount: 11,
                        unit: '/md',
                        desc: 'Kết cấu thép hình chữ U chắc chắn, mặt bậc tôn gân chống trơn trượt, lan can bảo vệ tiêu chuẩn cho khách sạn, căn hộ và nhà xưởng.'
                    },
                    {
                        id: 'p12',
                        name: 'Lan can kính cường lực tay vịn thép hộp / inox 304',
                        subcat: 'Lan can kính tay vịn thép/inox',
                        driveId: '1SAT3NM6dZaZkaQP3x_0yEjbC2m2RgQ_6',
                        price: 1280000,
                        oldPrice: 1450000,
                        discount: 12,
                        unit: '/md',
                        desc: 'Kính cường lực 10mm trong suốt kết hợp trụ thép hoặc inox 304 không gỉ, hiện đại, bền đẹp và dễ dàng vệ sinh lau chùi.'
                    }
                ]
            },
            {
                id: 'cat-hang-rao',
                title: 'Hàng Rào & Khung Bảo Vệ',
                products: [
                    {
                        id: 'p13',
                        name: 'Hàng rào sắt chống trộm mũi giáo sơn tĩnh điện',
                        subcat: 'Hàng rào sắt chống trộm, hàng rào nghệ thuật',
                        driveId: '17w8imITOdCyJ6uju3D1TDf_uOxiylzQU',
                        price: 680000,
                        oldPrice: 780000,
                        discount: 13,
                        unit: '/m²',
                        desc: 'Sắt hộp mạ kẽm 20x20 dày 1.2mm hàn kín chống thấm nước bên trong, mũi giáo sắc nét tăng cường an ninh bảo vệ khuôn viên nhà ở.'
                    },
                    {
                        id: 'p14',
                        name: 'Khung bảo vệ cửa sổ sắt hộp mỹ thuật chống trộm',
                        subcat: 'Khung bảo vệ cửa sổ, chuồng cọp ban công',
                        driveId: '1sPrA80Si5m6dcH59JHfAxbQFP-0wRDfI',
                        price: 460000,
                        oldPrice: 540000,
                        discount: 15,
                        unit: '/m²',
                        desc: 'Gia công chính xác theo kích thước ô cửa thực tế, đảm bảo an toàn cho trẻ nhỏ và chống đột nhập nhưng vẫn giữ độ thông thoáng.'
                    },
                    {
                        id: 'p15',
                        name: 'Chuồng cọp ban công & khung bảo vệ giếng trời',
                        subcat: 'Khung bảo vệ cửa sổ, chuồng cọp ban công',
                        driveId: '1sPrA80Si5m6dcH59JHfAxbQFP-0wRDfI',
                        price: 490000,
                        oldPrice: 560000,
                        discount: 13,
                        unit: '/m²',
                        desc: 'Thiết kế có cửa mở thoát hiểm thông minh, sắt hộp mạ kẽm sơn chống rỉ 2 lớp bền bỉ, tích hợp giá phơi đồ và giàn treo cây tiện lợi.'
                    },
                    {
                        id: 'p16',
                        name: 'Hàng rào sắt nghệ thuật biệt thự hoa văn uốn thủ công',
                        subcat: 'Hàng rào sắt chống trộm, hàng rào nghệ thuật',
                        driveId: '17w8imITOdCyJ6uju3D1TDf_uOxiylzQU',
                        price: 1180000,
                        oldPrice: 1350000,
                        discount: 13,
                        unit: '/m²',
                        desc: 'Sắt đặc uốn nghệ thuật kết hợp phụ kiện gang đúc tinh tế, mang lại vẻ đẹp bề thế và đồng bộ với cửa cổng sắt mỹ thuật.'
                    }
                ]
            },
            {
                id: 'cat-theo-yeu-cau',
                title: 'Cơ Khí Dân Dụng Theo Yêu Cầu',
                products: [
                    {
                        id: 'p17',
                        name: 'Gia công kệ sắt trưng bày, bàn ghế khung sắt mặt gỗ',
                        subcat: 'Gia công kệ sắt, nội thất công nghiệp',
                        driveId: '1IbsrHSdhjPf1MgXK4LHzQIZhcfjA_Fcv',
                        price: 1450000,
                        oldPrice: 1680000,
                        discount: 14,
                        unit: '/bộ',
                        desc: 'Khung sắt hộp sơn tĩnh điện kết hợp mặt gỗ cao su/thông ghép phủ PU chống ẩm, thiết kế theo phong cách công nghiệp cho quán cafe và văn phòng.'
                    },
                    {
                        id: 'p18',
                        name: 'Gia công cơ khí đặc thù theo bản vẽ kiến trúc sư',
                        subcat: 'Hạng mục cơ khí đặc thù theo bản vẽ',
                        driveId: '1V_Vc2kX9WMdnLwVuTe9c2SSwzNkcBfmq',
                        price: 950000,
                        oldPrice: 1100000,
                        discount: 14,
                        unit: '/hạng mục',
                        desc: 'Nhận chế tạo kết cấu thép trang trí, khung biển hiệu, giá đỡ thiết bị và các chi tiết cơ khí chính xác theo đúng bản vẽ kỹ thuật CAD.'
                    },
                    {
                        id: 'p19',
                        name: 'Kệ sắt kho hàng đa năng chịu tải trọng lớn',
                        subcat: 'Gia công kệ sắt, nội thất công nghiệp',
                        driveId: '1IbsrHSdhjPf1MgXK4LHzQIZhcfjA_Fcv',
                        price: 1190000,
                        oldPrice: 1350000,
                        discount: 12,
                        unit: '/bộ',
                        desc: 'Kệ sắt lắp ghép hoặc hàn cố định theo kích thước kho hàng, tải trọng từ 150kg - 500kg/tầng, tối ưu không gian lưu trữ.'
                    },
                    {
                        id: 'p20',
                        name: 'Bàn làm việc & quầy pha chế khung thép công nghiệp',
                        subcat: 'Hạng mục cơ khí đặc thù theo bản vẽ',
                        driveId: '1V_Vc2kX9WMdnLwVuTe9c2SSwzNkcBfmq',
                        price: 1850000,
                        oldPrice: 2150000,
                        discount: 14,
                        unit: '/bộ',
                        desc: 'Thiết kế riêng theo không gian thực tế của cửa hàng, mối hàn mịn đẹp, kết cấu vững chãi không rung lắc khi sử dụng lâu dài.'
                    }
                ]
            }
        ];

        const allProducts = productCategories.flatMap(c => c.products.map(p => ({ ...p, categoryTitle: c.title })));

        // =====================================================================
        // DỮ LIỆU BÀI VIẾT TRANG CHỦ (DÙNG ĐÚNG 3 ẢNH BÀI VIẾT NGƯỜI DÙNG CẤP)
        // =====================================================================
        const articlesData = [
            {
                id: 'a1',
                category: 'cong-trinh',
                categoryLabel: 'Công trình thực tế',
                date: '20/11/2026',
                driveId: '1dSK_gwctnKDv6xjClWk8Re87MgrYqDO6',
                title: 'Kinh nghiệm lựa chọn cửa cổng sắt nghệ thuật bền đẹp với khí hậu biển Đà Nẵng',
                excerpt: 'Khí hậu ven biển có độ ẩm và hơi muối cao dễ làm sắt thép nhanh oxy hóa. Cùng Anh Automatic tìm hiểu quy trình chọn sắt mạ kẽm và sơn 2 thành phần chuẩn kỹ thuật.',
                content: 'Tại khu vực Đà Nẵng, gió biển mang hơi muối khiến các hạng mục cửa cổng ngoài trời dễ bị bong tróc nếu thi công sai quy chuẩn. Anh Automatic luôn ưu tiên sử dụng sắt hộp mạ kẽm dày tối thiểu 1.4mm, xử lý sạch mối hàn, phủ lớp sơn lót epoxy chống gỉ chuyên dụng trước khi hoàn thiện sơn màu hoặc sơn tĩnh điện. Nhờ đó bộ cửa cổng giữ được độ bền kết cấu và tính thẩm mỹ trên 10 năm.'
            },
            {
                id: 'a2',
                category: 'ky-thuat',
                categoryLabel: 'Kinh nghiệm kỹ thuật',
                date: '14/11/2026',
                driveId: '1wqZSPWXHRC1RcdGT1rPBIik92xuXa-lt',
                title: 'Giải pháp thi công nhà thép tiền chế tiết kiệm 30% chi phí cho quán cafe & nhà hàng',
                excerpt: 'Nhà khung thép tiền chế đang trở thành xu hướng xây dựng hàng đầu tại Đà Nẵng nhờ tốc độ thi công thần tốc, dễ mở rộng không gian và tái sử dụng vật liệu.',
                content: 'So với xây dựng bê tông cốt thép truyền thống, nhà khung thép tiền chế giúp chủ đầu tư quán cafe, nhà hàng rút ngắn 40-50% thời gian hoàn thiện mặt bằng. Toàn bộ cấu kiện cột kèo được Anh Automatic gia công chuẩn xác tại xưởng, sau đó vận chuyển lắp dựng nhanh gọn bằng bu-lông cường độ cao, vừa tối ưu ngân sách vừa tạo phong cách kiến trúc công nghiệp hiện đại.'
            },
            {
                id: 'a3',
                category: 'cong-trinh',
                categoryLabel: 'Công trình thực tế',
                date: '05/11/2026',
                driveId: '1BPml5vs1xMMSX2uvaie3AvTNYCOUg57r',
                title: 'Quy trình thi công đóng tôn chống thấm & mái tôn chống nóng chuẩn chịu bão miền Trung',
                excerpt: 'Bí quyết gia cố xà gồ, bắn vít chống dột và xử lý máng xối kín khít giúp ngôi nhà luôn mát mẻ mùa hè và an toàn tuyệt đối trước những cơn bão lớn.',
                content: 'Để hệ mái tôn và tôn đóng vách chống thấm đạt độ bền cao trong mùa mưa bão Đà Nẵng, khoảng cách xà gồ phải được tính toán chịu lực gió giật hợp lý, sử dụng vít bắn tôn có gioăng cao su EPDM chịu tia UV và gia cố nẹp chống lật mép tôn. Đội ngũ kỹ thuật Anh Automatic cam kết kiểm tra thử nước kỹ lưỡng trước khi bàn giao cho gia chủ.'
            }
        ];

        // =====================================================================
        // RENDER 5 DANH MỤC SẢN PHẨM (2 CỘT MOBILE / 4 CỘT PC)
        // =====================================================================
        function renderProductSections() {
            const container = document.getElementById('productSectionsContainer');
            container.innerHTML = productCategories.map(cat => `
                <section id="${cat.id}" class="scroll-mt-28">
                    <div class="flatsome-heading">
                        <h2 class="text-sm sm:text-lg lg:text-xl font-extrabold text-brand uppercase">${cat.title}</h2>
                        <a href="#form-bao-gia" class="text-[11px] sm:text-xs font-semibold text-gray-500 hover:text-brand whitespace-nowrap ml-2">Báo giá hạng mục &rarr;</a>
                    </div>

                    <!-- Điện thoại 2 cột, Máy tính 4 cột; tên sản phẩm đầy đủ không bị tràn hay thiếu chữ -->
                    <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4 lg:gap-5">
                        ${cat.products.map(p => `
                            <article class="bg-white rounded-xl border border-gray-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
                                <!-- Ảnh sản phẩm + Nhãn giảm giá % góc trên bên trái -->
                                <div class="relative aspect-[4/3] w-full overflow-hidden bg-gray-100 cursor-pointer" onclick="openProductDetail('${p.id}')">
                                    <span class="absolute top-2 left-2 z-10 bg-brand-accent text-white text-[10px] sm:text-xs font-bold px-2 py-0.5 rounded-md shadow">
                                        -${p.discount}%
                                    </span>
                                    <img
                                        src="${driveUrl(p.driveId, 'w800')}"
                                        data-gdrive="${p.driveId}"
                                        alt="${p.name}"
                                        loading="lazy"
                                        class="w-full h-full object-cover hover:scale-105 transition duration-500"
                                        onerror="handleDriveImgError(this, '${p.name.slice(0, 20)}')"
                                    >
                                </div>

                                <!-- Thông tin sản phẩm: căn lề gọn, tên sản phẩm hiển thị trọn vẹn -->
                                <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between gap-2">
                                    <div>
                                        <div class="text-[10px] sm:text-[11px] text-gray-500 mb-0.5 break-words">${p.subcat}</div>
                                        <h3 onclick="openProductDetail('${p.id}')" class="text-xs sm:text-sm font-bold text-gray-900 leading-snug break-words cursor-pointer hover:text-brand transition">
                                            ${p.name}
                                        </h3>
                                    </div>

                                    <div class="space-y-2 pt-1">
                                        <!-- Giá bán & giá gốc -->
                                        <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                                            <span class="text-xs sm:text-sm font-extrabold text-brand-accent">${formatVND(p.price)}<span class="text-[10px] font-medium text-gray-500">${p.unit}</span></span>
                                            <span class="text-[10px] sm:text-xs text-gray-400 line-through">${formatVND(p.oldPrice)}</span>
                                        </div>

                                        <!-- Nút thêm giỏ hàng -->
                                        <button type="button" onclick="addToCart('${p.id}')" class="w-full py-1.5 sm:py-2 px-2 rounded-lg bg-brand-soft hover:bg-brand text-brand hover:text-white border border-brand/20 text-[11px] sm:text-xs font-semibold transition flex items-center justify-center gap-1.5">
                                            <i class="fa-solid fa-cart-plus text-[11px]"></i>
                                            <span>Thêm giỏ hàng</span>
                                        </button>
                                    </div>
                                </div>
                            </article>
                        `).join('')}
                    </div>
                </section>
            `).join('');
        }

        // =====================================================================
        // RENDER DANH MỤC BÀI VIẾT TRANG CHỦ
        // =====================================================================
        function renderArticles(filterCat = 'all') {
            const grid = document.getElementById('articlesGrid');
            const filtered = filterCat === 'all'
                ? articlesData
                : articlesData.filter(a => a.category === filterCat);

            grid.innerHTML = filtered.map(a => `
                <article class="bg-white rounded-xl overflow-hidden border border-gray-200 shadow-sm hover:shadow-md transition flex flex-col">
                    <div class="aspect-[16/10] w-full overflow-hidden bg-gray-100 cursor-pointer" onclick="openArticleDetail('${a.id}')">
                        <img
                            src="${driveUrl(a.driveId, 'w900')}"
                            data-gdrive="${a.driveId}"
                            alt="${a.title}"
                            loading="lazy"
                            class="w-full h-full object-cover hover:scale-105 transition duration-500"
                            onerror="handleDriveImgError(this, 'Tin+Tuc+Co+Khi')"
                        >
                    </div>
                    <div class="p-4 flex-1 flex flex-col justify-between space-y-3">
                        <div class="space-y-1.5">
                            <div class="flex items-center justify-between text-[11px] text-gray-500">
                                <span class="font-semibold text-brand">${a.categoryLabel}</span>
                                <span><i class="fa-regular fa-calendar mr-1"></i>${a.date}</span>
                            </div>
                            <h3 onclick="openArticleDetail('${a.id}')" class="text-sm font-bold text-gray-900 leading-snug cursor-pointer hover:text-brand transition">
                                ${a.title}
                            </h3>
                            <p class="text-xs text-gray-600 leading-relaxed">${a.excerpt}</p>
                        </div>
                        <button type="button" onclick="openArticleDetail('${a.id}')" class="self-start text-xs font-bold text-brand-accent hover:underline">
                            Đọc chi tiết &rarr;
                        </button>
                    </div>
                </article>
            `).join('');
        }

        // =====================================================================
        // MODAL CHI TIẾT SẢN PHẨM & BÀI VIẾT
        // =====================================================================
        const detailModal = document.getElementById('detailModal');
        const detailModalBody = document.getElementById('detailModalBody');

        function closeDetailModal() {
            detailModal.classList.add('hidden');
            detailModal.classList.remove('flex');
        }
        document.getElementById('detailModalClose').addEventListener('click', closeDetailModal);
        detailModal.addEventListener('click', (e) => {
            if (e.target === detailModal) closeDetailModal();
        });

        function openProductDetail(productId) {
            const p = allProducts.find(item => item.id === productId);
            if (!p) return;
            detailModalBody.innerHTML = `
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-start">
                    <div class="relative rounded-xl overflow-hidden border border-gray-200 aspect-[4/3] bg-gray-100">
                        <span class="absolute top-2.5 left-2.5 bg-brand-accent text-white text-xs font-bold px-2.5 py-0.5 rounded-md">-${p.discount}%</span>
                        <img src="${driveUrl(p.driveId, 'w900')}" data-gdrive="${p.driveId}" alt="${p.name}" class="w-full h-full object-cover" onerror="handleDriveImgError(this, 'San+Pham')">
                    </div>
                    <div class="space-y-3">
                        <div class="text-xs font-semibold text-brand">${p.categoryTitle} • ${p.subcat}</div>
                        <h3 class="text-lg font-extrabold text-gray-900 leading-snug">${p.name}</h3>
                        <div class="flex items-baseline gap-2">
                            <span class="text-xl font-extrabold text-brand-accent">${formatVND(p.price)}<span class="text-xs font-medium text-gray-500">${p.unit}</span></span>
                            <span class="text-sm text-gray-400 line-through">${formatVND(p.oldPrice)}</span>
                        </div>
                        <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">${p.desc}</p>
                        <div class="bg-brand-soft p-3 rounded-lg text-xs text-gray-700 space-y-1">
                            <div><i class="fa-solid fa-check text-brand mr-1.5"></i>Khảo sát đo đạc thực tế miễn phí tại Đà Nẵng</div>
                            <div><i class="fa-solid fa-check text-brand mr-1.5"></i>Thi công trực tiếp tại xưởng Anh Automatic</div>
                        </div>
                        <div class="flex flex-wrap gap-2 pt-1">
                            <button type="button" onclick="addToCart('${p.id}'); closeDetailModal();" class="flex-1 py-2.5 px-4 rounded-lg bg-brand text-white hover:bg-brand-dark text-xs sm:text-sm font-bold transition">
                                <i class="fa-solid fa-cart-plus mr-1.5"></i>Thêm vào giỏ
                            </button>
                            <a href="tel:0905073005" class="py-2.5 px-4 rounded-lg bg-brand-accent text-white hover:bg-brand-accentHover text-xs sm:text-sm font-bold transition">
                                <i class="fa-solid fa-phone mr-1"></i>0905.073.005
                            </a>
                        </div>
                    </div>
                </div>
            `;
            detailModal.classList.remove('hidden');
            detailModal.classList.add('flex');
        }

        function openArticleDetail(articleId) {
            const a = articlesData.find(item => item.id === articleId);
            if (!a) return;
            detailModalBody.innerHTML = `
                <div class="space-y-4">
                    <div class="text-xs font-semibold text-brand-accent">${a.categoryLabel} • ${a.date}</div>
                    <h3 class="text-lg sm:text-xl font-extrabold text-gray-900 leading-snug">${a.title}</h3>
                    <div class="rounded-xl overflow-hidden aspect-[16/9] bg-gray-100">
                        <img src="${driveUrl(a.driveId, 'w1000')}" data-gdrive="${a.driveId}" alt="${a.title}" class="w-full h-full object-cover" onerror="handleDriveImgError(this, 'Bai+Viet')">
                    </div>
                    <p class="text-sm text-gray-700 leading-relaxed">${a.excerpt}</p>
                    <p class="text-sm text-gray-700 leading-relaxed">${a.content}</p>
                    <div class="pt-3 border-t border-gray-200 flex flex-wrap items-center justify-between gap-3">
                        <span class="text-xs font-semibold text-brand">Cần tư vấn kỹ thuật trực tiếp? Gọi 0905.073.005</span>
                        <a href="#form-bao-gia" onclick="closeDetailModal()" class="px-4 py-2 rounded-lg bg-brand-accent text-white text-xs font-bold hover:bg-brand-accentHover transition">Nhận báo giá ngay</a>
                    </div>
                </div>
            `;
            detailModal.classList.remove('hidden');
            detailModal.classList.add('flex');
        }

        // =====================================================================
        // GIỎ HÀNG (CART LOGIC)
        // =====================================================================
        let cart = [];

        function addToCart(productId) {
            const p = allProducts.find(item => item.id === productId);
            if (!p) return;
            const existing = cart.find(item => item.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...p, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${p.name}" vào giỏ hàng`);
        }

        function changeCartQty(productId, delta) {
            const idx = cart.findIndex(item => item.id === productId);
            if (idx === -1) return;
            cart[idx].qty += delta;
            if (cart[idx].qty <= 0) cart.splice(idx, 1);
            updateCartUI();
        }

        function updateCartUI() {
            const countEl = document.getElementById('cartCount');
            const listEl = document.getElementById('cartItemsList');
            const totalEl = document.getElementById('cartTotalPrice');

            const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
            const totalPrice = cart.reduce((sum, item) => sum + item.price * item.qty, 0);

            countEl.textContent = totalQty;
            totalEl.textContent = formatVND(totalPrice);

            if (cart.length === 0) {
                listEl.innerHTML = `
                    <div class="text-center py-12 text-gray-400 space-y-2">
                        <i class="fa-solid fa-cart-shopping text-3xl opacity-40"></i>
                        <p class="text-xs">Giỏ hàng đang trống. Hãy chọn hạng mục bạn quan tâm để nhận báo giá.</p>
                    </div>
                `;
                return;
            }

            listEl.innerHTML = cart.map(item => `
                <div class="flex gap-3 p-2.5 rounded-lg border border-gray-200 bg-white items-center">
                    <img src="${driveUrl(item.driveId, 'w300')}" data-gdrive="${item.driveId}" alt="${item.name}" class="w-16 h-14 rounded object-cover shrink-0 bg-gray-100" onerror="handleDriveImgError(this, 'SP')">
                    <div class="flex-1 min-w-0">
                        <div class="text-xs font-bold text-gray-800 leading-snug break-words">${item.name}</div>
                        <div class="text-xs font-extrabold text-brand-accent mt-0.5">${formatVND(item.price)}${item.unit}</div>
                        <div class="flex items-center gap-2 mt-1.5">
                            <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">-</button>
                            <span class="text-xs font-semibold">${item.qty}</span>
                            <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        // Mở / Đóng Giỏ hàng
        const cartOverlay = document.getElementById('cartOverlay');
        const cartDrawer = document.getElementById('cartDrawer');
        function openCart() {
            cartOverlay.classList.remove('hidden');
            cartDrawer.classList.remove('translate-x-full');
        }
        function closeCart() {
            cartOverlay.classList.add('hidden');
            cartDrawer.classList.add('translate-x-full');
        }
        document.getElementById('cartOpenBtn').addEventListener('click', openCart);
        document.getElementById('cartCloseBtn').addEventListener('click', closeCart);
        cartOverlay.addEventListener('click', closeCart);

        document.getElementById('cartCheckoutBtn').addEventListener('click', () => {
            if (cart.length === 0) {
                showToast('Vui lòng chọn ít nhất 1 sản phẩm trước khi gửi yêu cầu.');
                return;
            }
            const summary = cart.map(i => `${i.name} (SL: ${i.qty})`).join('; ');
            document.getElementById('qNote').value = `Tôi muốn nhận báo giá thi công các hạng mục trong giỏ hàng: ${summary}`;
            closeCart();
            document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
            showToast('Đã điền danh sách hạng mục vào form báo giá!');
        });

        // =====================================================================
        // BANNER TỰ TRƯỢT 2 SLIDE (HỖ TRỢ VUỐT TRÊN ĐIỆN THOẠI)
        // =====================================================================
        let currentSlide = 0;
        const totalSlides = 2;
        const bannerTrack = document.getElementById('bannerTrack');
        const bannerDots = document.querySelectorAll('.banner-dot');
        let autoSlideTimer;

        function goToSlide(index) {
            currentSlide = (index + totalSlides) % totalSlides;
            bannerTrack.style.transform = `translateX(-${currentSlide * 100}%)`;
            bannerDots.forEach((dot, i) => {
                if (i === currentSlide) {
                    dot.classList.remove('w-2', 'bg-white/50');
                    dot.classList.add('w-6', 'bg-white');
                } else {
                    dot.classList.remove('w-6', 'bg-white');
                    dot.classList.add('w-2', 'bg-white/50');
                }
            });
        }

        function startAutoSlide() {
            clearInterval(autoSlideTimer);
            autoSlideTimer = setInterval(() => goToSlide(currentSlide + 1), 5000);
        }

        document.getElementById('prevBanner').addEventListener('click', () => {
            goToSlide(currentSlide - 1);
            startAutoSlide();
        });
        document.getElementById('nextBanner').addEventListener('click', () => {
            goToSlide(currentSlide + 1);
            startAutoSlide();
        });
        bannerDots.forEach(dot => {
            dot.addEventListener('click', () => {
                goToSlide(Number(dot.dataset.slide));
                startAutoSlide();
            });
        });

        // Hỗ trợ vuốt cảm ứng (swipe) cho Banner trên điện thoại
        let touchStartX = 0;
        const heroSlider = document.getElementById('heroSlider');
        heroSlider.addEventListener('touchstart', (e) => {
            touchStartX = e.changedTouches[0].screenX;
        }, { passive: true });
        heroSlider.addEventListener('touchend', (e) => {
            const diff = e.changedTouches[0].screenX - touchStartX;
            if (Math.abs(diff) > 40) {
                goToSlide(diff < 0 ? currentSlide + 1 : currentSlide - 1);
                startAutoSlide();
            }
        }, { passive: true });

        // =====================================================================
        // TÌM KIẾM NHANH SẢN PHẨM TRÊN HEADER
        // =====================================================================
        const searchInput = document.getElementById('searchInput');
        const searchResults = document.getElementById('searchResults');

        function performSearch(query) {
            const q = query.trim().toLowerCase();
            if (!q) {
                searchResults.classList.add('hidden');
                return;
            }
            const matches = allProducts.filter(p =>
                p.name.toLowerCase().includes(q) ||
                p.subcat.toLowerCase().includes(q) ||
                p.categoryTitle.toLowerCase().includes(q)
            );
            if (matches.length === 0) {
                searchResults.innerHTML = `<div class="p-3 text-xs text-gray-500">Không tìm thấy sản phẩm phù hợp với "${query}".</div>`;
            } else {
                searchResults.innerHTML = matches.slice(0, 6).map(p => `
                    <button type="button" onclick="openProductDetail('${p.id}'); searchResults.classList.add('hidden');" class="w-full text-left flex items-center gap-3 p-2.5 hover:bg-brand-soft border-b border-gray-100 last:border-0 transition">
                        <img src="${driveUrl(p.driveId, 'w200')}" data-gdrive="${p.driveId}" alt="${p.name}" class="w-11 h-9 rounded object-cover shrink-0 bg-gray-100" onerror="handleDriveImgError(this, 'SP')">
                        <div class="min-w-0 flex-1">
                            <div class="text-xs font-bold text-gray-800 leading-snug break-words">${p.name}</div>
                            <div class="text-[11px] font-bold text-brand-accent">${formatVND(p.price)}${p.unit}</div>
                        </div>
                    </button>
                `).join('');
            }
            searchResults.classList.remove('hidden');
        }

        searchInput.addEventListener('input', (e) => performSearch(e.target.value));
        document.getElementById('searchForm').addEventListener('submit', (e) => {
            e.preventDefault();
            performSearch(searchInput.value);
        });
        document.addEventListener('click', (e) => {
            if (!e.target.closest('#searchForm') && !e.target.closest('#searchResults')) {
                searchResults.classList.add('hidden');
            }
        });

        // =====================================================================
        // MENU DI ĐỘNG & LỌC DANH MỤC BÀI VIẾT & FORM BÁO GIÁ
        // =====================================================================
        const mobileMenuOverlay = document.getElementById('mobileMenuOverlay');
        const mobileMenuDrawer = document.getElementById('mobileMenuDrawer');

        function openMobileMenu() {
            mobileMenuOverlay.classList.remove('hidden');
            mobileMenuDrawer.classList.remove('-translate-x-full');
        }
        function closeMobileMenu() {
            mobileMenuOverlay.classList.add('hidden');
            mobileMenuDrawer.classList.add('-translate-x-full');
        }

        document.getElementById('mobileMenuBtn').addEventListener('click', openMobileMenu);
        document.getElementById('mobileMenuClose').addEventListener('click', closeMobileMenu);
        mobileMenuOverlay.addEventListener('click', closeMobileMenu);
        document.querySelectorAll('.mobile-nav-link').forEach(link => link.addEventListener('click', closeMobileMenu));

        document.querySelectorAll('.mobile-acc-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                const panel = btn.nextElementSibling;
                const icon = btn.querySelector('i');
                panel.classList.toggle('hidden');
                icon.classList.toggle('rotate-180');
            });
        });

        // Lọc tab bài viết trang chủ
        document.querySelectorAll('.article-tab').forEach(btn => {
            btn.addEventListener('click', () => {
                const cat = btn.dataset.cat;
                document.querySelectorAll('.article-tab').forEach(b => {
                    if (b.dataset.cat === cat) {
                        b.classList.add('bg-brand', 'text-white');
                        b.classList.remove('bg-white', 'text-gray-700', 'border', 'border-gray-200');
                    } else {
                        b.classList.remove('bg-brand', 'text-white');
                        b.classList.add('bg-white', 'text-gray-700', 'border', 'border-gray-200');
                    }
                });
                renderArticles(cat);
            });
        });

        // Xử lý gửi form báo giá (Không dùng alert)
        document.getElementById('quoteForm').addEventListener('submit', (e) => {
            e.preventDefault();
            const successBox = document.getElementById('quoteSuccessBox');
            successBox.classList.remove('hidden');
            showToast('Đã gửi yêu cầu báo giá thành công!');
            e.target.reset();
        });

        // Khởi tạo toàn bộ giao diện
        window.addEventListener('DOMContentLoaded', () => {
            renderProductSections();
            renderArticles('all');
            updateCartUI();
            startAutoSlide();
        });
    </script>
</body>
</html>
