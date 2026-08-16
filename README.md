// ==UserScript==
// @name         Hades Bypass v2 - Ultimate Edition
// @namespace    http://tampermonkey.net/
// @version      3.0
// @description  Bypass toàn diện: Tua thời gian, chống dừng tab, ép hiện captcha & thanh điều khiển Hades
// @author       Hades
// @match        https://work.ink/*
// @match        https://*.work.ink/*
// @match        *://*/*
// @run-at       document-start
// @grant        none
// ==/UserScript==

(function() {
    'use strict';

    // 1. TUA NHANH THỜI GIAN
    const originalSetInterval = window.setInterval;
    const originalSetTimeout = window.setTimeout;
    window.setInterval = (cb, d, ...a) => originalSetInterval(cb, d / 50, ...a);
    window.setTimeout = (cb, d, ...a) => originalSetTimeout(cb, d / 50, ...a);

    // 2. CHỐNG DỪNG KHI CHUYỂN TAB
    Object.defineProperty(document, 'hidden', { value: false, writable: true });
    Object.defineProperty(document, 'visibilityState', { value: 'visible', writable: true });
    window.addEventListener('blur', (e) => e.stopImmediatePropagation(), true);

    // 3. XỬ LÝ GIAO DIỆN HADES V2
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
                    <div id="h-text" style="font-size:14px; color:#4ade80; font-weight:bold;">Đang kích hoạt</div>
                </div>
            </div>
            <div id="h-switch" style="width:40px; height:20px; background:#22c55e; border-radius:10px; position:relative; cursor:pointer;">
                <div id="h-knob" style="width:16px; height:16px; background:white; border-radius:50%; position:absolute; top:2px; left:22px; transition:0.3s;"></div>
            </div>
        `;
        document.body.appendChild(ui);

        // 4. ÉP HIỆN CAPTCHA
        setInterval(() => {
            document.querySelectorAll('iframe').forEach(f => {
                if(f.style.display === 'none') { f.style.display = 'block'; f.style.visibility = 'visible'; }
            });
        }, 1000);

        // Nút Bật/Tắt
        ui.querySelector('#h-switch').addEventListener('click', () => {
            isActive = !isActive;
            const knob = document.getElementById('h-knob');
            const icon = document.getElementById('h-icon');
            const text = document.getElementById('h-text');
            
            if(isActive) {
                knob.style.left = '22px';
                icon.innerText = '🟢';
                text.innerText = 'Đang kích hoạt';
                text.style.color = '#4ade80';
            } else {
                knob.style.left = '2px';
                icon.innerText = '🔴';
                text.innerText = 'Đang tạm dừng';
                text.style.color = '#ef4444';
            }
        });
    });
})();
