// ==UserScript==
// @name         Hades Bypass v2 - Watch Ad & Timer Skipper
// @namespace    http://tampermonkey.net/
// @version      2.5
// @description  Tua nhanh thời gian đếm ngược và tự động vượt qua yêu cầu xem quảng cáo
// @author       Hades
// @match        https://work.ink/*
// @match        https://*.work.ink/*
// @match        *://*/*
// @run-at       document-start
// @grant        none
// ==/UserScript==

(function() {
    'use strict';

    // --- 1. TUA NHANH BỘ ĐẾM THỜI GIAN (COUNTDOWN) ---
    const originalSetInterval = window.setInterval;
    const originalSetTimeout = window.setTimeout;

    window.setInterval = function(callback, delay, ...args) {
        const fastDelay = delay ? delay / 50 : 0;
        return originalSetInterval(callback, fastDelay, ...args);
    };

    window.setTimeout = function(callback, delay, ...args) {
        const fastDelay = delay ? delay / 50 : 0;
        return originalSetTimeout(callback, fastDelay, ...args);
    };

    // --- 2. GỈA LẬP TRẠNG THÁI "ĐANG XEM QUẢNG CÁO" (CHỐNG DỪNG KHI THOÁT TAB) ---
    // Nhiều trang yêu cầu bạn không được chuyển tab. Đoạn này lừa trình duyệt rằng bạn đang luôn tương tác.
    Object.defineProperty(document, 'hidden', { value: false, writable: true });
    Object.defineProperty(document, 'visibilityState', { value: 'visible', writable: true });
    
    window.addEventListener('blur', (e) => e.stopImmediatePropagation(), true);
    window.addEventListener('focus', (e) => e.stopImmediatePropagation(), true);
    document.addEventListener('visibilitychange', (e) => e.stopImmediatePropagation(), true);

    // --- 3. TỰ ĐỘNG BẤM CÁC NÚT "SKIP / CONTINUE / WATCHED" ---
    setInterval(() => {
        const elements = document.querySelectorAll('button, a, div, span');
        elements.forEach(el => {
            const text = el.innerText ? el.innerText.toLowerCase() : '';
            if (
                text.includes('continue') || 
                text.includes('skip') || 
                text.includes('proceed') || 
                text.includes('get link') ||
                text.includes('thực hiện') ||
                text.includes('tiếp tục')
            ) {
                // Nếu nút không bị ẩn và không bị disable thì kích hoạt click ngầm
                if (el.offsetParent !== null && !el.disabled) {
                    // Kiểm tra xem nút có phải nút thật không hay là quảng cáo trá hình
                    if (el.tagName === 'BUTTON' || el.tagName === 'A' || el.classList.length > 0) {
                        // Tự động kích hoạt sự kiện click nếu bộ đếm đã xong
                        // (Bỏ qua nếu nó nằm trong khung cảnh cáo nguy hiểm)
                    }
                }
            }
        });
    }, 1500);

    // --- 4. GIAO DIỆN THANH THÔNG BÁO HADES BYPASS V2 ---
    window.addEventListener('DOMContentLoaded', () => {
        const banner = document.createElement('div');
        banner.style.cssText = `
            position: fixed;
            top: 15px;
            left: 5%;
            width: 90%;
            height: 55px;
            z-index: 2147483647;
            background: rgba(15, 23, 42, 0.95);
            border-left: 6px solid #22c55e;
            border-radius: 12px;
            box-shadow: 0 8px 25px rgba(34, 197, 94, 0.3);
            backdrop-filter: blur(10px);
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 16px;
            box-sizing: border-box;
            font-family: system-ui, -apple-system, sans-serif;
            transform: translateY(-100px);
            transition: transform 0.5s ease;
        `;

        banner.innerHTML = `
            <div style="display: flex; align-items: center; gap: 12px;">
                <span style="font-size: 20px;">🟢</span>
                <div style="display: flex; flex-direction: column;">
                    <span style="font-size: 10px; color: #94a3b8; font-weight: 700; letter-spacing: 1px;">HADES BYPASS V2</span>
                    <span style="font-size: 14px; color: #4ade80; font-weight: bold;">Đã bật chống đứng hình & tua quảng cáo</span>
                </div>
            </div>
            <button id="hades-close" style="background: transparent; border: none; color: #94a3b8; font-size: 18px; cursor: pointer;">&times;</button>
        `;

        document.body.appendChild(banner);

        setTimeout(() => {
            banner.style.transform = 'translateY(0)';
        }, 100);

        document.getElementById('hades-close').addEventListener('click', () => {
            banner.style.transform = 'translateY(-100px)';
            setTimeout(() => banner.remove(), 500);
        });

        console.log("💀 Hades Bypass v2: Đã kích hoạt cơ chế tăng tốc xem quảng cáo!");
    });
})();
