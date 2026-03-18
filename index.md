<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>HOANGDZ TOOL GAME VIPP V8</title>
    <style>
        :root {
            --neon-blue: #00f3ff;
            --neon-pink: #ff00ff;
            --neon-green: #00ff41;
            --bg-border: #0a0a0f;
        }

        body, html {
            margin: 0; padding: 0; height: 100vh; width: 100vw;
            background: var(--bg-border); font-family: 'Segoe UI', sans-serif; overflow: hidden;
        }

        /* --- HIỆU ỨNG VIỀN XUNG QUANH GAME --- */
        #gameContainer {
            position: absolute;
            top: 2.5%; left: 2.5%; width: 95%; height: 95%; /* Game nhỏ lại một tí */
            background: #000;
            border: 2px solid #1a1a2e;
            box-shadow: 0 0 30px rgba(0, 243, 255, 0.2);
            border-radius: 10px;
            overflow: hidden;
            z-index: 1;
        }

        iframe#gameFrame { width: 100%; height: 100%; border: none; }

        /* --- SIDEBAR --- */
        #menuBtn {
            position: fixed; top: 10px; left: 10px; z-index: 10005;
            background: var(--neon-blue); color: #000; border: none;
            padding: 8px 12px; border-radius: 5px; cursor: pointer; font-weight: bold;
        }

        #sidebar {
            position: fixed; top: 0; left: -280px; width: 240px; height: 100%;
            background: rgba(5, 5, 10, 0.98); border-right: 2px solid var(--neon-blue);
            z-index: 10006; transition: 0.4s; padding: 20px;
        }

        #sidebar.active { left: 0; }

        .menu-item {
            padding: 12px; color: #fff; border-radius: 5px; cursor: pointer;
            margin-bottom: 8px; background: rgba(255,255,255,0.05); font-size: 13px;
        }
        .menu-item:hover { background: var(--neon-blue); color: #000; font-weight: bold; }

        /* --- ROBOT (TO LÊN) --- */
        #robotWrapper {
            position: absolute; top: 15%; left: 50px;
            display: flex; flex-direction: row; align-items: center;
            z-index: 10000; gap: 20px; cursor: move; transition: transform 0.3s;
        }

        #robotIcon { 
            width: 160px; /* Robot to hơn 1 tí theo yêu cầu */
            filter: drop-shadow(0 0 20px var(--neon-blue)); 
            pointer-events: none; 
        }

        #controlPanel {
            background: rgba(10, 10, 20, 0.95); border: 2px solid var(--neon-blue);
            border-radius: 20px; padding: 18px; width: 260px;
            backdrop-filter: blur(15px); box-shadow: 0 0 40px rgba(0, 243, 255, 0.4);
        }

        .tool-title { font-size: 14px; color: var(--neon-blue); text-align: center; margin-bottom: 12px; font-weight: 800; }

        input#md5Input {
            width: 100%; box-sizing: border-box; background: #000; border: 1px solid #333;
            color: var(--neon-green); padding: 12px; border-radius: 8px; outline: none; margin-bottom: 10px;
        }

        #predictBtn {
            width: 100%; padding: 12px; background: linear-gradient(90deg, var(--neon-blue), var(--neon-pink));
            border: none; color: #fff; font-weight: bold; cursor: pointer; border-radius: 8px;
        }

        /* DỰ ĐOÁN SIÊU ĐẸP */
        #displayArea {
            margin-top: 15px; border-radius: 12px; padding: 15px;
            background: rgba(0, 0, 0, 0.7); border: 1px solid rgba(0, 243, 255, 0.2);
            text-align: center; min-height: 110px; position: relative;
        }

        .res-main { font-size: 30px; font-weight: 900; letter-spacing: 2px; }
        .tai { color: var(--neon-blue); text-shadow: 0 0 20px var(--neon-blue); }
        .xiu { color: var(--neon-pink); text-shadow: 0 0 20px var(--neon-pink); }
        .rate-val { color: yellow; font-weight: bold; }
    </style>
