+++
title = 'مطابع وإعلانات - الديوانية'
description = 'معرض أعمال التصميم والمطبوعات والإعلانات - الديوانية.'
keywords = 'مطابع, إعلانات, الديوانية, تصميم مطبوعات, تصميم جرافيك, MBT'
draft = false
+++

<style>
/* إخفاء إجباري للهيدر والفوتر (Desktop + Mobile) */
body > header,
body > footer,
header.header, 
footer.footer,
.mobile-bottom-nav,
#whatsapp-modal,
.logo, .nav, #menu {
display: none !important; 
opacity: 0 !important;
visibility: hidden !important;
height: 0 !important;
margin: 0 !important;
padding: 0 !important;
pointer-events: none !important;
}

/* التخلص من المسافات الفارغة */
.main { 
padding-top: 20px !important; 
margin-top: 0 !important; 
min-height: 100vh !important;
}
    /* تصغير عنوان الصفحة الرئيسي في الهاتف */
    @media (max-width: 768px) {
        .page-header h1, 
        .entry-header h1 {
            font-size: 1.2rem !important;
            line-height: 1.3 !important;
        }
    }
    
    /* =========================================
1. الإعدادات الأساسية وشبكة الأعمدة (Flexbox)
       ========================================= */
    .page-description, .post-description { display: none !important; }
    .logo-gallery-container { 
        padding: 40px 20px; 
        max-width: 1300px; 
        margin: 0 auto; 
        direction: rtl; 
    }
    
    .mbt-logo-grid { 
        display: flex;
        gap: 25px;
        align-items: flex-start; 
    }
    
    .masonry-column {
        flex: 1;
        display: flex;
        flex-direction: column;
        gap: 25px;
        width: 100%;
    }

    /* =========================================
2. كروت الصور 
       ========================================= */
    .logo-thumb-card { 
        position: relative; 
        border-radius: 20px; 
        overflow: hidden; 
        
        height: max-content !important; 
        aspect-ratio: auto !important;
        padding: 0 !important;
        background: transparent !important; 
        
        box-shadow: 0 10px 30px rgba(0,0,0,0.3); 
        cursor: pointer; 
        display: block !important; 
        text-decoration: none; 
        
        /* إعدادات الحركة للظهور عند النزول */
        opacity: 0;
        transform: translateY(40px);
        transition: transform 0.6s cubic-bezier(0.25, 0.8, 0.25, 1), opacity 0.6s ease-out, box-shadow 0.4s ease, background 0.4s ease;
    }

    .logo-thumb-card.show {
        opacity: 1;
        transform: translateY(0);
    }

    .thumb-image { 
        display: block !important; 
        margin: 0 !important;
        padding: 0 !important;
        width: 100% !important; 
        height: auto !important; 
        object-fit: cover !important; 
        z-index: 1; 
        transition: transform 0.8s ease, filter 0.5s ease; 
        pointer-events: none; 
    }

    .zoom-icon-glass { 
        position: absolute; 
        top: 50%; left: 50%; 
        transform: translate(-50%, -50%) scale(0.9); 
        width: 60px; height: 60px; 
        background: rgba(225, 196, 67, 0.15); 
        backdrop-filter: blur(10px); 
        -webkit-backdrop-filter: blur(10px); 
        border: 1px solid rgba(225, 196, 67, 0.4); 
        border-radius: 50%; 
        display: flex; align-items: center; justify-content: center; 
        opacity: 0; 
        transition: all 0.4s ease; 
        z-index: 2; 
        pointer-events: none; 
    }
    .zoom-icon-glass::after { 
        content: "🔍"; 
        font-size: 1.5rem; 
        text-shadow: 0 0 15px rgba(225, 196, 67, 0.5); 
    }
    
    @media (min-width: 769px) {
        .logo-thumb-card.show:hover { 
            transform: translateY(-8px); 
            box-shadow: 0 15px 40px rgba(0,0,0,0.6), 0 0 25px rgba(225, 196, 67, 0.15); 
            background: rgba(20, 20, 20, 0.4) !important; 
        }
        .logo-thumb-card.show:hover .thumb-image { 
            transform: scale(1.03); 
        }
        .logo-thumb-card.show:hover .zoom-icon-glass { 
            transform: translate(-50%, -50%) scale(1); 
            opacity: 1; 
        }
    }

    /* =========================================
3. عارض الصور (Lightbox)
       ========================================= */
    .mbt-lightbox { 
        display: none; 
        position: fixed; 
        top: 0; left: 0; right: 0; bottom: 0; 
        background: rgba(5, 5, 5, 0.95); 
        backdrop-filter: blur(15px);
        -webkit-backdrop-filter: blur(15px);
        z-index: 999999; 
        align-items: center; justify-content: center; 
        opacity: 0; 
        transition: opacity 0.4s ease; 
        overflow: hidden;
    }
    .mbt-lightbox.active { display: flex; opacity: 1; }

    .lb-top-bar { 
        position: absolute; top: 0; left: 0; right: 0; padding: 20px 30px; 
        display: flex; justify-content: space-between; align-items: center; z-index: 100; 
    }
    .lb-controls { display: flex; gap: 15px; direction: ltr; }
    
    .lb-icon-btn, .lightbox-close { 
        width: 45px; height: 45px; 
        background: rgba(255,255,255,0.1); border: 1px solid rgba(255,255,255,0.2); 
        border-radius: 50%; color: #fff; display: flex; align-items: center; justify-content: center; 
        font-size: 1.2rem; cursor: pointer; transition: all 0.3s; 
        backdrop-filter: blur(5px); -webkit-backdrop-filter: blur(5px);
    }
    .lb-icon-btn:hover, .lightbox-close:hover { 
        background: #e1c443; color: #000; border-color: #e1c443; transform: scale(1.1); 
    }

    .lb-nav { 
        position: absolute; top: 50%; transform: translateY(-50%); 
        background: rgba(0,0,0,0.5); border: 1px solid rgba(255,255,255,0.1); color: #fff; 
        width: 50px; height: 50px; border-radius: 50%; display: flex; align-items: center; justify-content: center; 
        font-size: 1.2rem; cursor: pointer; z-index: 100; transition: all 0.3s; 
        backdrop-filter: blur(5px); -webkit-backdrop-filter: blur(5px);
        direction: ltr !important; 
    }
    .lb-nav:hover { background: #e1c443; color: #000; border-color: #e1c443; transform: translateY(-50%) scale(1.1); }
    .right-nav { right: 20px; }
    .left-nav { left: 20px; }

    .lightbox-content-wrapper { 
        width: 100vw; height: 100vh; 
        display: flex; align-items: center; justify-content: center;
        position: relative; 
    }
    
    .lightbox-image { 
        max-width: 90vw; max-height: 85vh; 
        object-fit: contain; 
        transition: transform 0.1s ease-out; 
        transform-origin: center center; 
        cursor: grab; 
        user-select: none; 
        -webkit-user-drag: none;
        filter: drop-shadow(0 10px 30px rgba(0,0,0,0.5));
    }
    .lightbox-image:active { cursor: grabbing; }

    @media (max-width: 768px) {
        .page-header h1, 
        .entry-header h1,
        .post-title {
            font-size: 1.2rem !important;
            white-space: nowrap !important;
            overflow: hidden !important;
            text-overflow: ellipsis !important;
            line-height: 1.3 !important;
            margin-bottom: 10px !important;
        }
    }
</style>

<div class="logo-gallery-container">
    <div class="mbt-logo-grid" id="mbt-logo-grid"></div>
</div>

<div class="mbt-lightbox" id="image-lightbox"><div class="lb-top-bar"><div class="lb-controls"><button class="lb-icon-btn" id="lb-play" onclick="window.toggleSlideshow()" title="تشغيل تلقائي">▶</button><button class="lb-icon-btn" onclick="window.resetZoom()" title="استعادة الحجم الأصلي">⛶</button></div><div class="lightbox-close" onclick="window.closeImageModal()" title="إغلاق">✕</div></div><button class="lb-nav right-nav" onclick="window.prevImage(event)">&#10095;</button><button class="lb-nav left-nav" onclick="window.nextImage(event)">&#10094;</button><div class="lightbox-content-wrapper" id="lb-wrapper"><img id="lb-image-viewer" class="lightbox-image" src="" alt="مطابع وإعلانات الديوانية"></div></div>

<script>
(function() {
    // ==========================================
    // 1. قائمة صور أعمال المطابع والإعلانات (ارفعها على R2 واكتب أسماءها هنا)
    // ==========================================
    const myWorks = [
        "diwwn (1).jpg", "diwwn (2).jpg", "diwwn (3).jpg", "diwwn (4).jpg", "diwwn (5).jpg",
        "diww (1).jpg", "diww (2).jpg", "diww (3).jpg", "diww (4).jpg",
        "diw (6).jpg", "diw (7).jpg", "diw (8).jpg", "diw (9).jpg", "diw (10).jpg",
        "diw (11).jpg", "diw (12).jpg", "diw (13).jpg", "diw (14).jpg", "diw (15).jpg",
        "diw (16).jpg", "diw (17).jpg", "diw (18).jpg", "diw (19).jpg", "diw (20).jpg",
        "diw (21).jpg", "diw (22).jpg", "diw (23).jpg", "diw (24).jpg", "diw (25).jpg",
        "diw (26).jpg", "diw (27).jpg", "diw (28).jpg", "diw (29).jpg", "diw (30).jpg",
        "diw (31).jpg", "diw (32).jpg", "diw (33).jpg", "diw (34).jpg", "diw (35).jpg",
        "diw (36).jpg", "diw (1).jpg", "diw (2).jpg", "diw (3).jpg", "diw (4).jpg",
        "diw (37).jpg", "diw (38).jpg", "diw (39).jpg", "diw (40).jpg", "diw (41).jpg",
        "diw (5).jpg"
    ];

    const r2_base = "https://media.mbt.ad/";

    const images = myWorks.map(file => {
        const fullUrl = r2_base + encodeURIComponent(file);
        const thumbUrl = `https://wsrv.nl/?url=${encodeURIComponent(fullUrl)}&w=400&output=webp&q=75`;
        return { fullUrl, thumbUrl };
    });

    let currentIndex = 0;
    let slideshowInterval = null;
    let isPlaying = false;
    let scale = 1;
    let isDragging = false;
    let startX, startY, translateX = 0, translateY = 0;

    // ==========================================
    // 2. بناء المعرض المطور
    // ==========================================
    function buildLogoGallery() {
        const gridContainer = document.getElementById('mbt-logo-grid');
        if (!gridContainer || gridContainer.innerHTML.trim() !== "") return; 

        // 3 أعمدة للكمبيوتر و 2 للهاتف
        let columnCount = window.innerWidth <= 992 ? 2 : 3;

        for (let i = 0; i < columnCount; i++) {
            gridContainer.insertAdjacentHTML('beforeend', `<div class="masonry-column" id="masonry-col-${i}"></div>`);
        }

        // استخدام الصور المصغرة thumbUrl في المعرض
        images.forEach((imgObj, index) => {
            const cardHTML = `
                <a href="javascript:void(0);" onclick="window.openImageModal(${index})" class="logo-thumb-card protected-item">
                    <img class="thumb-image" src="${imgObj.thumbUrl}" loading="lazy" alt="مطابع وإعلانات الديوانية">
                    <div class="zoom-icon-glass"></div>
                </a>
            `;
            const targetColIndex = index % columnCount;
            const targetCol = document.getElementById(`masonry-col-${targetColIndex}`);
            targetCol.insertAdjacentHTML('beforeend', cardHTML);
        });

        document.querySelectorAll('.protected-item, .lightbox-image').forEach(item => {
            item.oncontextmenu = e => e.preventDefault();
            item.ondragstart = e => e.preventDefault();
        });

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('show');
                    observer.unobserve(entry.target); 
                }
            });
        }, { threshold: 0.1 }); 

        document.querySelectorAll('.logo-thumb-card').forEach(card => {
            observer.observe(card);
        });
    }

    // ==========================================
    // 3. دوال التحكم بالنافذة (الدقة العالية)
    // ==========================================
    window.openImageModal = function(index) {
        currentIndex = index;
        const lbImage = document.getElementById('lb-image-viewer');
        if(lbImage) lbImage.src = images[currentIndex].fullUrl;
        window.resetZoom();
        const lightbox = document.getElementById('image-lightbox');
        if(lightbox) lightbox.classList.add('active');
        document.body.style.overflow = 'hidden';
    };

    window.closeImageModal = function() {
        const lightbox = document.getElementById('image-lightbox');
        if(lightbox) lightbox.classList.remove('active');
        document.body.style.overflow = 'auto';
        if(isPlaying) window.toggleSlideshow(); 
        setTimeout(() => { 
            const lbImage = document.getElementById('lb-image-viewer');
            if(lbImage) lbImage.src = ""; 
            window.resetZoom(); 
        }, 400);
    };

    window.nextImage = function(e) {
        if(e) e.stopPropagation();
        currentIndex = (currentIndex + 1) % images.length;
        const lbImage = document.getElementById('lb-image-viewer');
        if(lbImage) lbImage.src = images[currentIndex].fullUrl;
        window.resetZoom();
    };

    window.prevImage = function(e) {
        if(e) e.stopPropagation();
        currentIndex = (currentIndex - 1 + images.length) % images.length;
        const lbImage = document.getElementById('lb-image-viewer');
        if(lbImage) lbImage.src = images[currentIndex].fullUrl;
        window.resetZoom();
    };

    // ==========================================
    // 4. العرض التلقائي والسحب والتكبير
    // ==========================================
    window.toggleSlideshow = function(e) {
        if(e) e.stopPropagation();
        const btn = document.getElementById('lb-play');
        if (isPlaying) {
            clearInterval(slideshowInterval);
            if(btn) btn.innerHTML = '▶';
            isPlaying = false;
        } else {
            slideshowInterval = setInterval(() => window.nextImage(), 3000); 
            if(btn) btn.innerHTML = '⏸';
            isPlaying = true;
        }
    };

    window.resetZoom = function(e) {
        if(e) e.stopPropagation();
        scale = 1; translateX = 0; translateY = 0;
        applyTransform();
    };

    function applyTransform() {
        const lbImage = document.getElementById('lb-image-viewer');
        if(lbImage) lbImage.style.transform = `translate(${translateX}px, ${translateY}px) scale(${scale})`;
    }

    setTimeout(() => {
        const lbWrapper = document.getElementById('lb-wrapper');
        const lbImage = document.getElementById('lb-image-viewer');
        const lightbox = document.getElementById('image-lightbox');

        if(lbWrapper && lbImage) {
            lbWrapper.addEventListener('wheel', (e) => {
                e.preventDefault();
                const delta = e.deltaY < 0 ? 1 : -1;
                scale += delta * 0.15; 
                scale = Math.min(Math.max(1, scale), 5); 
                if(scale === 1) { translateX = 0; translateY = 0; } 
                applyTransform();
            });

            lbWrapper.addEventListener('mousedown', (e) => {
                if (scale > 1 && e.target === lbImage) {
                    isDragging = true;
                    startX = e.clientX - translateX;
                    startY = e.clientY - translateY;
                }
            });
            window.addEventListener('mousemove', (e) => {
                if (isDragging) {
                    e.preventDefault();
                    translateX = e.clientX - startX;
                    translateY = e.clientY - startY;
                    applyTransform();
                }
            });
            window.addEventListener('mouseup', () => { isDragging = false; });

            let initialDistance = null;
            let initialScale = 1;

            lbWrapper.addEventListener('touchstart', (e) => {
                if (e.touches.length === 2) {
                    initialDistance = Math.hypot(e.touches[0].clientX - e.touches[1].clientX, e.touches[0].clientY - e.touches[1].clientY);
                    initialScale = scale;
                } else if (e.touches.length === 1 && scale > 1 && e.target === lbImage) {
                    isDragging = true;
                    startX = e.touches[0].clientX - translateX;
                    startY = e.touches[0].clientY - translateY;
                }
            });

            lbWrapper.addEventListener('touchmove', (e) => {
                if (e.touches.length === 2) {
                    e.preventDefault(); 
                    const currentDistance = Math.hypot(e.touches[0].clientX - e.touches[1].clientX, e.touches[0].clientY - e.touches[1].clientY);
                    const delta = currentDistance / initialDistance;
                    scale = Math.min(Math.max(1, initialScale * delta), 5);
                    if(scale === 1) { translateX = 0; translateY = 0; }
                    applyTransform();
                } else if (e.touches.length === 1 && isDragging) {
                    e.preventDefault();
                    translateX = e.touches[0].clientX - startX;
                    translateY = e.touches[0].clientY - startY;
                    applyTransform();
                }
            });

            lbWrapper.addEventListener('touchend', () => { isDragging = false; });
        }

        if(lightbox) {
            lightbox.addEventListener('click', function(e) {
                if (e.target === this || e.target.id === 'lb-wrapper') {
                    window.closeImageModal();
                }
            });
        }
    }, 100);

    buildLogoGallery();

})();
</script>