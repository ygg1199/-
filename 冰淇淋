<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="default">
<meta name="apple-mobile-web-app-title" content="SCOOP">
<meta name="theme-color" content="#FFF9F3">
<title>SCOOP 冰淇淋</title>
<style>
  *{box-sizing:border-box;-webkit-tap-highlight-color:transparent;}
  html,body{margin:0;padding:0;}
  body{
    background:#FFF9F3;color:#332D29;
    font-family:Roboto,-apple-system,BlinkMacSystemFont,"PingFang SC","Helvetica Neue",Arial,sans-serif;
    padding-bottom:calc(84px + env(safe-area-inset-bottom));
    -webkit-font-smoothing:antialiased;
  }
  #app{padding:24px 20px 0;max-width:520px;margin:0 auto;}

  /* ---------- 通用 ---------- */
  .page-title{font-size:26px;font-weight:700;margin:0 0 4px;letter-spacing:-.5px;}
  .page-sub{font-size:14px;color:#9A9089;margin:0 0 20px;}
  .btn{
    display:flex;align-items:center;justify-content:center;
    width:100%;height:54px;border:none;border-radius:18px;
    font-size:16px;font-weight:600;font-family:inherit;
    background:#332D29;color:#fff;cursor:pointer;
    transition:transform .15s ease,opacity .15s;
  }
  .btn:active{transform:scale(.98);}
  .spacer{height:96px;}

  /* ---------- 首页 ---------- */
  .brand{font-size:12px;letter-spacing:4px;font-weight:700;color:#C9BEB4;margin-bottom:10px;}
  .hero-title{font-size:32px;line-height:1.2;font-weight:700;letter-spacing:-1px;margin:0 0 10px;}
  .hero-sub{font-size:15px;color:#8C837C;line-height:1.6;margin:0 0 28px;}
  .featured{
    display:flex;align-items:center;gap:14px;background:#fff;
    border-radius:22px;padding:16px;margin-bottom:22px;cursor:pointer;
    box-shadow:0 6px 24px rgba(51,45,41,.06);
  }
  .featured-visual{
    position:relative;width:56px;height:66px;flex-shrink:0;
    display:flex;flex-direction:column;align-items:center;justify-content:flex-end;
  }
  .fv-scoop{width:44px;height:32px;border-radius:50%;}
  .fv-cone{width:0;height:0;border-left:20px solid transparent;border-right:20px solid transparent;border-top:32px solid #D9A96A;margin-top:-5px;}
  .featured-body{flex:1;min-width:0;}
  .featured-tag{font-size:11px;color:#B8AC9F;letter-spacing:1px;margin-bottom:4px;}
  .featured-name{font-size:17px;font-weight:600;margin-bottom:3px;}
  .featured-desc{font-size:12.5px;color:#9A9089;}
  .chev{font-size:26px;color:#D6CCC3;padding-right:4px;}

  /* ---------- 定制预览 ---------- */
  .preview-card{
    background:#fff;border-radius:24px;padding:18px;margin-bottom:22px;
    box-shadow:0 6px 24px rgba(51,45,41,.06);
  }
  .stage{height:250px;display:flex;align-items:flex-end;justify-content:center;}
  .stage-inner{display:flex;flex-direction:column;align-items:center;}

  .cream{
    width:76px;height:40px;background:#fff;border-radius:50% 50% 45% 45%;
    margin-bottom:-14px;z-index:4;position:relative;
    box-shadow:0 3px 10px rgba(51,45,41,.08);
  }
  .cream::after{
    content:'';position:absolute;left:50%;top:-11px;transform:translateX(-50%);
    width:26px;height:22px;background:#fff;border-radius:50%;
  }

  .toppings{
    display:flex;flex-wrap:wrap;gap:5px;justify-content:center;
    max-width:88px;margin-bottom:-8px;z-index:6;position:relative;
  }
  .toppings .dot{width:8px;height:8px;border-radius:50%;display:block;}

  .scoop-stack{position:relative;display:flex;flex-direction:column;align-items:center;padding-top:20px;}
  .scoop{
    width:104px;height:56px;border-radius:50%;margin-top:-18px;position:relative;
    box-shadow:inset -6px -8px 16px rgba(0,0,0,.10),
               inset 6px 8px 14px rgba(255,255,255,.45),
               0 2px 6px rgba(51,45,41,.06);
  }
  .scoop::after{
    content:'';position:absolute;top:9px;left:18px;width:26px;height:13px;
    border-radius:50%;background:rgba(255,255,255,.5);filter:blur(2px);
  }
  .drizzle{
    position:absolute;top:-6px;left:50%;transform:translateX(-50%);
    width:76px;height:28px;border-radius:16px 16px 34px 34px;
    z-index:5;opacity:.92;
  }

  .vessel{margin-top:-12px;position:relative;z-index:2;}
  .vessel.cup{
    width:118px;height:96px;
    background:linear-gradient(180deg,rgba(255,255,255,.92),rgba(240,234,228,.95));
    border:2px solid #EAE1D8;border-radius:12px 12px 28px 28px;
    box-shadow:inset 0 -12px 0 rgba(0,0,0,.03);
  }
  .vessel.cone{
    width:118px;height:116px;
    background:linear-gradient(180deg,#E9C088,#D39A5B 55%,#B57C40);
    clip-path:polygon(0 0,100% 0,50% 100%);
  }
  .vessel.cone::after{
    content:'';position:absolute;inset:0;
    background:
      repeating-linear-gradient(48deg,transparent 0 10px,rgba(120,80,40,.22) 10px 12px),
      repeating-linear-gradient(-48deg,transparent 0 10px,rgba(120,80,40,.22) 10px 12px);
    clip-path:inherit;
  }

  /* ---------- 选项组 ---------- */
  .group{margin-bottom:22px;}
  .group-label{font-size:13px;font-weight:600;color:#6E645C;margin-bottom:10px;letter-spacing:.3px;}
  .flavor-scroll{
    display:flex;gap:10px;overflow-x:auto;padding-bottom:6px;
    scrollbar-width:none;-ms-overflow-style:none;
  }
  .flavor-scroll::-webkit-scrollbar{display:none;}
  .flavor-card{
    flex-shrink:0;display:flex;align-items:center;gap:8px;
    background:#fff;border:2px solid transparent;border-radius:16px;
    padding:10px 14px;font-family:inherit;font-size:13.5px;color:#332D29;
    cursor:pointer;box-shadow:0 3px 12px rgba(51,45,41,.05);
    transition:border-color .15s;
  }
  .flavor-card.active{border-color:#332D29;}
  .flavor-dot{width:16px;height:16px;border-radius:50%;flex-shrink:0;}
  .flavor-name{white-space:nowrap;}
  .flavor-desc{font-size:12.5px;color:#A69C94;margin:10px 0 0 2px;}

  .chips{display:flex;flex-wrap:wrap;gap:9px;}
  .chip{
    background:#fff;border:2px solid transparent;border-radius:14px;
    padding:10px 16px;font-family:inherit;font-size:13.5px;color:#332D29;
    cursor:pointer;box-shadow:0 3px 12px rgba(51,45,41,.05);
    transition:border-color .15s,background .15s;
  }
  .chip.active{border-color:#332D29;font-weight:600;}

  /* ---------- 悬浮价格条 ---------- */
  .customize-bar{
    position:fixed;left:16px;right:16px;
    bottom:calc(78px + env(safe-area-inset-bottom));
    background:#fff;border-radius:20px;padding:12px 14px 12px 20px;
    display:flex;align-items:center;gap:14px;
    box-shadow:0 8px 30px rgba(51,45,41,.14);z-index:49;
    max-width:488px;margin:0 auto;
  }
  .price-info{flex-shrink:0;}
  .price-label{font-size:11px;color:#A69C94;margin-bottom:2px;}
  .price-value{font-size:20px;font-weight:700;letter-spacing:-.5px;}
  .customize-bar .btn{flex:1;width:auto;height:46px;border-radius:14px;font-size:15px;}

  /* ---------- 购物车 ---------- */
  .cart-item{
    display:flex;align-items:center;gap:14px;background:#fff;
    border-radius:20px;padding:14px;margin-bottom:12px;
    box-shadow:0 4px 18px rgba(51,45,41,.05);
  }
  .mini-scoop{width:44px;height:44px;border-radius:50%;flex-shrink:0;
    box-shadow:inset -4px -5px 10px rgba(0,0,0,.1);}
  .cart-info{flex:1;min-width:0;}
  .cart-name{font-size:14.5px;font-weight:600;margin-bottom:3px;}
  .cart-meta{font-size:12px;color:#A69C94;margin-bottom:5px;}
  .cart-price{font-size:14px;font-weight:700;}
  .remove-btn{
    width:30px;height:30px;border-radius:50%;border:none;background:#F5EFE9;
    color:#A69C94;font-size:14px;cursor:pointer;flex-shrink:0;
    display:flex;align-items:center;justify-content:center;
  }
  .summary{
    background:#fff;border-radius:20px;padding:16px 18px;margin:8px 0 18px;
    box-shadow:0 4px 18px rgba(51,45,41,.05);
  }
  .summary-row{display:flex;justify-content:space-between;align-items:center;font-size:14px;}
  .summary-row .total{font-size:22px;font-weight:700;}
  .empty{text-align:center;padding:60px 20px;}
  .empty-icon{font-size:52px;margin-bottom:14px;}
  .empty p{color:#A69C94;font-size:14px;margin:0 0 24px;}
  .empty .btn{max-width:240px;margin:0 auto;}

  /* ---------- 结算 ---------- */
  .panel{
    background:#fff;border-radius:20px;padding:16px 18px;margin-bottom:14px;
    box-shadow:0 4px 18px rgba(51,45,41,.05);
  }
  .panel-title{font-size:13px;font-weight:600;color:#6E645C;margin-bottom:12px;}
  .panel-item{
    display:flex;justify-content:space-between;font-size:13.5px;
    padding:7px 0;border-bottom:1px solid #F6F0EA;
  }
  .panel-item:last-child{border-bottom:none;}
  .note{font-size:12.5px;color:#A69C94;line-height:1.6;margin:0;}

  /* ---------- 成功页 ---------- */
  .success{text-align:center;padding:70px 20px;}
  .check{
    width:76px;height:76px;border-radius:50%;background:#332D29;color:#fff;
    font-size:36px;display:flex;align-items:center;justify-content:center;
    margin:0 auto 24px;
  }
  .success h1{font-size:24px;margin:0 0 10px;}
  .success .muted{font-size:13.5px;color:#A69C94;margin:0 0 32px;}
  .success .btn{max-width:260px;margin:0 auto;}

  /* ---------- 底部导航 ---------- */
  .bottom-nav{
    position:fixed;left:0;right:0;bottom:0;
    height:calc(68px + env(safe-area-inset-bottom));
    padding-bottom:env(safe-area-inset-bottom);
    display:flex;background:rgba(255,255,255,.94);
    backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px);
    border-top:1px solid #F2EAE2;z-index:50;
  }
  .nav-item{
    flex:1;display:flex;flex-direction:column;align-items:center;justify-content:center;
    gap:3px;background:none;border:none;font-family:inherit;
    font-size:11px;color:#B3A79C;cursor:pointer;position:relative;
  }
  .nav-item.active{color:#332D29;font-weight:600;}
  .nav-item svg{
    width:22px;height:22px;stroke:currentColor;fill:none;
    stroke-width:1.8;stroke-linecap:round;stroke-linejoin:round;
  }
  .badge{
    position:absolute;top:9px;right:calc(50% - 20px);
    min-width:16px;height:16px;border-radius:8px;background:#E9A0AC;color:#fff;
    font-size:10px;line-height:16px;text-align:center;padding:0 4px;font-weight:700;
  }
</style>
</head>
<body>

<div id="app"></div>

<nav class="bottom-nav">
  <button class="nav-item" data-page="home" onclick="go('home')">
    <svg viewBox="0 0 24 24"><path d="M3 10.5 12 3l9 7.5"/><path d="M5 9.8V21h14V9.8"/></svg>
    <span>首页</span>
  </button>
  <button class="nav-item" data-page="customize" onclick="go('customize')">
    <svg viewBox="0 0 24 24"><path d="M7 10.5a5 5 0 0 1 10 0"/><path d="M7 10.5h10L12 21z"/></svg>
    <span>定制</span>
  </button>
  <button class="nav-item" data-page="cart" onclick="go('cart')">
    <svg viewBox="0 0 24 24"><path d="M6 8h12l-1.2 12H7.2z"/><path d="M9 8V6a3 3 0 0 1 6 0v2"/></svg>
    <span>购物车</span>
    <span class="badge" id="cartBadge" style="display:none">0</span>
  </button>
  <button class="nav-item" data-page="checkout" onclick="go('checkout')">
    <svg viewBox="0 0 24 24"><path d="M6 3h12v18l-3-2-3 2-3-2-3 2z"/><path d="M9 8h6M9 12h6"/></svg>
    <span>结算</span>
  </button>
</nav>

<script>
/* =========================================================
   数据层：直接来自 icecream_app.json
   ========================================================= */
const DATA = {
  flavors: [
    { id: "pistachio_sea_salt", name: "开心果海盐", color: "#B8C99A", description: "清新坚果香，微咸回甘" },
    { id: "raspberry_vanilla", name: "树莓香草", color: "#E9A0AC", description: "酸甜树莓与柔滑香草" },
    { id: "dark_chocolate_hazelnut", name: "黑巧榛子", color: "#765044", description: "浓郁黑巧，烘烤榛子香" },
    { id: "mango_passionfruit", name: "芒果百香果", color: "#FFC46B", description: "热带果香，明亮酸甜" },
    { id: "wild_blueberry", name: "野生蓝莓", color: "#8C91C8", description: "野生蓝莓，轻盈果香" }
  ],
  options: {
    scoops: [1, 2, 3],
    sauce: ["不加", "焦糖酱", "巧克力酱", "树莓酱"],
    cream: ["加奶油", "不加"],
    topping: ["不加", "开心果碎", "巧克力脆珠", "彩虹糖针"],
    container: ["玻璃杯", "脆筒"]
  },
  pricing: {
    base_price: 18,
    extra_scoop_price: 7,
    sauce_price: 3,
    cream_price: 3,
    topping_price: 4,
    cone_extra_price: 2
  }
};

const SAUCE_COLOR = { "焦糖酱": "#C98A3C", "巧克力酱": "#5C3A2A", "树莓酱": "#D4536E" };
const TOPPING_COLOR = { "开心果碎": "#A8C06A", "巧克力脆珠": "#6B4A38" };
const RAINBOW = ["#FF6B9D", "#FFC46B", "#6FD3C7", "#8C91C8", "#B8C99A"];

/* =========================================================
   状态
   ========================================================= */
const state = {
  page: "home",
  sel: {
    flavor: "pistachio_sea_salt",
    scoops: 1,
    sauce: "不加",
    cream: "不加",
    topping: "不加",
    container: "玻璃杯"
  },
  cart: [],
  fulfillment: "到店自取"
};

/* =========================================================
   工具函数
   ========================================================= */
function getFlavor(id) {
  return DATA.flavors.find(f => f.id === id) || DATA.flavors[0];
}

function calcPrice(item) {
  const p = DATA.pricing;
  let total = p.base_price + (item.scoops - 1) * p.extra_scoop_price;
  if (item.sauce !== "不加") total += p.sauce_price;
  if (item.cream === "加奶油") total += p.cream_price;
  if (item.topping !== "不加") total += p.topping_price;
  if (item.container === "脆筒") total += p.cone_extra_price;
  return total;
}

function summarize(item) {
  const parts = [];
  if (item.sauce !== "不加") parts.push(item.sauce);
  if (item.cream === "加奶油") parts.push("加奶油");
  if (item.topping !== "不加") parts.push(item.topping);
  parts.push(item.container);
  return parts.join(" · ");
}

/* =========================================================
   导航
   ========================================================= */
function go(page) {
  state.page = page;
  render();
  window.scrollTo(0, 0);
}

function updateNav() {
  document.querySelectorAll(".nav-item").forEach(el => {
    el.classList.toggle("active", el.dataset.page === state.page);
  });
  const badge = document.getElementById("cartBadge");
  if (badge) {
    if (state.cart.length > 0) {
      badge.style.display = "block";
      badge.textContent = state.cart.length;
    } else {
      badge.style.display = "none";
    }
  }
}

/* =========================================================
   渲染入口
   ========================================================= */
function render() {
  const app = document.getElementById("app");
  const views = {
    home: renderHome,
    customize: renderCustomize,
    cart: renderCart,
    checkout: renderCheckout,
    success: renderSuccess
  };
  app.innerHTML = (views[state.page] || renderHome)();
  updateNav();

  if (state.page === "customize") {
    renderPreview();
    updateCustomizeUI();
    updatePrice();
  }
}

/* =========================================================
   首页
   ========================================================= */
function renderHome() {
  const f = getFlavor("pistachio_sea_salt");
  return `
    <div class="brand">SCOOP</div>
    <h1 class="hero-title">今天，来点甜的。</h1>
    <p class="hero-sub">把喜欢的味道，装进一杯小小的快乐。</p>

    <div class="featured" onclick="go('customize')">
      <div class="featured-visual">
        <div class="fv-scoop" style="background:${f.color}"></div>
        <div class="fv-cone"></div>
      </div>
      <div class="featured-body">
        <div class="featured-tag">今日推荐</div>
        <div class="featured-name">${f.name}</div>
        <div class="featured-desc">${f.description}</div>
      </div>
      <div class="chev">›</div>
    </div>

    <button class="btn" onclick="go('customize')">开始定制</button>
  `;
}

/* =========================================================
   定制页
   ========================================================= */
function chipGroup(group, label, values) {
  return `
    <div class="group">
      <div class="group-label">${label}</div>
      <div class="chips">
        ${values.map(v => `
          <button class="chip" data-group="${group}" data-value="${v}"
                  onclick="setOption(this)">${group === "scoops" ? v + " 球" : v}</button>
        `).join("")}
      </div>
    </div>
  `;
}

function renderCustomize() {
  return `
    <h1 class="page-title">定制你的冰淇淋</h1>
    <p class="page-sub">每一勺，都可以不一样。</p>

    <div class="preview-card">
      <div class="stage" id="stage"></div>
    </div>

    <div class="group">
      <div class="group-label">口味</div>
      <div class="flavor-scroll">
        ${DATA.flavors.map(f => `
          <button class="flavor-card" data-id="${f.id}" onclick="setFlavor('${f.id}')">
            <span class="flavor-dot" style="background:${f.color}"></span>
            <span class="flavor-name">${f.name}</span>
          </button>
        `).join("")}
      </div>
      <p class="flavor-desc" id="flavorDesc"></p>
    </div>

    ${chipGroup("scoops", "冰淇淋球", DATA.options.scoops)}
    ${chipGroup("sauce", "酱汁", DATA.options.sauce)}
    ${chipGroup("cream", "奶油", DATA.options.cream)}
    ${chipGroup("topping", "配料", DATA.options.topping)}
    ${chipGroup("container", "杯型 / 脆筒", DATA.options.container)}

    <div class="spacer"></div>

    <div class="customize-bar">
      <div class="price-info">
        <div class="price-label">当前价格</div>
        <div class="price-value" id="priceText">¥18</div>
      </div>
      <button class="btn" onclick="addToCart()">加入购物车</button>
    </div>
  `;
}

/* =========================================================
   实时预览
   ========================================================= */
function renderPreview() {
  const stage = document.getElementById("stage");
  if (!stage) return;

  const flavor = getFlavor(state.sel.flavor);
  const n = state.sel.scoops;

  let scoops = "";
  for (let i = 0; i < n; i++) {
    scoops += `<div class="scoop" style="background:${flavor.color}"></div>`;
  }

  let drizzle = "";
  if (state.sel.sauce !== "不加") {
    const c = SAUCE_COLOR[state.sel.sauce] || "#8B5A2B";
    drizzle = `<div class="drizzle" style="background:${c}"></div>`;
  }

  const cream = state.sel.cream === "加奶油" ? `<div class="cream"></div>` : "";

  let toppings = "";
  if (state.sel.topping !== "不加") {
    let colors;
    let count;
    if (state.sel.topping === "彩虹糖针") {
      colors = RAINBOW;
      count = 14;
    } else {
      colors = [TOPPING_COLOR[state.sel.topping] || "#E7A0B4"];
      count = 9;
    }
    const dots = Array.from({ length: count })
      .map((_, i) => `<span class="dot" style="background:${colors[i % colors.length]}"></span>`)
      .join("");
    toppings = `<div class="toppings">${dots}</div>`;
  }

  const vessel = state.sel.container === "玻璃杯"
    ? `<div class="vessel cup"></div>`
    : `<div class="vessel cone"></div>`;

  stage.innerHTML = `
    <div class="stage-inner">
      ${cream}
      ${toppings}
      <div class="scoop-stack">
        ${drizzle}
        ${scoops}
      </div>
      ${vessel}
    </div>
  `;
}

/* =========================================================
   交互
   ========================================================= */
function setOption(el) {
  const group = el.dataset.group;
  let value = el.dataset.value;
  if (group === "scoops") value = parseInt(value, 10);
  state.sel[group] = value;
  updateCustomizeUI();
  renderPreview();
  updatePrice();
}

function setFlavor(id) {
  state.sel.flavor = id;
  updateCustomizeUI();
  renderPreview();
  updatePrice();
}

function updateCustomizeUI() {
  document.querySelectorAll(".chip[data-group]").forEach(el => {
    el.classList.toggle(
      "active",
      String(state.sel[el.dataset.group]) === el.dataset.value
    );
  });
  document.querySelectorAll(".flavor-card").forEach(el => {
    el.classList.toggle("active", el.dataset.id === state.sel.flavor);
  });
  const desc = document.getElementById("flavorDesc");
  if (desc) desc.textContent = getFlavor(state.sel.flavor).description;
}

function updatePrice() {
  const el = document.getElementById("priceText");
  if (el) el.textContent = "¥" + calcPrice(state.sel);
}

/* =========================================================
   购物车
   ========================================================= */
function addToCart() {
  state.cart.push({
    ...state.sel,
    price: calcPrice(state.sel),
    uid: Date.now() + Math.random()
  });
  go("cart");
}

function removeItem(index) {
  state.cart.splice(index, 1);
  render();
}

function renderCart() {
  if (state.cart.length === 0) {
    return `
      <h1 class="page-title">购物车</h1>
      <div class="empty">
        <div class="empty-icon">🍨</div>
        <p>购物车还是空的</p>
        <button class="btn" onclick="go('customize')">去定制一杯</button>
      </div>
    `;
  }

  const subtotal = state.cart.reduce((s, i) => s + i.price, 0);

  return `
    <h1 class="page-title">购物车</h1>
    <p class="page-sub">共 ${state.cart.length} 杯</p>

    ${state.cart.map((item, idx) => {
      const f = getFlavor(item.flavor);
      return `
        <div class="cart-item">
          <div class="mini-scoop" style="background:${f.color}"></div>
          <div class="cart-info">
            <div class="cart-name">${f.name} · ${item.scoops} 球</div>
            <div class="cart-meta">${summarize(item)}</div>
            <div class="cart-price">¥${item.price}</div>
          </div>
          <button class="remove-btn" onclick="removeItem(${idx})">✕</button>
        </div>
      `;
    }).join("")}

    <div class="summary">
      <div class="summary-row">
        <span>小计</span>
        <span class="total">¥${subtotal}</span>
      </div>
    </div>

    <button class="btn" onclick="go('checkout')">去结算</button>
  `;
}

/* =========================================================
   结算
   ========================================================= */
function setFulfillment(method) {
  state.fulfillment = method;
  const y = window.scrollY;
  render();
  window.scrollTo(0, y);
}

function submitOrder() {
  if (state.cart.length === 0) return;
  state.cart = [];
  state.page = "success";
  render();
  window.scrollTo(0, 0);
}

function renderCheckout() {
  if (state.cart.length === 0) {
    return `
      <h1 class="page-title">确认订单</h1>
      <div class="empty">
        <div class="empty-icon">🧾</div>
        <p>没有可结算的商品</p>
        <button class="btn" onclick="go('customize')">去定制一杯</button>
      </div>
    `;
  }

  const subtotal = state.cart.reduce((s, i) => s + i.price, 0);

  return `
    <h1 class="page-title">确认订单</h1>
    <p class="page-sub">核对一下，就可以啦。</p>

    <div class="panel">
      <div class="panel-title">订单内容</div>
      ${state.cart.map(item => {
        const f = getFlavor(item.flavor);
        return `
          <div class="panel-item">
            <span>${f.name} · ${item.scoops} 球</span>
            <span>¥${item.price}</span>
          </div>
        `;
      }).join("")}
    </div>

    <div class="panel">
      <div class="panel-title">取货方式</div>
      <div class="chips">
        ${["到店自取", "门店配送（演示）"].map(m => `
          <button class="chip ${state.fulfillment === m ? "active" : ""}"
                  onclick="setFulfillment('${m}')">${m}</button>
        `).join("")}
      </div>
    </div>

    <div class="panel">
      <div class="panel-title">支付</div>
      <p class="note">当前为演示模式，不会产生真实扣款，也不会提交真实订单。</p>
    </div>

    <div class="summary">
      <div class="summary-row">
        <span>合计</span>
        <span class="total">¥${subtotal}</span>
      </div>
    </div>

    <button class="btn" onclick="submitOrder()">提交订单（演示）</button>
  `;
}

/* =========================================================
   成功页
   ========================================================= */
function renderSuccess() {
  return `
    <div class="success">
      <div class="check">✓</div>
      <h1>下单成功</h1>
      <p class="muted">这是演示订单，不会产生真实扣款。</p>
      <button class="btn" onclick="go('home')">回到首页</button>
    </div>
  `;
}

/* =========================================================
   启动
   ========================================================= */
render();
</script>
</body>
</html>