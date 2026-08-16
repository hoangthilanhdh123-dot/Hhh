// ==UserScript==
// @name         Hades Bypass v2 - Work.ink
// @namespace    http://tampermonkey.net/
// @version      2.0
// @description  Tua nhanh thời gian chờ và hỗ trợ bypass work.ink tự động
// @author       Hades
// @match        https://work.ink/*
// @match        https://*.work.ink/*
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

    // --- 2. GIAO DIỆN THANH THÔNG BÁO HADES BYPASS V2 ---
    window.addEventListener('DOMContentLoaded', () => {
        // Tạo thanh thông báo ngang phong cách mobile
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
                    <span style="font-size: 14px; color: #4ade80; font-weight: bold;">Đang tăng tốc work.ink (50x)</span>
                </div>
            </div>
            <button id="hades-close" style="background: transparent; border: none; color: #94a3b8; font-size: 18px; cursor: pointer;">&times;</button>
        `;

        document.body.appendChild(banner);

        // Hiệu ứng trượt xuống
        setTimeout(() => {
            banner.style.transform = 'translateY(0)';
        }, 100);

        // Nút tắt thông báo
        document.getElementById('hades-close').addEventListener('click', () => {
            banner.style.transform = 'translateY(-100px)';
            setTimeout(() => banner.remove(), 500);
        });

        console.log("💀 Hades Bypass v2 đã kích hoạt trên trang Work.ink");
    });
})();
