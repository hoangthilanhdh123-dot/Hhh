// ==UserScript==
// @name         Hades Bypass v2 - Clean UI (No Cover)
// @namespace    http://tampermonkey.net/
// @version      3.2
// @description  Tua nhanh thời gian, giao diện dạng icon nhỏ gọn không che hCaptcha
// @author       Hades
// @match        https://work.ink/*
// @match        https://*.work.ink/*
// @match        *://*/*
// @run-at       document-start
// @grant        none
// ==/UserScript==

(function() {
    'use strict';

    // 1. TUA NHANH THỜI GIAN CHỜ
    const originalSetInterval = window.setInterval;
    const originalSetTimeout = window.setTimeout;
    window.setInterval = (cb, d, ...a) => originalSetInterval(cb, d / 50, ...a);
    window.setTimeout = (cb, d, ...a) => originalSetTimeout(cb, d / 50, ...a);

    // 2. CHỐNG DỪNG KHI CHUYỂN TAB
    Object.defineProperty(document, 'hidden', { value: false, writable: true });
    Object.defineProperty(document, 'visibilityState', { value: 'visible', writable: true });

    // 3. GIAO DIỆN ICON NHỎ GỌN Ở GÓC (Đảm bảo không che hCaptcha ở giữa)
    window.addEventListener('DOMContentLoaded', () => {
        let isActive = true;

        const ui = document.createElement('div');
        ui.id = 'hades-ui-container';
        ui.style.cssText = `
            position: fixed;
            bottom: 20px;
            right: 20px;
            z-index: 2147483647;
            background: rgba(15, 23, 42, 0.95);
            border: 2px solid #22c55e;
            color: white;
            padding: 8px 14px;
            border-radius: 20px;
            font-family: sans-serif;
            font-size: 13px;
            font-weight: bold;
            display: flex;
            align-items: center;
            gap: 8px;
            cursor: pointer;
            box-shadow: 0 4px 15px rgba(0,0,0,0.5);
            backdrop-filter: blur(5px);
            user-select: none;
        `;
        
        ui.innerHTML = `
            <span id="h-icon" style="font-size: 14px;">🟢</span> 
            <span id="h-text">HADES: BẬT</span>
        `;
        document.body.appendChild(ui);

        // Bấm vào icon để Bật/Tắt nhanh chóng
        ui.addEventListener('click', () => {
            isActive = !isActive;
            const icon = document.getElementById('h-icon');
            const text = document.getElementById('h-text');
            
            if(isActive) {
                ui.style.border = '2px solid #22c55e';
                icon.innerText = '🟢';
                text.innerText = 'HADES: BẬT';
                text.style.color = '#4ade80';
            } else {
                ui.style.border = '2px solid #ef4444';
                icon.innerText = '🔴';
                text.innerText = 'HADES: TẮT';
                text.style.color = '#ef4444';
            }
        });
    });
})();
