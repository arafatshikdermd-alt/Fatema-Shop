<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<title>FATEMA SHOP - বিশ্বাসের সাথে অনলাইন শপিং</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700;800&family=Noto+Sans+Bengali:wght@400;500;600;700&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
<style>
:root {
  --primary: #FF6B00;
  --primary-dark: #E55A00;
  --primary-light: #FF8C35;
  --accent: #FFB347;
  --bg: #F5F5F5;
  --white: #FFFFFF;
  --text: #212121;
  --text2: #555555;
  --border: #E0E0E0;
  --card-shadow: 0 2px 12px rgba(255,107,0,0.10);
  --radius: 14px;
  --font-main: 'Montserrat', 'Noto Sans Bengali', sans-serif;
}
* { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; }
body { font-family: var(--font-main); background: var(--bg); color: var(--text); min-height: 100vh; overflow-x: hidden; padding-bottom: 70px; }

/* TOPBAR */
.topbar { background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%); color: #fff; padding: 0 14px; height: 56px; display: flex; align-items: center; justify-content: space-between; position: sticky; top: 0; z-index: 100; box-shadow: 0 2px 12px rgba(255,107,0,0.3); }
.topbar-logo { display: flex; align-items: center; gap: 8px; cursor: pointer; }
.topbar-logo .logo-icon { width: 34px; height: 34px; background: #fff; border-radius: 8px; display: flex; align-items: center; justify-content: center; }
.topbar-logo .logo-icon img { width: 28px; height: 28px; object-fit: cover; border-radius: 6px; }
.topbar-logo .logo-text { font-size: 18px; font-weight: 800; letter-spacing: 1px; }
.topbar-logo .logo-text span { color: var(--accent); }
.topbar-actions { display: flex; gap: 4px; align-items: center; }
.topbar-btn { background: rgba(255,255,255,0.15); border: none; color: #fff; width: 38px; height: 38px; border-radius: 10px; display: flex; align-items: center; justify-content: center; font-size: 17px; cursor: pointer; transition: background 0.2s; position: relative; }
.topbar-btn:hover { background: rgba(255,255,255,0.25); }
.badge { position: absolute; top: 4px; right: 4px; background: #fff; color: var(--primary); font-size: 9px; font-weight: 700; border-radius: 50%; width: 16px; height: 16px; display: flex; align-items: center; justify-content: center; }

/* SEARCH BAR */
.search-bar { background: #fff; padding: 10px 14px; display: flex; gap: 8px; align-items: center; box-shadow: 0 2px 8px rgba(0,0,0,0.06); }
.search-input-wrap { flex: 1; display: flex; align-items: center; background: var(--bg); border-radius: 10px; padding: 0 12px; border: 1.5px solid var(--border); transition: border 0.2s; }
.search-input-wrap:focus-within { border-color: var(--primary); }
.search-input-wrap i { color: var(--text2); font-size: 15px; margin-right: 8px; }
.search-input { border: none; background: transparent; outline: none; font-family: var(--font-main); font-size: 14px; color: var(--text); width: 100%; padding: 9px 0; }
.search-btn { background: var(--primary); color: #fff; border: none; border-radius: 10px; padding: 10px 16px; font-size: 14px; font-weight: 600; cursor: pointer; transition: background 0.2s; }
.search-btn:hover { background: var(--primary-dark); }

/* PAGES */
.page { display: none; animation: fadeIn 0.3s ease; }
.page.active { display: block; }
@keyframes fadeIn { from { opacity: 0; transform: translateY(8px); } to { opacity: 1; transform: translateY(0); } }

/* HERO SLIDER */
.slider-wrap { position: relative; overflow: hidden; height: 200px; background: #ddd; }
.slider-track { display: flex; height: 100%; transition: transform 0.5s cubic-bezier(0.25,0.46,0.45,0.94); }
.slide { min-width: 100%; height: 100%; }
.slide img { width: 100%; height: 100%; object-fit: cover; display: block; }
.slide-fallback { width: 100%; height: 100%; display: flex; align-items: center; justify-content: center; font-size: 15px; color: #fff; font-weight: 600; }
.slider-dots { position: absolute; bottom: 10px; left: 50%; transform: translateX(-50%); display: flex; gap: 6px; }
.dot { width: 7px; height: 7px; border-radius: 50%; background: rgba(255,255,255,0.6); cursor: pointer; transition: background 0.2s, width 0.2s; }
.dot.active { background: #fff; width: 18px; border-radius: 4px; }
.slider-arrow { position: absolute; top: 50%; transform: translateY(-50%); background: rgba(255,255,255,0.8); border: none; border-radius: 50%; width: 30px; height: 30px; display: flex; align-items: center; justify-content: center; cursor: pointer; font-size: 13px; color: var(--primary); }
.slider-arrow.prev { left: 8px; }
.slider-arrow.next { right: 8px; }

/* CATEGORIES */
.section { padding: 16px 14px; }
.section-header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 12px; }
.section-title { font-size: 16px; font-weight: 700; color: var(--text); display: flex; align-items: center; gap: 8px; }
.section-title::before { content: ''; width: 4px; height: 18px; background: var(--primary); border-radius: 2px; display: inline-block; }
.see-all { font-size: 12px; color: var(--primary); font-weight: 600; cursor: pointer; }
.cat-scroll { display: flex; gap: 10px; overflow-x: auto; padding-bottom: 6px; scrollbar-width: none; }
.cat-scroll::-webkit-scrollbar { display: none; }
.cat-chip { display: flex; flex-direction: column; align-items: center; gap: 5px; min-width: 68px; cursor: pointer; }
.cat-icon { width: 54px; height: 54px; border-radius: 14px; background: linear-gradient(135deg, var(--primary-light), var(--primary)); display: flex; align-items: center; justify-content: center; font-size: 22px; color: #fff; box-shadow: 0 4px 12px rgba(255,107,0,0.25); transition: transform 0.2s; }
.cat-chip:hover .cat-icon { transform: scale(1.08); }
.cat-chip.active .cat-icon { background: linear-gradient(135deg, var(--primary-dark), #c44a00); }
.cat-name { font-size: 11px; font-weight: 600; color: var(--text2); text-align: center; white-space: nowrap; }

/* OFFER BANNER */
.offer-banner { margin: 0 14px 12px; border-radius: var(--radius); overflow: hidden; background: linear-gradient(135deg, #FF6B00, #FF3300); color: #fff; padding: 16px 20px; display: flex; align-items: center; justify-content: space-between; }
.offer-text h3 { font-size: 18px; font-weight: 800; }
.offer-text p { font-size: 12px; opacity: 0.9; margin-top: 4px; }
.offer-badge { background: rgba(255,255,255,0.2); border-radius: 10px; padding: 8px 14px; font-size: 22px; font-weight: 800; }

/* FLASH SALE */
.flash-bar { background: linear-gradient(90deg, #FF6B00, #FF3300); color: #fff; padding: 10px 14px; display: flex; align-items: center; justify-content: space-between; }
.flash-title { display: flex; align-items: center; gap: 8px; font-weight: 700; font-size: 15px; }
.flash-timer { display: flex; gap: 4px; align-items: center; font-size: 12px; font-weight: 700; }
.timer-box { background: rgba(255,255,255,0.2); border-radius: 5px; padding: 3px 7px; font-size: 13px; }

/* PRODUCT GRID */
.product-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; }
.product-card { background: var(--white); border-radius: var(--radius); overflow: hidden; box-shadow: var(--card-shadow); cursor: pointer; transition: transform 0.2s, box-shadow 0.2s; position: relative; }
.product-card:hover { transform: translateY(-3px); box-shadow: 0 8px 24px rgba(255,107,0,0.18); }
.product-img { width: 100%; height: 160px; object-fit: cover; display: block; background: var(--bg); }
.product-img-placeholder { width: 100%; height: 160px; background: linear-gradient(135deg, #f0f0f0, #e0e0e0); display: flex; align-items: center; justify-content: center; font-size: 36px; color: #ccc; }
.product-info { padding: 10px; }
.product-name { font-size: 13px; font-weight: 600; color: var(--text); line-height: 1.4; margin-bottom: 6px; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; }
.product-price { display: flex; align-items: center; gap: 6px; flex-wrap: wrap; }
.price-current { font-size: 15px; font-weight: 700; color: var(--primary); }
.price-old { font-size: 12px; color: #aaa; text-decoration: line-through; }
.discount-tag { background: var(--primary); color: #fff; font-size: 10px; font-weight: 700; border-radius: 5px; padding: 2px 6px; }
.out-of-stock { position: absolute; top: 10px; left: 10px; background: rgba(0,0,0,0.7); color: #fff; font-size: 10px; font-weight: 700; padding: 3px 8px; border-radius: 5px; }
.product-stars { display: flex; align-items: center; gap: 3px; margin-top: 4px; }
.product-stars .stars { color: #FFC107; font-size: 11px; }
.product-stars span { font-size: 10px; color: #888; }
.add-cart-btn { width: 100%; margin-top: 8px; background: var(--primary); color: #fff; border: none; border-radius: 8px; padding: 8px; font-size: 12px; font-weight: 600; font-family: var(--font-main); cursor: pointer; transition: background 0.2s; display: flex; align-items: center; justify-content: center; gap: 5px; }
.add-cart-btn:hover { background: var(--primary-dark); }

/* BOTTOM NAV */
.bottom-nav { position: fixed; bottom: 0; left: 0; right: 0; background: #fff; border-top: 1px solid var(--border); display: flex; z-index: 100; box-shadow: 0 -2px 12px rgba(0,0,0,0.08); }
.nav-item { flex: 1; display: flex; flex-direction: column; align-items: center; justify-content: center; padding: 8px 0; cursor: pointer; transition: color 0.2s; color: #999; position: relative; }
.nav-item.active { color: var(--primary); }
.nav-item i { font-size: 20px; }
.nav-item span { font-size: 10px; font-weight: 600; margin-top: 3px; }
.nav-badge { position: absolute; top: 5px; right: calc(50% - 18px); background: var(--primary); color: #fff; font-size: 9px; font-weight: 700; border-radius: 50%; width: 15px; height: 15px; display: flex; align-items: center; justify-content: center; }

/* DRAWER */
.drawer-overlay { position: fixed; inset: 0; background: rgba(0,0,0,0.5); z-index: 200; opacity: 0; pointer-events: none; transition: opacity 0.3s; }
.drawer-overlay.open { opacity: 1; pointer-events: all; }
.drawer { position: fixed; top: 0; left: -280px; width: 280px; height: 100vh; background: #fff; z-index: 201; transition: left 0.3s cubic-bezier(0.25,0.46,0.45,0.94); overflow-y: auto; }
.drawer.open { left: 0; }
.drawer-header { background: linear-gradient(135deg, var(--primary), var(--primary-dark)); padding: 40px 20px 20px; color: #fff; }
.drawer-avatar { width: 60px; height: 60px; border-radius: 50%; background: rgba(255,255,255,0.2); display: flex; align-items: center; justify-content: center; font-size: 26px; margin-bottom: 12px; }
.drawer-name { font-size: 16px; font-weight: 700; }
.drawer-email { font-size: 12px; opacity: 0.85; margin-top: 3px; }
.drawer-menu { padding: 8px 0; }
.drawer-item { display: flex; align-items: center; gap: 14px; padding: 14px 20px; cursor: pointer; transition: background 0.2s; font-size: 14px; font-weight: 500; color: var(--text); }
.drawer-item:hover { background: #FFF3EE; color: var(--primary); }
.drawer-item i { width: 20px; color: var(--primary); font-size: 16px; }
.drawer-divider { height: 1px; background: var(--border); margin: 4px 0; }

/* PRODUCT DETAIL */
.detail-img-scroll { display: flex; gap: 10px; overflow-x: auto; padding: 14px; scrollbar-width: none; }
.detail-img-scroll::-webkit-scrollbar { display: none; }
.detail-img-thumb { width: 80px; height: 80px; border-radius: 10px; object-fit: cover; border: 2px solid transparent; cursor: pointer; flex-shrink: 0; transition: border-color 0.2s; }
.detail-img-thumb.active { border-color: var(--primary); }
.detail-main-img { width: 100%; height: 280px; object-fit: cover; background: var(--bg); }
.detail-info { background: #fff; padding: 16px; margin-top: 8px; border-radius: var(--radius) var(--radius) 0 0; }
.detail-name { font-size: 17px; font-weight: 700; line-height: 1.4; margin-bottom: 8px; }
.detail-price { font-size: 22px; font-weight: 800; color: var(--primary); }
.detail-old { font-size: 14px; color: #aaa; text-decoration: line-through; margin-left: 8px; }
.detail-stock { display: inline-flex; align-items: center; gap: 5px; font-size: 12px; font-weight: 600; background: #E8F5E9; color: #2E7D32; border-radius: 6px; padding: 4px 10px; margin-top: 8px; }
.detail-stock.out { background: #FFEBEE; color: #C62828; }
.qty-row { display: flex; align-items: center; gap: 12px; margin: 14px 0; }
.qty-btn { width: 34px; height: 34px; border-radius: 8px; background: var(--bg); border: 1.5px solid var(--border); font-size: 18px; font-weight: 700; color: var(--primary); cursor: pointer; display: flex; align-items: center; justify-content: center; }
.qty-val { font-size: 18px; font-weight: 700; min-width: 32px; text-align: center; }
.detail-tabs { display: flex; border-bottom: 2px solid var(--border); margin: 14px 0 0; }
.tab-btn { flex: 1; padding: 10px; text-align: center; font-size: 13px; font-weight: 600; color: var(--text2); border: none; background: transparent; cursor: pointer; border-bottom: 2px solid transparent; margin-bottom: -2px; transition: color 0.2s, border-color 0.2s; }
.tab-btn.active { color: var(--primary); border-bottom-color: var(--primary); }
.tab-content { padding: 14px 0; }
.tab-panel { display: none; font-size: 13px; color: var(--text2); line-height: 1.7; }
.tab-panel.active { display: block; }
.action-row { display: flex; gap: 10px; padding: 14px; background: #fff; margin-top: 8px; }
.btn-cart { flex: 1; background: #FFF3EE; color: var(--primary); border: 1.5px solid var(--primary); border-radius: 10px; padding: 12px; font-size: 14px; font-weight: 700; font-family: var(--font-main); cursor: pointer; display: flex; align-items: center; justify-content: center; gap: 6px; }
.btn-buy { flex: 1; background: var(--primary); color: #fff; border: none; border-radius: 10px; padding: 12px; font-size: 14px; font-weight: 700; font-family: var(--font-main); cursor: pointer; display: flex; align-items: center; justify-content: center; gap: 6px; }

/* CART */
.cart-item { background: #fff; border-radius: var(--radius); padding: 12px; display: flex; gap: 12px; align-items: center; margin-bottom: 10px; box-shadow: var(--card-shadow); }
.cart-item-img { width: 70px; height: 70px; object-fit: cover; border-radius: 10px; background: var(--bg); flex-shrink: 0; }
.cart-item-info { flex: 1; }
.cart-item-name { font-size: 13px; font-weight: 600; line-height: 1.4; margin-bottom: 4px; }
.cart-item-price { font-size: 15px; font-weight: 700; color: var(--primary); }
.cart-item-qty { display: flex; align-items: center; gap: 8px; margin-top: 6px; }
.cart-qty-btn { width: 28px; height: 28px; border-radius: 7px; background: var(--bg); border: 1px solid var(--border); font-size: 16px; color: var(--primary); cursor: pointer; display: flex; align-items: center; justify-content: center; }
.cart-qty-val { font-size: 14px; font-weight: 700; min-width: 24px; text-align: center; }
.cart-delete { color: #e53935; font-size: 18px; cursor: pointer; padding: 4px; }

/* ORDER SUMMARY */
.summary-card { background: #fff; border-radius: var(--radius); padding: 14px; margin-top: 10px; box-shadow: var(--card-shadow); }
.summary-row { display: flex; justify-content: space-between; align-items: center; padding: 6px 0; font-size: 14px; }
.summary-row.total { font-weight: 700; font-size: 16px; color: var(--primary); border-top: 1px solid var(--border); margin-top: 6px; padding-top: 10px; }
.coupon-row { display: flex; gap: 8px; margin-top: 10px; }
.coupon-input { flex: 1; border: 1.5px solid var(--border); border-radius: 9px; padding: 10px 12px; font-family: var(--font-main); font-size: 13px; outline: none; }
.coupon-input:focus { border-color: var(--primary); }
.coupon-btn { background: var(--primary); color: #fff; border: none; border-radius: 9px; padding: 10px 16px; font-family: var(--font-main); font-size: 13px; font-weight: 600; cursor: pointer; }

/* CHECKOUT FORM */
.checkout-section { background: #fff; border-radius: var(--radius); padding: 14px; margin-bottom: 10px; box-shadow: var(--card-shadow); }
.checkout-section h3 { font-size: 14px; font-weight: 700; color: var(--primary); margin-bottom: 12px; display: flex; align-items: center; gap: 6px; }
.form-group { margin-bottom: 12px; }
.form-label { font-size: 12px; font-weight: 600; color: var(--text2); margin-bottom: 5px; display: block; }
.form-input, .form-select { width: 100%; border: 1.5px solid var(--border); border-radius: 9px; padding: 11px 12px; font-family: var(--font-main); font-size: 14px; outline: none; color: var(--text); background: var(--bg); transition: border-color 0.2s; }
.form-input:focus, .form-select:focus { border-color: var(--primary); background: #fff; }
.payment-method { border: 1.5px solid var(--border); border-radius: 10px; padding: 12px; margin-bottom: 8px; cursor: pointer; display: flex; align-items: center; gap: 10px; transition: border-color 0.2s, background 0.2s; }
.payment-method.selected { border-color: var(--primary); background: #FFF3EE; }
.pm-icon { width: 36px; height: 36px; border-radius: 8px; display: flex; align-items: center; justify-content: center; font-size: 20px; }
.pm-info { flex: 1; }
.pm-name { font-size: 14px; font-weight: 600; }
.pm-num { font-size: 12px; color: var(--text2); margin-top: 2px; }
.pm-radio { width: 18px; height: 18px; border-radius: 50%; border: 2px solid var(--border); display: flex; align-items: center; justify-content: center; transition: border-color 0.2s; }
.payment-method.selected .pm-radio { border-color: var(--primary); }
.pm-radio-inner { width: 10px; height: 10px; border-radius: 50%; background: var(--primary); display: none; }
.payment-method.selected .pm-radio-inner { display: block; }

/* AUTH FORMS */
.auth-wrap { min-height: calc(100vh - 140px); display: flex; align-items: center; justify-content: center; padding: 20px; }
.auth-card { background: #fff; border-radius: 20px; padding: 30px 24px; width: 100%; max-width: 400px; box-shadow: 0 8px 32px rgba(255,107,0,0.12); }
.auth-logo { text-align: center; margin-bottom: 20px; }
.auth-logo .title { font-size: 24px; font-weight: 800; color: var(--primary); }
.auth-logo .sub { font-size: 12px; color: var(--text2); margin-top: 4px; }
.auth-tab { display: flex; border-radius: 10px; background: var(--bg); padding: 4px; margin-bottom: 20px; }
.auth-tab-btn { flex: 1; padding: 10px; text-align: center; font-size: 13px; font-weight: 600; border: none; background: transparent; border-radius: 8px; cursor: pointer; color: var(--text2); font-family: var(--font-main); transition: all 0.2s; }
.auth-tab-btn.active { background: var(--primary); color: #fff; }
.btn-primary { width: 100%; background: var(--primary); color: #fff; border: none; border-radius: 10px; padding: 14px; font-size: 15px; font-weight: 700; font-family: var(--font-main); cursor: pointer; transition: background 0.2s; margin-top: 4px; }
.btn-primary:hover { background: var(--primary-dark); }

/* ORDERS */
.order-card { background: #fff; border-radius: var(--radius); padding: 14px; margin-bottom: 10px; box-shadow: var(--card-shadow); }
.order-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px; }
.order-id { font-size: 13px; font-weight: 700; color: var(--text); }
.order-date { font-size: 11px; color: var(--text2); }
.status-badge { font-size: 11px; font-weight: 700; border-radius: 6px; padding: 3px 10px; }
.status-pending { background: #FFF3E0; color: #E65100; }
.status-processing { background: #E3F2FD; color: #1565C0; }
.status-delivered { background: #E8F5E9; color: #2E7D32; }
.status-cancelled { background: #FFEBEE; color: #C62828; }
.order-items-list { font-size: 12px; color: var(--text2); margin-bottom: 8px; }
.order-total { font-size: 15px; font-weight: 700; color: var(--primary); }
.tracking-steps { display: flex; flex-direction: column; gap: 0; padding: 10px 0; }
.track-step { display: flex; gap: 12px; position: relative; }
.track-step:not(:last-child)::before { content: ''; position: absolute; left: 10px; top: 22px; width: 2px; height: calc(100% - 2px); background: var(--border); }
.track-step.done::before { background: var(--primary); }
.track-dot { width: 22px; height: 22px; border-radius: 50%; background: var(--border); display: flex; align-items: center; justify-content: center; font-size: 11px; color: #fff; flex-shrink: 0; z-index: 1; }
.track-step.done .track-dot { background: var(--primary); }
.track-info { padding-bottom: 18px; }
.track-info h4 { font-size: 13px; font-weight: 600; }
.track-info p { font-size: 11px; color: var(--text2); margin-top: 2px; }

/* PROFILE */
.profile-header { background: linear-gradient(135deg, var(--primary), var(--primary-dark)); padding: 30px 20px 20px; color: #fff; text-align: center; }
.profile-avatar { width: 72px; height: 72px; border-radius: 50%; background: rgba(255,255,255,0.2); border: 3px solid rgba(255,255,255,0.5); display: flex; align-items: center; justify-content: center; font-size: 32px; margin: 0 auto 10px; }
.profile-name { font-size: 18px; font-weight: 700; }
.profile-email { font-size: 12px; opacity: 0.85; margin-top: 3px; }
.profile-menu-item { background: #fff; display: flex; align-items: center; justify-content: space-between; padding: 16px 20px; border-bottom: 1px solid var(--border); cursor: pointer; transition: background 0.2s; font-size: 14px; font-weight: 500; }
.profile-menu-item:hover { background: #FFF3EE; }
.profile-menu-item i { color: var(--primary); margin-right: 10px; }
.profile-menu-item .arrow { color: #ccc; font-size: 13px; }

/* NOTIFICATIONS */
.notif-item { background: #fff; padding: 14px; border-bottom: 1px solid var(--border); display: flex; gap: 12px; cursor: pointer; }
.notif-icon { width: 40px; height: 40px; border-radius: 10px; background: #FFF3EE; display: flex; align-items: center; justify-content: center; color: var(--primary); font-size: 18px; flex-shrink: 0; }
.notif-title { font-size: 13px; font-weight: 600; margin-bottom: 3px; }
.notif-msg { font-size: 12px; color: var(--text2); line-height: 1.5; }
.notif-time { font-size: 10px; color: #bbb; margin-top: 4px; }

/* TOAST */
.toast { position: fixed; bottom: 80px; left: 50%; transform: translateX(-50%) translateY(20px); background: #323232; color: #fff; padding: 10px 20px; border-radius: 10px; font-size: 13px; font-weight: 500; opacity: 0; pointer-events: none; transition: opacity 0.3s, transform 0.3s; z-index: 999; white-space: nowrap; max-width: 90vw; text-align: center; }
.toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }
.toast.success { background: #2E7D32; }
.toast.error { background: #C62828; }
.toast.warning { background: #E65100; }

/* BACK BTN */
.back-bar { background: #fff; padding: 14px 16px; display: flex; align-items: center; gap: 10px; font-size: 15px; font-weight: 700; cursor: pointer; border-bottom: 1px solid var(--border); }
.back-bar i { color: var(--primary); }

/* SKELETON */
.skeleton { background: linear-gradient(90deg, #f0f0f0 25%, #e0e0e0 50%, #f0f0f0 75%); background-size: 200% 100%; animation: shimmer 1.5s infinite; border-radius: 8px; }
@keyframes shimmer { 0% { background-position: 200% 0; } 100% { background-position: -200% 0; } }

/* RATING STARS */
.rating-input { display: flex; gap: 6px; margin: 8px 0; }
.rating-star { font-size: 28px; color: #ddd; cursor: pointer; transition: color 0.1s; }
.rating-star.active, .rating-star:hover { color: #FFC107; }

/* EMPTY */
.empty-state { text-align: center; padding: 50px 20px; }
.empty-state i { font-size: 56px; color: #ddd; margin-bottom: 16px; }
.empty-state h3 { font-size: 17px; font-weight: 700; color: var(--text2); }
.empty-state p { font-size: 13px; color: #bbb; margin-top: 6px; }

/* LOADING */
.loading-overlay { position: fixed; inset: 0; background: rgba(255,255,255,0.85); display: flex; align-items: center; justify-content: center; z-index: 999; }
.spinner { width: 44px; height: 44px; border: 4px solid var(--border); border-top-color: var(--primary); border-radius: 50%; animation: spin 0.8s linear infinite; }
@keyframes spin { to { transform: rotate(360deg); } }

.fab { position: fixed; bottom: 84px; right: 16px; width: 50px; height: 50px; background: var(--primary); color: #fff; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 22px; box-shadow: 0 4px 16px rgba(255,107,0,0.4); cursor: pointer; z-index: 90; transition: transform 0.2s; }
.fab:hover { transform: scale(1.1); }

.section-divider { height: 8px; background: var(--bg); }

.review-card { background: #fff; border-radius: var(--radius); padding: 12px; margin-bottom: 8px; box-shadow: var(--card-shadow); }
.review-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 6px; }
.review-user { font-size: 13px; font-weight: 600; }
.review-stars { color: #FFC107; font-size: 12px; }
.review-text { font-size: 13px; color: var(--text2); line-height: 1.6; }
.review-date { font-size: 10px; color: #bbb; margin-top: 4px; }

/* SCROLLABLE PRODUCT ROW */
.product-row { display: flex; gap: 12px; overflow-x: auto; padding-bottom: 6px; scrollbar-width: none; }
.product-row::-webkit-scrollbar { display: none; }
.product-row .product-card { min-width: 160px; }

@media (max-width: 400px) {
  .product-grid { grid-template-columns: repeat(2, 1fr); gap: 8px; }
}
</style>
</head>
<body>

<!-- TOP BAR -->
<div class="topbar">
  <div class="topbar-logo" onclick="showPage('home')">
    <div class="logo-icon"><i class="fa-solid fa-bag-shopping" style="color:var(--primary);font-size:18px;"></i></div>
    <div class="logo-text">FATEMA <span>SHOP</span></div>
  </div>
  <div class="topbar-actions">
    <button class="topbar-btn" onclick="showPage('notifications')"><i class="fa-regular fa-bell"></i><span class="badge" id="notifBadge" style="display:none"></span></button>
    <button class="topbar-btn" onclick="showCartPage()"><i class="fa-solid fa-cart-shopping"></i><span class="badge" id="cartBadge">0</span></button>
    <button class="topbar-btn" onclick="openDrawer()"><i class="fa-solid fa-bars"></i></button>
  </div>
</div>

<!-- SEARCH BAR -->
<div class="search-bar" id="searchBarWrap">
  <div class="search-input-wrap">
    <i class="fa-solid fa-magnifying-glass"></i>
    <input class="search-input" type="text" placeholder="পণ্য খুঁজুন..." id="searchInput" oninput="onSearchInput(this.value)">
  </div>
  <button class="search-btn" onclick="doSearch()">খুঁজুন</button>
</div>

<!-- DRAWER -->
<div class="drawer-overlay" id="drawerOverlay" onclick="closeDrawer()"></div>
<div class="drawer" id="drawer">
  <div class="drawer-header">
    <div class="drawer-avatar" id="drawerAvatar"><i class="fa-solid fa-user"></i></div>
    <div class="drawer-name" id="drawerName">অতিথি ব্যবহারকারী</div>
    <div class="drawer-email" id="drawerEmail">লগইন করুন</div>
  </div>
  <div class="drawer-menu">
    <div class="drawer-item" onclick="goDrawer('home')"><i class="fa-solid fa-house"></i> হোম</div>
    <div class="drawer-item" onclick="goDrawer('categories')"><i class="fa-solid fa-th-large"></i> সকল ক্যাটাগরি</div>
    <div class="drawer-item" onclick="goDrawer('orders')"><i class="fa-solid fa-box"></i> আমার অর্ডার</div>
    <div class="drawer-item" onclick="goDrawer('profile')"><i class="fa-solid fa-user"></i> প্রোফাইল</div>
    <div class="drawer-item" onclick="goDrawer('notifications')"><i class="fa-solid fa-bell"></i> নোটিফিকেশন</div>
    <div class="drawer-divider"></div>
    <div class="drawer-item" onclick="goDrawer('wishlist')"><i class="fa-solid fa-heart"></i> উইশলিস্ট</div>
    <div class="drawer-item" onclick="contactUs()"><i class="fa-solid fa-headset"></i> যোগাযোগ</div>
    <div class="drawer-divider"></div>
    <div class="drawer-item" id="logoutBtn" onclick="logoutUser()"><i class="fa-solid fa-right-from-bracket"></i> লগআউট</div>
  </div>
</div>

<!-- PAGES -->

<!-- HOME PAGE -->
<div class="page active" id="page-home">
  <!-- SLIDER -->
  <div class="slider-wrap" id="sliderWrap">
    <div class="slider-track" id="sliderTrack"></div>
    <button class="slider-arrow prev" onclick="slideChange(-1)"><i class="fa-solid fa-chevron-left"></i></button>
    <button class="slider-arrow next" onclick="slideChange(1)"><i class="fa-solid fa-chevron-right"></i></button>
    <div class="slider-dots" id="sliderDots"></div>
  </div>

  <!-- CATEGORIES -->
  <div class="section">
    <div class="section-header">
      <div class="section-title">ক্যাটাগরি</div>
      <div class="see-all" onclick="showPage('categories')">সব দেখুন</div>
    </div>
    <div class="cat-scroll" id="homeCats"></div>
  </div>

  <!-- OFFER BANNER -->
  <div class="offer-banner" id="offerBanner">
    <div class="offer-text"><h3>বিশেষ অফার!</h3><p>সেরা দামে সেরা পণ্য পান</p></div>
    <div class="offer-badge">৳৳</div>
  </div>

  <!-- FLASH SALE -->
  <div class="flash-bar">
    <div class="flash-title"><i class="fa-solid fa-bolt"></i> ফ্ল্যাশ সেল</div>
    <div class="flash-timer">
      <div class="timer-box" id="timerH">00</div>:
      <div class="timer-box" id="timerM">00</div>:
      <div class="timer-box" id="timerS">00</div>
    </div>
  </div>
  <div class="section">
    <div class="product-row" id="flashProducts"></div>
  </div>
  <div class="section-divider"></div>

  <!-- FEATURED -->
  <div class="section">
    <div class="section-header">
      <div class="section-title">ফিচার্ড পণ্য</div>
      <div class="see-all" onclick="showPage('products')">সব দেখুন</div>
    </div>
    <div class="product-grid" id="featuredProducts"></div>
  </div>
  <div class="section-divider"></div>

  <!-- LATEST -->
  <div class="section">
    <div class="section-header">
      <div class="section-title">নতুন পণ্য</div>
      <div class="see-all" onclick="showPage('products')">সব দেখুন</div>
    </div>
    <div class="product-row" id="latestProducts"></div>
  </div>
  <div class="section-divider"></div>

  <!-- BEST SELLING -->
  <div class="section">
    <div class="section-header">
      <div class="section-title">সেরা বিক্রয়</div>
      <div class="see-all" onclick="showPage('products')">সব দেখুন</div>
    </div>
    <div class="product-grid" id="bestProducts"></div>
  </div>

  <!-- DISCOUNT -->
  <div class="section">
    <div class="section-header">
      <div class="section-title">ডিসকাউন্ট পণ্য</div>
    </div>
    <div class="product-grid" id="discountProducts"></div>
  </div>
</div>

<!-- ALL PRODUCTS PAGE -->
<div class="page" id="page-products">
  <div class="back-bar" onclick="showPage('home')"><i class="fa-solid fa-arrow-left"></i> সকল পণ্য</div>
  <div class="section">
    <div class="product-grid" id="allProductsGrid"></div>
    <div class="empty-state" id="noProducts" style="display:none"><i class="fa-solid fa-box-open"></i><h3>কোনো পণ্য নেই</h3></div>
  </div>
</div>

<!-- CATEGORIES PAGE -->
<div class="page" id="page-categories">
  <div class="back-bar" onclick="showPage('home')"><i class="fa-solid fa-arrow-left"></i> সকল ক্যাটাগরি</div>
  <div class="section">
    <div id="catProductsSection">
      <div class="cat-scroll" id="allCatsRow" style="margin-bottom:14px;"></div>
      <div class="product-grid" id="catProductsGrid"></div>
      <div class="empty-state" id="noCatProducts" style="display:none"><i class="fa-solid fa-box-open"></i><h3>এই ক্যাটাগরিতে পণ্য নেই</h3></div>
    </div>
  </div>
</div>

<!-- SEARCH RESULTS PAGE -->
<div class="page" id="page-search">
  <div class="back-bar" onclick="showPage('home')"><i class="fa-solid fa-arrow-left"></i> সার্চ ফলাফল</div>
  <div class="section">
    <div class="product-grid" id="searchResults"></div>
    <div class="empty-state" id="noSearch" style="display:none"><i class="fa-solid fa-magnifying-glass"></i><h3>কোনো পণ্য পাওয়া যায়নি</h3></div>
  </div>
</div>

<!-- PRODUCT DETAIL PAGE -->
<div class="page" id="page-product-detail">
  <div class="back-bar" id="detailBackBar" onclick="history.back()"><i class="fa-solid fa-arrow-left"></i> পণ্যের বিবরণ</div>
  <div id="detailContent"></div>
</div>

<!-- CART PAGE -->
<div class="page" id="page-cart">
  <div class="back-bar" onclick="showPage('home')"><i class="fa-solid fa-arrow-left"></i> কার্ট</div>
  <div class="section">
    <div id="cartItems"></div>
    <div class="summary-card" id="cartSummary" style="display:none">
      <div class="summary-row"><span>পণ্যের মোট</span><span id="cartSubtotal">৳0</span></div>
      <div class="summary-row"><span>ডেলিভারি চার্জ</span><span id="cartDelivery">৳0</span></div>
      <div class="summary-row" id="discountRow" style="display:none"><span>ছাড়</span><span id="cartDiscount" style="color:green">-৳0</span></div>
      <div class="coupon-row">
        <input class="coupon-input" type="text" placeholder="কুপন কোড লিখুন" id="couponInput">
        <button class="coupon-btn" onclick="applyCoupon()">প্রয়োগ</button>
      </div>
      <div class="summary-row total"><span>মোট পরিশোধ</span><span id="cartTotal">৳0</span></div>
      <button class="btn-primary" style="margin-top:12px;" onclick="showPage('checkout')">চেকআউট করুন <i class="fa-solid fa-arrow-right"></i></button>
    </div>
    <div class="empty-state" id="emptyCart" style="display:none"><i class="fa-solid fa-cart-shopping"></i><h3>কার্ট খালি</h3><p>পণ্য যোগ করুন</p></div>
  </div>
</div>

<!-- CHECKOUT PAGE -->
<div class="page" id="page-checkout">
  <div class="back-bar" onclick="showPage('cart')"><i class="fa-solid fa-arrow-left"></i> চেকআউট</div>
  <div class="section">
    <div class="checkout-section">
      <h3><i class="fa-solid fa-user"></i> ব্যক্তিগত তথ্য</h3>
      <div class="form-group"><label class="form-label">পূর্ণ নাম *</label><input class="form-input" id="co_name" type="text" placeholder="আপনার পূর্ণ নাম"></div>
      <div class="form-group"><label class="form-label">মোবাইল নম্বর *</label><input class="form-input" id="co_mobile" type="tel" placeholder="01XXXXXXXXX"></div>
      <div class="form-group"><label class="form-label">ইমেইল</label><input class="form-input" id="co_email" type="email" placeholder="email@example.com"></div>
    </div>
    <div class="checkout-section">
      <h3><i class="fa-solid fa-location-dot"></i> ডেলিভারি ঠিকানা</h3>
      <div class="form-group"><label class="form-label">বিভাগ *</label>
        <select class="form-select" id="co_division" onchange="onDivisionChange(this.value)">
          <option value="">বিভাগ নির্বাচন করুন</option>
          <option>ঢাকা</option><option>চট্টগ্রাম</option><option>রাজশাহী</option><option>খুলনা</option><option>বরিশাল</option><option>সিলেট</option><option>রংপুর</option><option>ময়মনসিংহ</option>
        </select>
      </div>
      <div class="form-group"><label class="form-label">জেলা *</label><input class="form-input" id="co_district" type="text" placeholder="জেলার নাম"></div>
      <div class="form-group"><label class="form-label">উপজেলা *</label><input class="form-input" id="co_upazila" type="text" placeholder="উপজেলার নাম"></div>
      <div class="form-group"><label class="form-label">ইউনিয়ন/এলাকা</label><input class="form-input" id="co_union" type="text" placeholder="ইউনিয়ন বা এলাকার নাম"></div>
      <div class="form-group"><label class="form-label">পূর্ণ ঠিকানা *</label><textarea class="form-input" id="co_address" rows="3" placeholder="বাড়ি নং, রাস্তা, বিস্তারিত ঠিকানা"></textarea></div>
      <div class="summary-card" style="margin-top:0;background:var(--bg);">
        <div class="summary-row"><span>ডেলিভারি চার্জ</span><span id="co_delivery_note">-</span></div>
        <div style="font-size:11px;color:var(--text2);margin-top:4px;">ঢাকা ভিতরে: ৳80 | ঢাকা বাইরে: ৳150</div>
      </div>
    </div>
    <div class="checkout-section">
      <h3><i class="fa-solid fa-money-bill-wave"></i> পেমেন্ট পদ্ধতি</h3>
      <div id="paymentMethods"></div>
      <div id="paymentInstruction" style="display:none;background:#FFF3EE;border-radius:10px;padding:12px;margin-top:10px;font-size:13px;color:var(--text2);line-height:1.6;"></div>
    </div>
    <div class="checkout-section">
      <h3><i class="fa-solid fa-receipt"></i> অর্ডার সারসংক্ষেপ</h3>
      <div class="summary-row"><span>পণ্যের মোট</span><span id="co_subtotal">৳0</span></div>
      <div class="summary-row"><span>ডেলিভারি চার্জ</span><span id="co_del_charge">৳0</span></div>
      <div class="summary-row" id="co_discount_row" style="display:none"><span>ছাড়</span><span id="co_discount" style="color:green">-৳0</span></div>
      <div class="summary-row total"><span>মোট পরিশোধ</span><span id="co_total">৳0</span></div>
      <div style="background:#E3F2FD;border-radius:10px;padding:12px;margin-top:12px;font-size:13px;color:#1565C0;line-height:1.6;">
        <i class="fa-solid fa-info-circle"></i> ক্যাশ অন ডেলিভারি: পণ্য পৌঁছানোর আগে ডেলিভারি চার্জ পরিশোধ করতে হবে।
      </div>
    </div>
    <button class="btn-primary" style="margin-bottom:20px;" onclick="placeOrder()"><i class="fa-solid fa-check-circle"></i> অর্ডার নিশ্চিত করুন</button>
  </div>
</div>

<!-- ORDERS PAGE -->
<div class="page" id="page-orders">
  <div class="back-bar" onclick="showPage('profile')"><i class="fa-solid fa-arrow-left"></i> আমার অর্ডার</div>
  <div style="display:flex;gap:0;overflow-x:auto;background:#fff;border-bottom:1px solid var(--border);scrollbar-width:none;">
    <button class="tab-btn active" id="ordTab_all" onclick="filterOrders('all')">সব</button>
    <button class="tab-btn" id="ordTab_pending" onclick="filterOrders('pending')">পেন্ডিং</button>
    <button class="tab-btn" id="ordTab_processing" onclick="filterOrders('processing')">প্রসেসিং</button>
    <button class="tab-btn" id="ordTab_delivered" onclick="filterOrders('delivered')">ডেলিভারি</button>
    <button class="tab-btn" id="ordTab_cancelled" onclick="filterOrders('cancelled')">বাতিল</button>
  </div>
  <div class="section">
    <div id="ordersContainer"></div>
    <div class="empty-state" id="noOrders" style="display:none"><i class="fa-solid fa-box-open"></i><h3>কোনো অর্ডার নেই</h3></div>
  </div>
</div>

<!-- ORDER DETAIL PAGE -->
<div class="page" id="page-order-detail">
  <div class="back-bar" onclick="showPage('orders')"><i class="fa-solid fa-arrow-left"></i> অর্ডার বিবরণ</div>
  <div class="section" id="orderDetailContent"></div>
</div>

<!-- NOTIFICATIONS PAGE -->
<div class="page" id="page-notifications">
  <div class="back-bar" onclick="showPage('home')"><i class="fa-solid fa-arrow-left"></i> নোটিফিকেশন</div>
  <div id="notifContainer"></div>
  <div class="empty-state" id="noNotifs" style="display:none"><i class="fa-regular fa-bell"></i><h3>কোনো নোটিফিকেশন নেই</h3></div>
</div>

<!-- PROFILE PAGE -->
<div class="page" id="page-profile">
  <div class="profile-header">
    <div class="profile-avatar" id="profileAvatar"><i class="fa-solid fa-user"></i></div>
    <div class="profile-name" id="profileName">লোড হচ্ছে...</div>
    <div class="profile-email" id="profileEmail"></div>
  </div>
  <div id="profileMenuWrap">
    <div class="profile-menu-item" onclick="showPage('orders')"><i class="fa-solid fa-box"></i> আমার অর্ডার <i class="fa-solid fa-chevron-right arrow"></i></div>
    <div class="profile-menu-item" onclick="showEditProfile()"><i class="fa-solid fa-user-pen"></i> প্রোফাইল সম্পাদনা <i class="fa-solid fa-chevron-right arrow"></i></div>
    <div class="profile-menu-item" onclick="showPage('addresses')"><i class="fa-solid fa-location-dot"></i> ঠিকানা <i class="fa-solid fa-chevron-right arrow"></i></div>
    <div class="profile-menu-item" onclick="showPage('notifications')"><i class="fa-solid fa-bell"></i> নোটিফিকেশন <i class="fa-solid fa-chevron-right arrow"></i></div>
    <div class="profile-menu-item" onclick="contactUs()"><i class="fa-solid fa-headset"></i> সাপোর্ট <i class="fa-solid fa-chevron-right arrow"></i></div>
    <div class="profile-menu-item" style="color:var(--primary);" onclick="logoutUser()"><i class="fa-solid fa-right-from-bracket"></i> লগআউট <i class="fa-solid fa-chevron-right arrow"></i></div>
  </div>
</div>

<!-- EDIT PROFILE PAGE -->
<div class="page" id="page-edit-profile">
  <div class="back-bar" onclick="showPage('profile')"><i class="fa-solid fa-arrow-left"></i> প্রোফাইল সম্পাদনা</div>
  <div class="section">
    <div class="checkout-section">
      <div class="form-group"><label class="form-label">পূর্ণ নাম</label><input class="form-input" id="ep_name" type="text"></div>
      <div class="form-group"><label class="form-label">মোবাইল</label><input class="form-input" id="ep_mobile" type="tel"></div>
      <div class="form-group"><label class="form-label">ইমেইল</label><input class="form-input" id="ep_email" type="email" disabled style="opacity:0.6;"></div>
      <button class="btn-primary" onclick="saveProfile()">সংরক্ষণ করুন</button>
    </div>
    <div class="checkout-section" style="margin-top:10px;">
      <h3><i class="fa-solid fa-lock"></i> পাসওয়ার্ড পরিবর্তন</h3>
      <div class="form-group"><label class="form-label">নতুন পাসওয়ার্ড</label><input class="form-input" id="ep_newpass" type="password" placeholder="নতুন পাসওয়ার্ড"></div>
      <div class="form-group"><label class="form-label">পাসওয়ার্ড নিশ্চিত করুন</label><input class="form-input" id="ep_confirmpass" type="password" placeholder="পাসওয়ার্ড পুনরায়"></div>
      <button class="btn-primary" onclick="changePassword()">পাসওয়ার্ড পরিবর্তন</button>
    </div>
  </div>
</div>

<!-- ADDRESSES PAGE -->
<div class="page" id="page-addresses">
  <div class="back-bar" onclick="showPage('profile')"><i class="fa-solid fa-arrow-left"></i> আমার ঠিকানা</div>
  <div class="section" id="addressContainer"></div>
  <button class="btn-primary" style="margin:0 14px 20px;width:calc(100% - 28px);" onclick="showAddAddress()"><i class="fa-solid fa-plus"></i> নতুন ঠিকানা যোগ করুন</button>
</div>

<!-- AUTH PAGE -->
<div class="page" id="page-auth">
  <div class="auth-wrap">
    <div class="auth-card">
      <div class="auth-logo"><div class="title">FATEMA SHOP</div><div class="sub">বিশ্বাসের সাথে অনলাইন শপিং</div></div>
      <div class="auth-tab">
        <button class="auth-tab-btn active" id="loginTabBtn" onclick="switchAuthTab('login')">লগইন</button>
        <button class="auth-tab-btn" id="registerTabBtn" onclick="switchAuthTab('register')">নিবন্ধন</button>
      </div>
      <!-- LOGIN -->
      <div id="loginForm">
        <div class="form-group"><label class="form-label">ইমেইল</label><input class="form-input" id="login_email" type="email" placeholder="আপনার ইমেইল"></div>
        <div class="form-group"><label class="form-label">পাসওয়ার্ড</label><input class="form-input" id="login_pass" type="password" placeholder="পাসওয়ার্ড"></div>
        <button class="btn-primary" onclick="loginUser()">লগইন করুন</button>
      </div>
      <!-- REGISTER -->
      <div id="registerForm" style="display:none">
        <div class="form-group"><label class="form-label">পূর্ণ নাম</label><input class="form-input" id="reg_name" type="text" placeholder="আপনার পূর্ণ নাম"></div>
        <div class="form-group"><label class="form-label">মোবাইল</label><input class="form-input" id="reg_mobile" type="tel" placeholder="01XXXXXXXXX"></div>
        <div class="form-group"><label class="form-label">ইমেইল</label><input class="form-input" id="reg_email" type="email" placeholder="আপনার ইমেইল"></div>
        <div class="form-group"><label class="form-label">পাসওয়ার্ড</label><input class="form-input" id="reg_pass" type="password" placeholder="পাসওয়ার্ড"></div>
        <button class="btn-primary" onclick="registerUser()">নিবন্ধন করুন</button>
      </div>
    </div>
  </div>
</div>

<!-- BOTTOM NAV -->
<nav class="bottom-nav">
  <div class="nav-item active" id="nav-home" onclick="showPage('home')"><i class="fa-solid fa-house"></i><span>হোম</span></div>
  <div class="nav-item" id="nav-categories" onclick="showPage('categories')"><i class="fa-solid fa-th-large"></i><span>ক্যাটাগরি</span></div>
  <div class="nav-item" id="nav-cart" onclick="showCartPage()"><i class="fa-solid fa-cart-shopping"></i><span>কার্ট</span><span class="nav-badge" id="cartNavBadge" style="display:none"></span></div>
  <div class="nav-item" id="nav-orders" onclick="requireLogin('orders')"><i class="fa-solid fa-box"></i><span>অর্ডার</span></div>
  <div class="nav-item" id="nav-profile" onclick="showProfilePage()"><i class="fa-solid fa-user"></i><span>প্রোফাইল</span></div>
</nav>

<!-- TOAST -->
<div class="toast" id="toast"></div>

<!-- LOADING -->
<div class="loading-overlay" id="loading" style="display:none"><div class="spinner"></div></div>

<!-- FIREBASE -->
<script type="module">
import { initializeApp } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-app.js";
import { getDatabase, ref, onValue, set, push, update, remove, get } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-database.js";
import { getAuth, createUserWithEmailAndPassword, signInWithEmailAndPassword, signOut, onAuthStateChanged, updatePassword } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-auth.js";

// ===== FIREBASE CONFIG =====
const firebaseConfig = {
  apiKey: "AIzaSyDUEe-G2Bs49H8JqWftiaaKBweS5-ydqCg",
  authDomain: "fatema-shop-8a70d.firebaseapp.com",
  databaseURL: "https://fatema-shop-8a70d-default-rtdb.asia-southeast1.firebasedatabase.app",
  projectId: "fatema-shop-8a70d",
  storageBucket: "fatema-shop-8a70d.firebasestorage.app",
  messagingSenderId: "271728884367",
  appId: "1:271728884367:web:a8ca59219e5684c2ed4efa",
  measurementId: "G-L9M9GNKW92"
};

const app = initializeApp(firebaseConfig);
const db = getDatabase(app);
const auth = getAuth(app);

// ===== STATE =====
let currentUser = null;
let userData = {};
let allProducts = {};
let allCategories = {};
let allBanners = [];
let cartItems = {};
let deliveryCharges = { dhaka: 80, outside: 150 };
let paymentMethods = {};
let selectedPayment = null;
let selectedCoupon = null;
let currentDiscount = 0;
let coupons = {};
let allOrders = {};
let notifications = [];
let settings = { name: 'FATEMA SHOP', tagline: 'বিশ্বাসের সাথে অনলাইন শপিং' };
let sliderIndex = 0;
let sliderInterval = null;
let wishlist = {};
let selectedCat = 'all';
let pageHistory = ['home'];

// ===== INIT =====
window.addEventListener('DOMContentLoaded', () => {
  loadSettings();
  loadBanners();
  loadCategories();
  loadProducts();
  loadDeliveryCharges();
  loadPaymentMethods();
  loadCoupons();
  loadNotifications();
  startFlashTimer();
});

onAuthStateChanged(auth, user => {
  currentUser = user;
  if (user) {
    loadUserData(user.uid);
    loadCart(user.uid);
    loadOrders(user.uid);
    updateDrawer(user);
  } else {
    updateDrawer(null);
    updateCartBadge(0);
  }
});

// ===== SETTINGS =====
function loadSettings() {
  onValue(ref(db, 'settings'), snap => {
    if (snap.exists()) {
      const s = snap.val();
      settings = { ...settings, ...s };
      if (s.themeColor) document.documentElement.style.setProperty('--primary', s.themeColor);
    }
  });
}

// ===== BANNERS =====
function loadBanners() {
  onValue(ref(db, 'banners'), snap => {
    allBanners = [];
    if (snap.exists()) {
      snap.forEach(child => allBanners.push({ id: child.key, ...child.val() }));
    }
    renderSlider();
  });
}

function renderSlider() {
  const track = document.getElementById('sliderTrack');
  const dots = document.getElementById('sliderDots');
  if (!allBanners.length) {
    track.innerHTML = `<div class="slide"><div class="slide-fallback" style="background:linear-gradient(135deg,#FF6B00,#FF3300);"><div style="text-align:center"><h2 style="font-size:22px;">FATEMA SHOP</h2><p>বিশ্বাসের সাথে অনলাইন শপিং</p></div></div></div>`;
    dots.innerHTML = '';
    return;
  }
  track.innerHTML = allBanners.map(b => `<div class="slide"><img src="${b.imageUrl || ''}" onerror="this.style.display='none'" alt="Banner" loading="lazy"><div class="slide-fallback" style="background:linear-gradient(135deg,#FF6B00,#FF3300);display:${b.imageUrl ? 'none' : 'flex'}"><h2>${b.title || ''}</h2></div></div>`).join('');
  dots.innerHTML = allBanners.map((_, i) => `<div class="dot ${i===0?'active':''}" onclick="goSlide(${i})"></div>`).join('');
  clearInterval(sliderInterval);
  sliderInterval = setInterval(() => slideChange(1), 3500);
}

window.slideChange = (dir) => {
  if (!allBanners.length) return;
  sliderIndex = (sliderIndex + dir + allBanners.length) % allBanners.length;
  updateSlider();
};
window.goSlide = (i) => { sliderIndex = i; updateSlider(); };

function updateSlider() {
  document.getElementById('sliderTrack').style.transform = `translateX(-${sliderIndex * 100}%)`;
  document.querySelectorAll('.dot').forEach((d, i) => d.classList.toggle('active', i === sliderIndex));
}

// ===== CATEGORIES =====
function loadCategories() {
  onValue(ref(db, 'categories'), snap => {
    allCategories = {};
    if (snap.exists()) snap.forEach(c => allCategories[c.key] = c.val());
    renderHomeCats();
    renderAllCats();
  });
}

function renderHomeCats() {
  const el = document.getElementById('homeCats');
  const icons = ['🛍️','👗','📱','🏠','🍎','💄','🎮','📚','👟','⚽'];
  const cats = Object.entries(allCategories);
  el.innerHTML = `<div class="cat-chip ${selectedCat==='all'?'active':''}" onclick="filterByCat('all')"><div class="cat-icon">🏪</div><div class="cat-name">সব</div></div>` +
    cats.map(([id, c], i) => `<div class="cat-chip ${selectedCat===id?'active':''}" onclick="filterByCat('${id}')"><div class="cat-icon">${c.icon || icons[i % icons.length]}</div><div class="cat-name">${c.name || ''}</div></div>`).join('');
}

function renderAllCats() {
  const el = document.getElementById('allCatsRow');
  const icons = ['🛍️','👗','📱','🏠','🍎','💄','🎮','📚','👟','⚽'];
  const cats = Object.entries(allCategories);
  el.innerHTML = `<div class="cat-chip active" onclick="filterCatPage('all')"><div class="cat-icon">🏪</div><div class="cat-name">সব</div></div>` +
    cats.map(([id, c], i) => `<div class="cat-chip" onclick="filterCatPage('${id}')"><div class="cat-icon">${c.icon || icons[i % icons.length]}</div><div class="cat-name">${c.name || ''}</div></div>`).join('');
}

window.filterByCat = (catId) => {
  selectedCat = catId;
  renderHomeCats();
};

window.filterCatPage = (catId) => {
  document.querySelectorAll('#allCatsRow .cat-chip').forEach(el => el.classList.remove('active'));
  event.currentTarget.classList.add('active');
  const grid = document.getElementById('catProductsGrid');
  const none = document.getElementById('noCatProducts');
  const prods = Object.entries(allProducts).filter(([_, p]) => catId === 'all' || p.category === catId);
  grid.innerHTML = prods.map(([id, p]) => productCard(id, p)).join('');
  none.style.display = prods.length ? 'none' : 'block';
};

// ===== PRODUCTS =====
function loadProducts() {
  onValue(ref(db, 'products'), snap => {
    allProducts = {};
    if (snap.exists()) snap.forEach(p => allProducts[p.key] = p.val());
    renderHomeProducts();
    renderCatProducts();
  });
}

function renderHomeProducts() {
  const prods = Object.entries(allProducts);
  const featured = prods.filter(([_, p]) => p.featured);
  const latest = [...prods].reverse().slice(0, 10);
  const bestSell = prods.filter(([_, p]) => p.bestSelling);
  const discount = prods.filter(([_, p]) => p.discountPrice && p.discountPrice < p.price);
  const flash = prods.filter(([_, p]) => p.flashSale);

  document.getElementById('featuredProducts').innerHTML = (featured.length ? featured : prods).slice(0, 6).map(([id, p]) => productCard(id, p)).join('') || '<div class="empty-state"><i class="fa-solid fa-box-open"></i><h3>পণ্য নেই</h3></div>';
  document.getElementById('latestProducts').innerHTML = latest.slice(0, 8).map(([id, p]) => productCard(id, p)).join('');
  document.getElementById('bestProducts').innerHTML = (bestSell.length ? bestSell : prods).slice(0, 4).map(([id, p]) => productCard(id, p)).join('');
  document.getElementById('discountProducts').innerHTML = (discount.length ? discount : prods.slice(0, 4)).map(([id, p]) => productCard(id, p)).join('');
  document.getElementById('flashProducts').innerHTML = (flash.length ? flash : prods).slice(0, 6).map(([id, p]) => productCard(id, p)).join('');
  document.getElementById('allProductsGrid').innerHTML = prods.map(([id, p]) => productCard(id, p)).join('');
}

function renderCatProducts() {
  const el = document.getElementById('catProductsGrid');
  const prods = Object.entries(allProducts);
  el.innerHTML = prods.map(([id, p]) => productCard(id, p)).join('');
}

function productCard(id, p) {
  const hasDiscount = p.discountPrice && p.discountPrice < p.price;
  const disc = hasDiscount ? Math.round((1 - p.discountPrice / p.price) * 100) : 0;
  const outOfStock = p.stock <= 0;
  return `<div class="product-card" onclick="openProduct('${id}')">
    ${outOfStock ? '<div class="out-of-stock">স্টক শেষ</div>' : ''}
    ${p.imageUrls && p.imageUrls[0] ? `<img class="product-img" src="${p.imageUrls[0]}" loading="lazy" onerror="this.style.display='none'">` : `<div class="product-img-placeholder"><i class="fa-solid fa-image"></i></div>`}
    <div class="product-info">
      <div class="product-name">${p.name || 'পণ্য'}</div>
      <div class="product-price">
        <div class="price-current">৳${(hasDiscount ? p.discountPrice : p.price) || 0}</div>
        ${hasDiscount ? `<div class="price-old">৳${p.price}</div><div class="discount-tag">${disc}% ছাড়</div>` : ''}
      </div>
      <div class="product-stars"><span class="stars">${'★'.repeat(Math.min(5, Math.round(p.rating || 4)))}</span><span>(${p.reviewCount || 0})</span></div>
      <button class="add-cart-btn" onclick="event.stopPropagation();addToCart('${id}')"><i class="fa-solid fa-cart-plus"></i> কার্টে যোগ করুন</button>
    </div>
  </div>`;
}

window.openProduct = (id) => {
  const p = allProducts[id];
  if (!p) return;
  pageHistory.push('product-detail');
  renderProductDetail(id, p);
  showPage('product-detail');
};

function renderProductDetail(id, p) {
  const hasDiscount = p.discountPrice && p.discountPrice < p.price;
  const imgs = p.imageUrls || [];
  const reviews = p.reviews ? Object.entries(p.reviews) : [];
  const related = Object.entries(allProducts).filter(([rid]) => rid !== id && allProducts[rid].category === p.category).slice(0, 4);

  document.getElementById('detailContent').innerHTML = `
    <div style="background:#fff;">
      <img id="detailMainImg" class="detail-main-img" src="${imgs[0] || ''}" onerror="this.style.display='none'" alt="${p.name}">
      ${imgs.length > 1 ? `<div class="detail-img-scroll">${imgs.map((url, i) => `<img class="detail-img-thumb ${i===0?'active':''}" src="${url}" onclick="setDetailImg('${url}',this)" loading="lazy">`).join('')}</div>` : ''}
    </div>
    <div class="detail-info">
      <div class="detail-name">${p.name || ''}</div>
      <div style="display:flex;align-items:baseline;gap:8px;margin-top:8px;">
        <div class="detail-price">৳${(hasDiscount ? p.discountPrice : p.price) || 0}</div>
        ${hasDiscount ? `<div class="detail-old">৳${p.price}</div><div class="discount-tag">${Math.round((1 - p.discountPrice / p.price) * 100)}% ছাড়</div>` : ''}
      </div>
      <div class="detail-stock ${p.stock > 0 ? '' : 'out'}"><i class="fa-solid fa-${p.stock > 0 ? 'check-circle' : 'xmark-circle'}"></i> ${p.stock > 0 ? `স্টক আছে (${p.stock}টি)` : 'স্টক শেষ'}</div>
      <div class="qty-row"><span style="font-size:13px;font-weight:600;">পরিমাণ:</span><button class="qty-btn" onclick="changeQty(-1,'dqty')">-</button><span class="qty-val" id="dqty">1</span><button class="qty-btn" onclick="changeQty(1,'dqty')">+</button></div>
      <div class="detail-tabs">
        <button class="tab-btn active" onclick="switchDetailTab('desc',this)">বিবরণ</button>
        <button class="tab-btn" onclick="switchDetailTab('reviews',this)">রিভিউ (${reviews.length})</button>
        <button class="tab-btn" onclick="switchDetailTab('related',this)">সম্পর্কিত</button>
      </div>
      <div class="tab-content">
        <div class="tab-panel active" id="tab-desc">${p.description || 'কোনো বিবরণ নেই।'}</div>
        <div class="tab-panel" id="tab-reviews">
          <div style="margin-bottom:14px;">
            <div style="font-size:14px;font-weight:600;margin-bottom:8px;">রিভিউ দিন</div>
            <div class="rating-input" id="ratingInput">${[1,2,3,4,5].map(n=>`<span class="rating-star" onclick="setRating(${n},'${id}')" data-val="${n}">★</span>`).join('')}</div>
            <textarea class="form-input" id="reviewText" rows="2" placeholder="আপনার মন্তব্য লিখুন..."></textarea>
            <button class="btn-primary" style="margin-top:8px;" onclick="submitReview('${id}')">রিভিউ জমা দিন</button>
          </div>
          ${reviews.length ? reviews.map(([rid, r]) => `<div class="review-card"><div class="review-header"><div class="review-user">${r.userName || 'ব্যবহারকারী'}</div><div class="review-stars">${'★'.repeat(r.rating || 5)}</div></div><div class="review-text">${r.text || ''}</div><div class="review-date">${r.date || ''}</div></div>`).join('') : '<p style="color:#bbb;font-size:13px;text-align:center;padding:20px 0;">এখনো কোনো রিভিউ নেই</p>'}
        </div>
        <div class="tab-panel" id="tab-related"><div class="product-grid">${related.map(([rid, rp]) => productCard(rid, rp)).join('') || '<p style="color:#bbb;text-align:center;padding:20px;">কোনো সম্পর্কিত পণ্য নেই</p>'}</div></div>
      </div>
    </div>
    <div class="action-row">
      <button class="btn-cart" onclick="addToCart('${id}')"><i class="fa-solid fa-cart-plus"></i> কার্টে যোগ</button>
      <button class="btn-buy" onclick="buyNow('${id}')"><i class="fa-solid fa-bolt"></i> এখনই কিনুন</button>
    </div>
    ${related.length > 0 ? `<div class="section-divider"></div><div class="section"><div class="section-header"><div class="section-title">সম্পর্কিত পণ্য</div></div><div class="product-grid">${related.map(([rid,rp]) => productCard(rid,rp)).join('')}</div></div>` : ''}
  `;
}

window.setDetailImg = (url, el) => {
  document.getElementById('detailMainImg').src = url;
  document.querySelectorAll('.detail-img-thumb').forEach(t => t.classList.remove('active'));
  el.classList.add('active');
};

window.switchDetailTab = (tab, btn) => {
  document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
  document.querySelectorAll('.tab-panel').forEach(p => p.classList.remove('active'));
  btn.classList.add('active');
  document.getElementById('tab-' + tab).classList.add('active');
};

window.changeQty = (dir, elId) => {
  const el = document.getElementById(elId);
  const v = Math.max(1, parseInt(el.textContent) + dir);
  el.textContent = v;
};

// ===== CART =====
function loadCart(uid) {
  onValue(ref(db, 'cart/' + uid), snap => {
    cartItems = {};
    if (snap.exists()) snap.forEach(c => cartItems[c.key] = c.val());
    updateCartBadge(Object.keys(cartItems).length);
  });
}

function updateCartBadge(n) {
  document.getElementById('cartBadge').textContent = n;
  const nb = document.getElementById('cartNavBadge');
  nb.style.display = n > 0 ? 'flex' : 'none';
  nb.textContent = n;
}

window.addToCart = (productId) => {
  if (!currentUser) { showPage('auth'); showToast('কার্টে যোগ করতে লগইন করুন', 'warning'); return; }
  const p = allProducts[productId];
  if (!p) return;
  const qty = parseInt(document.getElementById('dqty')?.textContent) || 1;
  const cartRef = ref(db, `cart/${currentUser.uid}/${productId}`);
  get(cartRef).then(snap => {
    const existing = snap.exists() ? snap.val().qty : 0;
    set(cartRef, { productId, name: p.name, price: p.discountPrice || p.price, imageUrl: (p.imageUrls || [])[0] || '', qty: existing + qty });
    showToast('কার্টে যোগ হয়েছে!', 'success');
  });
};

window.buyNow = (productId) => {
  addToCart(productId);
  setTimeout(() => showPage('cart'), 500);
};

window.showCartPage = () => {
  renderCart();
  showPage('cart');
};

function renderCart() {
  const items = Object.entries(cartItems);
  const el = document.getElementById('cartItems');
  const summary = document.getElementById('cartSummary');
  const empty = document.getElementById('emptyCart');
  if (!items.length) { el.innerHTML = ''; summary.style.display = 'none'; empty.style.display = 'block'; return; }
  empty.style.display = 'none'; summary.style.display = 'block';
  el.innerHTML = items.map(([id, item]) => `
    <div class="cart-item">
      ${item.imageUrl ? `<img class="cart-item-img" src="${item.imageUrl}" onerror="this.parentElement.querySelector('.cart-item-img').style.display='none'">` : `<div class="cart-item-img" style="display:flex;align-items:center;justify-content:center;font-size:24px;color:#ccc;"><i class="fa-solid fa-image"></i></div>`}
      <div class="cart-item-info">
        <div class="cart-item-name">${item.name || ''}</div>
        <div class="cart-item-price">৳${item.price || 0}</div>
        <div class="cart-item-qty">
          <button class="cart-qty-btn" onclick="updateCartQty('${id}',-1)">-</button>
          <span class="cart-qty-val">${item.qty || 1}</span>
          <button class="cart-qty-btn" onclick="updateCartQty('${id}',1)">+</button>
        </div>
      </div>
      <span class="cart-delete" onclick="removeFromCart('${id}')"><i class="fa-solid fa-trash"></i></span>
    </div>
  `).join('');
  updateCartSummary();
}

window.updateCartQty = (id, dir) => {
  const item = cartItems[id];
  if (!item) return;
  const newQty = Math.max(1, item.qty + dir);
  set(ref(db, `cart/${currentUser.uid}/${id}/qty`), newQty);
};

window.removeFromCart = (id) => {
  remove(ref(db, `cart/${currentUser.uid}/${id}`));
};

function updateCartSummary() {
  const items = Object.values(cartItems);
  const subtotal = items.reduce((s, i) => s + (i.price * i.qty), 0);
  const del = getDeliveryCharge('outside');
  const disc = currentDiscount ? Math.round(subtotal * currentDiscount / 100) : 0;
  const total = subtotal + del - disc;
  document.getElementById('cartSubtotal').textContent = '৳' + subtotal;
  document.getElementById('cartDelivery').textContent = '৳' + del;
  document.getElementById('cartTotal').textContent = '৳' + total;
  if (disc > 0) { document.getElementById('discountRow').style.display = 'flex'; document.getElementById('cartDiscount').textContent = '-৳' + disc; }
  renderCheckoutSummary(subtotal, del, disc);
}

function getDeliveryCharge(type) {
  return type === 'dhaka' ? (deliveryCharges.dhaka || 80) : (deliveryCharges.outside || 150);
}

function renderCheckoutSummary(subtotal, del, disc) {
  const total = subtotal + del - disc;
  document.getElementById('co_subtotal').textContent = '৳' + subtotal;
  document.getElementById('co_del_charge').textContent = '৳' + del;
  document.getElementById('co_total').textContent = '৳' + total;
  if (disc > 0) { document.getElementById('co_discount_row').style.display = 'flex'; document.getElementById('co_discount').textContent = '-৳' + disc; }
}

window.applyCoupon = () => {
  const code = document.getElementById('couponInput').value.trim().toUpperCase();
  if (!code) return;
  const coupon = Object.values(coupons).find(c => c.code === code && c.active);
  if (!coupon) { showToast('অবৈধ কুপন কোড', 'error'); return; }
  if (coupon.expiry && new Date(coupon.expiry) < new Date()) { showToast('কুপনের মেয়াদ শেষ', 'error'); return; }
  currentDiscount = coupon.discount || 0;
  selectedCoupon = coupon;
  showToast(`কুপন প্রয়োগ হয়েছে! ${currentDiscount}% ছাড়`, 'success');
  updateCartSummary();
};

// ===== DELIVERY =====
function loadDeliveryCharges() {
  onValue(ref(db, 'deliveryCharges'), snap => {
    if (snap.exists()) deliveryCharges = snap.val();
  });
}

window.onDivisionChange = (division) => {
  const isDhaka = division === 'ঢাকা';
  const charge = isDhaka ? deliveryCharges.dhaka : deliveryCharges.outside;
  document.getElementById('co_delivery_note').textContent = '৳' + charge;
  document.getElementById('co_del_charge').textContent = '৳' + charge;
  const items = Object.values(cartItems);
  const subtotal = items.reduce((s, i) => s + (i.price * i.qty), 0);
  const disc = currentDiscount ? Math.round(subtotal * currentDiscount / 100) : 0;
  document.getElementById('co_total').textContent = '৳' + (subtotal + charge - disc);
};

// ===== PAYMENT =====
function loadPaymentMethods() {
  onValue(ref(db, 'payments'), snap => {
    paymentMethods = {};
    if (snap.exists()) snap.forEach(p => paymentMethods[p.key] = p.val());
    renderPaymentMethods();
  });
}

function renderPaymentMethods() {
  const el = document.getElementById('paymentMethods');
  if (!el) return;
  const methods = Object.entries(paymentMethods).filter(([_, p]) => p.enabled !== false);
  if (!methods.length) { el.innerHTML = '<p style="color:#bbb;font-size:13px;">কোনো পেমেন্ট পদ্ধতি উপলব্ধ নেই</p>'; return; }
  const icons = { bkash: '🩷', nagad: '🧡', rocket: '💜', bank: '🏦' };
  el.innerHTML = methods.map(([id, p]) => `
    <div class="payment-method" id="pm_${id}" onclick="selectPayment('${id}')">
      <div class="pm-icon">${icons[p.type] || '💳'}</div>
      <div class="pm-info"><div class="pm-name">${p.name || p.type}</div><div class="pm-num">${p.number || ''}</div></div>
      <div class="pm-radio"><div class="pm-radio-inner"></div></div>
    </div>
  `).join('');
}

window.selectPayment = (id) => {
  document.querySelectorAll('.payment-method').forEach(el => el.classList.remove('selected'));
  document.getElementById('pm_' + id)?.classList.add('selected');
  selectedPayment = id;
  const p = paymentMethods[id];
  const inst = document.getElementById('paymentInstruction');
  if (p) {
    inst.style.display = 'block';
    inst.innerHTML = `<strong>পেমেন্ট নির্দেশনা:</strong><br>নম্বর: <strong>${p.number}</strong><br>প্রথমে ডেলিভারি চার্জ পাঠান। তারপর অর্ডার নিশ্চিত হবে।`;
  }
};

// ===== COUPONS =====
function loadCoupons() {
  onValue(ref(db, 'coupons'), snap => {
    coupons = {};
    if (snap.exists()) snap.forEach(c => coupons[c.key] = c.val());
  });
}

// ===== ORDERS =====
function loadOrders(uid) {
  onValue(ref(db, 'orders'), snap => {
    allOrders = {};
    if (snap.exists()) snap.forEach(o => {
      const order = o.val();
      if (order.userId === uid) allOrders[o.key] = order;
    });
    renderOrders('all');
  });
}

window.placeOrder = async () => {
  if (!currentUser) { showPage('auth'); return; }
  const name = document.getElementById('co_name').value.trim();
  const mobile = document.getElementById('co_mobile').value.trim();
  const division = document.getElementById('co_division').value;
  const district = document.getElementById('co_district').value.trim();
  const upazila = document.getElementById('co_upazila').value.trim();
  const address = document.getElementById('co_address').value.trim();
  if (!name || !mobile || !division || !district || !upazila || !address) { showToast('সকল তথ্য পূরণ করুন', 'error'); return; }
  if (!selectedPayment) { showToast('পেমেন্ট পদ্ধতি নির্বাচন করুন', 'error'); return; }
  const items = Object.values(cartItems);
  if (!items.length) { showToast('কার্ট খালি', 'error'); return; }
  showLoading(true);
  const isDhaka = division === 'ঢাকা';
  const del = isDhaka ? deliveryCharges.dhaka : deliveryCharges.outside;
  const subtotal = items.reduce((s, i) => s + (i.price * i.qty), 0);
  const disc = currentDiscount ? Math.round(subtotal * currentDiscount / 100) : 0;
  const total = subtotal + del - disc;
  const orderId = 'ORD' + Date.now();
  const order = {
    orderId, userId: currentUser.uid, userName: name, mobile, email: document.getElementById('co_email').value,
    division, district, upazila, union: document.getElementById('co_union').value,
    address, items, subtotal, deliveryCharge: del, discount: disc, total,
    paymentMethod: selectedPayment, coupon: selectedCoupon?.code || null,
    status: 'pending', date: new Date().toLocaleString('bn-BD'), timestamp: Date.now()
  };
  await set(ref(db, 'orders/' + orderId), order);
  await remove(ref(db, 'cart/' + currentUser.uid));
  selectedCoupon = null; currentDiscount = 0;
  showLoading(false);
  showToast('অর্ডার সফলভাবে দেওয়া হয়েছে!', 'success');
  showPage('orders');
};

window.filterOrders = (status) => {
  document.querySelectorAll('[id^="ordTab_"]').forEach(b => b.classList.remove('active'));
  document.getElementById('ordTab_' + status)?.classList.add('active');
  renderOrders(status);
};

function renderOrders(filter) {
  const el = document.getElementById('ordersContainer');
  const none = document.getElementById('noOrders');
  const orders = Object.entries(allOrders).filter(([_, o]) => filter === 'all' || o.status === filter);
  orders.sort((a, b) => (b[1].timestamp || 0) - (a[1].timestamp || 0));
  if (!orders.length) { el.innerHTML = ''; none.style.display = 'block'; return; }
  none.style.display = 'none';
  const statusMap = { pending: 'পেন্ডিং', processing: 'প্রসেসিং', delivered: 'ডেলিভারি হয়েছে', cancelled: 'বাতিল' };
  el.innerHTML = orders.map(([id, o]) => `
    <div class="order-card" onclick="openOrderDetail('${id}')">
      <div class="order-header">
        <div><div class="order-id">${o.orderId || id}</div><div class="order-date">${o.date || ''}</div></div>
        <div class="status-badge status-${o.status}">${statusMap[o.status] || o.status}</div>
      </div>
      <div class="order-items-list">${(o.items || []).slice(0, 2).map(i => i.name).join(', ')}${(o.items || []).length > 2 ? ` এবং আরো ${o.items.length - 2}টি` : ''}</div>
      <div class="order-total">মোট: ৳${o.total || 0}</div>
    </div>
  `).join('');
}

window.openOrderDetail = (id) => {
  const o = allOrders[id];
  if (!o) return;
  const steps = ['pending', 'processing', 'delivered'];
  const stepLabels = ['অর্ডার দেওয়া হয়েছে', 'প্রসেসিং হচ্ছে', 'ডেলিভারি হয়েছে'];
  const currIdx = steps.indexOf(o.status);
  document.getElementById('orderDetailContent').innerHTML = `
    <div class="order-card">
      <div class="order-header"><div><div class="order-id">${o.orderId}</div><div class="order-date">${o.date}</div></div><div class="status-badge status-${o.status}">${o.status}</div></div>
    </div>
    <div class="checkout-section">
      <h3><i class="fa-solid fa-route"></i> ট্র্যাকিং</h3>
      <div class="tracking-steps">
        ${steps.map((s, i) => `<div class="track-step ${currIdx >= i ? 'done' : ''}"><div class="track-dot">${currIdx >= i ? '✓' : ''}</div><div class="track-info"><h4>${stepLabels[i]}</h4><p>${currIdx >= i ? o.date : 'অপেক্ষায়'}</p></div></div>`).join('')}
        ${o.status === 'cancelled' ? `<div class="track-step done" style="--primary:#C62828"><div class="track-dot" style="background:#C62828">✕</div><div class="track-info"><h4>বাতিল করা হয়েছে</h4></div></div>` : ''}
      </div>
    </div>
    <div class="checkout-section">
      <h3><i class="fa-solid fa-box"></i> পণ্য সমূহ</h3>
      ${(o.items || []).map(i => `<div class="summary-row"><span>${i.name} × ${i.qty}</span><span>৳${i.price * i.qty}</span></div>`).join('')}
      <div class="summary-row"><span>ডেলিভারি</span><span>৳${o.deliveryCharge}</span></div>
      ${o.discount ? `<div class="summary-row"><span>ছাড়</span><span style="color:green">-৳${o.discount}</span></div>` : ''}
      <div class="summary-row total"><span>মোট</span><span>৳${o.total}</span></div>
    </div>
    <div class="checkout-section">
      <h3><i class="fa-solid fa-location-dot"></i> ডেলিভারি ঠিকানা</h3>
      <p style="font-size:14px;color:var(--text2);line-height:1.8;">${o.userName}<br>${o.mobile}<br>${o.upazila}, ${o.district}, ${o.division}<br>${o.address}</p>
    </div>
    <div class="checkout-section">
      <h3><i class="fa-solid fa-credit-card"></i> পেমেন্ট</h3>
      <p style="font-size:14px;">${o.paymentMethod || ''}</p>
    </div>
  `;
  showPage('order-detail');
};

// ===== NOTIFICATIONS =====
function loadNotifications() {
  onValue(ref(db, 'notifications'), snap => {
    notifications = [];
    if (snap.exists()) snap.forEach(n => notifications.push({ id: n.key, ...n.val() }));
    notifications.reverse();
    const badge = document.getElementById('notifBadge');
    badge.style.display = notifications.length ? 'flex' : 'none';
    badge.textContent = notifications.length;
  });
}

window.showPage = (page) => {
  if (page === 'notifications') renderNotifications();
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.getElementById('page-' + page)?.classList.add('active');
  document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
  const navMap = { home: 'nav-home', categories: 'nav-categories', cart: 'nav-cart', orders: 'nav-orders', profile: 'nav-profile' };
  if (navMap[page]) document.getElementById(navMap[page])?.classList.add('active');
  window.scrollTo(0, 0);
  const searchBar = document.getElementById('searchBarWrap');
  searchBar.style.display = ['home', 'products', 'categories', 'search'].includes(page) ? 'flex' : 'none';
};

function renderNotifications() {
  const el = document.getElementById('notifContainer');
  const none = document.getElementById('noNotifs');
  if (!notifications.length) { el.innerHTML = ''; none.style.display = 'block'; return; }
  none.style.display = 'none';
  el.innerHTML = notifications.map(n => `
    <div class="notif-item">
      <div class="notif-icon"><i class="fa-solid fa-${n.type === 'promo' ? 'tag' : 'bell'}"></i></div>
      <div><div class="notif-title">${n.title || ''}</div><div class="notif-msg">${n.message || ''}</div><div class="notif-time">${n.date || ''}</div></div>
    </div>
  `).join('');
}

// ===== AUTH =====
window.switchAuthTab = (tab) => {
  document.getElementById('loginTabBtn').classList.toggle('active', tab === 'login');
  document.getElementById('registerTabBtn').classList.toggle('active', tab === 'register');
  document.getElementById('loginForm').style.display = tab === 'login' ? 'block' : 'none';
  document.getElementById('registerForm').style.display = tab === 'register' ? 'block' : 'none';
};

window.loginUser = async () => {
  const email = document.getElementById('login_email').value.trim();
  const pass = document.getElementById('login_pass').value;
  if (!email || !pass) { showToast('সকল তথ্য পূরণ করুন', 'error'); return; }
  showLoading(true);
  try {
    await signInWithEmailAndPassword(auth, email, pass);
    showLoading(false); showToast('লগইন সফল!', 'success'); showPage('home');
  } catch (e) { showLoading(false); showToast('লগইন ব্যর্থ: ' + (e.code || e.message), 'error'); }
};

window.registerUser = async () => {
  const name = document.getElementById('reg_name').value.trim();
  const mobile = document.getElementById('reg_mobile').value.trim();
  const email = document.getElementById('reg_email').value.trim();
  const pass = document.getElementById('reg_pass').value;
  if (!name || !mobile || !email || !pass) { showToast('সকল তথ্য পূরণ করুন', 'error'); return; }
  if (pass.length < 6) { showToast('পাসওয়ার্ড কমপক্ষে ৬ অক্ষরের হতে হবে', 'error'); return; }
  showLoading(true);
  try {
    const cred = await createUserWithEmailAndPassword(auth, email, pass);
    await set(ref(db, 'users/' + cred.user.uid), { name, mobile, email, createdAt: Date.now() });
    showLoading(false); showToast('নিবন্ধন সফল!', 'success'); showPage('home');
  } catch (e) { showLoading(false); showToast('নিবন্ধন ব্যর্থ: ' + (e.code || e.message), 'error'); }
};

window.logoutUser = async () => {
  await signOut(auth);
  cartItems = {}; updateCartBadge(0); allOrders = {};
  showToast('লগআউট হয়েছে', 'success'); showPage('home'); closeDrawer();
};

function loadUserData(uid) {
  onValue(ref(db, 'users/' + uid), snap => {
    if (snap.exists()) {
      userData = snap.val();
      document.getElementById('profileName').textContent = userData.name || 'ব্যবহারকারী';
      document.getElementById('profileEmail').textContent = userData.email || '';
      document.getElementById('ep_name').value = userData.name || '';
      document.getElementById('ep_mobile').value = userData.mobile || '';
      document.getElementById('ep_email').value = userData.email || '';
    }
  });
}

window.saveProfile = async () => {
  if (!currentUser) return;
  const name = document.getElementById('ep_name').value.trim();
  const mobile = document.getElementById('ep_mobile').value.trim();
  await update(ref(db, 'users/' + currentUser.uid), { name, mobile });
  showToast('প্রোফাইল আপডেট হয়েছে!', 'success');
};

window.changePassword = async () => {
  const np = document.getElementById('ep_newpass').value;
  const cp = document.getElementById('ep_confirmpass').value;
  if (!np || np !== cp) { showToast('পাসওয়ার্ড মিলছে না', 'error'); return; }
  if (np.length < 6) { showToast('কমপক্ষে ৬ অক্ষর', 'error'); return; }
  try { await updatePassword(currentUser, np); showToast('পাসওয়ার্ড পরিবর্তন হয়েছে!', 'success'); }
  catch (e) { showToast('পাসওয়ার্ড পরিবর্তন ব্যর্থ', 'error'); }
};

function updateDrawer(user) {
  document.getElementById('drawerName').textContent = user ? (userData.name || 'ব্যবহারকারী') : 'অতিথি ব্যবহারকারী';
  document.getElementById('drawerEmail').textContent = user ? (user.email || '') : 'লগইন করুন';
}

// ===== PROFILE / PAGES =====
window.showProfilePage = () => {
  if (!currentUser) { showPage('auth'); return; }
  showPage('profile');
};

window.requireLogin = (page) => {
  if (!currentUser) { showPage('auth'); showToast('এই পেজের জন্য লগইন করুন', 'warning'); return; }
  showPage(page);
};

window.showEditProfile = () => showPage('edit-profile');

window.showAddAddress = () => showToast('শীঘ্রই আসছে', 'warning');

// ===== SEARCH =====
window.onSearchInput = (val) => { if (!val.trim()) return; };
window.doSearch = () => {
  const q = document.getElementById('searchInput').value.trim().toLowerCase();
  if (!q) return;
  const results = Object.entries(allProducts).filter(([_, p]) => (p.name || '').toLowerCase().includes(q) || (p.description || '').toLowerCase().includes(q) || (p.category || '').toLowerCase().includes(q));
  const el = document.getElementById('searchResults');
  const none = document.getElementById('noSearch');
  el.innerHTML = results.map(([id, p]) => productCard(id, p)).join('');
  none.style.display = results.length ? 'none' : 'block';
  showPage('search');
};

// ===== REVIEWS =====
let currentRating = 0;
window.setRating = (n, productId) => {
  currentRating = n;
  document.querySelectorAll('.rating-star').forEach((s, i) => s.classList.toggle('active', i < n));
};

window.submitReview = async (productId) => {
  if (!currentUser) { showToast('লগইন করুন', 'warning'); return; }
  if (!currentRating) { showToast('রেটিং দিন', 'warning'); return; }
  const text = document.getElementById('reviewText').value.trim();
  const review = { userId: currentUser.uid, userName: userData.name || 'ব্যবহারকারী', rating: currentRating, text, date: new Date().toLocaleDateString('bn-BD'), timestamp: Date.now() };
  await push(ref(db, `products/${productId}/reviews`), review);
  showToast('রিভিউ জমা হয়েছে!', 'success');
  document.getElementById('reviewText').value = '';
  currentRating = 0;
};

// ===== HELPERS =====
window.openDrawer = () => { document.getElementById('drawer').classList.add('open'); document.getElementById('drawerOverlay').classList.add('open'); };
window.closeDrawer = () => { document.getElementById('drawer').classList.remove('open'); document.getElementById('drawerOverlay').classList.remove('open'); };
window.goDrawer = (page) => { closeDrawer(); if (page === 'orders' || page === 'profile') requireLogin(page); else showPage(page); };

window.contactUs = () => {
  get(ref(db, 'settings')).then(snap => {
    const s = snap.val() || {};
    const wa = s.whatsapp;
    if (wa) window.open('https://wa.me/' + wa.replace(/\D/g, ''), '_blank');
    else showToast('যোগাযোগ নম্বর পাওয়া যায়নি', 'warning');
  });
};

function showLoading(show) { document.getElementById('loading').style.display = show ? 'flex' : 'none'; }

let toastTimer;
window.showToast = (msg, type = '') => {
  const t = document.getElementById('toast');
  t.textContent = msg; t.className = 'toast show' + (type ? ' ' + type : '');
  clearTimeout(toastTimer); toastTimer = setTimeout(() => t.classList.remove('show'), 2800);
};

function startFlashTimer() {
  const end = new Date(); end.setHours(23, 59, 59);
  setInterval(() => {
    const now = new Date(); const diff = end - now;
    const h = Math.floor(diff / 3600000), m = Math.floor((diff % 3600000) / 60000), s = Math.floor((diff % 60000) / 1000);
    document.getElementById('timerH').textContent = String(h).padStart(2, '0');
    document.getElementById('timerM').textContent = String(m).padStart(2, '0');
    document.getElementById('timerS').textContent = String(s).padStart(2, '0');
  }, 1000);
}

// Initial page
showPage('home');
</script>
</body>
</html>
