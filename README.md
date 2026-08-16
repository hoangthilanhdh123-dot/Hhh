// ==UserScript==
// @name         Hades Bypass v2 - Manual hCaptcha Friendly
// @namespace    http://tampermonkey.net/
// @version      3.1
// @description  Tua nhanh thời gian, giữ nguyên hCaptcha hiển thị rõ ràng để bạn tự giải
// @author       Hades
// @match        https://work.ink/*
// @match        https://*.work.ink/*
// @match        *://*/*
// @run-at       document-start
// @grant        none
// ==/UserScript==

(function() {
    'use strict';

    // 1. TUA NHANH THỜI GIAN CHỜ (Vẫn giữ để qua phần đếm ngược)
    const originalSetInterval = window.setInterval;
    const originalSetTimeout = window.setTimeout;
    window.setInterval = (cb, d, ...a) => originalSetInterval(cb, d / 50, ...a);
    window.setTimeout = (cb, d, ...a) => originalSetTimeout(cb, d / 50, ...a);

    // 2. CHỐNG DỪNG KHI CHUYỂN TAB
    Object.defineProperty(document, 'hidden', { value: false, writable: true });
    Object.defineProperty(document, 'visibilityState', { value: 'visible', writable: true });

    // 3. ÉP HCAPTCHA HIỆN RÕ VÀ KHÔNG BỊ CHE KHUẤT (UNHIDDEN / UNBLOCKED)
    setInterval(() => {
        // Tìm tất cả các khung chứa hCaptcha hoặc iframe liên quan
        const elements = document.querySelectorAll('iframe, div');
        elements.forEach(el => {
            const src = el.src || '';
            const id = el.id || '';
            const className = typeof el.className === 'string' ? el.className : '';
            
            if (src.includes('hcaptcha') || id.includes('hcaptcha') || className.includes('hcaptcha')) {
                // Ép nổi lên trên cùng, hiển thị hoàn toàn, không bị mờ hay ẩn
                el.style.display = 'block';
                el.style.visibility = 'visible';
                el.style.opacity = '1';
                el.style.zIndex = '2147483646'; // Nằm ngay dưới thanh thông báo Hades
            }
        });
    }, 1000);

    // 4. GIAO DIỆN THANH ĐIỀU KHIỂN HADES V2
    window.addEventListener('DOMContentLoaded', () => {
        let isActive = true;

        const ui = document.createElement('div');
        ui.id = 'hades-ui-container';
        ui.style.cssText = `position:fixed; top:15px; left:5%; width:90%; height:55px; z-index:2147483647; background:rgba(15,23,42,0.95); border-left:6px solid #22c55e; border-radius:12px; box-shadow:0 8px 25px rgba(0,0,0,0.5); backdrop-filter:blur(10px); display:flex; justify-content:space-between; align-items:center; padding:0 16px; box-sizing:border-box; font-family:sans-serif; transition:0.5s;`;
        
        ui.innerHTML = `
            <div style="display:flex; align-items:center; gap:12px;">
                <span id="h-icon" style="font-size:20px;">🟢</span>
                <div>
                    <div style="font-size:10px; color:#94a3b8; font-weight:700;">HADES BYPASS V2</div>
                    <div id="h-text" style="font-size:14px; color:#4ade80; font-weight:bold;">Sẵn sàng (Tự giải hCaptcha)</div>
                </div>
            </div>
            <div id="h-switch" style="width:40px; height:20px; background:#22c55e; border-radius:10px; position:relative; cursor:pointer;">
                <div id="h-knob" style="width:16px; height:16px; background:white; border-radius:50%; position:absolute; top:2px; left:22px; transition:0.3s;"></div>
            </div>
        `;
        document.body.appendChild(ui);

        // Nút Bật/Tắt
        ui.querySelector('#h-switch').addEventListener('click', () => {
            isActive = !isActive;
            const knob = document.getElementById('h-knob');
            const icon = document.getElementById('h-icon');
            const text = document.getElementById('h-text');
            
            if(isActive) {
                knob.style.left = '22px';
                icon.innerText = '🟢';
                text.innerText = 'Sẵn sàng (Tự giải hCaptcha)';
                text.style.color = '#4ade80';
            } else {
                knob.style.left = '2px';
                icon.innerText = '🔴';
                text.innerText = 'Đã tạm dừng';
                text.style.color = '#ef4444';
            }
        });
    });
})();
