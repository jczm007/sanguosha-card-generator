<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <title>三国杀武将牌生成器 · 经典版</title>
    <style>
        :root {
            --bg: #1e1e28;
            --panel-bg: #252535;
            --text: #e0d5c1;
            --text-secondary: #b0a590;
            --accent: #c8a34e;
            --border: #3a3040;
            --input-bg: #1a1a28;
            --input-border: #4a3a50;
            --btn-primary: #c8a34e;
            --btn-hover: #d4b35f;
            --btn-text: #1a1a2e;
            --wei: #3b7ec7;
            --shu: #c7443b;
            --wu: #4a9e5c;
            --qun: #8b5cb8;
            --shen: #d4a843;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            font-family: 'PingFang SC', 'Microsoft YaHei', 'Noto Sans SC', sans-serif;
            background: var(--bg);
            color: var(--text);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: flex-start;
            padding: 12px;
        }

        .app-container {
            display: flex;
            gap: 20px;
            max-width: 1300px;
            width: 100%;
            flex-wrap: wrap;
            justify-content: center;
            align-items: flex-start;
        }

        .panel {
            background: var(--panel-bg);
            border-radius: 20px;
            border: 1px solid var(--border);
            box-shadow: 0 20px 50px rgba(0, 0, 0, 0.4);
            padding: 20px 18px;
        }

        .form-panel {
            flex: 1 1 380px;
            max-width: 480px;
            min-width: 320px;
            display: flex;
            flex-direction: column;
            gap: 16px;
        }

        .form-panel h1 {
            font-size: 1.5em;
            text-align: center;
            color: var(--accent);
            letter-spacing: 3px;
            font-weight: 700;
            text-shadow: 0 0 30px rgba(200, 163, 78, 0.3);
        }

        .section-title {
            font-size: 0.8em;
            letter-spacing: 2px;
            color: var(--accent);
            font-weight: 600;
            border-left: 3px solid var(--accent);
            padding-left: 10px;
            margin-bottom: 2px;
        }

        .input-group {
            display: flex;
            flex-direction: column;
            gap: 4px;
        }
        .input-group label {
            font-size: 0.85em;
            color: var(--text-secondary);
            letter-spacing: 1px;
        }
        .input-group input {
            background: var(--input-bg);
            border: 2px solid var(--input-border);
            border-radius: 8px;
            padding: 10px 14px;
            color: var(--text);
            font-size: 0.95em;
            font-family: inherit;
            transition: all 0.3s;
            outline: none;
            -webkit-appearance: none;
        }
        .input-group input:focus {
            border-color: var(--accent);
            box-shadow: 0 0 15px rgba(200, 163, 78, 0.15);
        }

        .row {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }
        .row .input-group {
            flex: 1;
            min-width: 100px;
        }

        .faction-selector {
            display: flex;
            gap: 6px;
            flex-wrap: wrap;
        }
        .faction-btn {
            flex: 1;
            min-width: 44px;
            padding: 10px 4px;
            border-radius: 8px;
            border: 2px solid transparent;
            cursor: pointer;
            font-weight: 700;
            font-size: 0.9em;
            letter-spacing: 1px;
            text-align: center;
            transition: all 0.3s;
            color: #fff;
            background: var(--input-bg);
            font-family: inherit;
            user-select: none;
        }
        .faction-btn.wei {
            border-color: #3b7ec7;
            color: #6aafef;
        }
        .faction-btn.wei.active {
            background: #3b7ec7;
            color: #fff;
            box-shadow: 0 0 20px rgba(59, 126, 199, 0.5);
        }
        .faction-btn.shu {
            border-color: #c7443b;
            color: #e87060;
        }
        .faction-btn.shu.active {
            background: #c7443b;
            color: #fff;
            box-shadow: 0 0 20px rgba(199, 68, 59, 0.5);
        }
        .faction-btn.wu {
            border-color: #4a9e5c;
            color: #6cc77e;
        }
        .faction-btn.wu.active {
            background: #4a9e5c;
            color: #fff;
            box-shadow: 0 0 20px rgba(74, 158, 92, 0.5);
        }
        .faction-btn.qun {
            border-color: #8b5cb8;
            color: #b080d8;
        }
        .faction-btn.qun.active {
            background: #8b5cb8;
            color: #fff;
            box-shadow: 0 0 20px rgba(139, 92, 184, 0.5);
        }
        .faction-btn.shen {
            border-color: #d4a843;
            color: #e8c460;
        }
        .faction-btn.shen.active {
            background: #d4a843;
            color: #1a1a2e;
            box-shadow: 0 0 25px rgba(212, 168, 67, 0.6);
        }

        .hp-selector {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 16px;
            background: #1f1218;
            border-radius: 30px;
            padding: 12px 20px;
            border: 2px solid #3a1a20;
            user-select: none;
        }
        .hp-btn-round {
            width: 44px;
            height: 44px;
            border-radius: 50%;
            border: 2px solid #5a2a30;
            cursor: pointer;
            font-size: 1.5em;
            font-weight: 700;
            transition: all 0.25s;
            background: #2a1018;
            color: #e87060;
            display: flex;
            align-items: center;
            justify-content: center;
            font-family: inherit;
        }
        .hp-btn-round:hover:not(:disabled) {
            background: #3d1a24;
            border-color: #c7443b;
            box-shadow: 0 0 15px rgba(199, 68, 59, 0.4);
        }
        .hp-btn-round:disabled {
            opacity: 0.3;
            cursor: not-allowed;
        }
        .hp-display {
            display: flex;
            flex-direction: column;
            align-items: center;
        }
        .hp-display .hp-value {
            font-size: 2.6em;
            font-weight: 900;
            color: #ff6b5b;
            text-shadow: 0 0 30px rgba(255, 107, 91, 0.5);
            line-height: 1;
        }
        .hp-display .hp-label {
            font-size: 0.65em;
            color: #a07070;
            letter-spacing: 2px;
        }

        /* 图片上传区域 */
        .upload-area {
            display: flex;
            align-items: center;
            justify-content: center;
            border: 2px dashed var(--input-border);
            border-radius: 12px;
            padding: 16px;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s;
            background: var(--input-bg);
            position: relative;
            min-height: 80px;
            -webkit-tap-highlight-color: transparent;
            user-select: none;
        }
        .upload-area:active {
            background: #1f1f30;
        }
        .upload-area.has-image {
            border-style: solid;
            border-color: #4a9e5c;
            padding: 6px;
        }
        .upload-placeholder {
            color: var(--text-secondary);
            font-size: 0.85em;
            pointer-events: none;
        }
        .upload-placeholder .icon {
            font-size: 1.8em;
            display: block;
            margin-bottom: 4px;
        }
        .remove-img-btn {
            position: absolute;
            top: 8px;
            right: 8px;
            background: #c0392b;
            color: #fff;
            border: none;
            border-radius: 50%;
            width: 26px;
            height: 26px;
            cursor: pointer;
            font-size: 0.85em;
            z-index: 5;
            display: none;
            align-items: center;
            justify-content: center;
        }
        .remove-img-btn:hover {
            background: #e74c3c;
        }
        .upload-area.has-image .remove-img-btn {
            display: flex;
        }

        .skills-container {
            display: flex;
            flex-direction: column;
            gap: 10px;
        }
        .skill-card {
            background: var(--input-bg);
            border: 1px solid var(--border);
            border-radius: 10px;
            padding: 12px;
        }
        .skill-card .skill-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 6px;
        }
        .skill-card .skill-number {
            font-weight: 700;
            color: var(--accent);
            font-size: 0.8em;
        }
        .skill-card .remove-skill-btn {
            background: transparent;
            border: 1px solid #5a3040;
            color: #c0392b;
            cursor: pointer;
            border-radius: 50%;
            width: 24px;
            height: 24px;
            font-size: 0.8em;
            transition: all 0.3s;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        .skill-card .remove-skill-btn:hover {
            background: #c0392b;
            color: #fff;
        }
        .skill-card .skill-row {
            display: flex;
            gap: 6px;
            flex-wrap: wrap;
        }
        .skill-card .skill-row input {
            flex: 1;
            min-width: 80px;
            background: #12121f;
            border: 1px solid #3a3045;
            border-radius: 6px;
            padding: 8px 10px;
            color: var(--text);
            font-family: inherit;
            font-size: 0.85em;
            outline: none;
            -webkit-appearance: none;
        }
        .skill-card .skill-row input.skill-name-input {
            max-width: 110px;
            font-weight: 600;
        }

        .add-skill-btn {
            background: transparent;
            border: 1px dashed #5a4a60;
            color: var(--text-secondary);
            padding: 10px;
            border-radius: 8px;
            cursor: pointer;
            font-size: 0.85em;
            letter-spacing: 2px;
            transition: all 0.3s;
            font-family: inherit;
            text-align: center;
            user-select: none;
        }
        .add-skill-btn:active {
            background: rgba(200, 163, 78, 0.05);
        }

        .btn-row {
            display: flex;
            gap: 8px;
            flex-wrap: wrap;
        }
        .btn {
            flex: 1;
            min-width: 90px;
            padding: 12px 16px;
            border-radius: 10px;
            border: none;
            cursor: pointer;
            font-weight: 700;
            font-size: 0.9em;
            letter-spacing: 1px;
            transition: all 0.3s;
            font-family: inherit;
            user-select: none;
            -webkit-tap-highlight-color: transparent;
        }
        .btn:active {
            transform: scale(0.96);
        }
        .btn-primary {
            background: var(--btn-primary);
            color: var(--btn-text);
        }
        .btn-primary:hover {
            background: var(--btn-hover);
        }
        .btn-export {
            background: #2e7d32;
            color: #fff;
        }
        .btn-export:hover {
            background: #388e3c;
        }
        .btn-secondary {
            background: transparent;
            border: 2px solid var(--accent);
            color: var(--accent);
        }

        .preview-panel {
            flex: 0 0 auto;
            position: sticky;
            top: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 12px;
            padding: 20px;
        }
        .preview-panel h2 {
            font-size: 0.9em;
            letter-spacing: 2px;
            color: var(--text-secondary);
            font-weight: 500;
        }
        .canvas-wrapper {
            border-radius: 14px;
            overflow: hidden;
            box-shadow: 0 25px 60px rgba(0, 0, 0, 0.5);
            line-height: 0;
            max-width: 100%;
        }
        canvas {
            display: block;
            width: 100%;
            height: auto;
        }

        /* 导出预览弹窗 */
        .export-modal {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.85);
            z-index: 1000;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 20px;
            animation: fadeIn 0.3s ease;
        }
        .export-modal img {
            max-width: 90%;
            max-height: 70vh;
            border-radius: 12px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.5);
        }
        .export-modal .hint {
            color: #fff;
            margin-top: 20px;
            font-size: 1em;
            text-align: center;
            background: rgba(255,255,255,0.15);
            padding: 12px 24px;
            border-radius: 30px;
            letter-spacing: 1px;
        }
        .export-modal .close-btn {
            position: absolute;
            top: 20px;
            right: 20px;
            background: rgba(255,255,255,0.2);
            border: none;
            color: #fff;
            font-size: 1.5em;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .toast {
            position: fixed;
            top: 20px;
            left: 50%;
            transform: translateX(-50%);
            background: #2e7d32;
            color: #fff;
            padding: 12px 24px;
            border-radius: 24px;
            font-weight: 600;
            z-index: 999;
            pointer-events: none;
            animation: toastIn 0.4s ease, toastOut 0.4s ease 2s forwards;
        }
        @keyframes toastIn {
            from { opacity: 0; transform: translateX(-50%) translateY(-30px); }
            to { opacity: 1; transform: translateX(-50%) translateY(0); }
        }
        @keyframes toastOut {
            from { opacity: 1; }
            to { opacity: 0; transform: translateX(-50%) translateY(-20px); }
        }

        @media (max-width: 900px) {
            .app-container {
                flex-direction: column;
                align-items: center;
            }
            .preview-panel {
                position: relative;
                top: 0;
                width: 100%;
                max-width: 400px;
            }
            .canvas-wrapper {
                width: 100%;
            }
        }
    </style>
</head>
<body>
    <div class="app-container">
        <div class="panel form-panel">
            <h1>🏯 三国杀武将牌</h1>
            <div class="section-title">📋 基本信息</div>
            <div class="row">
                <div class="input-group">
                    <label>武将名</label>
                    <input type="text" id="warlordName" placeholder="例：诸葛亮" maxlength="12">
                </div>
                <div class="input-group">
                    <label>称号</label>
                    <input type="text" id="titleName" placeholder="例：卧龙" maxlength="10">
                </div>
            </div>
            <div class="input-group">
                <label>设计者</label>
                <input type="text" id="designer" placeholder="例：佚名" maxlength="16">
            </div>

            <div class="section-title">🏴 阵营</div>
            <div class="faction-selector" id="factionSelector">
                <button class="faction-btn wei active" data-faction="wei">魏</button>
                <button class="faction-btn shu" data-faction="shu">蜀</button>
                <button class="faction-btn wu" data-faction="wu">吴</button>
                <button class="faction-btn qun" data-faction="qun">群</button>
                <button class="faction-btn shen" data-faction="shen">神</button>
            </div>

            <div class="section-title">❤️ 体力上限</div>
            <div class="hp-selector">
                <button class="hp-btn-round" id="hpMinusBtn">−</button>
                <div class="hp-display">
                    <span class="hp-value" id="hpValueText">3</span>
                    <span class="hp-label">体力</span>
                </div>
                <button class="hp-btn-round" id="hpPlusBtn">+</button>
            </div>

            <div class="section-title">🖼️ 武将插画</div>
            <div class="upload-area" id="uploadArea">
                <div class="upload-placeholder" id="uploadPlaceholder">
                    <span class="icon">🎨</span>点击上传图片
                </div>
                <button class="remove-img-btn" id="removeImgBtn" title="移除">✕</button>
                <input type="file" id="imageInput" accept="image/*" style="position:absolute;opacity:0;width:0;height:0;">
            </div>

            <div class="section-title">⚡ 技能</div>
            <div class="skills-container" id="skillsContainer">
                <div class="skill-card">
                    <div class="skill-header">
                        <span class="skill-number">技能 1</span>
                        <button class="remove-skill-btn" style="display:none;">✕</button>
                    </div>
                    <div class="skill-row">
                        <input type="text" class="skill-name-input" placeholder="技能名" maxlength="10">
                        <input type="text" class="skill-desc-input" placeholder="描述" maxlength="100">
                    </div>
                </div>
            </div>
            <button class="add-skill-btn" id="addSkillBtn">＋ 添加技能</button>

            <div class="btn-row">
                <button class="btn btn-primary" id="refreshPreviewBtn">🔄 刷新</button>
                <button class="btn btn-export" id="exportBtn">📥 导出</button>
            </div>
            <button class="btn btn-secondary" id="resetBtn">🔄 重置</button>
        </div>

        <div class="panel preview-panel">
            <h2>📷 卡牌预览</h2>
            <div class="canvas-wrapper">
                <canvas id="cardCanvas" width="500" height="700"></canvas>
            </div>
        </div>
    </div>

    <script>
        (function() {
            const canvas = document.getElementById('cardCanvas');
            const ctx = canvas.getContext('2d');
            ctx.imageSmoothingEnabled = true;
            ctx.imageSmoothingQuality = 'high';

            const warlordNameInput = document.getElementById('warlordName');
            const titleNameInput = document.getElementById('titleName');
            const designerInput = document.getElementById('designer');
            const factionSelector = document.getElementById('factionSelector');
            const hpMinusBtn = document.getElementById('hpMinusBtn');
            const hpPlusBtn = document.getElementById('hpPlusBtn');
            const hpValueText = document.getElementById('hpValueText');
            const uploadArea = document.getElementById('uploadArea');
            const uploadPlaceholder = document.getElementById('uploadPlaceholder');
            const removeImgBtn = document.getElementById('removeImgBtn');
            const imageInput = document.getElementById('imageInput');
            const skillsContainer = document.getElementById('skillsContainer');
            const addSkillBtn = document.getElementById('addSkillBtn');
            const refreshPreviewBtn = document.getElementById('refreshPreviewBtn');
            const exportBtn = document.getElementById('exportBtn');
            const resetBtn = document.getElementById('resetBtn');

            let currentFaction = 'wei';
            let currentHp = 3;
            const HP_MIN = 1;
            const HP_MAX = 12;
            let uploadedImage = null;

            const factionConfig = {
                wei: { name: '魏', primary: '#3b7ec7', dark: '#1e4d80', light: '#6aafef', accent: '#8ec8ff', bgDark: '#1a2535', textLight: '#d0e4ff' },
                shu: { name: '蜀', primary: '#c7443b', dark: '#7a1f18', light: '#e87060', accent: '#f09080', bgDark: '#2a1512', textLight: '#ffe0d8' },
                wu: { name: '吴', primary: '#4a9e5c', dark: '#1e4d2a', light: '#6cc77e', accent: '#90e8a0', bgDark: '#152218', textLight: '#d8ffe0' },
                qun: { name: '群', primary: '#8b5cb8', dark: '#3d1e60', light: '#b080d8', accent: '#c8a0f0', bgDark: '#1a1428', textLight: '#e8d8ff' },
                shen: { name: '神', primary: '#d4a843', dark: '#6b3a10', light: '#e8c460', accent: '#f5d878', bgDark: '#1f1408', textLight: '#fff8e0' },
            };

            function updateHpDisplay() {
                hpValueText.textContent = currentHp;
                hpMinusBtn.disabled = (currentHp <= HP_MIN);
                hpPlusBtn.disabled = (currentHp >= HP_MAX);
            }

            function increaseHp() { if (currentHp < HP_MAX) { currentHp++; updateHpDisplay(); drawCard(); } }
            function decreaseHp() { if (currentHp > HP_MIN) { currentHp--; updateHpDisplay(); drawCard(); } }

            function init() {
                updateHpDisplay();
                factionSelector.querySelectorAll('.faction-btn').forEach(btn => {
                    btn.addEventListener('click', function() {
                        factionSelector.querySelectorAll('.faction-btn').forEach(b => b.classList.remove('active'));
                        this.classList.add('active');
                        currentFaction = this.dataset.faction;
                        drawCard();
                    });
                });
                hpMinusBtn.addEventListener('click', decreaseHp);
                hpPlusBtn.addEventListener('click', increaseHp);

                // 上传区域：点击触发文件选择
                uploadArea.addEventListener('click', function(e) {
                    // 如果点击的是移除按钮，不触发上传
                    if (e.target === removeImgBtn) return;
                    imageInput.click();
                });
                imageInput.addEventListener('change', handleImageUpload);
                removeImgBtn.addEventListener('click', function(e) {
                    e.stopPropagation();
                    removeImage();
                });

                addSkillBtn.addEventListener('click', addSkillCard);
                updateSkillRemoveButtons();
                [warlordNameInput, titleNameInput, designerInput].forEach(input => {
                    input.addEventListener('input', debounce(drawCard, 200));
                });
                refreshPreviewBtn.addEventListener('click', drawCard);
                exportBtn.addEventListener('click', exportCard);
                resetBtn.addEventListener('click', resetAll);
                document.addEventListener('input', function(e) {
                    if (e.target.closest('.skill-card')) debounce(drawCard, 200)();
                });
                drawCard();
            }

            function debounce(fn, delay) {
                let timer;
                return function(...args) { clearTimeout(timer); timer = setTimeout(() => fn.apply(this, args), delay); };
            }

            function handleImageUpload(e) {
                const file = e.target.files[0];
                if (!file || !file.type.startsWith('image/')) {
                    showToast('请选择有效的图片文件');
                    return;
                }
                const reader = new FileReader();
                reader.onload = function(ev) {
                    const img = new Image();
                    img.onload = function() {
                        uploadedImage = img;
                        updateUploadDisplay();
                        drawCard();
                    };
                    img.src = ev.target.result;
                };
                reader.readAsDataURL(file);
                imageInput.value = '';
            }

            function removeImage() {
                uploadedImage = null;
                updateUploadDisplay();
                drawCard();
            }

            function updateUploadDisplay() {
                if (uploadedImage) {
                    uploadArea.classList.add('has-image');
                    uploadPlaceholder.innerHTML = '<span class="icon">✅</span>已上传';
                } else {
                    uploadArea.classList.remove('has-image');
                    uploadPlaceholder.innerHTML = '<span class="icon">🎨</span>点击上传图片';
                }
            }

            let skillCounter = 1;
            function addSkillCard() {
                skillCounter++;
                const card = document.createElement('div');
                card.className = 'skill-card';
                card.innerHTML = `
                    <div class="skill-header"><span class="skill-number">技能 ${skillCounter}</span><button class="remove-skill-btn">✕</button></div>
                    <div class="skill-row"><input type="text" class="skill-name-input" placeholder="技能名" maxlength="10"><input type="text" class="skill-desc-input" placeholder="描述" maxlength="100"></div>`;
                skillsContainer.appendChild(card);
                updateSkillRemoveButtons();
                setTimeout(() => card.querySelector('.skill-name-input').focus(), 100);
                drawCard();
            }

            function updateSkillRemoveButtons() {
                const cards = skillsContainer.querySelectorAll('.skill-card');
                cards.forEach((card, i) => {
                    const btn = card.querySelector('.remove-skill-btn');
                    btn.removeEventListener('click', handleRemoveSkill);
                    btn.addEventListener('click', handleRemoveSkill);
                    btn.style.display = cards.length <= 1 ? 'none' : 'flex';
                    card.querySelector('.skill-number').textContent = `技能 ${i + 1}`;
                });
                skillCounter = cards.length;
            }

            function handleRemoveSkill(e) {
                const cards = skillsContainer.querySelectorAll('.skill-card');
                if (cards.length <= 1) return showToast('至少保留一个技能');
                e.target.closest('.skill-card').remove();
                updateSkillRemoveButtons();
                drawCard();
            }

            function getSkillsData() {
                const cards = skillsContainer.querySelectorAll('.skill-card');
                const skills = [];
                cards.forEach(card => {
                    const name = card.querySelector('.skill-name-input').value.trim();
                    const desc = card.querySelector('.skill-desc-input').value.trim();
                    if (name || desc) skills.push({ name: name || '未命名', desc: desc || '' });
                });
                if (skills.length === 0) skills.push({ name: '技能名', desc: '描述' });
                return skills;
            }

            function drawCard() {
                const W = canvas.width, H = canvas.height;
                ctx.clearRect(0, 0, W, H);
                const faction = factionConfig[currentFaction];
                const warlordName = warlordNameInput.value.trim() || '武将名';
                const titleName = titleNameInput.value.trim() || '称号';
                const designer = designerInput.value.trim() || '佚名';
                const skills = getSkillsData();
                const hp = currentHp;

                const cardX = 30, cardY = 30, cardW = W - 60, cardH = H - 60, cardRadius = 10;

                ctx.save();
                ctx.shadowColor = 'rgba(0,0,0,0.6)'; ctx.shadowBlur = 20; ctx.shadowOffsetX = 4; ctx.shadowOffsetY = 6;
                roundRect(ctx, cardX, cardY, cardW, cardH, cardRadius, true, false);
                ctx.restore();

                const bgGrad = ctx.createLinearGradient(0, cardY, 0, cardY + cardH);
                bgGrad.addColorStop(0, '#1c1815'); bgGrad.addColorStop(0.3, '#2a2218'); bgGrad.addColorStop(0.7, '#1f1a14'); bgGrad.addColorStop(1, '#181410');
                roundRect(ctx, cardX, cardY, cardW, cardH, cardRadius, true, false);
                ctx.fillStyle = bgGrad; ctx.fill();

                ctx.save();
                ctx.beginPath(); roundRect(ctx, cardX, cardY, cardW, cardH, cardRadius, false, true); ctx.clip();
                for (let i = 0; i < cardH; i += 3) {
                    ctx.fillStyle = `rgba(255,255,255,${0.006 + Math.random() * 0.008})`;
                    ctx.fillRect(cardX, cardY + i, cardW, 1);
                }
                ctx.restore();

                roundRect(ctx, cardX, cardY, cardW, cardH, cardRadius, false, true);
                ctx.strokeStyle = faction.dark; ctx.lineWidth = 5; ctx.stroke();
                roundRect(ctx, cardX + 4, cardY + 4, cardW - 8, cardH - 8, cardRadius - 2, false, true);
                ctx.strokeStyle = faction.primary; ctx.lineWidth = 2; ctx.stroke();
                roundRect(ctx, cardX + 8, cardY + 8, cardW - 16, cardH - 16, cardRadius - 3, false, true);
                ctx.strokeStyle = faction.light; ctx.lineWidth = 0.8; ctx.setLineDash([6, 4]); ctx.stroke(); ctx.setLineDash([]);

                const imgX = cardX + 14, imgY = cardY + 50, imgW = cardW - 28, imgH = cardH - 80;
                ctx.fillStyle = '#1a1410';
                roundRect(ctx, imgX, imgY, imgW, imgH, 6, true, false); ctx.fill();

                ctx.save();
                ctx.beginPath(); roundRect(ctx, imgX, imgY, imgW, imgH, 6, false, true); ctx.clip();
                if (uploadedImage) {
                    const imgRatio = uploadedImage.width / uploadedImage.height;
                    const areaRatio = imgW / imgH;
                    let sx, sy, sw, sh;
                    if (imgRatio > areaRatio) {
                        sh = uploadedImage.height; sw = sh * areaRatio; sx = (uploadedImage.width - sw) / 2; sy = 0;
                    } else {
                        sw = uploadedImage.width; sh = sw / areaRatio; sx = 0; sy = (uploadedImage.height - sh) / 2;
                    }
                    ctx.drawImage(uploadedImage, sx, sy, sw, sh, imgX, imgY, imgW, imgH);
                } else {
                    const phGrad = ctx.createLinearGradient(imgX, imgY, imgX, imgY + imgH);
                    phGrad.addColorStop(0, '#2a2018'); phGrad.addColorStop(0.5, '#3a2a1a'); phGrad.addColorStop(1, '#2a2018');
                    ctx.fillStyle = phGrad; ctx.fillRect(imgX, imgY, imgW, imgH);
                    ctx.fillStyle = 'rgba(255,255,255,0.06)';
                    const cx = imgX + imgW / 2, cy = imgY + imgH / 2;
                    ctx.beginPath(); ctx.arc(cx, cy - 20, 35, 0, Math.PI * 2); ctx.fill();
                    ctx.beginPath(); ctx.ellipse(cx, cy + 40, 45, 50, 0, Math.PI, 0); ctx.fill();
                    ctx.fillStyle = 'rgba(255,255,255,0.12)';
                    ctx.font = 'bold 16px "PingFang SC","Microsoft YaHei",sans-serif';
                    ctx.textAlign = 'center'; ctx.fillText('暂无武将插画', cx, cy + 75);
                }
                ctx.restore();

                roundRect(ctx, imgX, imgY, imgW, imgH, 6, false, true);
                ctx.strokeStyle = faction.primary; ctx.lineWidth = 2.5; ctx.stroke();
                roundRect(ctx, imgX + 3, imgY + 3, imgW - 6, imgH - 6, 4, false, true);
                ctx.strokeStyle = 'rgba(255,255,255,0.15)'; ctx.lineWidth = 1; ctx.setLineDash([3, 3]); ctx.stroke(); ctx.setLineDash([]);

                const factionBadgeX = cardX + 24, factionBadgeY = cardY + 26;
                ctx.fillStyle = faction.dark;
                ctx.beginPath();
                ctx.moveTo(factionBadgeX - 12, factionBadgeY - 11); ctx.lineTo(factionBadgeX + 12, factionBadgeY - 11);
                ctx.lineTo(factionBadgeX + 14, factionBadgeY + 1); ctx.lineTo(factionBadgeX + 12, factionBadgeY + 13);
                ctx.lineTo(factionBadgeX - 12, factionBadgeY + 13); ctx.lineTo(factionBadgeX - 14, factionBadgeY + 1); ctx.closePath();
                ctx.fill();
                ctx.strokeStyle = faction.light; ctx.lineWidth = 1.5; ctx.stroke();
                ctx.fillStyle = '#fff'; ctx.font = 'bold 14px "KaiTi","STKaiti","楷体",serif'; ctx.textAlign = 'center';
                ctx.fillText(faction.name, factionBadgeX, factionBadgeY + 5);

                const jadeStartX = factionBadgeX + 26, jadeY = factionBadgeY - 1;
                const jadeSize = hp > 8 ? 4.5 : hp > 5 ? 5.5 : 6.5;
                const jadeSpacing = hp > 8 ? 12 : hp > 5 ? 14 : 16;
                for (let i = 0; i < hp; i++) {
                    const jx = jadeStartX + i * jadeSpacing;
                    if (jx + jadeSize > cardX + cardW - 20) break;
                    drawJade(ctx, jx, jadeY, jadeSize);
                }

                const nameX = cardX + 26, nameY = imgY + 20, nameAreaH = imgH - 40;
                ctx.save(); ctx.translate(nameX, nameY + nameAreaH / 2);
                ctx.fillStyle = '#ffffff'; ctx.font = 'bold 26px "KaiTi","STKaiti","楷体","PingFang SC",serif';
                ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
                ctx.shadowColor = 'rgba(0,0,0,0.6)'; ctx.shadowBlur = 5;
                const nameChars = warlordName.split(''); const charHeight = 32;
                const totalNameHeight = nameChars.length * charHeight;
                const startOffset = -totalNameHeight / 2 + charHeight / 2;
                nameChars.forEach((char, idx) => { ctx.fillText(char, 0, startOffset + idx * charHeight); });
                ctx.shadowBlur = 0; ctx.restore();

                const nameLineX = nameX + 18;
                ctx.strokeStyle = faction.light; ctx.lineWidth = 1; ctx.globalAlpha = 0.5;
                ctx.beginPath(); ctx.moveTo(nameLineX, nameY); ctx.lineTo(nameLineX, nameY + nameAreaH); ctx.stroke();
                ctx.globalAlpha = 1;

                const titleX = cardX + cardW - 30, titleY = imgY - 14;
                ctx.fillStyle = faction.accent; ctx.font = 'italic 13px "KaiTi","STKaiti","楷体",serif'; ctx.textAlign = 'right';
                ctx.fillText(`「${titleName}」`, titleX, titleY);

                const skillAreaX = imgX, skillAreaW = imgW, skillBottom = cardY + cardH - 24;
                const skillStartY = imgY + imgH * 0.6, skillAreaH = skillBottom - skillStartY;

                let fontSize = 14; const minFontSize = 9; let totalLines = 0; const skillLinesData = [];
                const calcLines = (size) => {
                    let lines = 0; const data = [];
                    skills.forEach(skill => {
                        const header = `【${skill.name}】`;
                        const combined = header + skill.desc;
                        const wrapped = wrapText(ctx, combined, skillAreaW - 20, size);
                        data.push({ header, desc: skill.desc, lines: wrapped }); lines += wrapped.length;
                    });
                    return { lines, data };
                };
                let result = calcLines(fontSize); totalLines = result.lines; skillLinesData.push(...result.data);
                while (fontSize > minFontSize && totalLines * (fontSize + 4) > skillAreaH - 10) {
                    fontSize--;
                    result = calcLines(fontSize); totalLines = result.lines; skillLinesData.length = 0; skillLinesData.push(...result.data);
                }
                const lineHeight = fontSize + 4;

                ctx.save(); ctx.beginPath(); ctx.rect(skillAreaX, skillStartY, skillAreaW, skillAreaH); ctx.clip();
                if (uploadedImage) {
                    const imgRatio = uploadedImage.width / uploadedImage.height; const areaRatio = imgW / imgH;
                    let sx, sy, sw, sh;
                    if (imgRatio > areaRatio) { sh = uploadedImage.height; sw = sh * areaRatio; sx = (uploadedImage.width - sw) / 2; sy = 0; }
                    else { sw = uploadedImage.width; sh = sw / areaRatio; sx = 0; sy = (uploadedImage.height - sh) / 2; }
                    ctx.drawImage(uploadedImage, sx, sy, sw, sh, imgX, imgY, imgW, imgH);
                } else { ctx.fillStyle = '#2a2018'; ctx.fillRect(imgX, imgY, imgW, imgH); }
                ctx.restore();

                ctx.save(); ctx.beginPath(); ctx.rect(skillAreaX, skillStartY, skillAreaW, skillAreaH); ctx.clip();
                ctx.shadowColor = 'rgba(0,0,0,0.8)'; ctx.shadowBlur = 4; ctx.shadowOffsetX = 1; ctx.shadowOffsetY = 1;
                const skillContentY = skillStartY + 12; let drawY = skillContentY;
                skillLinesData.forEach((skill, idx) => {
                    ctx.fillStyle = faction.accent; ctx.font = `bold ${fontSize}px "PingFang SC","Microsoft YaHei",sans-serif`; ctx.textAlign = 'left';
                    const headerW = ctx.measureText(skill.header).width;
                    if (drawY + lineHeight <= skillBottom - 2) { ctx.fillText(skill.header, skillAreaX + 10, drawY); }
                    ctx.fillStyle = '#f0e6d0'; ctx.font = `${fontSize}px "KaiTi","STKaiti","楷体",serif`;
                    const descLines = wrapText(ctx, skill.desc, skillAreaW - 20 - headerW - 4, fontSize);
                    if (descLines.length === 1 && headerW + ctx.measureText(descLines[0]).width < skillAreaW - 20) {
                        if (drawY + lineHeight <= skillBottom - 2) { ctx.fillText(descLines[0], skillAreaX + 10 + headerW + 2, drawY); }
                        drawY += lineHeight;
                    } else {
                        drawY += lineHeight;
                        descLines.forEach(line => { if (drawY + lineHeight <= skillBottom - 2) { ctx.fillText(line, skillAreaX + 14, drawY); drawY += lineHeight; } });
                    }
                    if (idx < skillLinesData.length - 1) drawY += 2;
                });
                ctx.shadowColor = 'transparent'; ctx.shadowBlur = 0; ctx.shadowOffsetX = 0; ctx.shadowOffsetY = 0;
                ctx.restore();

                const bottomY = cardY + cardH - 12;
                ctx.fillStyle = 'rgba(255,255,255,0.35)'; ctx.font = '10px "PingFang SC","Microsoft YaHei",sans-serif'; ctx.textAlign = 'center';
                ctx.fillText(`设计者：${designer}`, cardX + cardW / 2, bottomY);

                const glossGrad = ctx.createLinearGradient(0, cardY, 0, cardY + cardH);
                glossGrad.addColorStop(0, 'rgba(255,255,255,0.04)'); glossGrad.addColorStop(0.4, 'rgba(255,255,255,0.01)');
                glossGrad.addColorStop(0.5, 'rgba(255,255,255,0.06)'); glossGrad.addColorStop(0.6, 'rgba(255,255,255,0.0)');
                glossGrad.addColorStop(1, 'rgba(0,0,0,0.08)');
                roundRect(ctx, cardX, cardY, cardW, cardH, cardRadius, true, false); ctx.fillStyle = glossGrad; ctx.fill();
            }

            function roundRect(ctx, x, y, w, h, r, fill, stroke) {
                ctx.beginPath(); ctx.moveTo(x + r, y); ctx.lineTo(x + w - r, y);
                ctx.quadraticCurveTo(x + w, y, x + w, y + r); ctx.lineTo(x + w, y + h - r);
                ctx.quadraticCurveTo(x + w, y + h, x + w - r, y + h); ctx.lineTo(x + r, y + h);
                ctx.quadraticCurveTo(x, y + h, x, y + h - r); ctx.lineTo(x, y + r);
                ctx.quadraticCurveTo(x, y, x + r, y); ctx.closePath();
                if (fill) ctx.fill(); if (stroke) ctx.stroke();
            }

            function drawJade(ctx, cx, cy, size) {
                ctx.save(); ctx.translate(cx, cy);
                const grad = ctx.createRadialGradient(-size * 0.15, -size * 0.2, size * 0.1, 0, 0, size);
                grad.addColorStop(0, '#ff6b5b'); grad.addColorStop(0.4, '#d43030'); grad.addColorStop(0.75, '#8b1a1a'); grad.addColorStop(1, '#5a0a0a');
                ctx.fillStyle = grad;
                ctx.beginPath(); ctx.moveTo(0, -size);
                ctx.bezierCurveTo(size * 1.1, -size * 0.3, size * 0.9, size * 0.65, 0, size);
                ctx.bezierCurveTo(-size * 0.9, size * 0.65, -size * 1.1, -size * 0.3, 0, -size);
                ctx.fill(); ctx.strokeStyle = 'rgba(0,0,0,0.4)'; ctx.lineWidth = 0.8; ctx.stroke();
                ctx.fillStyle = 'rgba(255,255,255,0.3)'; ctx.beginPath(); ctx.arc(-size * 0.18, -size * 0.28, size * 0.22, 0, Math.PI * 2); ctx.fill();
                ctx.restore();
            }

            function wrapText(ctx, text, maxWidth, fontSize) {
                if (!text) return [''];
                ctx.save(); ctx.font = `${fontSize}px "KaiTi","STKaiti","楷体",serif`;
                const lines = []; let current = '';
                for (const char of text) {
                    const test = current + char;
                    if (ctx.measureText(test).width > maxWidth && current.length > 0) { lines.push(current); current = char; }
                    else current = test;
                }
                if (current) lines.push(current);
                ctx.restore(); return lines.length > 0 ? lines : [''];
            }

            function exportCard() {
                drawCard();
                // 生成高清图片数据
                const scale = 2;
                const expCanvas = document.createElement('canvas');
                expCanvas.width = canvas.width * scale; expCanvas.height = canvas.height * scale;
                const expCtx = expCanvas.getContext('2d');
                expCtx.imageSmoothingEnabled = true; expCtx.imageSmoothingQuality = 'high';
                expCtx.scale(scale, scale); expCtx.drawImage(canvas, 0, 0);
                const dataUrl = expCanvas.toDataURL('image/png', 1.0);

                // 判断是否为移动端
                const isMobile = /Android|iPhone|iPad|iPod|webOS/i.test(navigator.userAgent);
                if (isMobile) {
                    // 移动端：弹窗展示图片，用户长按保存
                    showExportModal(dataUrl);
                } else {
                    // 桌面端：直接下载
                    const link = document.createElement('a');
                    link.download = `三国杀_${warlordNameInput.value.trim() || '武将'}_${Date.now()}.png`;
                    link.href = dataUrl;
                    link.click();
                    showToast('✅ 卡牌已导出');
                }
            }

            function showExportModal(dataUrl) {
                // 移除已有的弹窗
                const existing = document.querySelector('.export-modal');
                if (existing) existing.remove();

                const modal = document.createElement('div');
                modal.className = 'export-modal';
                modal.innerHTML = `
                    <button class="close-btn">✕</button>
                    <img src="${dataUrl}" alt="武将卡牌" />
                    <div class="hint">长按图片即可保存到相册</div>
                `;
                document.body.appendChild(modal);
                modal.querySelector('.close-btn').addEventListener('click', () => modal.remove());
                modal.addEventListener('click', function(e) { if (e.target === modal) modal.remove(); });
            }

            function showToast(msg) {
                const existing = document.querySelector('.toast');
                if (existing) existing.remove();
                const t = document.createElement('div');
                t.className = 'toast'; t.textContent = msg;
                document.body.appendChild(t);
                setTimeout(() => t.remove(), 2500);
            }

            function resetAll() {
                warlordNameInput.value = ''; titleNameInput.value = ''; designerInput.value = '';
                currentFaction = 'wei';
                factionSelector.querySelectorAll('.faction-btn').forEach(b => b.classList.remove('active'));
                factionSelector.querySelector('[data-faction="wei"]').classList.add('active');
                currentHp = 3; updateHpDisplay();
                uploadedImage = null; updateUploadDisplay();
                skillsContainer.innerHTML = ''; skillCounter = 1;
                const card = document.createElement('div'); card.className = 'skill-card';
                card.innerHTML = `
                    <div class="skill-header"><span class="skill-number">技能 1</span><button class="remove-skill-btn" style="display:none;">✕</button></div>
                    <div class="skill-row"><input type="text" class="skill-name-input" placeholder="技能名" maxlength="10"><input type="text" class="skill-desc-input" placeholder="描述" maxlength="100"></div>`;
                skillsContainer.appendChild(card);
                updateSkillRemoveButtons();
                drawCard();
                showToast('🔄 已重置');
            }

            init();
            updateUploadDisplay();
        })();
    </script>
</body>
</html>
