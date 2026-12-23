(() => {
    const context = SillyTavern.getContext();
    const { eventSource, event_types } = context;
    const AudioCtx = window.AudioContext || window.webkitAudioContext;
    if (!AudioCtx) return;

    const CFG_KEY = 'tt_lite_chime_cfg_v2';
    const DB_NAME = 'tt_lite_chime_db';
    const STORE_NAME = 'sounds';
    const MAX_FILE_BYTES = 2 * 1024 * 1024; // 限制 2MB，防止误传整首歌占内存

    const DEFAULT_CFG = {
        enabled: true,
        volume: 0.7,
        preset: 'dingdong',
        errorEnabled: true,
        errorPreset: 'soft',
        customOkName: '',
        customErrName: '',
    };

    function loadCfg() {
        try {
            return { ...DEFAULT_CFG, ...JSON.parse(localStorage.getItem(CFG_KEY) || '{}') };
        } catch {
            return { ...DEFAULT_CFG };
        }
    }

    let cfg = loadCfg();
    const saveCfg = () => {
        try { localStorage.setItem(CFG_KEY, JSON.stringify(cfg)); } catch {}
    };

    // ---------- 极简 IndexedDB（仅在上传/播放自定义音时读写，平时零内存） ----------
    function openDB() {
        return new Promise((resolve, reject) => {
            const req = indexedDB.open(DB_NAME, 1);
            req.onupgradeneeded = () => {
                if (!req.result.objectStoreNames.contains(STORE_NAME)) {
                    req.result.createObjectStore(STORE_NAME);
                }
            };
            req.onsuccess = () => resolve(req.result);
            req.onerror = () => reject(req.error);
        });
    }

    async function dbSet(key, arrayBuffer) {
        const db = await openDB();
        return new Promise((resolve, reject) => {
            const tx = db.transaction(STORE_NAME, 'readwrite');
            tx.objectStore(STORE_NAME).put(arrayBuffer, key);
            tx.oncomplete = () => { db.close(); resolve(); };
            tx.onerror = () => { db.close(); reject(tx.error); };
        });
    }

    async function dbGet(key) {
        const db = await openDB();
        return new Promise((resolve, reject) => {
            const tx = db.transaction(STORE_NAME, 'readonly');
            const req = tx.objectStore(STORE_NAME).get(key);
            req.onsuccess = () => { db.close(); resolve(req.result || null); };
            req.onerror = () => { db.close(); reject(req.error); };
        });
    }

    async function dbDel(key) {
        const db = await openDB();
        return new Promise((resolve, reject) => {
            const tx = db.transaction(STORE_NAME, 'readwrite');
            tx.objectStore(STORE_NAME).delete(key);
            tx.oncomplete = () => { db.close(); resolve(); };
            tx.onerror = () => { db.close(); reject(tx.error); };
        });
    }

    // ---------- 音频引擎 ----------
    let ctx = null;
    let suspendTimer = 0;

    function getCtx() {
        if (!ctx) ctx = new AudioCtx();
        return ctx;
    }

    function scheduleSuspend(delayMs = 800) {
        clearTimeout(suspendTimer);
        suspendTimer = setTimeout(() => {
            if (ctx && ctx.state === 'running') ctx.suspend().catch(() => {});
        }, delayMs);
    }

    function armUnlock() {
        const unlock = () => {
            const c = getCtx();
            if (c.state !== 'running') {
                c.resume().then(() => scheduleSuspend(300)).catch(() => {});
            }
        };
        document.addEventListener('touchstart', unlock, { once: true, passive: true });
        document.addEventListener('pointerdown', unlock, { once: true, passive: true });
    }

    function playTone(c, freq, start, duration, baseVol, type = 'sine', attack = 0.015) {
        const vol = Math.max(0.0002, baseVol * cfg.volume);
        const osc = c.createOscillator();
        const gain = c.createGain();
        osc.type = type;
        osc.frequency.setValueAtTime(freq, start);
        gain.gain.setValueAtTime(0.0001, start);
        gain.gain.exponentialRampToValueAtTime(vol, start + attack);
        gain.gain.exponentialRampToValueAtTime(0.0001, start + duration);
        osc.connect(gain);
        gain.connect(c.destination);
        osc.onended = () => { osc.disconnect(); gain.disconnect(); };
        osc.start(start);
        osc.stop(start + duration + 0.02);
    }

    // 内置完成音效
    const OK_PRESETS = {
        dingdong(c, now) {
            playTone(c, 880, now, 0.28, 0.28, 'sine');
            playTone(c, 1174.66, now + 0.11, 0.30, 0.28, 'sine');
        },
        bell(c, now) {
            playTone(c, 1046.5, now, 0.45, 0.28, 'sine');
            playTone(c, 2093, now, 0.22, 0.07, 'sine');
        },
        marimba(c, now) {
            playTone(c, 523.25, now, 0.18, 0.30, 'triangle');
            playTone(c, 659.25, now + 0.09, 0.18, 0.30, 'triangle');
            playTone(c, 783.99, now + 0.18, 0.28, 0.30, 'triangle');
        },
        chord(c, now) {
            [523.25, 659.25, 783.99].forEach(f => playTone(c, f, now, 0.45, 0.15, 'sine'));
        },
        bubble(c, now) {
            const vol = Math.max(0.0002, 0.30 * cfg.volume);
            const osc = c.createOscillator();
            const gain = c.createGain();
            osc.type = 'sine';
            osc.frequency.setValueAtTime(360, now);
            osc.frequency.exponentialRampToValueAtTime(920, now + 0.14);
            gain.gain.setValueAtTime(0.0001, now);
            gain.gain.exponentialRampToValueAtTime(vol, now + 0.02);
            gain.gain.exponentialRampToValueAtTime(0.0001, now + 0.16);
            osc.connect(gain);
            gain.connect(c.destination);
            osc.onended = () => { osc.disconnect(); gain.disconnect(); };
            osc.start(now);
            osc.stop(now + 0.17);
        },
    };

    // 内置柔和报错音效（纯中低音，不尖锐）
    const ERR_PRESETS = {
        soft(c, now) {
            playTone(c, 349.23, now, 0.24, 0.25, 'sine', 0.025);
            playTone(c, 277.18, now + 0.16, 0.34, 0.22, 'sine', 0.025);
        },
        wood(c, now) {
            playTone(c, 293.66, now, 0.18, 0.26, 'sine', 0.02);
            playTone(c, 220.00, now + 0.15, 0.28, 0.24, 'sine', 0.02);
        },
    };

    const OK_KEYS = Object.keys(OK_PRESETS);

    async function playCustomFromDB(dbKey) {
        const raw = await dbGet(dbKey);
        if (!raw) return false;
        const c = getCtx();
        if (c.state !== 'running') await c.resume();
        const audioBuf = await c.decodeAudioData(raw.slice(0));
        const src = c.createBufferSource();
        const gain = c.createGain();
        src.buffer = audioBuf;
        gain.gain.value = cfg.volume;
        src.connect(gain);
        gain.connect(c.destination);
        src.onended = () => {
            src.disconnect();
            gain.disconnect();
            scheduleSuspend(400);
        };
        clearTimeout(suspendTimer);
        src.start(0);
        return true;
    }

    async function playOkSound(isTest = false) {
        if (!isTest && !cfg.enabled) return;
        if (cfg.volume <= 0) return;
        try {
            if (cfg.preset === 'custom') {
                const played = await playCustomFromDB('ok');
                if (played) return;
            }
            const c = getCtx();
            if (c.state !== 'running') await c.resume();
            clearTimeout(suspendTimer);
            const key = cfg.preset === 'random'
                ? OK_KEYS[Math.floor(Math.random() * OK_KEYS.length)]
                : (OK_PRESETS[cfg.preset] ? cfg.preset : 'dingdong');
            OK_PRESETS[key](c, c.currentTime);
            scheduleSuspend(800);
        } catch {}
    }

    async function playErrSound(isTest = false) {
        if (!isTest && (!cfg.enabled || !cfg.errorEnabled)) return;
        if (cfg.volume <= 0) return;
        try {
            if (cfg.errorPreset === 'custom') {
                const played = await playCustomFromDB('err');
                if (played) return;
            }
            const c = getCtx();
            if (c.state !== 'running') await c.resume();
            clearTimeout(suspendTimer);
            const fn = ERR_PRESETS[cfg.errorPreset] || ERR_PRESETS.soft;
            fn(c, c.currentTime);
            scheduleSuspend(800);
        } catch {}
    }

    // ---------- 极简原生设置面板（零自定义 CSS，自动继承主题） ----------
    function mountSettingsUI() {
        if (document.getElementById('tt_lite_chime_settings')) return;
        const container = document.getElementById('extensions_settings2')
            || document.getElementById('extensions_settings');
        if (!container) return;

        const root = document.createElement('div');
        root.id = 'tt_lite_chime_settings';
        root.className = 'inline-drawer';
        root.innerHTML = `
            <div class="inline-drawer-toggle inline-drawer-header">
                <b>TT 极简提示音</b>
                <div class="inline-drawer-icon fa-solid fa-circle-chevron-down down"></div>
            </div>
            <div class="inline-drawer-content" style="display:none; padding:6px 0;">
                <label class="checkbox_label" style="margin-bottom:8px;">
                    <input type="checkbox" id="tt_chime_enabled">
                    <span>启用生成提示音</span>
                </label>

                <div style="display:flex; align-items:center; gap:8px; margin-bottom:10px;">
                    <span style="white-space:nowrap;">音量</span>
                    <input type="range" id="tt_chime_vol" min="0" max="100" step="5" style="flex:1;">
                    <span id="tt_chime_vol_txt" style="min-width:36px; text-align:right;"></span>
                </div>

                <div style="margin-bottom:4px; opacity:0.85;">生成完成提示音</div>
                <div style="display:flex; gap:6px; align-items:center; margin-bottom:6px;">
                    <select id="tt_chime_ok_sel" class="text_pole" style="flex:1; margin:0;">
                        <option value="dingdong">清脆叮咚</option>
                        <option value="bell">水滴单铃</option>
                        <option value="marimba">柔和木琴</option>
                        <option value="chord">温暖和弦</option>
                        <option value="bubble">气泡噗咚</option>
                        <option value="random">每次随机</option>
                        <option value="custom">自定义音频</option>
                    </select>
                    <button type="button" id="tt_chime_ok_test" class="menu_button" style="width:auto; white-space:nowrap;">试听</button>
                </div>
                <div style="display:flex; gap:6px; align-items:center; margin-bottom:12px;">
                    <button type="button" id="tt_chime_ok_up" class="menu_button" style="width:auto; white-space:nowrap;">上传完成音</button>
                    <button type="button" id="tt_chime_ok_clr" class="menu_button" style="width:auto; white-space:nowrap;">清除</button>
                    <span id="tt_chime_ok_name" style="font-size:0.85em; opacity:0.75; overflow:hidden; text-overflow:ellipsis; white-space:nowrap;"></span>
                    <input type="file" id="tt_chime_ok_file" accept="audio/*,.mp3,.m4a,.wav" style="display:none;">
                </div>

                <label class="checkbox_label" style="margin-bottom:6px;">
                    <input type="checkbox" id="tt_chime_err_enabled">
                    <span>生成报错时播放柔和提示音</span>
                </label>
                <div style="display:flex; gap:6px; align-items:center; margin-bottom:6px;">
                    <select id="tt_chime_err_sel" class="text_pole" style="flex:1; margin:0;">
                        <option value="soft">柔和低音（咚嘟）</option>
                        <option value="wood">低沉木响</option>
                        <option value="custom">自定义报错音</option>
                    </select>
                    <button type="button" id="tt_chime_err_test" class="menu_button" style="width:auto; white-space:nowrap;">试听</button>
                </div>
                <div style="display:flex; gap:6px; align-items:center;">
                    <button type="button" id="tt_chime_err_up" class="menu_button" style="width:auto; white-space:nowrap;">上传报错音</button>
                    <button type="button" id="tt_chime_err_clr" class="menu_button" style="width:auto; white-space:nowrap;">清除</button>
                    <span id="tt_chime_err_name" style="font-size:0.85em; opacity:0.75; overflow:hidden; text-overflow:ellipsis; white-space:nowrap;"></span>
                  <input type="file" id="tt_chime_err_file" accept="audio/*,.mp3,.m4a,.wav" style="display:none;">
                </div>
                <div style="margin-top:10px; font-size:0.8em; opacity:0.6; text-align:right;">制作者：凛 &amp; Gemini 4 neon</div>
            </div>
        `;
        container.appendChild(root);

        const $ = (id) => root.querySelector(`#${id}`);
        const notify = (msg) => (window.toastr ? window.toastr.info(msg) : console.log('[TTChime]', msg));

        // 初始化数值
        $('tt_chime_enabled').checked = cfg.enabled;
        $('tt_chime_vol').value = Math.round(cfg.volume * 100);
        $('tt_chime_vol_txt').textContent = `${Math.round(cfg.volume * 100)}%`;
        $('tt_chime_ok_sel').value = cfg.preset;
        $('tt_chime_ok_name').textContent = cfg.customOkName || '未上传';
        $('tt_chime_err_enabled').checked = cfg.errorEnabled;
        $('tt_chime_err_sel').value = cfg.errorPreset;
        $('tt_chime_err_name').textContent = cfg.customErrName || '未上传';

        // 绑定控件事件
        $('tt_chime_enabled').addEventListener('change', (e) => {
            cfg.enabled = e.target.checked;
            saveCfg();
        });
        $('tt_chime_vol').addEventListener('input', (e) => {
            cfg.volume = Number(e.target.value) / 100;
            $('tt_chime_vol_txt').textContent = `${e.target.value}%`;
            saveCfg();
        });
        $('tt_chime_ok_sel').addEventListener('change', (e) => {
            cfg.preset = e.target.value;
            saveCfg();
            playOkSound(true);
        });
        $('tt_chime_ok_test').addEventListener('click', () => playOkSound(true));

        $('tt_chime_err_enabled').addEventListener('change', (e) => {
            cfg.errorEnabled = e.target.checked;
            saveCfg();
        });
        $('tt_chime_err_sel').addEventListener('change', (e) => {
            cfg.errorPreset = e.target.value;
            saveCfg();
            playErrSound(true);
        });
        $('tt_chime_err_test').addEventListener('click', () => playErrSound(true));

        // 通用上传逻辑（支持校验格式与大小）
        function bindUpload(btnId, clrId, fileId, nameId, selId, dbKey, nameProp, presetProp, testFn) {
            $(btnId).addEventListener('click', () => $(fileId).click());
            $(fileId).addEventListener('change', async (e) => {
                const file = e.target.files && e.target.files[0];
                e.target.value = '';
                if (!file) return;
                if (file.size > MAX_FILE_BYTES) {
                    notify('音频文件请小于 2MB（建议 1~5 秒短音效）');
                    return;
                }
                try {
                    const buf = await file.arrayBuffer();
                    // 先试解码一次，确认 iOS 支持该音频格式（如 mp3/m4a/wav）
                    const c = getCtx();
                    await c.decodeAudioData(buf.slice(0));
                    await dbSet(dbKey, buf);
                    cfg[nameProp] = file.name;
                    cfg[presetProp] = 'custom';
                    saveCfg();
                    $(nameId).textContent = file.name;
                    $(selId).value = 'custom';
                    notify(`已导入：${file.name}`);
                    testFn(true);
                } catch {
                    notify('无法解码该音频，iOS 建议使用 .mp3 / .m4a / .wav 格式');
                }
            });
            $(clrId).addEventListener('click', async () => {
                await dbDel(dbKey);
                cfg[nameProp] = '';
                if (cfg[presetProp] === 'custom') {
                    cfg[presetProp] = dbKey === 'ok' ? 'dingdong' : 'soft';
                    $(selId).value = cfg[presetProp];
                }
                saveCfg();
                $(nameId).textContent = '未上传';
                notify('已清除自定义音频');
            });
        }

        bindUpload('tt_chime_ok_up', 'tt_chime_ok_clr', 'tt_chime_ok_file', 'tt_chime_ok_name', 'tt_chime_ok_sel', 'ok', 'customOkName', 'preset', playOkSound);
        bindUpload('tt_chime_err_up', 'tt_chime_err_clr', 'tt_chime_err_file', 'tt_chime_err_name', 'tt_chime_err_sel', 'err', 'customErrName', 'errorPreset', playErrSound);
    }

    // ---------- 生成状态监听 ----------
    let activeGen = false;
    let gotReply = false;
    let stoppedByUser = false;
    let errorCheckTimer = 0;

    armUnlock();
    document.addEventListener('visibilitychange', () => {
        if (document.visibilityState === 'visible') armUnlock();
    });

    if (event_types.APP_READY) {
        eventSource.on(event_types.APP_READY, mountSettingsUI);
    }
    // 兼容扩展后加载的情况
    setTimeout(mountSettingsUI, 800);

    eventSource.on(event_types.GENERATION_STARTED, (type, _options, dryRun) => {
        if (dryRun || type === 'quiet') return;
        clearTimeout(errorCheckTimer);
        activeGen = true;
        gotReply = false;
        stoppedByUser = false;
    });

    eventSource.on(event_types.GENERATION_STOPPED, () => {
        stoppedByUser = true;
        activeGen = false;
        clearTimeout(errorCheckTimer);
    });

    const onSuccess = () => {
        if (!activeGen) return;
        gotReply = true;
        activeGen = false;
        clearTimeout(errorCheckTimer);
        if (!stoppedByUser) playOkSound(false);
    };

    eventSource.on(event_types.MESSAGE_RECEIVED, onSuccess);
    if (event_types.IMPERSONATE_READY) {
        eventSource.on(event_types.IMPERSONATE_READY, onSuccess);
    }

    eventSource.on(event_types.GENERATION_ENDED, () => {
        if (!activeGen) return;
        clearTimeout(errorCheckTimer);
        errorCheckTimer = setTimeout(() => {
            if (activeGen && !gotReply && !stoppedByUser) {
                activeGen = false;
                playErrSound(false);
            }
        }, 350);
    });
})();
