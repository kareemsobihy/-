[index.html.html](https://github.com/user-attachments/files/28471033/index.html.html)
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>هايبر وماركت تاليا - اشترِ أكثر ووفر أكثر</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet">
<script src="https://cdn.tailwindcss.com"></script>
<script>tailwind.config={theme:{extend:{fontFamily:{cairo:['Cairo','sans-serif']}}}}</script>
<style>
:root{--y:#FFD700;--yl:#FFF9D6;--yd:#E6B800;--p:#9C27B0;--pd:#6A1B9A;--pp:#4A148C;--pl:#F3E5F5;}
*{box-sizing:border-box;margin:0;padding:0;}
body{font-family:'Cairo',sans-serif;background:#f8f8f8;overflow-x:hidden;}
::-webkit-scrollbar{width:6px;}::-webkit-scrollbar-thumb{background:var(--p);border-radius:10px;}
@keyframes fadeUp{from{opacity:0;transform:translateY(25px)}to{opacity:1;transform:translateY(0)}}
@keyframes float{0%,100%{transform:translateY(0)}50%{transform:translateY(-10px)}}
@keyframes pulse-b{0%,100%{transform:scale(1)}50%{transform:scale(1.1)}}
@keyframes spin-s{from{transform:rotate(0)}to{transform:rotate(360deg)}}
@keyframes shake{0%,100%{transform:rotate(0)}20%{transform:rotate(-12deg)}40%{transform:rotate(12deg)}60%{transform:rotate(-8deg)}80%{transform:rotate(8deg)}}
@keyframes slideIn{from{transform:translateX(100%)}to{transform:translateX(0)}}
@keyframes pop{0%{transform:scale(0);opacity:0}60%{transform:scale(1.15)}100%{transform:scale(1);opacity:1}}
@keyframes ring{0%,100%{transform:scale(1);opacity:1}50%{transform:scale(1.4);opacity:0}}
.float-a{animation:float 3.5s ease-in-out infinite;}
.pulse-b{animation:pulse-b 1.8s ease-in-out infinite;}
.spin-s{animation:spin-s 18s linear infinite;}
.reveal{opacity:0;transform:translateY(28px);transition:all .65s ease;}
.reveal.vis{opacity:1;transform:translateY(0);}
.hdr{background:rgba(255,255,255,.97);backdrop-filter:blur(20px);box-shadow:0 2px 25px rgba(156,39,176,.1);}
.hero-bg{background:linear-gradient(135deg,#FFD700 0%,#FFBA00 35%,#9C27B0 65%,#4A148C 100%);}
.btn-p{background:linear-gradient(135deg,var(--p),var(--pd));color:white;transition:all .3s;border:none;cursor:pointer;}
.btn-p:hover{transform:translateY(-2px);box-shadow:0 8px 25px rgba(156,39,176,.4);}
.btn-y{background:linear-gradient(135deg,#FFD700,#FFBA00);color:#333;transition:all .3s;border:none;cursor:pointer;}
.btn-y:hover{transform:translateY(-2px);box-shadow:0 8px 25px rgba(255,215,0,.5);}
.pcard{transition:all .35s cubic-bezier(.34,1.56,.64,1);background:white;border-radius:20px;overflow:hidden;box-shadow:0 4px 15px rgba(0,0,0,.06);border:1px solid #f0f0f0;}
.pcard:hover{transform:translateY(-7px) scale(1.02);box-shadow:0 20px 50px rgba(156,39,176,.18);}
.pcard img{transition:transform .5s ease;}
.pcard:hover img{transform:scale(1.08);}
.cat-card{transition:all .3s ease;cursor:pointer;border-radius:20px;overflow:hidden;}
.cat-card:hover{transform:translateY(-6px) scale(1.03);box-shadow:0 15px 40px rgba(0,0,0,.15);}
.dbadge{background:linear-gradient(135deg,#ff3333,#cc0000);animation:pulse-b 1.5s ease-in-out infinite;}
.ocard{background:linear-gradient(135deg,#fff9d6,#fff3b0);border:2px solid var(--y);border-radius:24px;overflow:hidden;transition:all .3s;}
.ocard:hover{transform:translateY(-5px);box-shadow:0 15px 40px rgba(255,215,0,.4);}
.grad-txt{background:linear-gradient(135deg,var(--pd),var(--p));-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;}
.sec-ttl{position:relative;display:inline-block;}
.sec-ttl::after{content:'';position:absolute;bottom:-8px;right:0;width:55%;height:4px;background:linear-gradient(90deg,var(--p),var(--y));border-radius:10px;}
.cart-side{position:fixed;top:0;right:0;height:100%;width:100%;max-width:380px;background:white;z-index:60;transform:translateX(100%);transition:transform .4s cubic-bezier(.34,1.56,.64,1);box-shadow:-10px 0 40px rgba(0,0,0,.15);overflow-y:auto;}
.cart-side.open{transform:translateX(0);}
.ovl{position:fixed;inset:0;background:rgba(0,0,0,.6);z-index:50;opacity:0;pointer-events:none;transition:opacity .3s;}
.ovl.vis{opacity:1;pointer-events:all;}
.modal-wrap{position:fixed;inset:0;z-index:70;display:flex;align-items:center;justify-content:center;padding:16px;opacity:0;pointer-events:none;transition:opacity .3s;background:rgba(0,0,0,.65);}
.modal-wrap.vis{opacity:1;pointer-events:all;}
.modal-box{background:white;border-radius:28px;max-width:500px;width:100%;max-height:90vh;overflow-y:auto;transform:scale(.88);transition:transform .4s cubic-bezier(.34,1.56,.64,1);}
.modal-wrap.vis .modal-box{transform:scale(1);}
.toast{position:fixed;bottom:90px;left:50%;transform:translateX(-50%) translateY(100px);background:linear-gradient(135deg,var(--p),var(--pd));color:white;padding:13px 26px;border-radius:50px;box-shadow:0 10px 30px rgba(156,39,176,.4);transition:transform .4s cubic-bezier(.34,1.56,.64,1);z-index:99;font-weight:700;font-size:14px;white-space:nowrap;}
.toast.show{transform:translateX(-50%) translateY(0);}
.wa-btn{position:fixed;bottom:24px;left:24px;z-index:40;width:60px;height:60px;background:#25D366;border-radius:50%;display:flex;align-items:center;justify-content:center;box-shadow:0 5px 20px rgba(37,211,102,.5);animation:float 3s ease-in-out infinite;text-decoration:none;}
.wa-btn:hover{transform:scale(1.15);box-shadow:0 10px 35px rgba(37,211,102,.7);}
.wa-ring{position:absolute;inset:0;border-radius:50%;background:#4ade80;animation:ring 2s ease-out infinite;}
.tab-active{background:linear-gradient(135deg,var(--p),var(--pd));color:white;}
.tab-btn{transition:all .3s;cursor:pointer;border:2px solid #e5e7eb;background:white;color:#555;}
.tab-btn:hover{border-color:var(--p);color:var(--p);}
.star{color:#FFD700;}
.footer-bg{background:linear-gradient(135deg,#1a0030 0%,#2d004d 60%,#1a0030 100%);}
.search-dd{position:absolute;top:calc(100% + 8px);right:0;left:0;background:white;border-radius:16px;box-shadow:0 15px 40px rgba(0,0,0,.15);border:1px solid #f0f0f0;z-index:30;max-height:350px;overflow-y:auto;display:none;}
.search-dd.open{display:block;}
.nav-lnk{position:relative;font-weight:600;color:#555;transition:color .3s;text-decoration:none;font-size:.875rem;}
.nav-lnk::after{content:'';position:absolute;bottom:-4px;right:0;width:0;height:2px;background:var(--y);border-radius:10px;transition:width .3s;}
.nav-lnk:hover,.nav-lnk.act{color:var(--pd);}
.nav-lnk:hover::after,.nav-lnk.act::after{width:100%;}
.qty-box{display:flex;align-items:center;gap:8px;}
.qty-btn{width:30px;height:30px;border-radius:50%;border:2px solid #e5e7eb;background:white;cursor:pointer;font-weight:900;font-size:16px;display:flex;align-items:center;justify-content:center;transition:all .2s;}
.qty-btn:hover{background:var(--pl);border-color:var(--p);}
.cart-item{border-bottom:1px solid #f5f5f5;padding:14px 0;}
.countdown-box{background:var(--pp);color:white;border-radius:10px;padding:8px 10px;min-width:52px;text-align:center;}
.img-wr{overflow:hidden;}
.img-wr img{transition:transform .5s ease;}
.img-wr:hover img{transform:scale(1.08);}
.stat-card{background:white;border-radius:20px;box-shadow:0 6px 25px rgba(0,0,0,.07);transition:all .3s;}
.stat-card:hover{transform:translateY(-5px);box-shadow:0 15px 40px rgba(156,39,176,.14);}
.promo-card{border-radius:24px;overflow:hidden;transition:all .3s;cursor:pointer;}
.promo-card:hover{transform:translateY(-4px);box-shadow:0 15px 40px rgba(0,0,0,.2);}
input:focus,select:focus{outline:none;border-color:var(--p) !important;box-shadow:0 0 0 3px rgba(156,39,176,.12);}
@media(max-width:768px){.hero-ttl{font-size:2.4rem !important;}}
@media(max-width:480px){.hero-ttl{font-size:1.9rem !important;}}
</style>
</head>
<body>

<!-- TOAST -->
<div id="toast" class="toast"></div>

<!-- OVERLAY -->
<div id="ovl" class="ovl" onclick="closeAll()"></div>

<!-- CART SIDEBAR -->
<div id="cartSide" class="cart-side">
  <div style="padding:18px 20px;border-bottom:1px solid #f0e5f5;display:flex;align-items:center;justify-content:space-between;background:linear-gradient(to left,#f9f0ff,white);">
    <button onclick="closeCart()" style="background:none;border:none;cursor:pointer;font-size:22px;color:#999;">✕</button>
    <div style="display:flex;align-items:center;gap:10px;">
      <span style="font-weight:900;font-size:1.15rem;color:#333;">سلة التسوق</span>
      <span style="font-size:1.4rem;">🛒</span>
    </div>
  </div>
  <div id="cartItems" style="padding:16px 20px;"></div>
  <div id="cartEmpty" style="display:none;flex-direction:column;align-items:center;justify-content:center;padding:60px 20px;text-align:center;">
    <div style="font-size:4rem;margin-bottom:12px;">🛒</div>
    <p style="color:#999;font-weight:700;font-size:1rem;">السلة فارغة</p>
    <p style="color:#bbb;font-size:.85rem;margin-top:4px;">أضف منتجات لتبدأ التسوق!</p>
  </div>
  <div id="cartFooter" style="padding:16px 20px;border-top:1px solid #f0e5f5;background:#fafafa;display:none;">
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:14px;">
      <span style="font-weight:900;font-size:1.1rem;color:#333;">الإجمالي:</span>
      <span id="cartTotal" style="font-weight:900;font-size:1.5rem;color:var(--pd);">0 ج.م</span>
    </div>
    <button onclick="checkout()" class="btn-p" style="width:100%;padding:14px;border-radius:16px;font-weight:900;font-size:1rem;margin-bottom:10px;">🛍️ إتمام الشراء</button>
    <button onclick="closeCart()" style="width:100%;padding:11px;border-radius:16px;border:2px solid #e5e7eb;background:white;font-weight:700;color:#666;cursor:pointer;">مواصلة التسوق</button>
  </div>
</div>

<!-- QUICK VIEW MODAL -->
<div id="qvModal" class="modal-wrap">
  <div class="modal-box">
    <div id="qvContent"></div>
  </div>
</div>

<!-- SUCCESS MODAL -->
<div id="successModal" class="modal-wrap">
  <div class="modal-box" style="padding:40px 30px;text-align:center;">
    <div style="font-size:5rem;margin-bottom:20px;">🎉</div>
    <h2 style="font-weight:900;font-size:1.6rem;color:#333;margin-bottom:10px;">تم الطلب بنجاح!</h2>
    <p style="color:#777;margin-bottom:6px;">سيتواصل معك فريق تاليا خلال 30 دقيقة</p>
    <p style="font-weight:900;color:var(--pd);font-size:1.1rem;margin-bottom:18px;">📞 01284756252</p>
    <div style="background:#fff9d6;border:1px solid #ffe57a;border-radius:16px;padding:14px;margin-bottom:22px;">
      <p style="font-size:.85rem;color:#666;">📍 المنزلة دقهلية • بجوار مسجد الجرايحي • خلف صيدلية مصباح</p>
    </div>
    <button onclick="closeSuccess()" class="btn-y" style="width:100%;padding:14px;border-radius:16px;font-weight:900;font-size:1rem;">رائع! متابعة التسوق 🛒</button>
  </div>
</div>

<!-- ===== HEADER ===== -->
<header class="hdr sticky top-0 z-30">
  <div style="background:linear-gradient(90deg,var(--pp),var(--p),var(--pd));padding:6px 16px;text-align:center;color:white;font-size:.8rem;font-weight:700;">
    🎉 عروض حصرية كل أسبوع! &nbsp;|&nbsp; <span style="color:#FFD700;">اشترِ أكثر ووفر أكثر</span> &nbsp;|&nbsp; 📞 01284756252 &nbsp;|&nbsp; 📍 المنزلة دقهلية
  </div>
  <div style="max-width:1400px;margin:0 auto;padding:12px 20px;">
    <div style="display:flex;align-items:center;gap:14px;">
      <!-- LOGO -->
      <div style="display:flex;align-items:center;gap:10px;flex-shrink:0;text-decoration:none;" onclick="scrollTo(0,0)" class="cursor-pointer">
        <div style="width:48px;height:48px;border-radius:16px;background:linear-gradient(135deg,var(--p),var(--pp));display:flex;align-items:center;justify-content:center;font-weight:900;font-size:1.4rem;color:white;box-shadow:0 4px 15px rgba(156,39,176,.3);">ت</div>
        <div class="hidden-mobile">
          <div style="font-weight:900;font-size:1.05rem;color:var(--pd);line-height:1.2;">هايبر وماركت تاليا</div>
          <div style="font-size:.72rem;font-weight:700;color:var(--yd);">تاليا حاجة حلوة في كل بيت ✨</div>
        </div>
      </div>
      <!-- SEARCH -->
      <div style="flex:1;max-width:600px;position:relative;" class="search-wrap">
        <div style="display:flex;border-radius:16px;overflow:hidden;border:2.5px solid var(--p);box-shadow:0 3px 12px rgba(156,39,176,.1);">
          <input id="srchIn" type="text" placeholder="ابحث: طماطم، لحم، جبنة، أرز، مكرونة..." 
                 style="flex:1;padding:11px 16px;font-family:'Cairo',sans-serif;font-size:.9rem;border:none;outline:none;background:white;"
                 oninput="doSearch(this.value)" onfocus="doSearch(this.value)">
          <button style="padding:11px 18px;background:var(--p);border:none;cursor:pointer;" onclick="doSearch(document.getElementById('srchIn').value)">
            <svg width="20" height="20" fill="none" stroke="white" stroke-width="2.5" viewBox="0 0 24 24"><circle cx="11" cy="11" r="8"/><path d="m21 21-4.35-4.35"/></svg>
          </button>
        </div>
        <div id="srchDD" class="search-dd"></div>
      </div>
      <!-- ACTIONS -->
      <div style="display:flex;align-items:center;gap:10px;flex-shrink:0;">
        <a href="tel:01284756252" style="display:flex;align-items:center;gap:6px;padding:9px 14px;border-radius:14px;background:#fff9d6;color:var(--pd);font-weight:800;font-size:.82rem;text-decoration:none;" class="hidden-sm">
          📞 01284756252
        </a>
        <button id="cartBtn" onclick="toggleCart()" style="display:flex;align-items:center;gap:7px;padding:10px 16px;border-radius:14px;background:linear-gradient(135deg,var(--p),var(--pd));color:white;border:none;cursor:pointer;font-weight:800;font-size:.85rem;position:relative;font-family:'Cairo',sans-serif;">
          <svg width="20" height="20" fill="none" stroke="white" stroke-width="2" viewBox="0 0 24 24"><path d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"/></svg>
          <span class="hidden-sm">السلة</span>
          <span id="cntBadge" style="display:none;position:absolute;top:-8px;left:-8px;background:#ef4444;color:white;font-size:.7rem;font-weight:900;width:20px;height:20px;border-radius:50%;align-items:center;justify-content:center;">0</span>
        </button>
        <button id="menuBtn" onclick="toggleMenu()" style="padding:10px;border-radius:12px;background:var(--pl);border:none;cursor:pointer;" class="show-mobile">
          <svg width="22" height="22" fill="none" stroke="var(--p)" stroke-width="2.5" viewBox="0 0 24 24"><path d="M4 6h16M4 12h16M4 18h16"/></svg>
        </button>
      </div>
    </div>
    <!-- DESKTOP NAV -->
    <nav style="display:flex;align-items:center;gap:22px;margin-top:10px;padding-top:10px;border-top:1px solid #f0f0f0;flex-wrap:wrap;" class="desktop-nav">
      <a href="#home" class="nav-lnk act">🏠 الرئيسية</a>
      <a href="#cats" class="nav-lnk">📦 التصنيفات</a>
      <a href="#offers" class="nav-lnk">🔥 العروض <span style="background:#ef4444;color:white;font-size:.65rem;padding:1px 6px;border-radius:20px;font-weight:800;vertical-align:middle;">HOT</span></a>
      <a href="#products" class="nav-lnk">🛒 المنتجات</a>
      <a href="#fresh" class="nav-lnk">🥦 طازج يومياً</a>
      <a href="#meat" class="nav-lnk">🥩 لحوم ودواجن</a>
      <a href="#dairy" class="nav-lnk">🥛 ألبان وأجبان</a>
      <a href="#bakery" class="nav-lnk">🍞 مخبوزات</a>
      <a href="#grocery" class="nav-lnk">🥫 بقالة</a>
      <a href="#cleaning" class="nav-lnk">🧴 منظفات</a>
      <a href="#about" class="nav-lnk">ℹ️ عن تاليا</a>
      <div style="margin-right:auto;font-size:.78rem;color:#999;font-weight:600;">📍 المنزلة • دقهلية</div>
    </nav>
  </div>
  <!-- MOBILE MENU -->
  <div id="mobileMenu" style="display:none;background:white;border-top:1px solid #f0f0f0;padding:14px 16px;">
    <div style="display:flex;border-radius:14px;overflow:hidden;border:2px solid var(--p);margin-bottom:12px;">
      <input type="text" placeholder="ابحث عن منتجك..." style="flex:1;padding:10px 14px;border:none;outline:none;font-family:'Cairo',sans-serif;font-size:.85rem;">
      <button style="padding:10px 14px;background:var(--p);border:none;">🔍</button>
    </div>
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:8px;">
      <a href="#home" onclick="closeMenu()" style="padding:10px;background:var(--pl);color:var(--pd);border-radius:12px;text-align:center;font-weight:700;font-size:.82rem;text-decoration:none;">🏠 الرئيسية</a>
      <a href="#offers" onclick="closeMenu()" style="padding:10px;background:#fff9d6;color:#856600;border-radius:12px;text-align:center;font-weight:700;font-size:.82rem;text-decoration:none;">🔥 العروض</a>
      <a href="#cats" onclick="closeMenu()" style="padding:10px;background:var(--pl);color:var(--pd);border-radius:12px;text-align:center;font-weight:700;font-size:.82rem;text-decoration:none;">📦 التصنيفات</a>
      <a href="#products" onclick="closeMenu()" style="padding:10px;background:var(--pl);color:var(--pd);border-radius:12px;text-align:center;font-weight:700;font-size:.82rem;text-decoration:none;">🛒 المنتجات</a>
      <a href="#fresh" onclick="closeMenu()" style="padding:10px;background:#e8f5e9;color:#2e7d32;border-radius:12px;text-align:center;font-weight:700;font-size:.82rem;text-decoration:none;">🥦 الخضروات</a>
      <a href="#meat" onclick="closeMenu()" style="padding:10px;background:#ffebee;color:#c62828;border-radius:12px;text-align:center;font-weight:700;font-size:.82rem;text-decoration:none;">🥩 اللحوم</a>
      <a href="#dairy" onclick="closeMenu()" style="padding:10px;background:#e3f2fd;color:#1565c0;border-radius:12px;text-align:center;font-weight:700;font-size:.82rem;text-decoration:none;">🥛 الألبان</a>
      <a href="#about" onclick="closeMenu()" style="padding:10px;background:var(--pl);color:var(--pd);border-radius:12px;text-align:center;font-weight:700;font-size:.82rem;text-decoration:none;">ℹ️ عن تاليا</a>
    </div>
  </div>
</header>

<!-- ===== HERO ===== -->
<section id="home" class="hero-bg" style="position:relative;min-height:92vh;display:flex;align-items:center;overflow:hidden;">
  <div style="position:absolute;top:10%;right:5%;width:200px;height:200px;border-radius:50%;background:rgba(255,255,255,.08);"></div>
  <div style="position:absolute;bottom:15%;left:8%;width:140px;height:140px;border-radius:50%;border:3px solid rgba(255,255,255,.15);" class="spin-s"></div>
  <div style="position:absolute;top:20%;left:15%;width:80px;height:80px;border-radius:50%;background:rgba(255,255,255,.06);"></div>
  <div style="max-width:1400px;margin:0 auto;padding:60px 24px;position:relative;z-index:5;width:100%;">
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:50px;align-items:center;" class="hero-grid">
      <div style="color:white;">
        <div style="display:inline-flex;align-items:center;gap:8px;background:rgba(255,255,255,.18);backdrop-filter:blur(10px);padding:8px 18px;border-radius:50px;font-size:.82rem;font-weight:700;margin-bottom:20px;border:1px solid rgba(255,255,255,.25);">
          <span style="width:8px;height:8px;background:#4ade80;border-radius:50%;display:inline-block;animation:pulse-b 1.5s infinite;"></span>
          متجر يفتح كل يوم من 8ص لـ 12م
        </div>
        <h1 class="hero-ttl" style="font-weight:900;font-size:4rem;line-height:1.1;margin-bottom:16px;text-shadow:0 4px 20px rgba(0,0,0,.15);">
          اشترِ أكثر<br>
          <span style="color:#FFD700;text-shadow:0 0 30px rgba(255,215,0,.6);">ووفر أكثر</span>
        </h1>
        <p style="font-size:1.2rem;font-weight:700;margin-bottom:6px;color:rgba(255,255,255,.95);">هايبر وماركت تاليا — المنزلة دقهلية</p>
        <p style="font-size:.95rem;margin-bottom:24px;color:rgba(255,255,255,.8);line-height:1.7;">
          أجود المنتجات الطازجة • أسعار لا تُنافس • توصيل سريع لبيتك<br>
          <strong style="color:#FFD700;">تاليا حاجة حلوة في كل بيت 🏡</strong>
        </p>
        <div style="display:flex;gap:18px;margin-bottom:24px;flex-wrap:wrap;">
          <div style="text-align:center;">
            <div style="font-size:1.8rem;font-weight:900;color:#FFD700;">+800</div>
            <div style="font-size:.72rem;color:rgba(255,255,255,.7);font-weight:600;">منتج متاح</div>
          </div>
          <div style="width:1px;background:rgba(255,255,255,.2);"></div>
          <div style="text-align:center;">
            <div style="font-size:1.8rem;font-weight:900;color:#FFD700;">+8K</div>
            <div style="font-size:.72rem;color:rgba(255,255,255,.7);font-weight:600;">عميل سعيد</div>
          </div>
          <div style="width:1px;background:rgba(255,255,255,.2);"></div>
          <div style="text-align:center;">
            <div style="font-size:1.8rem;font-weight:900;color:#FFD700;">يومي</div>
            <div style="font-size:.72rem;color:rgba(255,255,255,.7);font-weight:600;">توصيل</div>
          </div>
          <div style="width:1px;background:rgba(255,255,255,.2);"></div>
          <div style="text-align:center;">
            <div style="font-size:1.8rem;font-weight:900;color:#FFD700;">30د</div>
            <div style="font-size:.72rem;color:rgba(255,255,255,.7);font-weight:600;">وقت الوصول</div>
          </div>
        </div>
        <div style="display:flex;gap:14px;flex-wrap:wrap;">
          <a href="#products" class="btn-y" style="padding:14px 28px;border-radius:16px;font-weight:900;font-size:1rem;text-decoration:none;display:inline-block;">🛒 تسوق الآن</a>
          <a href="#offers" style="padding:14px 28px;border-radius:16px;font-weight:800;font-size:1rem;text-decoration:none;border:2px solid white;color:white;display:inline-block;transition:all .3s;" onmouseover="this.style.background='rgba(255,255,255,.15)'" onmouseout="this.style.background='transparent'">🔥 العروض</a>
        </div>
        <div style="margin-top:24px;display:inline-flex;align-items:center;gap:12px;background:rgba(255,255,255,.15);backdrop-filter:blur(8px);padding:12px 20px;border-radius:16px;border:1px solid rgba(255,255,255,.2);">
          <span style="font-size:1.5rem;">📞</span>
          <div>
            <div style="font-weight:900;font-size:1.05rem;">01284756252</div>
            <div style="font-size:.75rem;color:rgba(255,255,255,.75);">المنزلة • بجوار مسجد الجرايحي</div>
          </div>
        </div>
      </div>
      <!-- Hero Image -->
      <div style="display:flex;justify-content:center;" class="float-a">
        <div style="position:relative;">
          <div style="position:absolute;inset:0;border-radius:50%;background:radial-gradient(circle,rgba(255,215,0,.35) 0%,transparent 70%);transform:scale(1.25);"></div>
          <div style="width:350px;height:350px;border-radius:50%;overflow:hidden;border:4px solid rgba(255,255,255,.3);box-shadow:0 30px 80px rgba(0,0,0,.25);position:relative;">
            <img src="https://images.unsplash.com/photo-1542838132-92c53300491e?w=600&q=80" style="width:100%;height:100%;object-fit:cover;" alt="تسوق">
          </div>
          <div style="position:absolute;top:-16px;right:-16px;background:white;border-radius:16px;box-shadow:0 8px 25px rgba(0,0,0,.15);padding:10px 14px;text-align:center;" class="pulse-b">
            <div style="font-weight:900;font-size:.85rem;color:var(--pd);">خصم يصل لـ</div>
            <div style="font-weight:900;font-size:1.5rem;color:#ef4444;">50%</div>
          </div>
          <div style="position:absolute;bottom:-14px;left:-14px;background:white;border-radius:16px;box-shadow:0 8px 25px rgba(0,0,0,.15);padding:10px 14px;display:flex;align-items:center;gap:8px;">
            <span style="font-size:1.5rem;">🥦</span>
            <div>
              <div style="font-weight:700;font-size:.72rem;color:#666;">طازج يومياً</div>
              <div style="font-weight:900;font-size:.85rem;color:var(--p);">خضار وفاكهة</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
  <div style="position:absolute;bottom:0;left:0;right:0;">
    <svg viewBox="0 0 1440 70" fill="white" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="none" style="display:block;width:100%;">
      <path d="M0,35 C360,70 1080,0 1440,35 L1440,70 L0,70 Z"/>
    </svg>
  </div>
</section>

<!-- ===== STATS ===== -->
<section style="padding:40px 20px;background:white;">
  <div style="max-width:1400px;margin:0 auto;display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:16px;">
    <div class="stat-card reveal" style="padding:22px;text-align:center;"><div style="font-size:2.5rem;margin-bottom:8px;">🛒</div><div style="font-weight:900;font-size:1.8rem;color:var(--pd);margin-bottom:4px;">+800</div><div style="color:#888;font-size:.82rem;font-weight:600;">منتج متاح</div></div>
    <div class="stat-card reveal" style="padding:22px;text-align:center;transition-delay:.08s"><div style="font-size:2.5rem;margin-bottom:8px;">😊</div><div style="font-weight:900;font-size:1.8rem;color:var(--pd);margin-bottom:4px;">+8000</div><div style="color:#888;font-size:.82rem;font-weight:600;">عميل سعيد</div></div>
    <div class="stat-card reveal" style="padding:22px;text-align:center;transition-delay:.16s"><div style="font-size:2.5rem;margin-bottom:8px;">⚡</div><div style="font-weight:900;font-size:1.8rem;color:var(--pd);margin-bottom:4px;">30د</div><div style="color:#888;font-size:.82rem;font-weight:600;">وقت التوصيل</div></div>
    <div class="stat-card reveal" style="padding:22px;text-align:center;transition-delay:.24s"><div style="font-size:2.5rem;margin-bottom:8px;">💎</div><div style="font-weight:900;font-size:1.8rem;color:var(--pd);margin-bottom:4px;">100%</div><div style="color:#888;font-size:.82rem;font-weight:600;">جودة مضمونة</div></div>
    <div class="stat-card reveal" style="padding:22px;text-align:center;transition-delay:.32s"><div style="font-size:2.5rem;margin-bottom:8px;">🏆</div><div style="font-weight:900;font-size:1.8rem;color:var(--pd);margin-bottom:4px;">5 سنوات</div><div style="color:#888;font-size:.82rem;font-weight:600;">خبرة وثقة</div></div>
    <div class="stat-card reveal" style="padding:22px;text-align:center;transition-delay:.4s"><div style="font-size:2.5rem;margin-bottom:8px;">📦</div><div style="font-weight:900;font-size:1.8rem;color:var(--pd);margin-bottom:4px;">يومياً</div><div style="color:#888;font-size:.82rem;font-weight:600;">منتجات طازجة</div></div>
  </div>
</section>

<!-- ===== MAIN CATEGORIES ===== -->
<section id="cats" style="padding:60px 20px;background:#f8f8f8;">
  <div style="max-width:1400px;margin:0 auto;">
    <div style="text-align:center;margin-bottom:40px;" class="reveal">
      <h2 class="sec-ttl" style="font-weight:900;font-size:2.2rem;color:var(--pd);display:inline-block;">تسوق حسب القسم</h2>
      <p style="color:#888;margin-top:22px;font-weight:600;">اختر من بين 10 أقسام رئيسية شاملة لكل احتياجاتك</p>
    </div>
    <div id="catsGrid" style="display:grid;grid-template-columns:repeat(auto-fill,minmax(160px,1fr));gap:16px;"></div>
  </div>
</section>

<!-- ===== OFFERS / FLASH SALES ===== -->
<section id="offers" style="padding:60px 20px;background:white;">
  <div style="max-width:1400px;margin:0 auto;">
    <div style="display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:16px;margin-bottom:36px;">
      <div class="reveal">
        <h2 class="sec-ttl" style="font-weight:900;font-size:2.2rem;color:var(--pd);display:inline-block;">عروض الأسبوع 🔥</h2>
        <p style="color:#888;margin-top:22px;font-weight:600;">عروض محدودة • وفر أكثر مع تاليا!</p>
      </div>
      <div style="display:flex;align-items:center;gap:10px;background:#f8f8f8;border-radius:16px;padding:14px 18px;border:1px solid #eee;" class="reveal">
        <span style="font-weight:700;color:#555;font-size:.85rem;">تنتهي خلال:</span>
        <div style="display:flex;gap:6px;align-items:center;">
          <div class="countdown-box"><div id="hh" style="font-weight:900;font-size:1.1rem;">12</div><div style="font-size:.65rem;opacity:.7;">ساعة</div></div>
          <span style="font-weight:900;color:var(--pp);">:</span>
          <div class="countdown-box"><div id="mm" style="font-weight:900;font-size:1.1rem;">30</div><div style="font-size:.65rem;opacity:.7;">دقيقة</div></div>
          <span style="font-weight:900;color:var(--pp);">:</span>
          <div class="countdown-box"><div id="ss" style="font-weight:900;font-size:1.1rem;">00</div><div style="font-size:.65rem;opacity:.7;">ثانية</div></div>
        </div>
      </div>
    </div>
    <div id="offersGrid" style="display:grid;grid-template-columns:repeat(auto-fill,minmax(260px,1fr));gap:20px;"></div>
  </div>
</section>

<!-- ===== PROMO BANNER ===== -->
<section style="padding:24px 20px;">
  <div style="max-width:1400px;margin:0 auto;">
    <div style="background:linear-gradient(135deg,var(--pp),var(--p),#CE93D8);border-radius:28px;padding:36px 40px;display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:20px;overflow:hidden;position:relative;">
      <div style="position:absolute;top:0;right:0;bottom:0;left:0;opacity:.07;font-size:8rem;display:flex;align-items:center;justify-content:flex-start;padding-right:20px;pointer-events:none;">🛒🥑🍎🧀🥩</div>
      <div style="color:white;position:relative;">
        <div style="font-size:.82rem;font-weight:700;color:#FFD700;margin-bottom:8px;">🎁 عرض خاص محدود!</div>
        <h3 style="font-weight:900;font-size:2rem;margin-bottom:6px;">اشتري بـ 200 ج.م فأكثر</h3>
        <p style="color:rgba(255,255,255,.85);font-weight:600;">واحصل على توصيل مجاني لباب بيتك في المنزلة!</p>
      </div>
      <div style="display:flex;flex-direction:column;align-items:center;gap:10px;position:relative;">
        <div style="background:#FFD700;color:#333;border-radius:16px;padding:14px 28px;font-weight:900;font-size:1.1rem;">🚚 توصيل مجاني</div>
        <a href="#products" style="color:rgba(255,255,255,.8);font-size:.85rem;font-weight:700;text-decoration:none;">تسوق الآن ←</a>
      </div>
    </div>
  </div>
</section>

<!-- ===== ALL PRODUCTS with TABS ===== -->
<section id="products" style="padding:60px 20px;background:#f8f8f8;">
  <div style="max-width:1400px;margin:0 auto;">
    <div style="display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:16px;margin-bottom:28px;">
      <div class="reveal">
        <h2 class="sec-ttl" style="font-weight:900;font-size:2.2rem;color:var(--pd);display:inline-block;">جميع المنتجات 🛒</h2>
        <p style="color:#888;margin-top:22px;font-weight:600;">تشكيلة ضخمة من أجود المنتجات</p>
      </div>
    </div>
    <!-- FILTER TABS -->
    <div id="filterTabs" style="display:flex;flex-wrap:wrap;gap:8px;margin-bottom:28px;"></div>
    <!-- PRODUCTS GRID -->
    <div id="productsGrid" style="display:grid;grid-template-columns:repeat(auto-fill,minmax(190px,1fr));gap:16px;"></div>
    <div style="text-align:center;margin-top:32px;">
      <button id="loadMoreBtn" onclick="loadMore()" class="btn-p" style="padding:14px 36px;border-radius:16px;font-weight:900;font-size:1rem;font-family:'Cairo',sans-serif;">عرض المزيد ←</button>
    </div>
  </div>
</section>

<!-- ===== FRESH PRODUCE ===== -->
<section id="fresh" style="padding:60px 20px;background:linear-gradient(135deg,#f0fff4,#e8f5e9);">
  <div style="max-width:1400px;margin:0 auto;">
    <div style="text-align:center;margin-bottom:36px;" class="reveal">
      <div style="display:inline-flex;align-items:center;gap:8px;background:#4CAF50;color:white;padding:6px 18px;border-radius:50px;font-size:.8rem;font-weight:700;margin-bottom:12px;">🌱 طازج يومياً من المزارع</div>
      <h2 class="sec-ttl" style="font-weight:900;font-size:2.2rem;color:#2e7d32;display:block;margin-top:10px;">خضروات وفاكهة طازجة</h2>
      <p style="color:#4a7c59;margin-top:22px;font-weight:600;">مباشرةً من أفضل المزارع • جودة مضمونة • أسعار يومية</p>
    </div>
    <div id="freshGrid" style="display:grid;grid-template-columns:repeat(auto-fill,minmax(190px,1fr));gap:16px;"></div>
  </div>
</section>

<!-- ===== MEAT & POULTRY ===== -->
<section id="meat" style="padding:60px 20px;background:linear-gradient(135deg,#fff5f5,#ffebee);">
  <div style="max-width:1400px;margin:0 auto;">
    <div style="text-align:center;margin-bottom:36px;" class="reveal">
      <div style="display:inline-flex;align-items:center;gap:8px;background:#f44336;color:white;padding:6px 18px;border-radius:50px;font-size:.8rem;font-weight:700;margin-bottom:12px;">🥩 ذبح يومي طازج</div>
      <h2 class="sec-ttl" style="font-weight:900;font-size:2.2rem;color:#c62828;display:block;margin-top:10px;">لحوم ودواجن طازجة</h2>
      <p style="color:#7f3b38;margin-top:22px;font-weight:600;">لحوم مختارة يومياً • دواجن طازجة • جودة عالية</p>
    </div>
    <div id="meatGrid" style="display:grid;grid-template-columns:repeat(auto-fill,minmax(190px,1fr));gap:16px;"></div>
  </div>
</section>

<!-- ===== DAIRY ===== -->
<section id="dairy" style="padding:60px 20px;background:linear-gradient(135deg,#f0f8ff,#e3f2fd);">
  <div style="max-width:1400px;margin:0 auto;">
    <div style="text-align:center;margin-bottom:36px;" class="reveal">
      <div style="display:inline-flex;align-items:center;gap:8px;background:#2196F3;color:white;padding:6px 18px;border-radius:50px;font-size:.8rem;font-weight:700;margin-bottom:12px;">🥛 طازج كل يوم</div>
      <h2 class="sec-ttl" style="font-weight:900;font-size:2.2rem;color:#1565c0;display:block;margin-top:10px;">ألبان وأجبان ومنتجات</h2>
      <p style="color:#3a6b95;margin-top:22px;font-weight:600;">تشكيلة واسعة من أجود منتجات الألبان</p>
    </div>
    <div id="dairyGrid" style="display:grid;grid-template-columns:repeat(auto-fill,minmax(190px,1fr));gap:16px;"></div>
  </div>
</section>

<!-- ===== BAKERY ===== -->
<section id="bakery" style="padding:60px 20px;background:linear-gradient(135deg,#fffbf0,#fff3e0);">
  <div style="max-width:1400px;margin:0 auto;">
    <div style="text-align:center;margin-bottom:36px;" class="reveal">
      <div style="display:inline-flex;align-items:center;gap:8px;background:#FF9800;color:white;padding:6px 18px;border-radius:50px;font-size:.8rem;font-weight:700;margin-bottom:12px;">🍞 طازج من الفرن</div>
      <h2 class="sec-ttl" style="font-weight:900;font-size:2.2rem;color:#e65100;display:block;margin-top:10px;">مخبوزات وحلويات</h2>
      <p style="color:#7d4e1a;margin-top:22px;font-weight:600;">عيش طازج • حلويات شرقية وغربية • كيك وتورتات</p>
    </div>
    <div id="bakeryGrid" style="display:grid;grid-template-columns:repeat(auto-fill,minmax(190px,1fr));gap:16px;"></div>
  </div>
</section>

<!-- ===== GROCERY ===== -->
<section id="grocery" style="padding:60px 20px;background:linear-gradient(135deg,#faf5ff,var(--pl));">
  <div style="max-width:1400px;margin:0 auto;">
    <div style="text-align:center;margin-bottom:36px;" class="reveal">
      <div style="display:inline-flex;align-items:center;gap:8px;background:var(--p);color:white;padding:6px 18px;border-radius:50px;font-size:.8rem;font-weight:700;margin-bottom:12px;">🥫 +300 منتج</div>
      <h2 class="sec-ttl" style="font-weight:900;font-size:2.2rem;color:var(--pd);display:block;margin-top:10px;">بقالة ومواد غذائية</h2>
      <p style="color:#6b4b8a;margin-top:22px;font-weight:600;">كل ما تحتاجه من مواد غذائية ومعلبات وزيوت</p>
    </div>
    <div id="groceryGrid" style="display:grid;grid-template-columns:repeat(auto-fill,minmax(190px,1fr));gap:16px;"></div>
  </div>
</section>

<!-- ===== CLEANING ===== -->
<section id="cleaning" style="padding:60px 20px;background:linear-gradient(135deg,#f0fdfa,#e0f2f1);">
  <div style="max-width:1400px;margin:0 auto;">
    <div style="text-align:center;margin-bottom:36px;" class="reveal">
      <div style="display:inline-flex;align-items:center;gap:8px;background:#009688;color:white;padding:6px 18px;border-radius:50px;font-size:.8rem;font-weight:700;margin-bottom:12px;">✨ جودة مضمونة</div>
      <h2 class="sec-ttl" style="font-weight:900;font-size:2.2rem;color:#00695c;display:block;margin-top:10px;">منظفات ومستلزمات المنزل</h2>
      <p style="color:#3d7a72;margin-top:22px;font-weight:600;">أفضل منتجات النظافة والعناية بالمنزل والشخصية</p>
    </div>
    <div id="cleaningGrid" style="display:grid;grid-template-columns:repeat(auto-fill,minmax(190px,1fr));gap:16px;"></div>
  </div>
</section>

<!-- ===== BEVERAGES ===== -->
<section id="beverages" style="padding:60px 20px;background:linear-gradient(135deg,#fff8f0,#fce4ec);">
  <div style="max-width:1400px;margin:0 auto;">
    <div style="text-align:center;margin-bottom:36px;" class="reveal">
      <div style="display:inline-flex;align-items:center;gap:8px;background:#e91e63;color:white;padding:6px 18px;border-radius:50px;font-size:.8rem;font-weight:700;margin-bottom:12px;">🧃 مشروبات متنوعة</div>
      <h2 class="sec-ttl" style="font-weight:900;font-size:2.2rem;color:#880e4f;display:block;margin-top:10px;">مشروبات وعصائر</h2>
      <p style="color:#7c3a5c;margin-top:22px;font-weight:600;">مياه • عصائر طبيعية • مشروبات غازية • شاي وقهوة</p>
    </div>
    <div id="beveragesGrid" style="display:grid;grid-template-columns:repeat(auto-fill,minmax(190px,1fr));gap:16px;"></div>
  </div>
</section>

<!-- ===== FROZEN ===== -->
<section id="frozen" style="padding:60px 20px;background:linear-gradient(135deg,#f0f8ff,#e8eaf6);">
  <div style="max-width:1400px;margin:0 auto;">
    <div style="text-align:center;margin-bottom:36px;" class="reveal">
      <div style="display:inline-flex;align-items:center;gap:8px;background:#3f51b5;color:white;padding:6px 18px;border-radius:50px;font-size:.8rem;font-weight:700;margin-bottom:12px;">❄️ مجمدات فاخرة</div>
      <h2 class="sec-ttl" style="font-weight:900;font-size:2.2rem;color:#283593;display:block;margin-top:10px;">مجمدات وأغذية جاهزة</h2>
      <p style="color:#3a4a80;margin-top:22px;font-weight:600;">بيتزا • برجر • كفتة • شرائح مجمدة وأكثر</p>
    </div>
    <div id="frozenGrid" style="display:grid;grid-template-columns:repeat(auto-fill,minmax(190px,1fr));gap:16px;"></div>
  </div>
</section>

<!-- ===== SNACKS ===== -->
<section id="snacks" style="padding:60px 20px;background:linear-gradient(135deg,#fffde7,#fff9c4);">
  <div style="max-width:1400px;margin:0 auto;">
    <div style="text-align:center;margin-bottom:36px;" class="reveal">
      <div style="display:inline-flex;align-items:center;gap:8px;background:#FFC107;color:#333;padding:6px 18px;border-radius:50px;font-size:.8rem;font-weight:700;margin-bottom:12px;">🍿 سناكس ومكسرات</div>
      <h2 class="sec-ttl" style="font-weight:900;font-size:2.2rem;color:#f57f17;display:block;margin-top:10px;">مكسرات وسناكس وحلويات</h2>
      <p style="color:#8a6000;margin-top:22px;font-weight:600;">شيبسي • مكسرات • شوكولاتة • بسكويت وأكثر</p>
    </div>
    <div id="snacksGrid" style="display:grid;grid-template-columns:repeat(auto-fill,minmax(190px,1fr));gap:16px;"></div>
  </div>
</section>

<!-- ===== BABY & PERSONAL CARE ===== -->
<section id="baby" style="padding:60px 20px;background:linear-gradient(135deg,#fce4ec,#fce4ec);">
  <div style="max-width:1400px;margin:0 auto;">
    <div style="text-align:center;margin-bottom:36px;" class="reveal">
      <div style="display:inline-flex;align-items:center;gap:8px;background:#e91e63;color:white;padding:6px 18px;border-radius:50px;font-size:.8rem;font-weight:700;margin-bottom:12px;">👶 عناية وحماية</div>
      <h2 class="sec-ttl" style="font-weight:900;font-size:2.2rem;color:#880e4f;display:block;margin-top:10px;">عناية شخصية وأطفال</h2>
      <p style="color:#7c3050;margin-top:22px;font-weight:600;">حفاضات • مناديل • شامبو • صابون وكريمات</p>
    </div>
    <div id="babyGrid" style="display:grid;grid-template-columns:repeat(auto-fill,minmax(190px,1fr));gap:16px;"></div>
  </div>
</section>

<!-- ===== ABOUT ===== -->
<section id="about" style="padding:70px 20px;background:linear-gradient(135deg,#f8f0ff,#fff9d6);">
  <div style="max-width:1400px;margin:0 auto;display:grid;grid-template-columns:1fr 1fr;gap:50px;align-items:center;" class="about-grid">
    <div class="reveal">
      <div style="display:inline-flex;align-items:center;gap:8px;background:var(--pl);color:var(--pd);padding:7px 18px;border-radius:50px;font-size:.8rem;font-weight:700;margin-bottom:18px;">ℹ️ قصة تاليا</div>
      <h2 style="font-weight:900;font-size:2.2rem;color:var(--pd);margin-bottom:16px;line-height:1.2;">تاليا.. أكثر من مجرد ماركت!<br><span style="color:var(--yd);">نحن جزء من بيتك</span></h2>
      <p style="color:#666;line-height:1.85;margin-bottom:14px;font-size:.95rem;">هايبر وماركت تاليا هو الخيار الأول للتسوق في المنزلة دقهلية منذ سنوات. نقدم أجود المنتجات الطازجة من خضروات ولحوم وألبان وبقالة وكل ما يحتاجه بيتك بأفضل الأسعار وأعلى جودة.</p>
      <p style="color:#666;line-height:1.85;margin-bottom:24px;font-size:.95rem;">نؤمن بأن كل عائلة تستحق أفضل المنتجات بأسعار في متناول الجميع. شعارنا: <strong style="color:var(--pd);">"اشترِ أكثر ووفر أكثر"</strong> وهذا وعدنا لك دائماً.</p>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-bottom:24px;">
        <div style="background:white;border-radius:16px;padding:16px;box-shadow:0 4px 15px rgba(0,0,0,.06);">✅ <strong>منتجات طازجة يومياً</strong></div>
        <div style="background:white;border-radius:16px;padding:16px;box-shadow:0 4px 15px rgba(0,0,0,.06);">💰 <strong>أسعار تنافسية</strong></div>
        <div style="background:white;border-radius:16px;padding:16px;box-shadow:0 4px 15px rgba(0,0,0,.06);">🚚 <strong>توصيل سريع</strong></div>
        <div style="background:white;border-radius:16px;padding:16px;box-shadow:0 4px 15px rgba(0,0,0,.06);">🌟 <strong>خدمة مميزة</strong></div>
        <div style="background:white;border-radius:16px;padding:16px;box-shadow:0 4px 15px rgba(0,0,0,.06);">🔄 <strong>استبدال فوري</strong></div>
        <div style="background:white;border-radius:16px;padding:16px;box-shadow:0 4px 15px rgba(0,0,0,.06);">📦 <strong>+800 منتج</strong></div>
      </div>
      <a href="tel:01284756252" class="btn-p" style="padding:14px 28px;border-radius:16px;font-weight:900;font-size:1rem;text-decoration:none;display:inline-block;">📞 اتصل بنا الآن</a>
    </div>
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:12px;" class="reveal">
      <div class="img-wr" style="border-radius:20px;overflow:hidden;height:220px;grid-row:span 2;">
        <img src="https://images.unsplash.com/photo-1542838132-92c53300491e?w=400&q=80" style="width:100%;height:100%;object-fit:cover;" alt="">
      </div>
      <div class="img-wr" style="border-radius:20px;overflow:hidden;height:104px;">
        <img src="https://images.unsplash.com/photo-1540420773420-3366772f4999?w=400&q=80" style="width:100%;height:100%;object-fit:cover;" alt="">
      </div>
      <div class="img-wr" style="border-radius:20px;overflow:hidden;height:104px;">
        <img src="https://images.unsplash.com/photo-1607623814075-e51df1bdc82f?w=400&q=80" style="width:100%;height:100%;object-fit:cover;" alt="">
      </div>
    </div>
  </div>
</section>

<!-- ===== DELIVERY ===== -->
<section style="padding:70px 20px;background:linear-gradient(135deg,var(--pp),var(--p));">
  <div style="max-width:1400px;margin:0 auto;text-align:center;">
    <h2 style="font-weight:900;font-size:2.2rem;color:white;margin-bottom:10px;">خدمة التوصيل 🚚</h2>
    <p style="color:rgba(255,255,255,.8);font-weight:600;margin-bottom:40px;">نوصل لباب بيتك في المنزلة بأسرع وقت!</p>
    <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:20px;margin-bottom:36px;">
      <div style="background:rgba(255,255,255,.1);backdrop-filter:blur(10px);border-radius:22px;padding:30px 22px;text-align:center;border:1px solid rgba(255,255,255,.2);color:white;" class="reveal">
        <div style="font-size:3rem;margin-bottom:12px;">📱</div>
        <h3 style="font-weight:900;font-size:1.1rem;margin-bottom:8px;">اطلب بسهولة</h3>
        <p style="color:rgba(255,255,255,.75);font-size:.85rem;line-height:1.6;">اتصل أو واتساب وسنجهز طلبك فوراً بدون أي تعقيد</p>
      </div>
      <div style="background:rgba(255,255,255,.1);backdrop-filter:blur(10px);border-radius:22px;padding:30px 22px;text-align:center;border:1px solid rgba(255,255,255,.2);color:white;" class="reveal">
        <div style="font-size:3rem;margin-bottom:12px;">⚡</div>
        <h3 style="font-weight:900;font-size:1.1rem;margin-bottom:8px;">توصيل سريع</h3>
        <p style="color:rgba(255,255,255,.75);font-size:.85rem;line-height:1.6;">30-60 دقيقة داخل المنزلة</p>
        <div style="background:#FFD700;color:#333;border-radius:20px;padding:5px 16px;display:inline-block;margin-top:10px;font-weight:900;font-size:.82rem;">30-60 دقيقة ⚡</div>
      </div>
      <div style="background:rgba(255,255,255,.1);backdrop-filter:blur(10px);border-radius:22px;padding:30px 22px;text-align:center;border:1px solid rgba(255,255,255,.2);color:white;" class="reveal">
        <div style="font-size:3rem;margin-bottom:12px;">💰</div>
        <h3 style="font-weight:900;font-size:1.1rem;margin-bottom:8px;">توصيل مجاني</h3>
        <p style="color:rgba(255,255,255,.75);font-size:.85rem;line-height:1.6;">مجاني على الطلبات فوق 200 جنيه</p>
      </div>
      <div style="background:rgba(255,255,255,.1);backdrop-filter:blur(10px);border-radius:22px;padding:30px 22px;text-align:center;border:1px solid rgba(255,255,255,.2);color:white;" class="reveal">
        <div style="font-size:3rem;margin-bottom:12px;">😍</div>
        <h3 style="font-weight:900;font-size:1.1rem;margin-bottom:8px;">رضا مضمون</h3>
        <p style="color:rgba(255,255,255,.75);font-size:.85rem;line-height:1.6;">أي منتج مش عاجبك نستبدله فوراً</p>
      </div>
    </div>
    <a href="https://wa.me/201284756252?text=مرحباً، أريد الطلب من هايبر وماركت تاليا" target="_blank" style="display:inline-flex;align-items:center;gap:10px;background:#25D366;color:white;padding:16px 36px;border-radius:20px;font-weight:900;font-size:1.05rem;text-decoration:none;box-shadow:0 8px 25px rgba(37,211,102,.4);transition:all .3s;" onmouseover="this.style.transform='scale(1.05)'" onmouseout="this.style.transform='scale(1)'">
      <svg width="24" height="24" viewBox="0 0 24 24" fill="white"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
      اطلب عبر واتساب الآن
    </a>
  </div>
</section>

<!-- ===== TESTIMONIALS ===== -->
<section style="padding:70px 20px;background:#f8f8f8;">
  <div style="max-width:1400px;margin:0 auto;">
    <div style="text-align:center;margin-bottom:40px;" class="reveal">
      <h2 class="sec-ttl" style="font-weight:900;font-size:2.2rem;color:var(--pd);display:inline-block;">عملاء تاليا بيقولوا إيه؟ 💬</h2>
      <p style="color:#888;margin-top:22px;font-weight:600;">آراء حقيقية من عائلات المنزلة</p>
    </div>
    <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:20px;" id="testimGrid"></div>
  </div>
</section>

<!-- ===== CONTACT ===== -->
<section style="padding:60px 20px;background:white;">
  <div style="max-width:800px;margin:0 auto;text-align:center;">
    <h2 style="font-weight:900;font-size:2rem;color:var(--pd);margin-bottom:32px;">تواصل معنا 📍</h2>
    <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:16px;">
      <div style="padding:24px;border-radius:22px;border:2px solid var(--pl);text-align:center;transition:border-color .3s;" onmouseover="this.style.borderColor='var(--p)'" onmouseout="this.style.borderColor='var(--pl)'">
        <div style="font-size:2.5rem;margin-bottom:10px;">📞</div>
        <div style="font-weight:700;color:#666;margin-bottom:6px;">اتصل بنا</div>
        <a href="tel:01284756252" style="font-weight:900;font-size:1.15rem;color:var(--pd);text-decoration:none;">01284756252</a>
      </div>
      <div style="padding:24px;border-radius:22px;border:2px solid var(--pl);text-align:center;" onmouseover="this.style.borderColor='var(--p)'" onmouseout="this.style.borderColor='var(--pl)'">
        <div style="font-size:2.5rem;margin-bottom:10px;">📍</div>
        <div style="font-weight:700;color:#666;margin-bottom:6px;">العنوان</div>
        <p style="font-weight:700;color:#555;font-size:.88rem;line-height:1.7;">المنزلة دقهلية<br>بجوار مسجد الجرايحي<br>خلف صيدلية مصباح</p>
      </div>
      <div style="padding:24px;border-radius:22px;border:2px solid var(--pl);text-align:center;" onmouseover="this.style.borderColor='var(--p)'" onmouseout="this.style.borderColor='var(--pl)'">
        <div style="font-size:2.5rem;margin-bottom:10px;">⏰</div>
        <div style="font-weight:700;color:#666;margin-bottom:6px;">مواعيد العمل</div>
        <p style="font-weight:700;color:#555;font-size:.88rem;line-height:1.7;">كل أيام الأسبوع<br>من 8 صباحاً<br>حتى 12 منتصف الليل</p>
      </div>
      <div style="padding:24px;border-radius:22px;border:2px solid #dcfce7;background:#f0fdf4;text-align:center;">
        <div style="font-size:2.5rem;margin-bottom:10px;">💬</div>
        <div style="font-weight:700;color:#666;margin-bottom:8px;">واتساب</div>
        <a href="https://wa.me/201284756252" target="_blank" style="background:#25D366;color:white;padding:8px 18px;border-radius:20px;font-weight:800;font-size:.85rem;text-decoration:none;display:inline-block;">تواصل الآن</a>
      </div>
    </div>
  </div>
</section>

<!-- ===== FOOTER ===== -->
<footer class="footer-bg" style="padding:60px 20px 30px;">
  <div style="max-width:1400px;margin:0 auto;">
    <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:36px;margin-bottom:48px;">
      <div>
        <div style="display:flex;align-items:center;gap:10px;margin-bottom:16px;">
          <div style="width:46px;height:46px;border-radius:14px;background:var(--y);display:flex;align-items:center;justify-content:center;font-weight:900;font-size:1.3rem;color:var(--pp);">ت</div>
          <div>
            <div style="font-weight:900;color:white;font-size:1rem;">هايبر وماركت تاليا</div>
            <div style="font-size:.72rem;color:#FFD700;font-weight:700;">تاليا حاجة حلوة في كل بيت</div>
          </div>
        </div>
        <p style="color:rgba(255,255,255,.55);font-size:.85rem;line-height:1.8;margin-bottom:16px;">وجهتك الأولى للتسوق في المنزلة دقهلية منذ سنوات. أجود المنتجات بأفضل الأسعار.</p>
        <div style="display:flex;gap:10px;">
          <a href="https://wa.me/201284756252" target="_blank" style="width:38px;height:38px;background:#25D366;border-radius:12px;display:flex;align-items:center;justify-content:center;text-decoration:none;">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="white"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
          </a>
          <a href="tel:01284756252" style="width:38px;height:38px;background:var(--p);border-radius:12px;display:flex;align-items:center;justify-content:center;font-size:1rem;text-decoration:none;">📞</a>
        </div>
      </div>
      <div>
        <h4 style="font-weight:900;color:#FFD700;margin-bottom:16px;font-size:1rem;">روابط سريعة</h4>
        <ul style="list-style:none;display:flex;flex-direction:column;gap:10px;">
          <li><a href="#home" style="color:rgba(255,255,255,.6);text-decoration:none;font-size:.85rem;font-weight:600;transition:color .2s;" onmouseover="this.style.color='#FFD700'" onmouseout="this.style.color='rgba(255,255,255,.6)'">🏠 الرئيسية</a></li>
          <li><a href="#offers" style="color:rgba(255,255,255,.6);text-decoration:none;font-size:.85rem;font-weight:600;" onmouseover="this.style.color='#FFD700'" onmouseout="this.style.color='rgba(255,255,255,.6)'">🔥 العروض الأسبوعية</a></li>
          <li><a href="#products" style="color:rgba(255,255,255,.6);text-decoration:none;font-size:.85rem;font-weight:600;" onmouseover="this.style.color='#FFD700'" onmouseout="this.style.color='rgba(255,255,255,.6)'">🛒 جميع المنتجات</a></li>
          <li><a href="#fresh" style="color:rgba(255,255,255,.6);text-decoration:none;font-size:.85rem;font-weight:600;" onmouseover="this.style.color='#FFD700'" onmouseout="this.style.color='rgba(255,255,255,.6)'">🥦 خضروات وفاكهة</a></li>
          <li><a href="#about" style="color:rgba(255,255,255,.6);text-decoration:none;font-size:.85rem;font-weight:600;" onmouseover="this.style.color='#FFD700'" onmouseout="this.style.color='rgba(255,255,255,.6)'">ℹ️ عن تاليا</a></li>
        </ul>
      </div>
      <div>
        <h4 style="font-weight:900;color:#FFD700;margin-bottom:16px;font-size:1rem;">أقسامنا</h4>
        <ul style="list-style:none;display:flex;flex-direction:column;gap:10px;">
          <li><a href="#fresh" style="color:rgba(255,255,255,.6);text-decoration:none;font-size:.85rem;font-weight:600;" onmouseover="this.style.color='#FFD700'" onmouseout="this.style.color='rgba(255,255,255,.6)'">🥦 خضروات وفاكهة</a></li>
          <li><a href="#meat" style="color:rgba(255,255,255,.6);text-decoration:none;font-size:.85rem;font-weight:600;" onmouseover="this.style.color='#FFD700'" onmouseout="this.style.color='rgba(255,255,255,.6)'">🥩 لحوم ودواجن</a></li>
          <li><a href="#dairy" style="color:rgba(255,255,255,.6);text-decoration:none;font-size:.85rem;font-weight:600;" onmouseover="this.style.color='#FFD700'" onmouseout="this.style.color='rgba(255,255,255,.6)'">🥛 ألبان وأجبان</a></li>
          <li><a href="#bakery" style="color:rgba(255,255,255,.6);text-decoration:none;font-size:.85rem;font-weight:600;" onmouseover="this.style.color='#FFD700'" onmouseout="this.style.color='rgba(255,255,255,.6)'">🍞 مخبوزات وحلويات</a></li>
          <li><a href="#grocery" style="color:rgba(255,255,255,.6);text-decoration:none;font-size:.85rem;font-weight:600;" onmouseover="this.style.color='#FFD700'" onmouseout="this.style.color='rgba(255,255,255,.6)'">🥫 بقالة ومعلبات</a></li>
          <li><a href="#cleaning" style="color:rgba(255,255,255,.6);text-decoration:none;font-size:.85rem;font-weight:600;" onmouseover="this.style.color='#FFD700'" onmouseout="this.style.color='rgba(255,255,255,.6)'">🧴 منظفات</a></li>
          <li><a href="#beverages" style="color:rgba(255,255,255,.6);text-decoration:none;font-size:.85rem;font-weight:600;" onmouseover="this.style.color='#FFD700'" onmouseout="this.style.color='rgba(255,255,255,.6)'">🧃 مشروبات</a></li>
          <li><a href="#snacks" style="color:rgba(255,255,255,.6);text-decoration:none;font-size:.85rem;font-weight:600;" onmouseover="this.style.color='#FFD700'" onmouseout="this.style.color='rgba(255,255,255,.6)'">🍿 سناكس ومكسرات</a></li>
        </ul>
      </div>
      <div>
        <h4 style="font-weight:900;color:#FFD700;margin-bottom:16px;font-size:1rem;">معلومات التواصل</h4>
        <div style="display:flex;flex-direction:column;gap:12px;">
          <div style="display:flex;gap:10px;align-items:flex-start;">
            <span style="font-size:1.1rem;margin-top:2px;">📍</span>
            <span style="color:rgba(255,255,255,.6);font-size:.85rem;font-weight:600;line-height:1.6;">المنزلة دقهلية<br>بجوار مسجد الجرايحي<br>خلف صيدلية مصباح</span>
          </div>
          <div style="display:flex;gap:10px;align-items:center;">
            <span style="font-size:1.1rem;">📞</span>
            <a href="tel:01284756252" style="color:rgba(255,255,255,.6);font-size:.85rem;font-weight:700;text-decoration:none;" onmouseover="this.style.color='#FFD700'" onmouseout="this.style.color='rgba(255,255,255,.6)'">01284756252</a>
          </div>
          <div style="display:flex;gap:10px;align-items:center;">
            <span style="font-size:1.1rem;">⏰</span>
            <span style="color:rgba(255,255,255,.6);font-size:.85rem;font-weight:600;">8ص - 12م • كل أيام الأسبوع</span>
          </div>
        </div>
        <div style="margin-top:18px;">
          <div style="color:rgba(255,255,255,.7);font-size:.82rem;font-weight:700;margin-bottom:10px;">وسائل الدفع:</div>
          <div style="display:flex;flex-wrap:wrap;gap:6px;">
            <span style="background:rgba(255,255,255,.1);color:rgba(255,255,255,.8);padding:4px 10px;border-radius:20px;font-size:.75rem;font-weight:600;">💵 نقداً</span>
            <span style="background:rgba(255,255,255,.1);color:rgba(255,255,255,.8);padding:4px 10px;border-radius:20px;font-size:.75rem;font-weight:600;">💳 فيزا</span>
            <span style="background:rgba(255,255,255,.1);color:rgba(255,255,255,.8);padding:4px 10px;border-radius:20px;font-size:.75rem;font-weight:600;">📱 فودافون كاش</span>
            <span style="background:rgba(255,255,255,.1);color:rgba(255,255,255,.8);padding:4px 10px;border-radius:20px;font-size:.75rem;font-weight:600;">💰 إنستاباي</span>
          </div>
        </div>
      </div>
    </div>
    <div style="border-top:1px solid rgba(255,255,255,.1);padding-top:24px;display:flex;flex-wrap:wrap;justify-content:space-between;align-items:center;gap:12px;color:rgba(255,255,255,.4);font-size:.8rem;">
      <span>© 2025 هايبر وماركت تاليا • جميع الحقوق محفوظة</span>
      <span>اشترِ أكثر ووفر أكثر 🛒</span>
      <span>صُنع بـ ❤️ للمنزلة دقهلية</span>
    </div>
  </div>
</footer>

<!-- WHATSAPP -->
<a href="https://wa.me/201284756252?text=مرحباً، أريد الطلب من هايبر وماركت تاليا" target="_blank" class="wa-btn">
  <div class="wa-ring"></div>
  <svg width="30" height="30" viewBox="0 0 24 24" fill="white"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
</a>

<!-- RESPONSIVE STYLES -->
<style>
@media(max-width:900px){.hero-grid{grid-template-columns:1fr !important;text-align:center;}.hero-grid>div:first-child{order:2;}.hero-grid>div:last-child{order:1;}.about-grid{grid-template-columns:1fr !important;}.desktop-nav{display:none !important;}.hidden-sm{display:none !important;}}
@media(max-width:640px){.hidden-mobile{display:none;}.show-mobile{display:flex !important;}.search-wrap{display:none;}}
@media(min-width:641px){.show-mobile{display:none !important;}}
</style>

<script>
// ========== ALL DATA ==========
const CATS = [
  {id:'all',name:'الكل',icon:'🛒',color:'#F3E5F5',border:'#9C27B0',count:120},
  {id:'fresh',name:'خضروات وفاكهة',icon:'🥦',color:'#E8F5E9',border:'#4CAF50',count:35},
  {id:'meat',name:'لحوم ودواجن',icon:'🥩',color:'#FFEBEE',border:'#F44336',count:22},
  {id:'dairy',name:'ألبان وأجبان',icon:'🥛',color:'#E3F2FD',border:'#2196F3',count:28},
  {id:'bakery',name:'مخبوزات',icon:'🍞',color:'#FFF3E0',border:'#FF9800',count:18},
  {id:'grocery',name:'بقالة ومعلبات',icon:'🥫',color:'#F3E5F5',border:'#9C27B0',count:55},
  {id:'cleaning',name:'منظفات',icon:'🧴',color:'#E0F2F1',border:'#009688',count:30},
  {id:'beverages',name:'مشروبات',icon:'🧃',color:'#FCE4EC',border:'#E91E63',count:25},
  {id:'frozen',name:'مجمدات',icon:'❄️',color:'#E8EAF6',border:'#3F51B5',count:20},
  {id:'snacks',name:'سناكس ومكسرات',icon:'🍿',color:'#FFFDE7',border:'#FFC107',count:40},
  {id:'baby',name:'عناية شخصية',icon:'🧼',color:'#FCE4EC',border:'#E91E63',count:22},
];

const PRODUCTS = [
  // FRESH PRODUCE
  {id:1,name:'طماطم طازجة',cat:'fresh',price:8,old:12,unit:'كيلو',rating:4.9,rev:312,img:'https://images.unsplash.com/photo-1546470427-e26264be0b0d?w=300&q=75',badge:'طازج',disc:33},
  {id:2,name:'موز أصفر',cat:'fresh',price:15,old:20,unit:'كيلو',rating:4.8,rev:189,img:'https://images.unsplash.com/photo-1571771894821-ce9b6c11b08e?w=300&q=75',badge:'عرض',disc:25},
  {id:3,name:'خيار طازج',cat:'fresh',price:6,old:9,unit:'كيلو',rating:4.7,rev:145,img:'https://images.unsplash.com/photo-1604977042946-1eecc30f269e?w=300&q=75',badge:'طازج',disc:33},
  {id:4,name:'تفاح أحمر',cat:'fresh',price:22,old:30,unit:'كيلو',rating:4.8,rev:201,img:'https://images.unsplash.com/photo-1568702846914-96b305d2aaeb?w=300&q=75',badge:'مستورد',disc:27},
  {id:5,name:'فراولة طازجة',cat:'fresh',price:25,old:35,unit:'كيلو',rating:4.9,rev:98,img:'https://images.unsplash.com/photo-1464965911861-746a04b4bca6?w=300&q=75',badge:'موسمي',disc:29},
  {id:6,name:'برتقال بلدي',cat:'fresh',price:12,old:16,unit:'كيلو',rating:4.7,rev:167,img:'https://images.unsplash.com/photo-1582979512210-99b6a53386f9?w=300&q=75',badge:'طازج',disc:25},
  {id:7,name:'بطاطس',cat:'fresh',price:7,old:10,unit:'كيلو',rating:4.6,rev:289,img:'https://images.unsplash.com/photo-1518977676601-b53f82aba655?w=300&q=75',badge:'',disc:30},
  {id:8,name:'بصل جاف',cat:'fresh',price:5,old:7,unit:'كيلو',rating:4.5,rev:198,img:'https://images.unsplash.com/photo-1518473563980-5fde24db7bf2?w=300&q=75',badge:'',disc:29},
  {id:9,name:'ثوم بلدي',cat:'fresh',price:35,old:45,unit:'كيلو',rating:4.8,rev:134,img:'https://images.unsplash.com/photo-1471178408013-0a07f08a1e28?w=300&q=75',badge:'بلدي',disc:22},
  {id:10,name:'فلفل رومي ملون',cat:'fresh',price:18,old:25,unit:'كيلو',rating:4.7,rev:112,img:'https://images.unsplash.com/photo-1563565375-f3fdfdbefa83?w=300&q=75',badge:'',disc:28},
  {id:11,name:'جزر طازج',cat:'fresh',price:6,old:9,unit:'كيلو',rating:4.6,rev:156,img:'https://images.unsplash.com/photo-1445282768818-728615cc910a?w=300&q=75',badge:'طازج',disc:33},
  {id:12,name:'ليمون أصفر',cat:'fresh',price:20,old:28,unit:'كيلو',rating:4.8,rev:178,img:'https://images.unsplash.com/photo-1588421357574-87938a86fa28?w=300&q=75',badge:'',disc:29},
  {id:13,name:'مانجو فاخرة',cat:'fresh',price:28,old:38,unit:'كيلو',rating:4.9,rev:89,img:'https://images.unsplash.com/photo-1553279768-865429fa0078?w=300&q=75',badge:'موسمي',disc:26},
  {id:14,name:'عنب أخضر',cat:'fresh',price:30,old:40,unit:'كيلو',rating:4.7,rev:102,img:'https://images.unsplash.com/photo-1537640538966-79f369143f8f?w=300&q=75',badge:'طازج',disc:25},
  {id:15,name:'بطيخ أحمر',cat:'fresh',price:5,old:7,unit:'كيلو',rating:4.8,rev:234,img:'https://images.unsplash.com/photo-1587049352846-4a222e784d38?w=300&q=75',badge:'موسمي',disc:29},
  // MEAT
  {id:16,name:'دجاج كامل طازج',cat:'meat',price:65,old:80,unit:'كيلو',rating:4.7,rev:312,img:'https://images.unsplash.com/photo-1587593810167-a84920ea0781?w=300&q=75',badge:'طازج',disc:19},
  {id:17,name:'لحم بتلو طازج',cat:'meat',price:180,old:220,unit:'كيلو',rating:4.8,rev:198,img:'https://images.unsplash.com/photo-1607623814075-e51df1bdc82f?w=300&q=75',badge:'طازج',disc:18},
  {id:18,name:'كبدة دجاج',cat:'meat',price:35,old:45,unit:'كيلو',rating:4.5,rev:145,img:'https://images.unsplash.com/photo-1606851094695-fb4a2f73e1fd?w=300&q=75',badge:'طازج',disc:22},
  {id:19,name:'لحم ضاني طازج',cat:'meat',price:250,old:300,unit:'كيلو',rating:4.9,rev:89,img:'https://images.unsplash.com/photo-1529692236671-f1f6cf9683ba?w=300&q=75',badge:'فاخر',disc:17},
  {id:20,name:'فراخ بانيه',cat:'meat',price:75,old:95,unit:'كيلو',rating:4.6,rev:167,img:'https://images.unsplash.com/photo-1562967914-608f82629710?w=300&q=75',badge:'',disc:21},
  {id:21,name:'سمك بوري طازج',cat:'meat',price:90,old:120,unit:'كيلو',rating:4.7,rev:134,img:'https://images.unsplash.com/photo-1510626176961-4b57d4fbad03?w=300&q=75',badge:'طازج',disc:25},
  {id:22,name:'كبدة بتلو',cat:'meat',price:120,old:150,unit:'كيلو',rating:4.6,rev:98,img:'https://images.unsplash.com/photo-1504674900247-0877df9cc836?w=300&q=75',badge:'طازج',disc:20},
  {id:23,name:'جمبري طازج',cat:'meat',price:200,old:260,unit:'كيلو',rating:4.9,rev:76,img:'https://images.unsplash.com/photo-1565680018434-b513d5e5fd47?w=300&q=75',badge:'فاخر',disc:23},
  // DAIRY
  {id:24,name:'لبن كاملة الدسم',cat:'dairy',price:22,old:26,unit:'لتر',rating:4.8,rev:456,img:'https://images.unsplash.com/photo-1550583724-b2692b85b150?w=300&q=75',badge:'طازج',disc:15},
  {id:25,name:'بيض بلدي طازج',cat:'dairy',price:48,old:60,unit:'30 بيضة',rating:4.9,rev:678,img:'https://images.unsplash.com/photo-1582722872445-44dc5f7e3c8f?w=300&q=75',badge:'بلدي',disc:20},
  {id:26,name:'جبنة بيضاء',cat:'dairy',price:38,old:48,unit:'250 جم',rating:4.8,rev:312,img:'https://images.unsplash.com/photo-1486297678162-eb2a19b0a32d?w=300&q=75',badge:'',disc:21},
  {id:27,name:'زبادي طبيعي',cat:'dairy',price:8,old:10,unit:'كوب',rating:4.7,rev:234,img:'https://images.unsplash.com/photo-1488477181946-6428a0291777?w=300&q=75',badge:'طازج',disc:20},
  {id:28,name:'جبنة رومي',cat:'dairy',price:85,old:110,unit:'كيلو',rating:4.7,rev:145,img:'https://images.unsplash.com/photo-1486297678162-eb2a19b0a32d?w=300&q=75',badge:'',disc:23},
  {id:29,name:'قشطة طازجة',cat:'dairy',price:18,old:24,unit:'250 جم',rating:4.8,rev:189,img:'https://images.unsplash.com/photo-1559181567-c3190ca9be46?w=300&q=75',badge:'طازج',disc:25},
  {id:30,name:'زبدة طبيعية',cat:'dairy',price:32,old:40,unit:'200 جم',rating:4.7,rev:167,img:'https://images.unsplash.com/photo-1589985270826-4b7bb135bc9d?w=300&q=75',badge:'',disc:20},
  {id:31,name:'لبن مخيض',cat:'dairy',price:12,old:16,unit:'لتر',rating:4.6,rev:123,img:'https://images.unsplash.com/photo-1550583724-b2692b85b150?w=300&q=75',badge:'طازج',disc:25},
  // BAKERY
  {id:32,name:'عيش بلدي',cat:'bakery',price:5,old:null,unit:'رغيف',rating:4.9,rev:890,img:'https://images.unsplash.com/photo-1549931319-a545dcf3bc7b?w=300&q=75',badge:'طازج',disc:0},
  {id:33,name:'كيك شوكولاتة',cat:'bakery',price:55,old:70,unit:'كيلو',rating:4.8,rev:234,img:'https://images.unsplash.com/photo-1578985545062-69928b1d9587?w=300&q=75',badge:'يومي',disc:21},
  {id:34,name:'فطير مشلتت',cat:'bakery',price:15,old:20,unit:'حبة',rating:4.7,rev:312,img:'https://images.unsplash.com/photo-1558961363-fa8fdf82db35?w=300&q=75',badge:'طازج',disc:25},
  {id:35,name:'بسكويت بالزبدة',cat:'bakery',price:18,old:24,unit:'علبة',rating:4.6,rev:189,img:'https://images.unsplash.com/photo-1499636136210-6f4ee915583e?w=300&q=75',badge:'',disc:25},
  {id:36,name:'كرواسون',cat:'bakery',price:8,old:10,unit:'حبة',rating:4.7,rev:145,img:'https://images.unsplash.com/photo-1555507036-ab1f4038808a?w=300&q=75',badge:'طازج',disc:20},
  {id:37,name:'خبز توست',cat:'bakery',price:12,old:15,unit:'كيس',rating:4.8,rev:267,img:'https://images.unsplash.com/photo-1509440159596-0249088772ff?w=300&q=75',badge:'',disc:20},
  {id:38,name:'حلاوة طحينية',cat:'bakery',price:25,old:32,unit:'250 جم',rating:4.7,rev:198,img:'https://images.unsplash.com/photo-1541598977-8b7eacd44fba?w=300&q=75',badge:'بلدي',disc:22},
  // GROCERY
  {id:39,name:'أرز مصري',cat:'grocery',price:28,old:36,unit:'كيلو',rating:4.7,rev:456,img:'https://images.unsplash.com/photo-1586201375761-83865001e31c?w=300&q=75',badge:'',disc:22},
  {id:40,name:'سكر أبيض',cat:'grocery',price:38,old:45,unit:'كيلو',rating:4.8,rev:345,img:'https://images.unsplash.com/photo-1558618666-fcd25c85cd64?w=300&q=75',badge:'',disc:16},
  {id:41,name:'زيت عباد الشمس',cat:'grocery',price:88,old:110,unit:'لتر',rating:4.6,rev:289,img:'https://images.unsplash.com/photo-1474979266404-7eaacbcd87c5?w=300&q=75',badge:'عرض',disc:20},
  {id:42,name:'مكرونة سباجيتي',cat:'grocery',price:12,old:16,unit:'500 جم',rating:4.7,rev:234,img:'https://images.unsplash.com/photo-1555949258-eb67b1ef0ceb?w=300&q=75',badge:'',disc:25},
  {id:43,name:'طحين أبيض',cat:'grocery',price:22,old:28,unit:'كيلو',rating:4.6,rev:312,img:'https://images.unsplash.com/photo-1574323347407-f5e1ad6d020b?w=300&q=75',badge:'',disc:21},
  {id:44,name:'عدس أحمر',cat:'grocery',price:18,old:24,unit:'كيلو',rating:4.7,rev:189,img:'https://images.unsplash.com/photo-1585666778622-3b4fb8afc1f3?w=300&q=75',badge:'',disc:25},
  {id:45,name:'فول مدمس معلب',cat:'grocery',price:8,old:11,unit:'علبة',rating:4.6,rev:345,img:'https://images.unsplash.com/photo-1593030103854-fb45f8eda9a9?w=300&q=75',badge:'عرض',disc:27},
  {id:46,name:'صلصة طماطم',cat:'grocery',price:6,old:9,unit:'علبة',rating:4.5,rev:267,img:'https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=300&q=75',badge:'',disc:33},
  {id:47,name:'ملح يودي',cat:'grocery',price:4,old:6,unit:'كيلو',rating:4.7,rev:234,img:'https://images.unsplash.com/photo-1518110925495-5fe2fda0442c?w=300&q=75',badge:'',disc:33},
  {id:48,name:'خل أبيض',cat:'grocery',price:6,old:8,unit:'لتر',rating:4.5,rev:145,img:'https://images.unsplash.com/photo-1623428187969-5da2dcea5ebf?w=300&q=75',badge:'',disc:25},
  {id:49,name:'زيت زيتون',cat:'grocery',price:120,old:150,unit:'750 مل',rating:4.9,rev:178,img:'https://images.unsplash.com/photo-1474979266404-7eaacbcd87c5?w=300&q=75',badge:'فاخر',disc:20},
  {id:50,name:'تونة معلبة',cat:'grocery',price:22,old:28,unit:'علبة',rating:4.7,rev:312,img:'https://images.unsplash.com/photo-1562575214-da9fcf59b907?w=300&q=75',badge:'عرض',disc:21},
  {id:51,name:'معكرونة بنة',cat:'grocery',price:14,old:18,unit:'500 جم',rating:4.6,rev:189,img:'https://images.unsplash.com/photo-1612927601601-6638404737ce?w=300&q=75',badge:'',disc:22},
  {id:52,name:'كاتشب هاينز',cat:'grocery',price:28,old:36,unit:'500 جم',rating:4.8,rev:234,img:'https://images.unsplash.com/photo-1607619662634-3ac55ec0e216?w=300&q=75',badge:'',disc:22},
  // CLEANING
  {id:53,name:'صابون غسيل يد',cat:'cleaning',price:12,old:16,unit:'قطعة',rating:4.6,rev:234,img:'https://images.unsplash.com/photo-1528740561583-dc2efdf97fca?w=300&q=75',badge:'عرض',disc:25},
  {id:54,name:'تايد أريال',cat:'cleaning',price:35,old:45,unit:'كيلو',rating:4.8,rev:312,img:'https://images.unsplash.com/photo-1585421514738-01798e348b17?w=300&q=75',badge:'عرض',disc:22},
  {id:55,name:'برايت للصحون',cat:'cleaning',price:18,old:24,unit:'لتر',rating:4.7,rev:189,img:'https://images.unsplash.com/photo-1563453392212-326f5e854473?w=300&q=75',badge:'',disc:25},
  {id:56,name:'فينيل للأرضيات',cat:'cleaning',price:22,old:30,unit:'لتر',rating:4.6,rev:167,img:'https://images.unsplash.com/photo-1563453392212-326f5e854473?w=300&q=75',badge:'',disc:27},
  {id:57,name:'ويندكس للزجاج',cat:'cleaning',price:28,old:36,unit:'500 مل',rating:4.7,rev:134,img:'https://images.unsplash.com/photo-1563453392212-326f5e854473?w=300&q=75',badge:'',disc:22},
  {id:58,name:'كلور نقي',cat:'cleaning',price:15,old:20,unit:'لتر',rating:4.5,rev:201,img:'https://images.unsplash.com/photo-1585421514738-01798e348b17?w=300&q=75',badge:'',disc:25},
  {id:59,name:'إسفنجة مطبخ',cat:'cleaning',price:8,old:12,unit:'3 قطع',rating:4.5,rev:345,img:'https://images.unsplash.com/photo-1583258292688-d0213dc5a3a8?w=300&q=75',badge:'عرض',disc:33},
  {id:60,name:'كيس قمامة',cat:'cleaning',price:10,old:14,unit:'رول',rating:4.6,rev:267,img:'https://images.unsplash.com/photo-1584813470613-5b1c1cad3d8a?w=300&q=75',badge:'',disc:29},
  // BEVERAGES
  {id:61,name:'مياه نيلوفر',cat:'beverages',price:5,old:7,unit:'1.5 لتر',rating:4.7,rev:456,img:'https://images.unsplash.com/photo-1523362628745-0c100150b504?w=300&q=75',badge:'',disc:29},
  {id:62,name:'عصير برتقال طازج',cat:'beverages',price:15,old:20,unit:'لتر',rating:4.9,rev:234,img:'https://images.unsplash.com/photo-1621506289937-a8e4df240d0b?w=300&q=75',badge:'طازج',disc:25},
  {id:63,name:'كوكاكولا',cat:'beverages',price:8,old:10,unit:'500 مل',rating:4.6,rev:345,img:'https://images.unsplash.com/photo-1554866585-cd94860890b7?w=300&q=75',badge:'',disc:20},
  {id:64,name:'شاي ليبتون',cat:'beverages',price:28,old:36,unit:'100 كيس',rating:4.8,rev:312,img:'https://images.unsplash.com/photo-1544787219-7f47ccb76574?w=300&q=75',badge:'',disc:22},
  {id:65,name:'قهوة نسكافيه',cat:'beverages',price:45,old:58,unit:'200 جم',rating:4.8,rev:267,img:'https://images.unsplash.com/photo-1559056199-641a0ac8b55e?w=300&q=75',badge:'',disc:22},
  {id:66,name:'عصير مانجو',cat:'beverages',price:12,old:16,unit:'1 لتر',rating:4.7,rev:189,img:'https://images.unsplash.com/photo-1601924582970-9238bcb495d9?w=300&q=75',badge:'عرض',disc:25},
  {id:67,name:'مياه صغيرة',cat:'beverages',price:15,old:20,unit:'12 كارتونة',rating:4.5,rev:234,img:'https://images.unsplash.com/photo-1519671282429-b44660ead0a7?w=300&q=75',badge:'عرض',disc:25},
  {id:68,name:'بيبسي',cat:'beverages',price:7,old:9,unit:'500 مل',rating:4.5,rev:312,img:'https://images.unsplash.com/photo-1553456558-aff63285bdd1?w=300&q=75',badge:'',disc:22},
  // FROZEN
  {id:69,name:'بيتزا مجمدة',cat:'frozen',price:65,old:85,unit:'حبة',rating:4.5,rev:189,img:'https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?w=300&q=75',badge:'',disc:24},
  {id:70,name:'برجر لحم مجمد',cat:'frozen',price:85,old:110,unit:'4 قطع',rating:4.6,rev:145,img:'https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=300&q=75',badge:'',disc:23},
  {id:71,name:'كفتة مجمدة',cat:'frozen',price:75,old:95,unit:'كيلو',rating:4.7,rev:167,img:'https://images.unsplash.com/photo-1529193591184-b1d58069ecdd?w=300&q=75',badge:'',disc:21},
  {id:72,name:'بطاطس مجمدة',cat:'frozen',price:35,old:48,unit:'كيلو',rating:4.6,rev:234,img:'https://images.unsplash.com/photo-1541592106381-b31e9677c0e5?w=300&q=75',badge:'عرض',disc:27},
  {id:73,name:'نقانق مجمدة',cat:'frozen',price:45,old:60,unit:'500 جم',rating:4.4,rev:123,img:'https://images.unsplash.com/photo-1476224203421-9ac39bcb3327?w=300&q=75',badge:'',disc:25},
  {id:74,name:'سمك مجمد',cat:'frozen',price:70,old:90,unit:'كيلو',rating:4.6,rev:145,img:'https://images.unsplash.com/photo-1510130387422-82bed34b37e9?w=300&q=75',badge:'',disc:22},
  {id:75,name:'فلافل جاهزة',cat:'frozen',price:25,old:33,unit:'كيس',rating:4.5,rev:189,img:'https://images.unsplash.com/photo-1547592180-85f173990554?w=300&q=75',badge:'',disc:24},
  // SNACKS
  {id:76,name:'شيبسي ليز',cat:'snacks',price:8,old:10,unit:'كيس',rating:4.7,rev:456,img:'https://images.unsplash.com/photo-1566478989037-eec170784d0b?w=300&q=75',badge:'عرض',disc:20},
  {id:77,name:'شوكولاتة كيتكات',cat:'snacks',price:12,old:16,unit:'قطعة',rating:4.8,rev:345,img:'https://images.unsplash.com/photo-1481391319762-47dff72954d9?w=300&q=75',badge:'',disc:25},
  {id:78,name:'مكسرات مشكلة',cat:'snacks',price:55,old:70,unit:'500 جم',rating:4.8,rev:234,img:'https://images.unsplash.com/photo-1553787499-6f9133860278?w=300&q=75',badge:'فاخر',disc:21},
  {id:79,name:'بسكويت أوريو',cat:'snacks',price:14,old:18,unit:'علبة',rating:4.7,rev:312,img:'https://images.unsplash.com/photo-1558961363-fa8fdf82db35?w=300&q=75',badge:'',disc:22},
  {id:80,name:'لوز محمص',cat:'snacks',price:65,old:85,unit:'500 جم',rating:4.9,rev:178,img:'https://images.unsplash.com/photo-1508061253366-f7da158b6d46?w=300&q=75',badge:'فاخر',disc:24},
  {id:81,name:'كاشو فاخر',cat:'snacks',price:95,old:120,unit:'500 جم',rating:4.9,rev:145,img:'https://images.unsplash.com/photo-1548068748-87c9ad50a4a8?w=300&q=75',badge:'فاخر',disc:21},
  {id:82,name:'شوكولاتة ميلكا',cat:'snacks',price:35,old:45,unit:'100 جم',rating:4.8,rev:267,img:'https://images.unsplash.com/photo-1481391319762-47dff72954d9?w=300&q=75',badge:'مستورد',disc:22},
  {id:83,name:'فشار',cat:'snacks',price:6,old:8,unit:'كيس',rating:4.5,rev:189,img:'https://images.unsplash.com/photo-1585647347483-22b66260dfff?w=300&q=75',badge:'',disc:25},
  // BABY & PERSONAL CARE
  {id:84,name:'حفاضات بامبرز',cat:'baby',price:95,old:120,unit:'علبة',rating:4.9,rev:456,img:'https://images.unsplash.com/photo-1471874708565-aba2ad1ed0e2?w=300&q=75',badge:'عرض',disc:21},
  {id:85,name:'شامبو بانتين',cat:'baby',price:38,old:50,unit:'400 مل',rating:4.7,rev:312,img:'https://images.unsplash.com/photo-1571781926291-c477ebfd024b?w=300&q=75',badge:'',disc:24},
  {id:86,name:'صابون دوف',cat:'baby',price:18,old:24,unit:'3 قطع',rating:4.8,rev:234,img:'https://images.unsplash.com/photo-1584305574647-0cc949a2bb9f?w=300&q=75',badge:'عرض',disc:25},
  {id:87,name:'مناديل ويتس',cat:'baby',price:22,old:30,unit:'رزمة',rating:4.7,rev:345,img:'https://images.unsplash.com/photo-1583258292688-d0213dc5a3a8?w=300&q=75',badge:'عرض',disc:27},
  {id:88,name:'معجون أسنان كولجيت',cat:'baby',price:18,old:24,unit:'150 مل',rating:4.8,rev:267,img:'https://images.unsplash.com/photo-1607613009820-a29f7bb81c04?w=300&q=75',badge:'',disc:25},
  {id:89,name:'كريم نيفيا',cat:'baby',price:28,old:36,unit:'150 مل',rating:4.7,rev:189,img:'https://images.unsplash.com/photo-1556228841-a3c527ebefe5?w=300&q=75',badge:'',disc:22},
  {id:90,name:'مناديل أطفال',cat:'baby',price:15,old:20,unit:'رزمة',rating:4.8,rev:312,img:'https://images.unsplash.com/photo-1583258292688-d0213dc5a3a8?w=300&q=75',badge:'للأطفال',disc:25},
];

const OFFERS = [
  {id:201,name:'مشروع خضار الأسبوع',desc:'طماطم + خيار + بطاطس + بصل + جزر',price:45,old:85,disc:47,img:'https://images.unsplash.com/photo-1540420773420-3366772f4999?w=400&q=80',tag:'الأوفر'},
  {id:202,name:'عرض الألبان المميز',desc:'لبن + جبنة + زبادي + قشطة',price:75,old:120,disc:38,img:'https://images.unsplash.com/photo-1628088062854-d1870b4553da?w=400&q=80',tag:'للعائلة'},
  {id:203,name:'كرتونة بيض كاملة',desc:'30 بيضة بلدي طازجة يومياً',price:78,old:120,disc:35,img:'https://images.unsplash.com/photo-1518569656558-1f25e69d2fd4?w=400&q=80',tag:'طازج'},
  {id:204,name:'مواد تنظيف المنزل',desc:'تايد + برايت + صابون + فينيل',price:95,old:160,disc:41,img:'https://images.unsplash.com/photo-1585421514738-01798e348b17?w=400&q=80',tag:'توفير ضخم'},
  {id:205,name:'عرض لحوم وتوفير',desc:'دجاج + كبدة + فراخ بانيه',price:130,old:200,disc:35,img:'https://images.unsplash.com/photo-1607623814075-e51df1bdc82f?w=400&q=80',tag:'طازج يومي'},
  {id:206,name:'مشروب العيلة',desc:'مياه + عصير + كوكاكولا + شاي',price:60,old:100,disc:40,img:'https://images.unsplash.com/photo-1553456558-aff63285bdd1?w=400&q=80',tag:'للجميع'},
  {id:207,name:'سناكس العيلة',desc:'شيبسي + مكسرات + شوكولاتة + بسكويت',price:70,old:115,disc:39,img:'https://images.unsplash.com/photo-1566478989037-eec170784d0b?w=400&q=80',tag:'جديد'},
  {id:208,name:'عرض المخبوزات',desc:'عيش + كيك + كرواسون + حلاوة',price:40,old:65,disc:38,img:'https://images.unsplash.com/photo-1558961363-fa8fdf82db35?w=400&q=80',tag:'من الفرن'},
];

const TESTIMONIALS = [
  {name:'أم أحمد',loc:'المنزلة',txt:'تاليا من أحسن ماركتات المنزلة! الأسعار كويسة جداً والمنتجات طازجة دايماً. بتعامل معاهم من سنتين وملقيتش حاجة تزعلني 😍',stars:5},
  {name:'محمد سامي',loc:'المنزلة',txt:'التوصيل كان بسرعة جداً، مش فضلتش ساعة وجاء طلبي. والأسعار أحسن من أي حتة تانية. استمروا على نفس المستوى! 🙌',stars:5},
  {name:'نانسي محمود',loc:'المنزلة',txt:'جودة المنتجات ممتازة والمكان نضيف ومنظم. شغل ضمير وبيخوفوا على العميل. تاليا يستاهل كل التقييمات! ⭐',stars:5},
  {name:'هاني إبراهيم',loc:'المنزلة',txt:'الخضروات طازجة جداً وبتجيب من المزارع مباشرة. السعر معقول جداً مقارنة بأي حتة تانية. أنصح الكل بيه 👍',stars:5},
  {name:'سمر علي',loc:'المنزلة',txt:'اللحوم طازجة وبيذبحوا يومياً. الخدمة ممتازة والناس بتعاملك باحترام. من زمان وأنا بتعامل مع تاليا ❤️',stars:5},
  {name:'أحمد الغندور',loc:'المنزلة',txt:'أفضل ماركت في المنزلة بلا منافس! التشكيلة ضخمة وبيلاقي كل حاجة بيحتاجها. التوصيل سريع وموثوق جداً 🚀',stars:5},
];

// ========== STATE ==========
let cart={}, currentCat='all', shown=12;

// ========== CART ==========
function addToCart(id,name,price,img){
  cart[id] ? cart[id].qty++ : (cart[id]={id,name,price,img,qty:1});
  updateCartUI();
  toast(`✅ ${name} أُضيف للسلة!`);
  const btn=document.getElementById('cartBtn');
  btn.style.animation='shake .5s ease';
  setTimeout(()=>btn.style.animation='',600);
}
function removeItem(id){delete cart[id];updateCartUI();}
function changeQty(id,d){
  if(!cart[id])return;
  cart[id].qty+=d;
  if(cart[id].qty<=0)delete cart[id];
  updateCartUI();
}
function updateCartUI(){
  const items=Object.values(cart);
  const total=items.reduce((s,i)=>s+i.price*i.qty,0);
  const count=items.reduce((s,i)=>s+i.qty,0);
  const badge=document.getElementById('cntBadge');
  if(count>0){badge.textContent=count;badge.style.display='flex';}else badge.style.display='none';
  document.getElementById('cartTotal').textContent=total.toFixed(0)+' ج.م';
  const ci=document.getElementById('cartItems');
  const ce=document.getElementById('cartEmpty');
  const cf=document.getElementById('cartFooter');
  if(!items.length){ci.innerHTML='';ce.style.display='flex';cf.style.display='none';return;}
  ce.style.display='none';cf.style.display='block';
  ci.innerHTML=items.map(i=>`
    <div class="cart-item" style="display:flex;gap:12px;align-items:center;">
      <img src="${i.img}" style="width:56px;height:56px;border-radius:14px;object-fit:cover;flex-shrink:0;">
      <div style="flex:1;min-width:0;">
        <div style="font-weight:800;font-size:.88rem;color:#333;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;">${i.name}</div>
        <div style="font-weight:900;color:var(--pd);font-size:.9rem;">${i.price} ج.م</div>
      </div>
      <div style="display:flex;align-items:center;gap:6px;flex-shrink:0;">
        <button class="qty-btn" onclick="changeQty(${i.id},-1)">-</button>
        <span style="font-weight:900;min-width:20px;text-align:center;">${i.qty}</span>
        <button class="qty-btn" onclick="changeQty(${i.id},1)" style="background:var(--p);color:white;border-color:var(--p);">+</button>
        <button onclick="removeItem(${i.id})" style="width:28px;height:28px;border-radius:50%;background:#ffebee;color:#ef4444;border:none;cursor:pointer;font-size:.8rem;margin-right:4px;">✕</button>
      </div>
    </div>`).join('');
}
function toggleCart(){
  const s=document.getElementById('cartSide');
  const o=document.getElementById('ovl');
  if(s.classList.contains('open')){closeCart();}
  else{s.classList.add('open');o.classList.add('vis');document.body.style.overflow='hidden';}
}
function closeCart(){
  document.getElementById('cartSide').classList.remove('open');
  document.getElementById('ovl').classList.remove('vis');
  document.body.style.overflow='';
}
function closeAll(){closeCart();closeQV();}
function checkout(){
  if(!Object.keys(cart).length){toast('❌ السلة فارغة!');return;}
  closeCart();
  document.getElementById('successModal').classList.add('vis');
  cart={};updateCartUI();
}
function closeSuccess(){document.getElementById('successModal').classList.remove('vis');}

// ========== QUICK VIEW ==========
function openQV(id){
  const p=[...PRODUCTS,...OFFERS].find(x=>x.id==id);
  if(!p)return;
  document.getElementById('qvContent').innerHTML=`
    <div style="position:relative;">
      <button onclick="closeQV()" style="position:absolute;top:12px;right:12px;z-index:5;width:34px;height:34px;border-radius:50%;background:rgba(255,255,255,.9);border:none;cursor:pointer;font-size:1rem;box-shadow:0 3px 10px rgba(0,0,0,.15);">✕</button>
      <img src="${p.img}" style="width:100%;height:220px;object-fit:cover;">
      <div style="position:absolute;bottom:0;left:0;right:0;height:80px;background:linear-gradient(to top,rgba(0,0,0,.5),transparent);"></div>
      ${p.badge||p.tag?`<span style="position:absolute;bottom:12px;right:12px;background:var(--p);color:white;font-size:.75rem;font-weight:900;padding:4px 12px;border-radius:20px;">${p.badge||p.tag}</span>`:''}
    </div>
    <div style="padding:22px;">
      <h3 style="font-weight:900;font-size:1.3rem;color:#333;margin-bottom:6px;">${p.name}</h3>
      ${p.desc?`<p style="color:#888;font-size:.85rem;margin-bottom:12px;">${p.desc}</p>`:''}
      ${p.rev?`<div style="display:flex;align-items:center;gap:6px;margin-bottom:12px;"><span class="star">★★★★★</span><span style="font-size:.8rem;color:#999;">(${p.rev} تقييم)</span></div>`:''}
      <div style="display:flex;align-items:center;gap:12px;margin-bottom:18px;">
        <span style="font-weight:900;font-size:1.8rem;color:var(--pd);">${p.price} ج.م</span>
        ${p.old?`<span style="text-decoration:line-through;color:#aaa;font-size:1rem;">${p.old} ج.م</span><span style="background:#ffebee;color:#ef4444;font-size:.8rem;font-weight:900;padding:4px 10px;border-radius:20px;">وفر ${p.disc}%</span>`:''}
      </div>
      <div style="display:flex;gap:10px;">
        <button onclick="addToCart(${p.id},'${p.name.replace(/'/g,"\\'")}',${p.price},'${p.img}');closeQV();" class="btn-p" style="flex:1;padding:13px;border-radius:14px;font-weight:900;font-size:.95rem;font-family:'Cairo',sans-serif;">🛒 أضف للسلة</button>
        <a href="https://wa.me/201284756252?text=أريد طلب: ${encodeURIComponent(p.name)}" target="_blank" style="width:50px;height:50px;background:#25D366;border-radius:14px;display:flex;align-items:center;justify-content:center;text-decoration:none;flex-shrink:0;">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="white"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
        </a>
      </div>
    </div>`;
  document.getElementById('qvModal').classList.add('vis');
  document.getElementById('ovl').classList.add('vis');
  document.body.style.overflow='hidden';
}
function closeQV(){
  document.getElementById('qvModal').classList.remove('vis');
  document.getElementById('ovl').classList.remove('vis');
  document.body.style.overflow='';
}

// ========== PRODUCT CARD ==========
function pCard(p){
  const badgeColors={'طازج':'#4CAF50','بلدي':'#8BC34A','عرض':'#FF5722','فاخر':'#9C27B0','مستورد':'#2196F3','موسمي':'#FF9800','للأطفال':'#E91E63','يومي':'#FF9800','':{}}
  const bc=badgeColors[p.badge]||'#9C27B0';
  return `<div class="pcard">
    <div style="position:relative;overflow:hidden;height:160px;cursor:pointer;" onclick="openQV(${p.id})">
      <img src="${p.img}" style="width:100%;height:100%;object-fit:cover;" loading="lazy" alt="${p.name}">
      <div style="position:absolute;inset:0;background:linear-gradient(to top,rgba(0,0,0,.25),transparent);opacity:0;transition:opacity .3s;" class="card-overlay"></div>
      ${p.badge?`<span style="position:absolute;top:8px;right:8px;background:${bc};color:white;font-size:.7rem;font-weight:900;padding:3px 9px;border-radius:20px;">${p.badge}</span>`:''}
      ${p.disc>0?`<span class="dbadge" style="position:absolute;top:8px;left:8px;color:white;font-size:.7rem;font-weight:900;padding:3px 9px;border-radius:20px;">-${p.disc}%</span>`:''}
      <button style="position:absolute;bottom:8px;right:50%;transform:translateX(50%);background:rgba(255,255,255,.9);color:var(--pd);border:none;padding:5px 12px;border-radius:20px;font-size:.72rem;font-weight:700;cursor:pointer;opacity:0;transition:opacity .3s;font-family:Cairo,sans-serif;white-space:nowrap;" class="qv-btn" onclick="event.stopPropagation();openQV(${p.id})">عرض سريع 👁️</button>
    </div>
    <div style="padding:12px;">
      <h3 style="font-weight:800;font-size:.88rem;color:#333;margin-bottom:6px;line-height:1.3;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;">${p.name}</h3>
      <div style="display:flex;align-items:center;gap:4px;margin-bottom:8px;">
        <span class="star" style="font-size:.8rem;">${'★'.repeat(Math.round(p.rating||5))}</span>
        <span style="font-size:.72rem;color:#bbb;">(${p.rev||0})</span>
      </div>
      <div style="display:flex;align-items:center;justify-content:space-between;">
        <div>
          <span style="font-weight:900;font-size:1rem;color:var(--pd);">${p.price}</span>
          <span style="font-size:.72rem;color:#aaa;"> ج.م/${p.unit}</span>
          ${p.old?`<div style="text-decoration:line-through;color:#bbb;font-size:.75rem;">${p.old} ج.م</div>`:'<div style="height:16px;"></div>'}
        </div>
        <button onclick="addToCart(${p.id},'${p.name.replace(/'/g,"\\'")}',${p.price},'${p.img}')" class="btn-p" style="width:36px;height:36px;border-radius:12px;font-size:1.2rem;font-family:Cairo,sans-serif;display:flex;align-items:center;justify-content:center;flex-shrink:0;">+</button>
      </div>
    </div>
  </div>`;
}

// ========== RENDER SECTIONS ==========
function renderCats(){
  document.getElementById('catsGrid').innerHTML=CATS.filter(c=>c.id!='all').map(c=>`
    <div class="cat-card" style="background:${c.color};border:2px solid ${c.border};padding:20px 12px;text-align:center;" onclick="filterTo('${c.id}')">
      <div style="font-size:2.5rem;margin-bottom:8px;">${c.icon}</div>
      <div style="font-weight:900;font-size:.85rem;color:#333;margin-bottom:4px;">${c.name}</div>
      <div style="font-size:.72rem;font-weight:700;color:${c.border};">${c.count} منتج</div>
    </div>`).join('');
}

function renderOffers(){
  document.getElementById('offersGrid').innerHTML=OFFERS.map(p=>`
    <div class="ocard cursor-pointer" onclick="openQV(${p.id})">
      <div style="position:relative;overflow:hidden;height:180px;">
        <img src="${p.img}" style="width:100%;height:100%;object-fit:cover;transition:transform .5s;" onmouseover="this.style.transform='scale(1.08)'" onmouseout="this.style.transform='scale(1)'" loading="lazy">
        <div style="position:absolute;inset:0;background:linear-gradient(to top,rgba(0,0,0,.45),transparent);"></div>
        <div class="dbadge" style="position:absolute;top:10px;right:10px;color:white;font-size:.8rem;font-weight:900;padding:4px 12px;border-radius:20px;">خصم ${p.disc}%</div>
        <span style="position:absolute;top:10px;left:10px;background:#FFD700;color:#333;font-size:.75rem;font-weight:900;padding:4px 12px;border-radius:20px;">${p.tag}</span>
      </div>
      <div style="padding:16px;">
        <h3 style="font-weight:900;font-size:.95rem;color:#333;margin-bottom:4px;">${p.name}</h3>
        <p style="font-size:.78rem;color:#888;margin-bottom:12px;">${p.desc}</p>
        <div style="display:flex;align-items:center;justify-content:space-between;">
          <div>
            <span style="font-weight:900;font-size:1.15rem;color:var(--pd);">${p.price} ج.م</span>
            <span style="text-decoration:line-through;color:#bbb;font-size:.85rem;margin-right:6px;">${p.old} ج.م</span>
          </div>
          <button onclick="event.stopPropagation();addToCart(${p.id},'${p.name.replace(/'/g,"\\'")}',${p.price},'${p.img}')" class="btn-p" style="width:36px;height:36px;border-radius:12px;font-size:1.2rem;font-family:Cairo,sans-serif;display:flex;align-items:center;justify-content:center;">+</button>
        </div>
      </div>
    </div>`).join('');
}

function renderFilterTabs(){
  document.getElementById('filterTabs').innerHTML=CATS.map(c=>`
    <button onclick="filterCat('${c.id}')" class="tab-btn ${currentCat===c.id?'tab-active':''}" 
            style="padding:8px 16px;border-radius:20px;font-weight:700;font-size:.82rem;font-family:Cairo,sans-serif;">
      ${c.icon} ${c.name}
    </button>`).join('');
}

function filterCat(cat){
  currentCat=cat;shown=12;
  renderFilterTabs();
  renderProducts();
}

function filterTo(cat){
  currentCat=cat;shown=12;
  renderFilterTabs();
  renderProducts();
  setTimeout(()=>document.getElementById('products').scrollIntoView({behavior:'smooth'}),100);
}

function renderProducts(){
  const filtered=currentCat==='all'?PRODUCTS:PRODUCTS.filter(p=>p.cat===currentCat);
  const vis=filtered.slice(0,shown);
  document.getElementById('productsGrid').innerHTML=vis.map(pCard).join('');
  addCardHovers();
  const btn=document.getElementById('loadMoreBtn');
  btn.style.display=shown>=filtered.length?'none':'inline-block';
}

function loadMore(){shown+=12;renderProducts();}

function renderSection(sectionId, cat){
  const products=PRODUCTS.filter(p=>p.cat===cat);
  document.getElementById(sectionId+'Grid').innerHTML=products.map(pCard).join('');
  addCardHovers();
}

function renderTestimonials(){
  document.getElementById('testimGrid').innerHTML=TESTIMONIALS.map(t=>`
    <div style="background:white;border-radius:22px;padding:24px;box-shadow:0 8px 30px rgba(0,0,0,.08);border-top:4px solid var(--y);transition:all .3s;" onmouseover="this.style.transform='translateY(-5px)';this.style.boxShadow='0 18px 50px rgba(156,39,176,.18)'" onmouseout="this.style.transform='translateY(0)';this.style.boxShadow='0 8px 30px rgba(0,0,0,.08)'">
      <div class="star" style="margin-bottom:10px;font-size:1rem;">${'★'.repeat(t.stars)}</div>
      <p style="color:#666;line-height:1.8;font-size:.88rem;margin-bottom:16px;">"${t.txt}"</p>
      <div style="display:flex;align-items:center;gap:10px;">
        <div style="width:40px;height:40px;border-radius:50%;background:linear-gradient(135deg,var(--p),var(--pd));display:flex;align-items:center;justify-content:center;color:white;font-weight:900;font-size:.9rem;">${t.name[0]}</div>
        <div>
          <div style="font-weight:900;font-size:.88rem;color:#333;">${t.name}</div>
          <div style="font-size:.75rem;color:#aaa;">📍 ${t.loc}</div>
        </div>
        <div style="margin-right:auto;font-size:1.1rem;">✅</div>
      </div>
    </div>`).join('');
}

// ========== SEARCH ==========
function doSearch(q){
  const dd=document.getElementById('srchDD');
  if(!q||q.length<2){dd.classList.remove('open');return;}
  const res=PRODUCTS.filter(p=>p.name.includes(q));
  if(!res.length){dd.innerHTML=`<div style="padding:14px;text-align:center;color:#999;font-size:.85rem;">لا توجد نتائج لـ "${q}"</div>`;dd.classList.add('open');return;}
  dd.innerHTML=res.slice(0,7).map(p=>`
    <div style="display:flex;align-items:center;gap:10px;padding:10px 14px;cursor:pointer;transition:background .2s;" onmouseover="this.style.background='#f9f0ff'" onmouseout="this.style.background='white'" onclick="openQV(${p.id});document.getElementById('srchDD').classList.remove('open');">
      <img src="${p.img}" style="width:42px;height:42px;border-radius:12px;object-fit:cover;flex-shrink:0;">
      <div style="flex:1;">
        <div style="font-weight:800;font-size:.85rem;color:#333;">${p.name}</div>
        <div style="font-weight:900;font-size:.82rem;color:var(--pd);">${p.price} ج.م / ${p.unit}</div>
      </div>
      ${p.disc>0?`<span style="background:#ffebee;color:#ef4444;font-size:.72rem;font-weight:900;padding:3px 8px;border-radius:20px;">-${p.disc}%</span>`:''}
    </div>`).join('');
  dd.classList.add('open');
}
document.addEventListener('click',e=>{if(!e.target.closest('.search-wrap'))document.getElementById('srchDD').classList.remove('open');});

// ========== MOBILE MENU ==========
function toggleMenu(){
  const m=document.getElementById('mobileMenu');
  m.style.display=m.style.display==='block'?'none':'block';
}
function closeMenu(){document.getElementById('mobileMenu').style.display='none';}

// ========== COUNTDOWN ==========
function tick(){
  const n=new Date(),e=new Date(n);e.setHours(23,59,59,999);
  const d=e-n;
  document.getElementById('hh').textContent=String(Math.floor(d/3600000)).padStart(2,'0');
  document.getElementById('mm').textContent=String(Math.floor(d%3600000/60000)).padStart(2,'0');
  document.getElementById('ss').textContent=String(Math.floor(d%60000/1000)).padStart(2,'0');
}

// ========== TOAST ==========
function toast(msg){
  const t=document.getElementById('toast');
  t.textContent=msg;t.classList.add('show');
  setTimeout(()=>t.classList.remove('show'),3000);
}

// ========== HOVER EFFECTS ==========
function addCardHovers(){
  document.querySelectorAll('.pcard').forEach(c=>{
    const overlay=c.querySelector('.card-overlay');
    const qvBtn=c.querySelector('.qv-btn');
    c.addEventListener('mouseenter',()=>{if(overlay)overlay.style.opacity='1';if(qvBtn)qvBtn.style.opacity='1';});
    c.addEventListener('mouseleave',()=>{if(overlay)overlay.style.opacity='0';if(qvBtn)qvBtn.style.opacity='0';});
  });
}

// ========== SCROLL REVEAL ==========
function handleReveal(){
  document.querySelectorAll('.reveal').forEach(el=>{
    if(el.getBoundingClientRect().top<window.innerHeight-70)el.classList.add('vis');
  });
}

// ========== SMOOTH SCROLL ==========
document.querySelectorAll('a[href^="#"]').forEach(a=>{
  a.addEventListener('click',e=>{
    const t=document.querySelector(a.getAttribute('href'));
    if(t){e.preventDefault();t.scrollIntoView({behavior:'smooth'});}
  });
});

// ========== INIT ==========
document.addEventListener('DOMContentLoaded',()=>{
  renderCats();
  renderOffers();
  renderFilterTabs();
  renderProducts();
  renderSection('fresh','fresh');
  renderSection('meat','meat');
  renderSection('dairy','dairy');
  renderSection('bakery','bakery');
  renderSection('grocery','grocery');
  renderSection('cleaning','cleaning');
  renderSection('beverages','beverages');
  renderSection('frozen','frozen');
  renderSection('snacks','snacks');
  renderSection('baby','baby');
  renderTestimonials();
  updateCartUI();
  tick();setInterval(tick,1000);
  handleReveal();
  window.addEventListener('scroll',handleReveal,{passive:true});
  window.addEventListener('scroll',()=>{
    const h=document.querySelector('header');
    h.style.boxShadow=window.scrollY>40?'0 4px 30px rgba(156,39,176,.18)':'0 2px 25px rgba(156,39,176,.1)';
  },{passive:true});
  document.addEventListener('keydown',e=>{if(e.key==='Escape'){closeCart();closeQV();closeSuccess();}});
});
</script>
</body>
</html>
HTMLEOF
echo "Done! File size: $(wc -c < /mnt/user-data/outputs/talia-hypermarket.html) bytes"
