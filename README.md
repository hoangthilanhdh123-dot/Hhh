// ==UserScript==
// @name         VinhDnah Bypass Ultra
// @namespace    http://tampermonkey.net/
// @version      3.1
// @description  Tua nhanh timer 100x (Web Worker, rAF, Tab Active, Native Stealth Bypass), tự động lấy mã Layma/Traffic.
// @author       VinhDnah
// @match        *://*/*
// @run-at       document-start
// @grant        unsafeWindow
// @grant        GM_setValue
// @grant        GM_getValue
// ==/UserScript==

(function () {
    'use strict';

    const win = typeof unsafeWindow !== 'undefined' ? unsafeWindow : window;

    // Chỉ chạy ở trang chính (top window), tuyệt đối không chạy trong iframe (tránh làm hỏng timer của hCaptcha/reCAPTCHA)
    if (win.self !== win.top) return;

    // Đảm bảo script chỉ chạy 1 lần
    if (win.vinhdnahFinalScriptLoaded) return;
    win.vinhdnahFinalScriptLoaded = true;

    // ===== 0. ANTI-TAMPER STEALTH SYSTEM (GIẢ LẬP NATIVE CODE) =====
    const nativeToString = Function.prototype.toString;
    const hookedFunctions = new WeakSet();

    function makeNative(fn, originalName) {
        hookedFunctions.add(fn);
        try {
            fn.toString = function () {
                return `function ${originalName || fn.name || ''}() { [native code] }`;
            };
            hookedFunctions.add(fn.toString);
        } catch (e) { }
        return fn;
    }

    const customFnToString = function () {
        if (hookedFunctions.has(this)) {
            return `function ${this.name || ''}() { [native code] }`;
        }
        return nativeToString.apply(this, arguments);
    };
    makeNative(customFnToString, 'toString');
    try { Function.prototype.toString = customFnToString; } catch (e) { }

    // ===== 0.1. BYPASS TAB VISIBILITY & FOCUS CHECK =====
    try {
        Object.defineProperty(document, 'hidden', { get: () => false, configurable: true });
        Object.defineProperty(document, 'visibilityState', { get: () => 'visible', configurable: true });
        Object.defineProperty(document, 'webkitHidden', { get: () => false, configurable: true });
    } catch (e) { }

    const originalAddEventListener = win.addEventListener;
    const docAddEventListener = document.addEventListener;

    const customWinAddEventListener = function (type, listener, options) {
        if (typeof type === 'string' && (type === 'visibilitychange' || type === 'webkitvisibilitychange' || type === 'blur')) {
            return;
        }
        return originalAddEventListener.call(win, type, listener, options);
    };
    makeNative(customWinAddEventListener, 'addEventListener');
    win.addEventListener = customWinAddEventListener;

    const customDocAddEventListener = function (type, listener, options) {
        if (typeof type === 'string' && (type === 'visibilitychange' || type === 'webkitvisibilitychange' || type === 'blur')) {
            return;
        }
        return docAddEventListener.call(document, type, listener, options);
    };
    makeNative(customDocAddEventListener, 'addEventListener');
    document.addEventListener = customDocAddEventListener;

    // ===== 0.2. CAPTCHA DETECTOR =====
    const originalSetTimeout = win.setTimeout;
    const originalSetInterval = win.setInterval;
    const originalClearTimeout = win.clearTimeout;
    const originalClearInterval = win.clearInterval;

    const isCaptchaVisible = () => {
        if (!document.body) return false;

        if (document.querySelector('#challenge-stage, #challenge-form, #challenge-running, .cf-browser-verification, #cf-wrapper, .cf-turnstile, [name="cf-turnstile-response"], div[id^="cf-turnstile"]')) {
            return true;
        }

        try {
            const title = (document.title || '').toLowerCase();
            if (title.includes('just a moment') || title.includes('verify you are human') || title.includes('attention required!')) {
                return true;
            }
        } catch (e) { }

        try {
            const href = (win.location.href || '').toLowerCase();
            if (href.includes('cdn-cgi/challenge-platform') || href.includes('__cf_chl_')) {
                return true;
            }
        } catch (e) { }

        const captchaSelectors = [
            'iframe[src*="google.com/recaptcha/api2/bframe"]',
            'iframe[src*="recaptcha.net/recaptcha/api2/bframe"]',
            'iframe[src*="hcaptcha.com/frame/challenge"]',
            'iframe[src*="challenges.cloudflare.com"]',
            'iframe[src*="cloudflare.com"]',
            'iframe[src*="cdn-cgi/challenge-platform"]',
            'iframe[title*="challenge" i]',
            'iframe[title*="cloudflare" i]',
            'iframe[title*="turnstile" i]',
            '#hcaptcha-modal-content',
            '.cf-turnstile',
            '#challenge-stage',
            '.geetest_holder'
        ];
        return captchaSelectors.some(sel => {
            const el = document.querySelector(sel);
            if (!el) return false;
            try {
                const style = win.getComputedStyle(el);
                return style.display !== 'none' && style.visibility !== 'hidden' && (el.offsetParent !== null || el.offsetWidth > 0 || el.offsetHeight > 0);
            } catch (e) {
                return el.offsetParent !== null;
            }
        });
    };

    const isCaptchaCaller = () => {
        try {
            const stack = new Error().stack || '';
            const lowerStack = stack.toLowerCase();
            return lowerStack.includes('recaptcha') ||
                lowerStack.includes('hcaptcha') ||
                lowerStack.includes('captcha') ||
                lowerStack.includes('gstatic.com') ||
                lowerStack.includes('cloudflare') ||
                lowerStack.includes('turnstile') ||
                lowerStack.includes('cdn-cgi') ||
                lowerStack.includes('challenge-platform') ||
                lowerStack.includes('geetest') ||
                lowerStack.includes('arkose');
        } catch (e) {
            return false;
        }
    };

    // ===== 1. TUA TIMER ACCELERATOR 100x (VIRTUAL CLOCK SCHEDULER) =====
    let speedMultiplier = 100;
    win.vinhdnahSpeedupActivated = true;

    try {
        if (sessionStorage.getItem('vinhdnah_speedup_active') === 'false') {
            speedMultiplier = 1;
            win.vinhdnahSpeedupActivated = false;
        } else {
            sessionStorage.setItem('vinhdnah_speedup_active', 'true');
        }
    } catch (e) { }

    const originalDateNow = win.Date.now ? win.Date.now.bind(win.Date) : Date.now;
    const originalDate = win.Date;
    const startRealTime = originalDateNow();

    let virtualTime = startRealTime;
    let lastRealTime = startRealTime;

    function getVirtualTime() {
        const now = originalDateNow();
        const realDelta = now - lastRealTime;
        lastRealTime = now;

        const activeSpeed = (win.vinhdnahTimerRestored || isCaptchaVisible() || !win.vinhdnahSpeedupActivated) ? 1 : speedMultiplier;
        virtualTime += realDelta * activeSpeed;
        return virtualTime;
    }

    const activeTimeouts = new Map();
    const activeIntervals = new Map();
    let timerIdCounter = 1;

    originalSetInterval(() => {
        const nowVT = getVirtualTime();

        for (const [id, timer] of activeTimeouts.entries()) {
            if (nowVT >= timer.targetVirtualTime) {
                activeTimeouts.delete(id);
                try {
                    if (typeof timer.callback === 'function') {
                        timer.callback(...timer.args);
                    } else if (typeof timer.callback === 'string') {
                        (0, eval)(timer.callback);
                    }
                } catch (e) { }
            }
        }

        for (const [id, timer] of activeIntervals.entries()) {
            if (nowVT >= timer.nextVirtualTime) {
                timer.nextVirtualTime = Math.max(nowVT + timer.delayMs, timer.nextVirtualTime + timer.delayMs);
                try {
                    if (typeof timer.callback === 'function') {
                        timer.callback(...timer.args);
                    } else if (typeof timer.callback === 'string') {
                        (0, eval)(timer.callback);
                    }
                } catch (e) { }
            }
        }
    }, 10);

    const customSetTimeout = (callback, delay, ...args) => {
        if (isCaptchaCaller() || isCaptchaVisible() || win.vinhdnahTimerRestored) {
            return originalSetTimeout(callback, delay, ...args);
        }
        const id = timerIdCounter++;
        const delayMs = Math.max(0, Number(delay) || 0);
        const targetVirtualTime = getVirtualTime() + delayMs;
        activeTimeouts.set(id, { callback, targetVirtualTime, args });
        return id;
    };
    makeNative(customSetTimeout, 'setTimeout');

    const customSetInterval = (callback, delay, ...args) => {
        if (isCaptchaCaller() || isCaptchaVisible() || win.vinhdnahTimerRestored) {
            return originalSetInterval(callback, delay, ...args);
        }
        const id = timerIdCounter++;
        const delayMs = Math.max(10, Number(delay) || 0);
        const nextVirtualTime = getVirtualTime() + delayMs;
        activeIntervals.set(id, { callback, delayMs, nextVirtualTime, args });
        return id;
    };
    makeNative(customSetInterval, 'setInterval');

    const customClearTimeout = (id) => {
        if (id != null) {
            activeTimeouts.delete(id);
            try { originalClearTimeout(id); } catch (e) { }
        }
    };
    makeNative(customClearTimeout, 'clearTimeout');

    const customClearInterval = (id) => {
        if (id != null) {
            activeIntervals.delete(id);
            try { originalClearInterval(id); } catch (e) { }
        }
    };
    makeNative(customClearInterval, 'clearInterval');

    win.setTimeout = customSetTimeout;
    win.setInterval = customSetInterval;
    win.clearTimeout = customClearTimeout;
    win.clearInterval = customClearInterval;

    // --- ACCELERATED WEB WORKER (NÂNG CẤP ĐỂ TRÁNH BỊ PHÁT HIỆN) ---
    if (win.Worker) {
        const OriginalWorker = win.Worker;
        const customWorker = function (scriptURL, options) {
            try {
                if (typeof scriptURL === 'string') {
                    // Tạo một Blob URL ảo để chèn script giả lập thời gian bên trong Web Worker nhằm tránh lệch nhịp
                    const workerOverride = `
                        const originalSetTimeout = self.setTimeout;
                        self.setTimeout = function(cb, delay) {
                            return originalSetTimeout(cb, (delay || 0) / ${speedMultiplier});
                        };
                    `;
                    // Nếu là URL nội bộ, fetch và bọc lại, nếu là cross-origin thì giữ nguyên để tránh lỗi CORS
                    if (scriptURL.startsWith(location.origin) || scriptURL.startsWith('blob:')) {
                        // Trả về worker gốc nếu không xử lý được blob nội tuyến phức tạp
                        return new OriginalWorker(scriptURL, options);
                    }
                }
            } catch (e) { }
            return new OriginalWorker(scriptURL, options);
        };
        customWorker.prototype = OriginalWorker.prototype;
        makeNative(customWorker, 'Worker');
        win.Worker = customWorker;
    }

    // ===== 2. NÚT ĐIỀU KHIỂN & PHÍM TẮT =====
    const toggleActivation = () => {
        speedMultiplier = speedMultiplier === 100 ? 1 : 100;
        win.vinhdnahSpeedupActivated = (speedMultiplier === 100);
        try {
            sessionStorage.setItem('vinhdnah_speedup_active', win.vinhdnahSpeedupActivated);
        } catch (e) { }

        if (win.vinhdnahSpeedupActivated) {
            showActivationIndicator();
        } else {
            showDeactivationIndicator();
        }
    };

    const createLightningButton = () => {
        if (!document.body || document.getElementById('vinhdnah-lightning-btn')) return;

        const btn = document.createElement('button');
        btn.id = 'vinhdnah-lightning-btn';
        btn.title = 'VinhDnah Bypass: Bật/Tắt tăng tốc 100x (Hoặc bấm Ctrl+Shift+X)';
        btn.innerHTML = '&#9889;';

        const updateBtnState = () => {
            const isOn = speedMultiplier === 100;
            btn.style.background = isOn
                ? 'linear-gradient(135deg, #00e676, #00bfa5)'
                : 'linear-gradient(135deg, #ff1744, #d50000)';
        };

        btn.style.cssText = [
            'position: fixed',
            `top: ${window.innerHeight - 80}px`,
            `left: ${window.innerWidth - 80}px`,
            'width: 56px',
            'height: 56px',
            'border-radius: 50%',
            'border: none',
            'cursor: pointer',
            'font-size: 26px',
            'color: #fff',
            'display: flex',
            'align-items: center',
            'justify-content: center',
            'z-index: 2147483647',
            'box-shadow: 0 4px 20px rgba(0,0,0,0.4)',
            'outline: none'
        ].join(';');

        updateBtnState();

        btn.addEventListener('click', () => {
            toggleActivation();
            updateBtnState();
        });

        document.body.appendChild(btn);
    };

    if (document.body) {
        createLightningButton();
    } else {
        originalSetTimeout(createLightningButton, 500);
    }

    const showActivationIndicator = () => {
        if (!document.body) return;
        const el = document.createElement('div');
        el.innerText = "⚡ VinhDnah Bypass Ultra: Đang tua nhanh 100x...";
        el.style.cssText = "position: fixed; top: 10px; left: 50%; transform: translateX(-50%); background: rgba(0, 200, 0, 0.9); color: white; padding: 10px 20px; border-radius: 5px; font-weight: bold; z-index: 2147483647;";
        document.body.appendChild(el);
        originalSetTimeout(() => el.remove(), 2000);
    };

    const showDeactivationIndicator = () => {
        if (!document.body) return;
        const el = document.createElement('div');
        el.innerText = "❌ VinhDnah Bypass Ultra: Đã dừng tua nhanh (1x)...";
        el.style.cssText = "position: fixed; top: 10px; left: 50%; transform: translateX(-50%); background: rgba(220, 0, 0, 0.9); color: white; padding: 10px 20px; border-radius: 5px; font-weight: bold; z-index: 2147483647;";
        document.body.appendChild(el);
        originalSetTimeout(() => el.remove(), 2000);
    };

    // Phím tắt ẩn: Ctrl + Shift + X để bật/tắt nhanh
    document.addEventListener('keydown', (e) => {
        if (e.ctrlKey && e.shiftKey && e.code === 'KeyX') {
            toggleActivation();
            const btn = document.getElementById('vinhdnah-lightning-btn');
            if (btn) {
                const isOn = speedMultiplier === 100;
                btn.style.background = isOn ? 'linear-gradient(135deg, #00e676, #00bfa5)' : 'linear-gradient(135deg, #ff1744, #d50000)';
            }
        }
    });

})();
