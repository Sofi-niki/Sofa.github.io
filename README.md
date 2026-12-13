<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Гончарная мастерская «Колокол»</title>
<style>
:root{
  --bg:#f6f1ea; --bg2:#efe7dc; --card:#fffdf9; --text:#3a312a; --muted:#8b7d6d;
  --accent:#9c7b52; --accent-dark:#6f5536; --accent-soft:#e7d9c4;
  --border:#e6dccd; --success:#5f7f4f; --danger:#a85c4a;
  --radius:18px; --radius-sm:12px; --shadow:0 10px 30px rgba(90,70,40,.08);
  --shadow-hover:0 18px 40px rgba(90,70,40,.14);
}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{
  font-family:'Segoe UI',system-ui,-apple-system,sans-serif;
  color:var(--text);line-height:1.65;min-height:100vh;display:flex;flex-direction:column;
  background-color:var(--bg);
  background-image:linear-gradient(rgba(246,241,234,.82), rgba(246,241,234,.9)), var(--bg-img, none);
  background-size:cover;background-position:center;background-attachment:fixed;background-repeat:no-repeat;
}
.container{width:100%;max-width:1180px;margin:0 auto;padding:0 22px}
main{flex:1;padding:34px 0 64px}
img{max-width:100%;display:block}
.img-fallback{display:flex;align-items:center;justify-content:center;color:var(--muted);font-size:.85rem;
  background:var(--bg2);width:100%;height:100%}

.header{background:rgba(255,253,249,.86);backdrop-filter:blur(12px);
  border-bottom:1px solid var(--border);position:sticky;top:0;z-index:100}