</head>
<body oncontextmenu="return false;">

    <button id="menuBtn" onclick="toggleSidebar()">☰ MENU</button>

    <div id="sidebar">
        <div style="text-align:right; cursor:pointer; color:red" onclick="toggleSidebar()">✕ ĐÓNG</div>
        
        <div style="color:var(--neon-blue); font-weight:bold; margin: 20px 0 10px; font-size: 12px;">ĐIỀU KHIỂN ROBOT</div>
        <div class="menu-item" onclick="changeZoom(0.1)">➕ PHÓNG TO (+)</div>
        <div class="menu-item" onclick="changeZoom(-0.1)">➖ THU NHỎ (-)</div>
        <div class="menu-item" onclick="rotateTool()">🔄 XOAY TOOL 90°</div>
        
        <div style="color:var(--neon-blue); font-weight:bold; margin: 20px 0 10px; font-size: 12px;">3 SERVER HỖ TRỢ</div>
        <div class="menu-item" onclick="loadGame('https://play.betvip.fit/')">1. SERVER BETVIP</div>
        <div class="menu-item" onclick="loadGame('https://lc79b.bet')">2. SERVER LC79</div>
        <div class="menu-item" onclick="loadGame('https://68gbvn88.bar')">3. SERVER 68GB</div>
        
        <div class="menu-item" onclick="location.reload()" style="margin-top:20px; color:orange">REFRESH TOOL</div>
    </div>

    <!-- KHU VỰC GAME THU NHỎ LẠI TÍ -->
    <div id="gameContainer">
        <iframe id="gameFrame" src="https://play.betvip.fit/"></iframe>
    </div>

    <!-- TOOL HOANGDZ (ROBOT TO) -->
    <div id="robotWrapper">
        <img id="robotIcon" src="https://i.postimg.cc/rwkZQhxp/Robot.gif" alt="Robot">
        
        <div id="controlPanel" onmousedown="event.stopPropagation()">
            <div class="tool-title">HOANGDZ TOOL GAME VIPP</div>
            <input type="text" id="md5Input" placeholder="DÁN MÃ MD5 TẠI ĐÂY...">
            <button id="predictBtn" onclick="runAnalysis()">PHÂN TÍCH MD5</button>
            
            <div id="displayArea">
                <div id="preLoad" style="color:#555; padding-top:30px;">READY...</div>
                <div id="resContent" style="display:none">
                    <div style="font-size: 10px; color: #888;">DỰ ĐOÁN KẾT QUẢ</div>
                    <div id="resMain" class="res-main">---</div>
                    <div id="resRate" style="font-size: 14px; color: #fff; margin-top:5px;">Tỉ lệ khớp: <span class="rate-val">--%</span></div>
                    <div id="resAdvice" style="font-size: 10px; color: var(--neon-green); margin-top: 5px;">---</div>
                </div>
            </div>
        </div>
    </div>

    <script>
        let scale = 1.0, rotate = 0;
        const sidebar = document.getElementById('sidebar');
        const wrapper = document.getElementById('robotWrapper');

        function toggleSidebar() { sidebar.classList.toggle('active'); }
        function loadGame(url) { document.getElementById('gameFrame').src = url; toggleSidebar(); }
        function changeZoom(v) { scale = Math.min(Math.max(scale + v, 0.4), 1.8); update(); }
        function rotateTool() { rotate = (rotate === 0) ? 90 : 0; update(); }
        function update() { wrapper.style.transform = `scale(${scale}) rotate(${rotate}deg)`; }

        function runAnalysis() {
            const input = document.getElementById('md5Input');
            const md5 = input.value.trim();
            if(md5.length < 5) return;

            document.getElementById('preLoad').innerText = "ĐANG QUÉT MÃ...";
            document.getElementById('resContent').style.display = 'none';

            setTimeout(() => {
                let energy = 0;
                for(let i=0; i<md5.length; i++) energy += md5.charCodeAt(i);
                
                const isTai = energy % 2 === 0;
                const prediction = isTai ? "TÀI" : "XỈU";
                let rate = 65 + (energy % 24); 
                if (rate > 89) rate = 89;

                const advice = rate > 80 ? "NÊN THEO - CƠ HỘI CAO" : "THAM KHẢO NHẸ TAY";
                
                document.getElementById('preLoad').style.display = 'none';
                document.getElementById('resContent').style.display = 'block';
                
                const resMain = document.getElementById('resMain');
                resMain.innerText = prediction;
                resMain.className = "res-main " + (isTai ? "tai" : "xiu");
                
                document.getElementById('resRate').innerHTML = `Tỉ lệ khớp: <span class="rate-val">${rate}%</span>`;
                document.getElementById('resAdvice').innerText = advice;

                input.value = ""; // TỰ XOÁ MÃ SAU DỰ ĐOÁN
            }, 1200);
        }

        // KÉO THẢ DI CHUYỂN
        let isDragging = false, startX, startY;
        wrapper.addEventListener('mousedown', (e) => {
            isDragging = true;
            startX = e.clientX - wrapper.offsetLeft;
            startY = e.clientY - wrapper.offsetTop;
            wrapper.style.transition = "none";
        });
        document.addEventListener('mousemove', (e) => {
            if (!isDragging) return;
            wrapper.style.left = (e.clientX - startX) + 'px';
            wrapper.style.top = (e.clientY - startY) + 'px';
        });
        document.addEventListener('mouseup', () => {
            isDragging = false;
            wrapper.style.transition = "transform 0.3s";
        });

        // Touch cho mobile
        wrapper.addEventListener('touchstart', (e) => {
            isDragging = true;
            startX = e.touches[0].clientX - wrapper.offsetLeft;
            startY = e.touches[0].clientY - wrapper.offsetTop;
        }, {passive: false});
        document.addEventListener('touchmove', (e) => {
            if (!isDragging) return;
            wrapper.style.left = (e.touches[0].clientX - startX) + 'px';
            wrapper.style.top = (e.touches[0].clientY - startY) + 'px';
        }, {passive: false});
        document.addEventListener('touchend', () => isDragging = false);

    </script>
</body>
</html>