.header-inner{display:flex;align-items:center;justify-content:space-between;gap:18px;padding:14px 22px;flex-wrap:wrap}
.logo{font-size:1.35rem;font-weight:700;color:var(--accent-dark);text-decoration:none;letter-spacing:.2px}
.nav{display:flex;gap:6px;flex-wrap:wrap;align-items:center}
.nav a{color:var(--text);text-decoration:none;font-size:.9rem;padding:8px 14px;border-radius:999px;transition:.2s;cursor:pointer}
.nav a:hover{background:var(--accent-soft)}
.nav a.active{background:var(--accent);color:#fff}
.header-actions{display:flex;gap:8px;align-items:center;flex-wrap:wrap}
.icon-btn{display:inline-flex;align-items:center;gap:6px;background:var(--card);border:1px solid var(--border);
  color:var(--text);padding:9px 14px;border-radius:999px;text-decoration:none;font-size:.88rem;cursor:pointer;transition:.2s;font-family:inherit}
.icon-btn:hover{box-shadow:var(--shadow);transform:translateY(-1px)}
.cart-btn{background:var(--accent);color:#fff;border:none}
.cart-btn:hover{background:var(--accent-dark)}

.footer{background:rgba(255,253,249,.9);border-top:1px solid var(--border);padding:26px 0;font-size:.82rem;color:var(--muted);text-align:center}

h1{font-size:1.9rem;margin-bottom:20px;color:var(--accent-dark);letter-spacing:-.3px}
h2{font-size:1.3rem;margin:30px 0 16px;color:var(--accent-dark)}
h3{font-size:1.05rem;margin-bottom:8px}
.btn{display:inline-block;background:var(--accent);color:#fff;border:none;padding:11px 22px;border-radius:999px;
  cursor:pointer;font-size:.95rem;text-decoration:none;transition:.2s;font-family:inherit;box-shadow:0 6px 16px rgba(156,123,82,.25)}
.btn:hover{background:var(--accent-dark);transform:translateY(-1px);box-shadow:0 10px 22px rgba(111,85,54,.3)}
.btn-outline{background:transparent;color:var(--accent-dark);border:1px solid var(--accent);box-shadow:none}
.btn-outline:hover{background:var(--accent);color:#fff}
.btn-danger{background:var(--danger);box-shadow:none} .btn-danger:hover{background:#8c4a3a}
.btn-sm{padding:7px 14px;font-size:.82rem}

.hero{position:relative;border-radius:calc(var(--radius) + 6px);overflow:hidden;margin-bottom:36px;box-shadow:var(--shadow)}
.carousel{position:relative;height:420px;background:var(--bg2)}
.carousel-track{display:flex;height:100%;transition:transform .6s cubic-bezier(.22,.61,.36,1)}
.carousel-slide{min-width:100%;height:100%;position:relative}
.carousel-slide img{width:100%;height:100%;object-fit:cover}
.carousel-slide .slide-overlay{position:absolute;inset:0;display:flex;flex-direction:column;justify-content:flex-end;
  padding:40px;background:linear-gradient(to top, rgba(40,30,20,.62), transparent 65%);color:#fff}
.carousel-slide h2{color:#fff;margin:0 0 8px;font-size:1.6rem;text-shadow:0 2px 12px rgba(0,0,0,.3)}
.carousel-slide p{max-width:520px;opacity:.92;text-shadow:0 1px 8px rgba(0,0,0,.35)}
.carousel-btn{position:absolute;top:50%;transform:translateY(-50%);width:46px;height:46px;border-radius:50%;
  border:none;background:rgba(255,253,249,.9);color:var(--accent-dark);font-size:1.3rem;cursor:pointer;
  display:flex;align-items:center;justify-content:center;box-shadow:var(--shadow);transition:.2s}
.carousel-btn:hover{background:#fff;transform:translateY(-50%) scale(1.06)}
.carousel-btn.prev{left:18px} .carousel-btn.next{right:18px}
.carousel-dots{position:absolute;bottom:18px;left:50%;transform:translateX(-50%);display:flex;gap:8px}
.carousel-dots button{width:9px;height:9px;border-radius:50%;border:none;background:rgba(255,255,255,.5);cursor:pointer;transition:.2s}
.carousel-dots button.active{background:#fff;width:26px;border-radius:999px}

.gallery{columns:3 240px;column-gap:16px}
.gallery figure{break-inside:avoid;margin:0 0 16px;border-radius:var(--radius-sm);overflow:hidden;
  box-shadow:var(--shadow);transition:.25s;cursor:pointer;position:relative;background:var(--bg2)}
.gallery figure:hover{transform:translateY(-3px);box-shadow:var(--shadow-hover)}
.gallery figure img{width:100%;object-fit:cover}
.gallery figure:nth-child(3n) img{aspect-ratio:3/4}
.gallery figure:nth-child(3n+1) img{aspect-ratio:4/3}
.gallery figure:nth-child(3n+2) img{aspect-ratio:1/1}
.gallery figcaption{position:absolute;left:0;right:0;bottom:0;padding:14px;color:#fff;font-size:.85rem;
  background:linear-gradient(to top, rgba(40,30,20,.6), transparent);opacity:0;transition:.25s}
.gallery figure:hover figcaption{opacity:1}

.filters{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:22px}
.filters button{background:var(--card);border:1px solid var(--border);padding:8px 18px;border-radius:999px;
  cursor:pointer;font-size:.85rem;color:var(--text);font-family:inherit;transition:.2s}
.filters button:hover{background:var(--accent-soft)}
.filters button.active{background:var(--accent);color:#fff;border-color:var(--accent)}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(240px,1fr));gap:22px}
.card{background:var(--card);border:1px solid var(--border);border-radius:var(--radius);padding:14px;
  display:flex;flex-direction:column;transition:.25s;cursor:pointer;box-shadow:0 2px 8px rgba(90,70,40,.04)}
.card:hover{box-shadow:var(--shadow-hover);transform:translateY(-4px)}
.card-img{height:190px;background:var(--bg2);border-radius:var(--radius-sm);display:flex;align-items:center;
  justify-content:center;margin-bottom:12px;overflow:hidden;position:relative}
.card-img img{width:100%;height:100%;object-fit:cover;transition:.35s}
.card:hover .card-img img{transform:scale(1.04)}
.card .price{font-weight:700;color:var(--accent-dark);margin:6px 0;font-size:1.05rem}
.card-actions{margin-top:auto;display:flex;gap:8px;padding-top:10px}

.hover-carousel{position:relative;width:100%;height:100%;overflow:hidden;border-radius:var(--radius-sm)}
.hover-carousel .hc-slide{position:absolute;inset:0;opacity:0;transition:opacity .5s ease}
.hover-carousel .hc-slide.active{opacity:1}
.hover-carousel .hc-slide img{width:100%;height:100%;object-fit:cover}
.hover-carousel .hc-dots{position:absolute;bottom:8px;left:50%;transform:translateX(-50%);display:flex;gap:5px;z-index:2}
.hover-carousel .hc-dots i{width:6px;height:6px;border-radius:50%;background:rgba(255,255,255,.55);transition:.2s}
.hover-carousel .hc-dots i.active{background:#fff;width:16px;border-radius:999px}

.form-group{margin-bottom:14px;display:flex;flex-direction:column;gap:5px}
.form-group label{font-size:.82rem;color:var(--muted);font-weight:600;letter-spacing:.2px}
input,select,textarea{padding:11px 14px;border:1px solid var(--border);border-radius:var(--radius-sm);
  font-size:.92rem;font-family:inherit;background:#fff;color:var(--text);width:100%;transition:.2s}
input:focus,select:focus,textarea:focus{outline:none;border-color:var(--accent);box-shadow:0 0 0 3px rgba(156,123,82,.15)}
.form-row{display:grid;grid-template-columns:1fr 1fr;gap:14px}
.auth-wrap{max-width:440px;margin:20px auto}
.auth-card{background:var(--card);border:1px solid var(--border);border-radius:calc(var(--radius) + 4px);
  padding:30px;box-shadow:var(--shadow)}
.auth-card h1{text-align:center;margin-bottom:6px}
.auth-sub{text-align:center;color:var(--muted);font-size:.9rem;margin-bottom:22px}
.auth-switch{text-align:center;font-size:.88rem;color:var(--muted);margin-top:16px}
.auth-switch a{color:var(--accent-dark);font-weight:600;cursor:pointer;text-decoration:none}
.auth-switch a:hover{text-decoration:underline}
.auth-error{display:none;width:100%;text-align:center;margin-bottom:14px;padding:10px 14px;border-radius:var(--radius-sm);
  background:#f5e6c8;color:#8a6d1f;font-size:.85rem}

table{width:100%;border-collapse:collapse;background:var(--card);border-radius:var(--radius);
  overflow:hidden;font-size:.88rem;box-shadow:0 2px 8px rgba(90,70,40,.04)}
th,td{padding:12px 14px;text-align:left;border-bottom:1px solid var(--border)}
th{background:#f2eadf;font-weight:600;color:var(--accent-dark)}
tr:last-child td{border-bottom:none}

.badge{display:inline-block;padding:3px 12px;border-radius:999px;font-size:.75rem;background:var(--border);color:var(--text)}
.badge-ok{background:#dbe8d3;color:var(--success)}
.badge-warn{background:#f5e6c8;color:#8a6d1f}

.summary{background:var(--card);border:1px solid var(--border);border-radius:var(--radius);padding:22px;margin-top:20px;box-shadow:0 2px 8px rgba(90,70,40,.04)}
.summary .row{display:flex;justify-content:space-between;margin-bottom:10px;font-size:.92rem}
.summary .total{font-size:1.18rem;font-weight:700;color:var(--accent-dark);border-top:1px solid var(--border);padding-top:12px;margin-top:6px}

.account-head{display:flex;gap:20px;align-items:center;background:var(--card);border:1px solid var(--border);
  border-radius:var(--radius);padding:22px;margin-bottom:22px;box-shadow:var(--shadow)}
.avatar{width:76px;height:76px;border-radius:50%;object-fit:cover;background:var(--bg2);
  display:flex;align-items:center;justify-content:center;flex-shrink:0;overflow:hidden}
.account-head .meta{flex:1}
.account-head .meta b{font-size:1.15rem;color:var(--accent-dark)}
.account-head .meta span{display:block;color:var(--muted);font-size:.88rem}

.tabs{display:flex;gap:8px;margin-bottom:20px;flex-wrap:wrap}
.tabs button{background:var(--card);border:1px solid var(--border);padding:9px 16px;border-radius:999px;
  cursor:pointer;color:var(--text);font-family:inherit;font-size:.88rem;transition:.2s}
.tabs button:hover{background:var(--accent-soft)}
.tabs button.active{background:var(--accent);color:#fff;border-color:var(--accent)}
.admin-form{background:var(--card);border:1px solid var(--border);border-radius:var(--radius);padding:22px;margin-bottom:22px;box-shadow:0 2px 8px rgba(90,70,40,.04)}
.stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:16px;margin-bottom:24px}
.stat{background:var(--card);border:1px solid var(--border);border-radius:var(--radius);padding:18px;text-align:center;box-shadow:0 2px 8px rgba(90,70,40,.04)}
.stat b{display:block;font-size:1.6rem;color:var(--accent-dark)}
.stat span{font-size:.78rem;color:var(--muted)}

.toast{position:fixed;bottom:26px;right:26px;background:var(--accent-dark);color:#fff;padding:13px 22px;
  border-radius:999px;opacity:0;transform:translateY(20px);transition:.3s;z-index:1000;pointer-events:none;
  font-size:.9rem;box-shadow:var(--shadow-hover)}
.toast.show{opacity:1;transform:translateY(0)}
.empty{text-align:center;color:var(--muted);padding:40px 0}

.product-view{display:grid;grid-template-columns:1fr 1fr;gap:34px;align-items:start}
.product-view .card-img{height:360px}
@media(max-width:760px){
  .product-view{grid-template-columns:1fr}
  .carousel{height:320px}
  .carousel-slide .slide-overlay{padding:24px}
}
@media(max-width:640px){
  .header-inner{justify-content:center}
  .nav{justify-content:center}
  .form-row{grid-template-columns:1fr}
  .gallery{columns:2 160px}
}
</style>
</head>
<body>

<header class="header">
  <div class="container header-inner">
    <a class="logo" data-link href="#/">Колокол</a>
    <nav class="nav" id="nav">
      <a data-link href="#/">Главная</a>
      <a data-link href="#/catalog">Каталог</a>
      <a data-link href="#/delivery">Оплата и доставка</a>
      <a data-link href="#/reviews">Отзывы</a>
      <span id="admin-nav-wrap" style="display:none">
        <a data-link href="#/admin">Админ</a>
      </span>
    </nav>
    <div class="header-actions" id="header-actions">
      <a class="icon-btn" data-link href="#/login" id="login-link">Войти</a>
      <a class="icon-btn" data-link href="#/register" id="register-link">Регистрация</a>
      <a class="icon-btn" data-link href="#/account" id="account-link" style="display:none">Кабинет</a>
      <button class="icon-btn" id="logout-link" style="display:none">Выйти</button>
      <a data-link href="#/cart" class="icon-btn cart-btn">Корзина <span id="cart-count">0</span></a>
    </div>
  </div>
</header>

<main id="app" class="container"></main>

<footer class="footer">
  <div class="container">
    <p>© 2025 Гончарная мастерская «Колокол». Арт-пространство лепки из глины.</p>
    <p>г. Москва, ул. Гончарная, 12 · +7 (999) 123-45-67 · info@kolokol.ru</p>
  </div>
</footer>

<script>
/* ============================================================
   КАРТИНКИ — PNG-файлы рядом с index.html (без папки images/)
   1.png — фон, 2–4 — карусель, 5–10 — галерея,
   11–16 — товары, 17–22 — МК (по 3), 23 — аватар.
   ============================================================ */
const IMG = {
  '1':  '1.png', '2':  '2.png', '3':  '3.png', '4':  '4.png',
  '5':  '5.png', '6':  '6.png', '7':  '7.png', '8':  '8.png',
  '9':  '9.png', '10': '10.png', '11': '11.png', '12': '12.png',
  '13': '13.png', '14': '14.png', '15': '15.png', '16': '16.png',
  '17': '17.png', '18': '18.png', '19': '19.png', '20': '20.png',
  '21': '21.png', '22': '22.png', '23': '23.png'
};
document.documentElement.style.setProperty('--bg-img',`url('${IMG['1']}')`);

/* ==================== "БД" ==================== */
const DB={
  get(k,d){try{return JSON.parse(localStorage.getItem('kolokol_'+k))??d}catch(e){return d}},
  set(k,v){localStorage.setItem('kolokol_'+k,JSON.stringify(v))}
};
const DB_VERSION=5;
function initDB(){
  if(localStorage.getItem('kolokol_db_version')!==String(DB_VERSION)){
    ['products','categories','coupons','pages','reviews','orders','orders_seq','cart']
      .forEach(k=>localStorage.removeItem('kolokol_'+k));
    localStorage.setItem('kolokol_db_version',String(DB_VERSION));
  }
  if(!localStorage.getItem('kolokol_products')){
    DB.set('products',[
      {id:1,name:'Кружка «Утро»',category:'Посуда',price:1200,stock:10,img:IMG['11'],desc:'Ручная лепка, глазурь цвета утреннего тумана.'},
      {id:2,name:'Ваза «Волна»',category:'Декор',price:2400,stock:5,img:IMG['12'],desc:'Высокая ваза с волнистым рельефом.'},
      {id:3,name:'Тарелка «Луг»',category:'Посуда',price:900,stock:15,img:IMG['13'],desc:'Тарелка с растительным орнаментом.'},
      {id:4,name:'Подсвечник «Тень»',category:'Декор',price:1100,stock:8,img:IMG['14'],desc:'Матовый подсвечник с рельефом.'},
      {id:5,name:'Миска «Поле»',category:'Посуда',price:1400,stock:7,img:IMG['15'],desc:'Глубокая миска с натуральной глазурью.'},
      {id:6,name:'Кувшин «Ручей»',category:'Декор',price:2100,stock:4,img:IMG['16'],desc:'Кувшин с изящной ручкой.'},
      {id:7,name:'Мастер-класс «Круг»',category:'Мастер-классы',price:3500,stock:99,
        imgs:[IMG['17'],IMG['18'],IMG['19']],
        desc:'2 часа за гончарным кругом, изделие ваше.'},
      {id:8,name:'Мастер-класс «Лепка»',category:'Мастер-классы',price:2800,stock:99,
        imgs:[IMG['20'],IMG['21'],IMG['22']],
        desc:'Групповая лепка из глины, 1.5 часа.'}
    ]);
    DB.set('categories',['Посуда','Декор','Мастер-классы']);
    DB.set('coupons',[{code:'CLAY10',discount:10,active:true},{code:'KOLOKOL500',discount:500,active:true}]);
    DB.set('pages',[
      {id:'about',title:'О мастерской',content:'«Колокол» — арт-пространство в центре Москвы, где каждый прикасается к глине. Индивидуальные и групповые мастер-классы по лепке и гончарному кругу, авторская керамика мастеров студии.'},
      {id:'delivery',title:'Оплата и доставка',content:'Оплата: картой онлайн, наличными при самовывозе. Доставка по Москве — 400 ₽, бесплатно от 5000 ₽. По России — СДЭК от 600 ₽. Самовывоз из мастерской — бесплатно.'}
    ]);
    DB.set('reviews',[
      {id:1,name:'Анна',rating:5,text:'Ходила на мастер-класс — в восторге! Забрала свою кружку, теперь пью из неё каждое утро.',userId:null},
      {id:2,name:'Михаил',rating:5,text:'Отличная студия, внимательные мастера. Заказывал вазу — пришла быстро и в идеальной упаковке.',userId:null},
      {id:3,name:'Ольга',rating:4,text:'Атмосферное место. Немного тесновато в группе, но результат того стоит.',userId:null}
    ]);
    DB.set('orders',[]);DB.set('cart',[]);DB.set('orders_seq',1000);
  }
  if(!localStorage.getItem('kolokol_users')){
    DB.set('users',[{id:1,name:'Администратор',email:'admin@kolokol.ru',password:'admin123',role:'admin'}]);
  }
}
initDB();

/* ==================== УТИЛИТЫ ==================== */
const $=s=>document.querySelector(s);
const money=n=>n.toLocaleString('ru-RU')+' ₽';
function toast(m){let e=document.querySelector('.toast');if(!e){e=document.createElement('div');e.className='toast';document.body.appendChild(e)}e.textContent=m;e.classList.add('show');clearTimeout(e._t);e._t=setTimeout(()=>e.classList.remove('show'),2200)}
const escapeHtml=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const cartCount=()=>DB.get('cart',[]).reduce((s,i)=>s+i.qty,0);
const cartTotal=()=>DB.get('cart',[]).reduce((s,i)=>s+i.price*i.qty,0);
function updateCartBadge(){const el=document.getElementById('cart-count');if(el)el.textContent=cartCount()}

const currentUser=()=>DB.get('current_user',null);
function setUser(u){DB.set('current_user',u);updateAuthUI()}
function updateAuthUI(){
  const u=currentUser();
  const loginLink=$('#login-link');
  const regLink=$('#register-link');
  const accLink=$('#account-link');
  const logoutBtn=$('#logout-link');
  const adminWrap=$('#admin-nav-wrap');
  if(!loginLink)return;
  if(u){
    loginLink.style.display='none';
    regLink.style.display='none';
    accLink.style.display='';
    accLink.textContent=u.name.split(' ')[0];
    logoutBtn.style.display='';
    if(adminWrap)adminWrap.style.display=(u.role==='admin')?'':'none';
  }else{
    loginLink.style.display='';
    regLink.style.display='';
    accLink.style.display='none';
    logoutBtn.style.display='none';
    if(adminWrap)adminWrap.style.display='none';
  }
  if(logoutBtn && !logoutBtn.dataset.bound){
    logoutBtn.dataset.bound='1';
    logoutBtn.onclick=()=>{DB.set('current_user',null);toast('Вы вышли');location.hash='#/'};
  }
}
function requireAuth(redirect='#/login'){if(!currentUser()){toast('Войдите в аккаунт');location.hash=redirect;return false}return true}
function requireAdmin(){const u=currentUser();if(!u||u.role!=='admin'){toast('Доступ только для администратора');location.hash='#/login';return false}return true}

/* ==================== hover-карусель (3 сек) ==================== */
const hoverTimers=new WeakMap();
function bindHoverCarousels(){
  document.querySelectorAll('.hover-carousel').forEach(box=>{
    if(box.dataset.bound)return;
    box.dataset.bound='1';
    const slides=[...box.querySelectorAll('.hc-slide')];
    const dots=[...box.querySelectorAll('.hc-dots i')];
    if(slides.length<2)return;
    let idx=0;
    function show(i){idx=(i+slides.length)%slides.length;slides.forEach((s,k)=>s.classList.toggle('active',k===idx));dots.forEach((d,k)=>d.classList.toggle('active',k===idx))}
    show(0);
    box.addEventListener('mouseenter',()=>{clearInterval(hoverTimers.get(box));const t=setInterval(()=>show(idx+1),3000);hoverTimers.set(box,t)});
    box.addEventListener('mouseleave',()=>{clearInterval(hoverTimers.get(box));hoverTimers.delete(box);show(0)});
  });
}

/* ==================== РОУТЕР ==================== */
const routes={'/':pageHome,'/catalog':pageCatalog,'/product':pageProduct,'/cart':pageCart,'/checkout':pageCheckout,'/delivery':pageDelivery,'/reviews':pageReviews,'/login':pageLogin,'/register':pageRegister,'/account':pageAccount,'/admin':pageAdmin};
function navigate(){
  const hash=location.hash.replace('#','')||'/';
  const [path,query]=hash.split('?');
  const params=new URLSearchParams(query||'');
  const fn=routes[path]||pageHome;
  $('#app').innerHTML=fn(params);
  bindPageEvents(path,params);updateNav(path);updateCartBadge();updateAuthUI();
  if(path==='/'||path==='/catalog')initCarousel();
  bindHoverCarousels();
  window.scrollTo(0,0);
}
function updateNav(path){document.querySelectorAll('#nav a').forEach(a=>{a.classList.toggle('active',a.getAttribute('href')==='#'+path)})}
document.addEventListener('click',e=>{const a=e.target.closest('[data-link]');if(a){e.preventDefault();location.hash=a.getAttribute('href')}});
window.addEventListener('hashchange',navigate);

let carouselIndex=0,carouselTimer=null;
function initCarousel(){
  const track=$('#carousel-track');if(!track)return;
  const dots=$('#carousel-dots');const slides=track.children.length;
  function go(i){carouselIndex=(i+slides)%slides;track.style.transform=`translateX(-${carouselIndex*100}%)`;if(dots)[...dots.children].forEach((d,k)=>d.classList.toggle('active',k===carouselIndex))}
  document.querySelectorAll('.carousel-btn.prev').forEach(b=>b.onclick=()=>go(carouselIndex-1));
  document.querySelectorAll('.carousel-btn.next').forEach(b=>b.onclick=()=>go(carouselIndex+1));
  if(dots)[...dots.children].forEach((d,k)=>d.onclick=()=>go(k));
  go(0);clearInterval(carouselTimer);carouselTimer=setInterval(()=>go(carouselIndex+1),5500);
}

function mediaBlock(p){
  if(Array.isArray(p.imgs)&&p.imgs.length){
    return `<div class="hover-carousel">
      ${p.imgs.map((src,i)=>`<div class="hc-slide ${i===0?'active':''}"><img src="${src}" alt="${escapeHtml(p.name)}"></div>`).join('')}
      <div class="hc-dots">${p.imgs.map((_,i)=>`<i class="${i===0?'active':''}"></i>`).join('')}</div>
    </div>`;
  }
  return `<img src="${p.img||''}" alt="${escapeHtml(p.name)}">`;
}

/* ==================== СТРАНИЦЫ ==================== */
function pageHome(){
  const pages=DB.get('pages',[]);const about=pages.find(p=>p.id==='about');
  const products=DB.get('products',[]).slice(0,4);
  const reviews=DB.get('reviews',[]).slice(0,2);
  const gallery=[
    {img:IMG['5'],cap:'Гончарный круг'},{img:IMG['6'],cap:'Глазурь и обжиг'},
    {img:IMG['7'],cap:'Лепка руками'},{img:IMG['8'],cap:'Готовая керамика'},
    {img:IMG['9'],cap:'Мастер-класс'},{img:IMG['10'],cap:'Уютная мастерская'}
  ];
  return `
  <section class="hero">
    <div class="carousel">
      <div class="carousel-track" id="carousel-track">
        <div class="carousel-slide"><img src="${IMG['2']}" alt="Мастерская"><div class="slide-overlay"><h2>Глина, которая вдохновляет</h2><p>Погрузитесь в атмосферу авторской керамики и ремесла ручной работы.</p></div></div>
        <div class="carousel-slide"><img src="${IMG['3']}" alt="Гончарный круг"><div class="slide-overlay"><h2>Мастер-классы для всех</h2><p>Индивидуальные и групповые занятия по лепке и гончарному кругу.</p></div></div>
        <div class="carousel-slide"><img src="${IMG['4']}" alt="Готовая керамика"><div class="slide-overlay"><h2>Авторская керамика</h2><p>Каждое изделие уникально — как и момент его создания.</p></div></div>
      </div>
      <button class="carousel-btn prev" aria-label="Назад">‹</button>
      <button class="carousel-btn next" aria-label="Вперёд">›</button>
      <div class="carousel-dots" id="carousel-dots"><button class="active"></button><button></button><button></button></div>
    </div>
  </section>

  <section style="text-align:center;margin:0 auto 10px;max-width:720px">
    <h1>Гончарная мастерская «Колокол»</h1>
    <p style="color:var(--muted)">${about?escapeHtml(about.content):''}</p>
    <div style="margin-top:22px;display:flex;gap:12px;justify-content:center;flex-wrap:wrap">
      <a class="btn" data-link href="#/catalog">Смотреть каталог</a>
      <a class="btn btn-outline" data-link href="#/delivery">Оплата и доставка</a>
    </div>
  </section>

  <h2>Интересное из мастерской</h2>
  <div class="gallery">${gallery.map(g=>`<figure onclick="location.hash='#/catalog'"><img src="${g.img}" alt="${g.cap}"><figcaption>${g.cap}</figcaption></figure>`).join('')}</div>

  <h2>Популярное</h2>
  <div class="grid">${products.map(productCard).join('')}</div>

  <h2>Отзывы</h2>
  ${reviews.map(r=>`<div class="card" style="margin-bottom:12px;cursor:default"><div style="color:#c89a3c;letter-spacing:2px">${'★'.repeat(r.rating)}${'☆'.repeat(5-r.rating)}</div><b>${escapeHtml(r.name)}</b><p style="color:var(--muted);font-size:.9rem">${escapeHtml(r.text)}</p></div>`).join('')}
  <div style="margin-top:12px"><a class="btn btn-outline btn-sm" data-link href="#/reviews">Все отзывы</a></div>`;
}

let currentCategory='all';
function pageCatalog(){
  const cats=DB.get('categories',[]);const products=DB.get('products',[]);
  const filtered=currentCategory==='all'?products:products.filter(p=>p.category===currentCategory);
  return `<h1>Каталог</h1>
  <div class="filters"><button class="${currentCategory==='all'?'active':''}" data-cat="all">Все</button>
    ${cats.map(c=>`<button class="${currentCategory===c?'active':''}" data-cat="${escapeHtml(c)}">${escapeHtml(c)}</button>`).join('')}</div>
  <div class="grid">${filtered.length?filtered.map(productCard).join(''):'<div class="empty">Товаров нет</div>'}</div>`;
}

function productCard(p){
  return `<div class="card" data-product="${p.id}">
    <div class="card-img">${mediaBlock(p)}</div>
    <h3>${escapeHtml(p.name)}</h3>
    <p style="color:var(--muted);font-size:.85rem;flex:1">${escapeHtml(p.desc)}</p>
    <div class="price">${money(p.price)}</div>
    <div class="card-actions">
      <button class="btn btn-sm" data-add="${p.id}">В корзину</button>
      <a class="btn btn-outline btn-sm" data-link href="#/product?id=${p.id}">Подробнее</a>
    </div></div>`;
}

function pageProduct(params){
  const id=+params.get('id');const p=DB.get('products',[]).find(x=>x.id===id);
  if(!p)return '<div class="empty">Товар не найден</div>';
  return `<a class="btn btn-outline btn-sm" data-link href="#/catalog" style="margin-bottom:18px">Назад в каталог</a>
  <div class="product-view">
    <div class="card-img">${mediaBlock(p)}</div>
    <div><h1>${escapeHtml(p.name)}</h1><p class="badge">${escapeHtml(p.category)}</p>
      <p style="margin:16px 0">${escapeHtml(p.desc)}</p>
      <p style="font-size:1.5rem;font-weight:700;color:var(--accent-dark)">${money(p.price)}</p>
      <p style="color:var(--muted);font-size:.85rem">В наличии: ${p.stock} шт.</p>
      <div style="margin-top:20px"><button class="btn" data-add="${p.id}">Добавить в корзину</button></div>
    </div></div>`;
}

function pageCart(){
  const cart=DB.get('cart',[]);
  if(!cart.length)return '<h1>Корзина</h1><div class="empty">Корзина пуста. <a data-link href="#/catalog" style="color:var(--accent)">Перейти в каталог</a></div>';
  return `<h1>Корзина</h1>
  <table><thead><tr><th>Товар</th><th>Цена</th><th>Кол-во</th><th>Сумма</th><th></th></tr></thead><tbody>
    ${cart.map(i=>`<tr><td>${escapeHtml(i.name)}</td><td>${money(i.price)}</td>
      <td><button class="btn btn-sm btn-outline" data-qty="${i.id}" data-delta="-1">−</button>
        <span style="display:inline-block;min-width:28px;text-align:center">${i.qty}</span>
        <button class="btn btn-sm btn-outline" data-qty="${i.id}" data-delta="1">+</button></td>
      <td>${money(i.price*i.qty)}</td>
      <td><button class="btn btn-sm btn-danger" data-remove="${i.id}">Удалить</button></td></tr>`).join('')}
  </tbody></table>
  <div class="summary">
    <div class="row"><span>Товары</span><span>${money(cartTotal())}</span></div>
    <div class="total row"><span>Итого</span><span>${money(cartTotal())}</span></div>
    <div style="margin-top:16px;display:flex;gap:10px"><a class="btn" data-link href="#/checkout">Оформить заказ</a>
      <button class="btn btn-outline" data-clear>Очистить корзину</button></div>
  </div>`;
}

function pageCheckout(){
  const cart=DB.get('cart',[]);
  if(!cart.length)return '<h1>Оформление</h1><div class="empty">Корзина пуста. <a data-link href="#/catalog" style="color:var(--accent)">В каталог</a></div>';
  const u=currentUser();
  return `<h1>Оформление заказа</h1>
  <form id="checkout-form" class="admin-form">
    <div class="form-row"><div class="form-group"><label>Имя*</label><input name="name" required value="${u?escapeHtml(u.name):''}"></div>
      <div class="form-group"><label>Телефон*</label><input name="phone" required></div></div>
    <div class="form-group"><label>Email</label><input type="email" name="email" value="${u?escapeHtml(u.email):''}"></div>
    <div class="form-group"><label>Адрес</label><input name="address" placeholder="г. Москва, ул. ..."></div>
    <div class="form-row"><div class="form-group"><label>Способ доставки</label>
      <select name="delivery" id="delivery-select"><option value="courier">Курьер по Москве — 400 ₽</option><option value="pickup">Самовывоз — бесплатно</option><option value="cdek">СДЭК по России — 600 ₽</option></select></div>
      <div class="form-group"><label>Скидочный купон</label><input name="coupon" placeholder="Например, CLAY10"></div></div>
    <div class="form-group"><label>Комментарий</label><textarea name="comment" rows="3"></textarea></div>
    <div class="summary">
      <div class="row"><span>Товары</span><span>${money(cartTotal())}</span></div>
      <div class="row"><span>Доставка</span><span id="delivery-cost">400 ₽</span></div>
      <div class="row" id="discount-row" style="display:none;color:var(--success)"><span>Скидка</span><span id="discount-amount">0 ₽</span></div>
      <div class="total row"><span>К оплате</span><span id="grand-total">${money(cartTotal()+400)}</span></div>
    </div>
    <div style="margin-top:18px"><button class="btn" type="submit">Подтвердить заказ</button></div>
  </form>`;
}

function pageDelivery(){
  const pages=DB.get('pages',[]);const d=pages.find(p=>p.id==='delivery');
  return `<h1>Оплата и доставка</h1><div class="card" style="cursor:default;padding:26px">
    <p style="margin-bottom:20px">${escapeHtml(d?d.content:'')}</p>
    <h3>Способы оплаты</h3><ul style="margin:10px 0 20px 22px;color:var(--muted)"><li>Банковская карта онлайн (Visa, Mastercard, МИР)</li><li>СБП по QR-коду</li><li>Наличными при самовывозе</li></ul>
    <h3>Доставка</h3><ul style="margin:10px 0 0 22px;color:var(--muted)"><li>Курьер по Москве — 400 ₽, от 5000 ₽ — бесплатно</li><li>СДЭК по России — от 600 ₽, 2–7 дней</li><li>Самовывоз: г. Москва, ул. Гончарная, 12 (ежедневно 10:00–20:00)</li></ul></div>`;
}

/* ==================== ОТЗЫВЫ ==================== */
function pageReviews(){
  const reviews=DB.get('reviews',[]);
  const u=currentUser();
  const form = u ? `
    <div class="admin-form" style="margin-bottom:22px">
      <h2 style="margin-top:0">Оставить отзыв</h2>
      <form id="review-form">
        <div class="form-row">
          <div class="form-group"><label>Оценка</label>
            <select name="rating">
              <option value="5">★★★★★ — Отлично</option>
              <option value="4">★★★★☆ — Хорошо</option>
              <option value="3">★★★☆☆ — Нормально</option>
              <option value="2">★★☆☆☆ — Плохо</option>
              <option value="1">★☆☆☆☆ — Ужасно</option>
            </select>
          </div>
          <div class="form-group"><label>Имя</label><input name="name" value="${escapeHtml(u.name)}" required></div>
        </div>
        <div class="form-group"><label>Текст отзыва</label><textarea name="text" rows="3" required placeholder="Поделитесь впечатлениями..."></textarea></div>
        <button class="btn" type="submit">Отправить отзыв</button>
      </form>
    </div>` : `
    <div class="card" style="cursor:default;margin-bottom:22px;text-align:center">
      <p style="color:var(--muted)">Чтобы оставить отзыв, <a data-link href="#/login" style="color:var(--accent)">войдите</a> или <a data-link href="#/register" style="color:var(--accent)">зарегистрируйтесь</a>.</p>
    </div>`;
  return `<h1>Отзывы о мастерской</h1>
  ${form}
  <div style="display:grid;gap:14px">
    ${reviews.length?reviews.slice().reverse().map(r=>`<div class="card" style="cursor:default">
      <div style="color:#c89a3c;letter-spacing:2px">${'★'.repeat(r.rating)}${'☆'.repeat(5-r.rating)}</div>
      <b>${escapeHtml(r.name)}</b>
      <p style="color:var(--muted);font-size:.92rem;margin-top:4px">${escapeHtml(r.text)}</p>
    </div>`).join(''):'<div class="empty">Пока нет отзывов</div>'}
  </div>`;
}

/* ==================== ВХОД / РЕГИСТРАЦИЯ ==================== */
function pageLogin(){
  if(currentUser())return '<div class="empty">Вы уже вошли. <a data-link href="#/account" style="color:var(--accent)">В аккаунт</a></div>';
  return `<div class="auth-wrap"><div class="auth-card">
    <h1>Вход</h1><p class="auth-sub">Рады видеть вас снова в «Колоколе»</p>
    <div id="auth-error" class="auth-error"></div>
    <form id="login-form">
      <div class="form-group"><label>Email</label><input type="email" name="email" required autocomplete="email"></div>
      <div class="form-group"><label>Пароль</label><input type="password" name="password" required autocomplete="current-password"></div>
      <button class="btn" type="submit" style="width:100%;margin-top:8px">Войти</button>
    </form>
    <p class="auth-switch">Нет аккаунта? <a data-link href="#/register">Зарегистрироваться</a></p>
    <p class="auth-switch" style="margin-top:8px;font-size:.8rem">Демо-админ: admin@kolokol.ru / admin123</p>
  </div></div>`;
}

function pageRegister(){
  if(currentUser())return '<div class="empty">Вы уже вошли. <a data-link href="#/account" style="color:var(--accent)">В аккаунт</a></div>';
  return `<div class="auth-wrap"><div class="auth-card">
    <h1>Регистрация</h1><p class="auth-sub">Создайте аккаунт, чтобы отслеживать заказы и оставлять отзывы</p>
    <div id="auth-error" class="auth-error"></div>
    <form id="register-form">
      <div class="form-group"><label>Имя</label><input name="name" required autocomplete="name"></div>
      <div class="form-group"><label>Email</label><input type="email" name="email" required autocomplete="email"></div>
      <div class="form-group"><label>Пароль (мин. 4 символа)</label><input type="password" name="password" required minlength="4" autocomplete="new-password"></div>
      <div class="form-group"><label>Повторите пароль</label><input type="password" name="password2" required minlength="4" autocomplete="new-password"></div>
      <button class="btn" type="submit" style="width:100%;margin-top:8px">Создать аккаунт</button>
    </form>
    <p class="auth-switch">Уже есть аккаунт? <a data-link href="#/login">Войти</a></p>
  </div></div>`;
}

function pageAccount(){
  if(!requireAuth())return '';
  const u=currentUser();
  const orders=DB.get('orders',[]).filter(o=>o.userId===u.id).slice().reverse();
  return `<h1>Личный кабинет</h1>
  <div class="account-head">
    <div class="avatar"><img src="${IMG['23']}" alt="Аватар"></div>
    <div class="meta"><b>${escapeHtml(u.name)}</b><span>${escapeHtml(u.email)}</span>
      ${u.role==='admin'?'<span class="badge" style="margin-top:6px">Администратор</span>':'<span class="badge" style="margin-top:6px">Пользователь</span>'}</div>
    <div style="display:flex;gap:8px;flex-wrap:wrap">
      ${u.role==='admin'?'<a class="btn btn-outline btn-sm" data-link href="#/admin">Админ-панель</a>':''}
      <button class="btn btn-danger btn-sm" id="logout-btn">Выйти</button></div>
  </div>
  <h2>Мои заказы</h2>
  ${orders.length?`<table><thead><tr><th>№</th><th>Дата</th><th>Доставка</th><th>Сумма</th><th>Статус</th></tr></thead><tbody>
    ${orders.map(o=>`<tr><td>#${o.id}</td><td>${new Date(o.date).toLocaleDateString('ru-RU')}</td><td>${o.delivery==='pickup'?'Самовывоз':o.delivery==='cdek'?'СДЭК':'Курьер'}</td><td>${money(o.total)}</td><td><span class="badge badge-ok">${o.status}</span></td></tr>`).join('')}
  </tbody></table>`:'<div class="empty">Заказов пока нет</div>'}`;
}

/* ==================== АДМИН-ПАНЕЛЬ ==================== */
let adminTab='products';
function pageAdmin(){
  if(!requireAdmin())return '';
  const tabs=[['products','Товары'],['categories','Категории'],['coupons','Купоны'],['pages','Разделы сайта'],['orders','Заказы'],['analytics','Аналитика'],['users','Пользователи'],['reviews','Отзывы']];
  return `<h1>Админ-панель</h1><div class="tabs">${tabs.map(([k,v])=>`<button class="${adminTab===k?'active':''}" data-tab="${k}">${v}</button>`).join('')}</div><div id="admin-content">${adminContent()}</div>`;
}
function adminContent(){switch(adminTab){case 'products':return adminProducts();case 'categories':return adminCategories();case 'coupons':return adminCoupons();case 'pages':return adminPages();case 'orders':return adminOrders();case 'analytics':return adminAnalytics();case 'users':return adminUsers();case 'reviews':return adminReviews();}}

function adminProducts(){
  const products=DB.get('products',[]);const cats=DB.get('categories',[]);
  return `<div class="admin-form"><h2 id="form-title">Добавить товар</h2>
    <form id="product-form"><input type="hidden" name="id">
      <div class="form-row"><div class="form-group"><label>Название*</label><input name="name" required></div>
        <div class="form-group"><label>Категория</label><select name="category">${cats.map(c=>`<option>${escapeHtml(c)}</option>`).join('')}</select></div></div>
      <div class="form-row"><div class="form-group"><label>Цена, ₽*</label><input type="number" name="price" min="0" required></div>
        <div class="form-group"><label>Остаток, шт.*</label><input type="number" name="stock" min="0" required></div></div>
      <div class="form-group"><label>Ключи картинок (из объекта IMG, через запятую для нескольких)</label><input name="keys" placeholder="11 или 17,18,19"></div>
      <div class="form-group"><label>Описание</label><input name="desc"></div>
      <button class="btn" type="submit">Сохранить</button>
      <button class="btn btn-outline" type="button" data-reset-product>Сбросить</button></form></div>
  <table><thead><tr><th>ID</th><th>Название</th><th>Категория</th><th>Цена</th><th>Остаток</th><th></th></tr></thead><tbody>
    ${products.map(p=>`<tr><td>${p.id}</td><td>${escapeHtml(p.name)}</td><td>${escapeHtml(p.category)}</td><td>${money(p.price)}</td><td>${p.stock}</td>
      <td style="white-space:nowrap"><button class="btn btn-sm btn-outline" data-edit-product="${p.id}">Изменить</button>
      <button class="btn btn-sm btn-danger" data-del-product="${p.id}">Удалить</button></td></tr>`).join('')}
  </tbody></table>`;
}
function adminCategories(){const cats=DB.get('categories',[]);return `<div class="admin-form"><form id="category-form" style="display:flex;gap:10px;align-items:flex-end;flex-wrap:wrap"><div class="form-group" style="flex:1;margin:0"><label>Новая категория</label><input name="name" required></div><button class="btn" type="submit">Добавить</button></form></div><table><thead><tr><th>Категория</th><th></th></tr></thead><tbody>${cats.map(c=>`<tr><td>${escapeHtml(c)}</td><td><button class="btn btn-sm btn-danger" data-del-cat="${escapeHtml(c)}">Удалить</button></td></tr>`).join('')}</tbody></table>`}
function adminCoupons(){const coupons=DB.get('coupons',[]);return `<div class="admin-form"><form id="coupon-form" style="display:flex;gap:10px;align-items:flex-end;flex-wrap:wrap"><div class="form-group" style="margin:0"><label>Код</label><input name="code" required placeholder="CLAY10"></div><div class="form-group" style="margin:0"><label>Скидка (₽ или %)</label><input name="discount" type="number" min="0" required></div><div class="form-group" style="margin:0"><label>Статус</label><select name="active"><option value="true">Активен</option><option value="false">Выключен</option></select></div><button class="btn" type="submit">Добавить</button></form></div><table><thead><tr><th>Код</th><th>Скидка</th><th>Статус</th><th></th></tr></thead><tbody>${coupons.map((c,i)=>`<tr><td><b>${escapeHtml(c.code)}</b></td><td>${c.discount} ${c.discount<100?'₽':'%'}</td><td>${c.active?'<span class="badge badge-ok">Активен</span>':'<span class="badge badge-warn">Выкл</span>'}</td><td style="white-space:nowrap"><button class="btn btn-sm btn-outline" data-toggle-coupon="${i}">Переключить</button><button class="btn btn-sm btn-danger" data-del-coupon="${i}">Удалить</button></td></tr>`).join('')}</tbody></table>`}
function adminPages(){const pages=DB.get('pages',[]);return `<div class="admin-form"><form id="page-form"><div class="form-group"><label>ID раздела (about/delivery/...)</label><input name="id" required></div><div class="form-group"><label>Заголовок</label><input name="title" required></div><div class="form-group"><label>Содержимое</label><textarea name="content" rows="4" required></textarea></div><button class="btn" type="submit">Сохранить</button></form></div><table><thead><tr><th>ID</th><th>Заголовок</th><th>Содержимое</th><th></th></tr></thead><tbody>${pages.map(p=>`<tr><td>${escapeHtml(p.id)}</td><td>${escapeHtml(p.title)}</td><td style="max-width:400px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap">${escapeHtml(p.content)}</td><td><button class="btn btn-sm btn-outline" data-edit-page="${escapeHtml(p.id)}">Изменить</button></td></tr>`).join('')}</tbody></table>`}
function adminOrders(){const orders=DB.get('orders',[]);if(!orders.length)return '<div class="empty">Заказов пока нет</div>';return `<table><thead><tr><th>№</th><th>Дата</th><th>Покупатель</th><th>Доставка</th><th>Сумма</th><th>Статус</th></tr></thead><tbody>${orders.slice().reverse().map(o=>`<tr><td>#${o.id}</td><td>${new Date(o.date).toLocaleDateString('ru-RU')}</td><td>${escapeHtml(o.name)}<br><small style="color:var(--muted)">${escapeHtml(o.phone)}</small></td><td>${o.delivery==='pickup'?'Самовывоз':o.delivery==='cdek'?'СДЭК':'Курьер'}</td><td>${money(o.total)}</td><td><span class="badge badge-ok">${o.status}</span></td></tr>`).join('')}</tbody></table>`}
function adminAnalytics(){const orders=DB.get('orders',[]);const totalRevenue=orders.reduce((s,o)=>s+o.total,0);const avg=orders.length?totalRevenue/orders.length:0;const products=DB.get('products',[]);const soldMap={};orders.forEach(o=>o.items.forEach(i=>{soldMap[i.name]=(soldMap[i.name]||0)+i.qty}));const top=Object.entries(soldMap).sort((a,b)=>b[1]-a[1]).slice(0,5);return `<div class="stats"><div class="stat"><b>${orders.length}</b><span>Заказов</span></div><div class="stat"><b>${money(totalRevenue)}</b><span>Выручка</span></div><div class="stat"><b>${money(Math.round(avg))}</b><span>Средний чек</span></div><div class="stat"><b>${products.length}</b><span>Товаров в каталоге</span></div></div><h2>Топ товаров</h2>${top.length?`<table><thead><tr><th>Товар</th><th>Продано, шт.</th></tr></thead><tbody>${top.map(([n,q])=>`<tr><td>${escapeHtml(n)}</td><td>${q}</td></tr>`).join('')}</tbody></table>`:'<div class="empty">Нет данных</div>'}`}
function adminUsers(){const users=DB.get('users',[]);return `<table><thead><tr><th>ID</th><th>Имя</th><th>Email</th><th>Роль</th></tr></thead><tbody>${users.map(u=>`<tr><td>${u.id}</td><td>${escapeHtml(u.name)}</td><td>${escapeHtml(u.email)}</td><td>${u.role==='admin'?'<span class="badge badge-ok">Админ</span>':'<span class="badge">Пользователь</span>'}</td></tr>`).join('')}</tbody></table>`}
function adminReviews(){
  const reviews=DB.get('reviews',[]);
  if(!reviews.length)return '<div class="empty">Отзывов пока нет</div>';
  return `<table><thead><tr><th>ID</th><th>Автор</th><th>Оценка</th><th>Текст</th><th></th></tr></thead><tbody>
    ${reviews.slice().reverse().map(r=>`<tr>
      <td>${r.id}</td>
      <td>${escapeHtml(r.name)}</td>
      <td style="color:#c89a3c;white-space:nowrap">${'★'.repeat(r.rating)}${'☆'.repeat(5-r.rating)}</td>
      <td style="max-width:380px">${escapeHtml(r.text)}</td>
      <td><button class="btn btn-sm btn-danger" data-del-review="${r.id}">Удалить</button></td>
    </tr>`).join('')}
  </tbody></table>`;
}

/* ==================== ОБРАБОТЧИКИ ==================== */
function bindPageEvents(path,params){
  document.querySelectorAll('[data-add]').forEach(btn=>{btn.onclick=e=>{e.stopPropagation();addToCart(+btn.dataset.add)}});
  if(path==='/catalog'){document.querySelectorAll('[data-cat]').forEach(b=>{b.onclick=()=>{currentCategory=b.dataset.cat;navigate()}})}
  if(path==='/cart'){
    document.querySelectorAll('[data-qty]').forEach(b=>{b.onclick=()=>changeQty(+b.dataset.qty,+b.dataset.delta)});
    document.querySelectorAll('[data-remove]').forEach(b=>{b.onclick=()=>removeFromCart(+b.dataset.remove)});
    const clear=$('[data-clear]');if(clear)clear.onclick=()=>{DB.set('cart',[]);toast('Корзина очищена');navigate()};
  }
  if(path==='/checkout'){
    const form=$('#checkout-form');const deliverySel=$('#delivery-select');const couponInput=form.querySelector('[name=coupon]');
    function recalc(){
      const base=cartTotal();const del=deliverySel.value==='pickup'?0:deliverySel.value==='cdek'?600:400;
      const coupon=couponInput.value.trim().toUpperCase();const coupons=DB.get('coupons',[]);
      const c=coupons.find(x=>x.code===coupon&&x.active);let discount=0;
      if(c)discount=c.discount<100?c.discount:Math.round(base*c.discount/100);
      const total=Math.max(0,base+del-discount);
      $('#delivery-cost').textContent=del===0?'бесплатно':money(del);
      const dr=$('#discount-row');if(discount>0){dr.style.display='flex';$('#discount-amount').textContent='−'+money(discount)}else dr.style.display='none';
      $('#grand-total').textContent=money(total);return {del,discount,total};
    }
    deliverySel.onchange=recalc;couponInput.oninput=recalc;recalc();
    form.onsubmit=e=>{
      e.preventDefault();const fd=new FormData(form);const {del,discount,total}=recalc();
      const seq=DB.get('orders_seq',1000)+1;DB.set('orders_seq',seq);
      const orders=DB.get('orders',[]);const u=currentUser();
      orders.push({id:seq,date:Date.now(),userId:u?u.id:null,name:fd.get('name'),phone:fd.get('phone'),email:fd.get('email'),address:fd.get('address'),delivery:fd.get('delivery'),comment:fd.get('comment'),coupon:fd.get('coupon'),discount,deliveryCost:del,total,status:'Новый',items:DB.get('cart',[])});
      DB.set('orders',orders);DB.set('cart',[]);toast(`Заказ #${seq} оформлен!`);location.hash='#/';
    };
  }
  if(path==='/login'){
    const f=$('#login-form');
    if(f)f.onsubmit=e=>{
      e.preventDefault();
      const err=$('#auth-error');err.style.display='none';
      const fd=new FormData(f);
      const email=fd.get('email').trim().toLowerCase();
      const pass=fd.get('password');
      const users=DB.get('users',[]);
      const u=users.find(x=>x.email.toLowerCase()===email&&x.password===pass);
      if(!u){err.textContent='Неверный email или пароль';err.style.display='block';return}
      setUser({id:u.id,name:u.name,email:u.email,role:u.role});
      toast('Добро пожаловать, '+u.name);
      location.hash=u.role==='admin'?'#/admin':'#/account';
    };
  }
  if(path==='/register'){
    const f=$('#register-form');
    if(f)f.onsubmit=e=>{
      e.preventDefault();
      const err=$('#auth-error');err.style.display='none';
      const fd=new FormData(f);
      const name=fd.get('name').trim();
      const email=fd.get('email').trim().toLowerCase();
      const pass=fd.get('password');
      const pass2=fd.get('password2');
      if(pass.length<4){err.textContent='Пароль должен быть не короче 4 символов';err.style.display='block';return}
      if(pass!==pass2){err.textContent='Пароли не совпадают';err.style.display='block';return}
      const users=DB.get('users',[]);
      if(users.some(x=>x.email.toLowerCase()===email)){err.textContent='Этот email уже зарегистрирован';err.style.display='block';return}
      const id=Date.now();
      users.push({id,name,email,password:pass,role:'user'});
      DB.set('users',users);
      setUser({id,name,email,role:'user'});
      toast('Аккаунт создан');
      location.hash='#/account';
    };
  }
  if(path==='/account'){const b=$('#logout-btn');if(b)b.onclick=()=>{DB.set('current_user',null);toast('Вы вышли');location.hash='#/'}}
  if(path==='/reviews'){
    const f=$('#review-form');
    if(f)f.onsubmit=e=>{
      e.preventDefault();
      const u=currentUser();
      if(!u){toast('Войдите, чтобы оставить отзыв');return}
      const fd=new FormData(f);
      const reviews=DB.get('reviews',[]);
      reviews.push({
        id:Date.now(),
        userId:u.id,
        name:(fd.get('name')||u.name).trim(),
        rating:+fd.get('rating'),
        text:(fd.get('text')||'').trim()
      });
      DB.set('reviews',reviews);
      toast('Спасибо за отзыв!');
      navigate();
    };
  }
  if(path==='/admin')bindAdminEvents();
}

function addToCart(id){const p=DB.get('products',[]).find(x=>x.id===id);if(!p)return;const cart=DB.get('cart',[]);const existing=cart.find(x=>x.id===id);if(existing)existing.qty++;else cart.push({id:p.id,name:p.name,price:p.price,qty:1});DB.set('cart',cart);toast(`«${p.name}» добавлен в корзину`);updateCartBadge()}
function changeQty(id,delta){const cart=DB.get('cart',[]);const item=cart.find(x=>x.id===id);if(!item)return;item.qty+=delta;if(item.qty<=0)return removeFromCart(id);DB.set('cart',cart);navigate()}
function removeFromCart(id){DB.set('cart',DB.get('cart',[]).filter(x=>x.id!==id));navigate()}

/* ==================== АДМИН-СОБЫТИЯ ==================== */
function bindAdminEvents(){
  document.querySelectorAll('[data-tab]').forEach(b=>{b.onclick=()=>{adminTab=b.dataset.tab;navigate()}});
  const pf=$('#product-form');
  if(pf){
    pf.onsubmit=e=>{
      e.preventDefault();const fd=new FormData(pf);const products=DB.get('products',[]);
      const id=fd.get('id')?+fd.get('id'):Date.now();
      const keys=(fd.get('keys')||'').split(',').map(s=>s.trim()).filter(Boolean);
      const urls=keys.map(k=>IMG[k]).filter(Boolean);
      const item={id,name:fd.get('name'),category:fd.get('category'),price:+fd.get('price'),stock:+fd.get('stock'),desc:fd.get('desc')||''};
      if(urls.length>1)item.imgs=urls;else if(urls.length===1)item.img=urls[0];
      const idx=products.findIndex(p=>p.id===id);if(idx>=0)products[idx]=item;else products.push(item);
      DB.set('products',products);toast('Товар сохранён');navigate();
    };
    $('[data-reset-product]').onclick=()=>{pf.reset();pf.querySelector('[name=id]').value='';$('#form-title').textContent='Добавить товар'};
  }
  document.querySelectorAll('[data-edit-product]').forEach(b=>{
    b.onclick=()=>{
      const p=DB.get('products',[]).find(x=>x.id===+b.dataset.editProduct);if(!p)return;
      const f=$('#product-form');
      ['id','name','category','price','stock','desc'].forEach(k=>{const el=f.querySelector(`[name=${k}]`);if(el)el.value=p[k]||''});
      const urls=p.imgs||(p.img?[p.img]:[]);
      const keys=urls.map(u=>Object.keys(IMG).find(k=>IMG[k]===u)).filter(Boolean);
      f.querySelector('[name=keys]').value=keys.join(',');
      $('#form-title').textContent='Редактировать товар';window.scrollTo(0,0);
    };
  });
  document.querySelectorAll('[data-del-product]').forEach(b=>{b.onclick=()=>{if(!confirm('Удалить товар?'))return;DB.set('products',DB.get('products',[]).filter(p=>p.id!==+b.dataset.delProduct));toast('Товар удалён');navigate()}});
  const cf=$('#category-form');if(cf)cf.onsubmit=e=>{e.preventDefault();const name=new FormData(cf).get('name').trim();const cats=DB.get('categories',[]);if(!cats.includes(name)){cats.push(name);DB.set('categories',cats);toast('Категория добавлена')}navigate()};
  document.querySelectorAll('[data-del-cat]').forEach(b=>{b.onclick=()=>{if(!confirm('Удалить категорию?'))return;DB.set('categories',DB.get('categories',[]).filter(c=>c!==b.dataset.delCat));navigate()}});
  const cpf=$('#coupon-form');if(cpf)cpf.onsubmit=e=>{e.preventDefault();const fd=new FormData(cpf);const coupons=DB.get('coupons',[]);coupons.push({code:fd.get('code').trim().toUpperCase(),discount:+fd.get('discount'),active:fd.get('active')==='true'});DB.set('coupons',coupons);toast('Купон добавлен');navigate()};
  document.querySelectorAll('[data-toggle-coupon]').forEach(b=>{b.onclick=()=>{const coupons=DB.get('coupons',[]);coupons[+b.dataset.toggleCoupon].active=!coupons[+b.dataset.toggleCoupon].active;DB.set('coupons',coupons);navigate()}});
  document.querySelectorAll('[data-del-coupon]').forEach(b=>{b.onclick=()=>{const coupons=DB.get('coupons',[]);coupons.splice(+b.dataset.delCoupon,1);DB.set('coupons',coupons);toast('Купон удалён');navigate()}});
  const pgf=$('#page-form');if(pgf){pgf.onsubmit=e=>{e.preventDefault();const fd=new FormData(pgf);const pages=DB.get('pages',[]);const item={id:fd.get('id').trim(),title:fd.get('title'),content:fd.get('content')};const idx=pages.findIndex(p=>p.id===item.id);if(idx>=0)pages[idx]=item;else pages.push(item);DB.set('pages',pages);toast('Раздел сохранён');navigate()}}
  document.querySelectorAll('[data-edit-page]').forEach(b=>{b.onclick=()=>{const p=DB.get('pages',[]).find(x=>x.id===b.dataset.editPage);if(!p)return;const f=$('#page-form');f.querySelector('[name=id]').value=p.id;f.querySelector('[name=title]').value=p.title;f.querySelector('[name=content]').value=p.content;window.scrollTo(0,0)}});
  document.querySelectorAll('[data-del-review]').forEach(b=>{
    b.onclick=()=>{
      if(!confirm('Удалить отзыв?'))return;
      DB.set('reviews',DB.get('reviews',[]).filter(r=>r.id!==+b.dataset.delReview));
      toast('Отзыв удалён');
      navigate();
    };
  });
}

/* ==================== СТАРТ ==================== */
navigate();
</script>
</body>
</html>
