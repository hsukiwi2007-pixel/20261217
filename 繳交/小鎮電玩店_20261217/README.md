---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

:::info
🌐 **作品網站（可直接執行）**：https://hsukiwi2007-pixel.github.io/20261217/
📦 **程式碼壓縮檔下載**：https://hsukiwi2007-pixel.github.io/20261217/%E7%B9%B3%E4%BA%A4/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217_%E7%A8%8B%E5%BC%8F%E7%A2%BC.zip
💻 **GitHub 原始碼**：https://github.com/hsukiwi2007-pixel/20261217
📝 **HackMD 筆記**：https://hackmd.io/@Hsu0924/rJgsR-WbXe
:::

## 詢問AI_1

> 需求卡｜結果：成功｜2026/12/17 14:29:20

:::success
```tex!
【角色】你是熟悉 three.js 和網頁遊戲的程式老師，請用大一同學聽得懂的話說明你做了什麼
【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。
【目標】依照本專案需求書，做出一個 3D 小鎮網頁：主角可以走進電玩店玩 p5.js 遊戲，闖關完成後從店裡跑出來
【使用對象】大一同學與老師，用電腦（鍵盤）和手機（觸控）試玩
【內容】40×40 草地、十字道路、4 棟顏色不同的房子（方塊加四角錐屋頂）、8 棵樹；電玩店是深紫色大房子，屋頂招牌用 CanvasTexture 寫「GAME 電玩店」（霓虹粉紅字）；主角用方塊身體、球形頭、圓柱手腳組成，戴紅色帽子；遊戲在 game/index.html
【版面】網頁全螢幕；相機在主角後上方跟隨；提示文字在畫面下方中央；遊戲用全螢幕 iframe 蓋在 3D 畫面上；過關橫幅在畫面上方中央；手機時左下角放 ↑↓←→ 按鈕、右下角放圓形「E」按鈕，提示文字改放畫面上方
【互動】滑鼠按那裡主角就會走到那裏，方向鍵或 WASD 走路和轉彎，碰到房子停住；走到電玩店門口 2 公尺內顯示「按 E 開門」；
按 E：門繞著門邊轉開 → 主角自動走進門裡、畫面變黑 → 顯示 game/index.html（載入後讓遊戲取得鍵盤焦點）；
遊戲走到出口時會送出 postMessage 訊息 { type: "game-cleared", score }：收到後關掉遊戲，主角從門裡往外跑、跳一下舉起雙手，上方跳出「闖關完成！得分 n / 3」，然後門關上、可以繼續走
【限制】three.js 用 lib/three.module.js（在 index.html 用 importmap 設定 "three"），不要用 CDN，也不要載入外部模型、圖片或字型；3D 物件全部用 three.js 內建幾何組合；game 資料夾不要修改；請給我完整的檔案內容並註明檔名，每一段程式都加中文註解
【驗收條件】
1. 當我開啟網頁，應該看到小鎮、電玩店招牌和主角
2. 當我按住 ↑，應該看到主角往前走、手腳擺動，撞到房子會停住
3. 當我走到電玩店門口按 E，應該看到門轉開、主角走進去，接著出現 p5.js 遊戲
4. 當我在遊戲裡答完題、走到出口，應該看到回到小鎮、主角從門裡跑出來，上方顯示得分
5. 當我用 F12 切換成手機模式，應該看到方向按鈕和 E 按鈕可以用

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_1
::::spoiler 按下顯示_程式碼_1
:::info
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>小鎮電玩店</title>
  <style>
    /* ===== 全局樣式設定：全螢幕無捲軸、防止手機誤觸反白 ===== */
    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
    }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: #111;
      font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
    }

    /* 3D 畫布容器 */
    #canvas-container {
      width: 100%;
      height: 100%;
      display: block;
    }

    /* ===== 提示文字（電腦版預設在畫面下方中央） ===== */
    #prompt-msg {
      position: fixed;
      bottom: 40px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(0, 0, 0, 0.78);
      color: #fff;
      padding: 12px 26px;
      border-radius: 30px;
      font-size: 20px;
      font-weight: bold;
      letter-spacing: 1px;
      border: 2px solid #ff4da6;
      box-shadow: 0 0 15px rgba(255, 77, 166, 0.6);
      display: none;
      z-index: 20;
      white-space: nowrap;
    }

    /* ===== 過關橫幅（畫面上方中央） ===== */
    #clear-banner {
      position: fixed;
      top: 28px;
      left: 50%;
      transform: translateX(-50%);
      background: linear-gradient(135deg, #ff2a85, #7b2cbf);
      color: #fff;
      padding: 14px 32px;
      border-radius: 16px;
      font-size: 24px;
      font-weight: bold;
      border: 3px solid #ffe066;
      box-shadow: 0 6px 24px rgba(0, 0, 0, 0.5);
      display: none;
      z-index: 25;
      white-space: nowrap;
    }

    /* ===== 轉場黑幕（進店與出店時的淡入淡出） ===== */
    #fade-overlay {
      position: fixed;
      inset: 0;
      background: #000;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.6s ease;
      z-index: 30;
    }

    /* ===== p5.js 電動玩具遊戲全螢幕 iframe ===== */
    #game-frame {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      border: none;
      display: none;
      z-index: 40;
      background: #000;
    }

    /* ===== 手機觸控按鈕群組（寬螢幕隱藏，手機或窄螢幕時顯示） ===== */
    #mobile-controls {
      display: none;
    }

    /* 左下角方向鍵十字盤 */
    #dpad {
      position: fixed;
      bottom: 24px;
      left: 24px;
      width: 156px;
      height: 156px;
      z-index: 22;
    }
    .dpad-btn {
      position: absolute;
      width: 50px;
      height: 50px;
      background: rgba(255, 255, 255, 0.35);
      border: 2px solid rgba(255, 255, 255, 0.8);
      border-radius: 12px;
      color: #fff;
      font-size: 22px;
      font-weight: bold;
      display: flex;
      align-items: center;
      justify-content: center;
      touch-action: none;
    }
    .dpad-btn:active, .dpad-btn.active {
      background: rgba(255, 77, 166, 0.75);
    }
    #btn-up    { top: 0; left: 53px; }
    #btn-down  { bottom: 0; left: 53px; }
    #btn-left  { top: 53px; left: 0; }
    #btn-right { top: 53px; right: 0; }

    /* 右下角圓形 E 開門按鈕 */
    #btn-action {
      position: fixed;
      bottom: 36px;
      right: 28px;
      width: 76px;
      height: 76px;
      border-radius: 50%;
      background: rgba(255, 42, 133, 0.75);
      border: 3px solid #fff;
      color: #fff;
      font-size: 28px;
      font-weight: bold;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.4);
      z-index: 22;
      touch-action: none;
    }
    #btn-action:active {
      transform: scale(0.92);
      background: rgba(255, 42, 133, 1);
    }

    /* ===== 手機版版面調整（螢幕寬度 <= 900px 或觸控裝置） ===== */
    @media (max-width: 900px), (pointer: coarse) {
      #mobile-controls {
        display: block;
      }
      /* 手機時提示文字改放畫面上方，避免被手指擋住 */
      #prompt-msg {
        bottom: auto;
        top: 84px;
        font-size: 18px;
        padding: 10px 20px;
      }
      #clear-banner {
        top: 20px;
        font-size: 18px;
        padding: 10px 20px;
      }
    }
  </style>

  <!-- 設定 importmap，讓程式直接載入本機的 lib/three.module.js -->
  <script type="importmap">
    {
      "imports": {
        "three": "./lib/three.module.js"
      }
    }
  </script>
</head>
<body>
  <!-- 3D 畫布與 UI 介面 -->
  <div id="canvas-container"></div>
  <div id="prompt-msg">按 E 開門</div>
  <div id="clear-banner">闖關完成！得分 0 / 3</div>
  <div id="fade-overlay"></div>

  <!-- 內嵌 p5.js 遊戲的 iframe -->
  <iframe id="game-frame" title="角色闖關測驗"></iframe>

  <!-- 手機觸控按鈕 -->
  <div id="mobile-controls">
    <div id="dpad">
      <button class="dpad-btn" id="btn-up">↑</button>
      <button class="dpad-btn" id="btn-down">↓</button>
      <button class="dpad-btn" id="btn-left">←</button>
      <button class="dpad-btn" id="btn-right">→</button>
    </div>
    <button id="btn-action">E</button>
  </div>

  <script type="module">
    import * as THREE from 'three';

    // =========================================================================
    // 1. 基本場景、相機與渲染器初始化
    // =========================================================================
    const container = document.getElementById('canvas-container');
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x87ceeb); // 晴朗天空藍
    scene.fog = new THREE.Fog(0x87ceeb, 25, 65);  // 遠景微霧增加立體感

    // 透視相機：視角 60 度
    const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 100);

    // WebGL 渲染器：開啟抗鋸齒與陰影
    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    container.appendChild(renderer.domElement);

    // 環境光與太陽光（平行光，負責產生影子）
    const ambientLight = new THREE.AmbientLight(0xffffff, 0.65);
    scene.add(ambientLight);

    const dirLight = new THREE.DirectionalLight(0xffffff, 0.9);
    dirLight.position.set(15, 25, 18);
    dirLight.castShadow = true;
    dirLight.shadow.mapSize.width = 1024;
    dirLight.shadow.mapSize.height = 1024;
    dirLight.shadow.camera.near = 1;
    dirLight.shadow.camera.far = 60;
    const d = 22;
    dirLight.shadow.camera.left = -d;
    dirLight.shadow.camera.right = d;
    dirLight.shadow.camera.top = d;
    dirLight.shadow.camera.bottom = -d;
    scene.add(dirLight);

    // =========================================================================
    // 2. 打造 40x40 小鎮地面與十字道路
    // =========================================================================
    const TOWN_SIZE = 40; // 小鎮總寬度 40 公尺（座標範圍 -20 ~ +20）

    // 40x40 綠色草地
    const grassGeo = new THREE.PlaneGeometry(TOWN_SIZE, TOWN_SIZE);
    const grassMat = new THREE.MeshLambertMaterial({ color: 0x5cb85c });
    const grass = new THREE.Mesh(grassGeo, grassMat);
    grass.rotation.x = -Math.PI / 2;
    grass.receiveShadow = true;
    scene.add(grass);

    // 十字柏油道路（稍微抬高 y=0.02 避免跟草地重疊閃爍）
    const roadMat = new THREE.MeshLambertMaterial({ color: 0x3b3b42 });
    const roadNS = new THREE.Mesh(new THREE.PlaneGeometry(4.4, TOWN_SIZE), roadMat);
    roadNS.rotation.x = -Math.PI / 2;
    roadNS.position.y = 0.02;
    roadNS.receiveShadow = true;
    scene.add(roadNS);

    const roadEW = new THREE.Mesh(new THREE.PlaneGeometry(TOWN_SIZE, 4.4), roadMat);
    roadEW.rotation.x = -Math.PI / 2;
    roadEW.position.y = 0.02;
    roadEW.receiveShadow = true;
    scene.add(roadEW);

    // 道路中央白色虛線
    const lineMat = new THREE.MeshBasicMaterial({ color: 0xffffff });
    for (let i = -18; i <= 18; i += 3) {
      if (Math.abs(i) < 2.5) continue; // 十字路口中央留空
      const dashNS = new THREE.Mesh(new THREE.PlaneGeometry(0.18, 1.4), lineMat);
      dashNS.rotation.x = -Math.PI / 2;
      dashNS.position.set(0, 0.03, i);
      scene.add(dashNS);

      const dashEW = new THREE.Mesh(new THREE.PlaneGeometry(1.4, 0.18), lineMat);
      dashEW.rotation.x = -Math.PI / 2;
      dashEW.position.set(i, 0.03, 0);
      scene.add(dashEW);
    }

    // =========================================================================
    // 3. 建造 4 棟房子（含深紫色電玩店與會轉開的門）與 8 棵樹
    // =========================================================================
    // 碰撞箱陣列：記錄每棟房子與樹的矩形範圍 { minX, maxX, minZ, maxZ }
    const colliders = [];

    // 輔助函式：建立一般小屋（方塊身體 + 四角錐屋頂 + 裝飾門）
    function createHouse(x, z, w, h, d, wallColor, roofColor, doorSide) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);

      // 房子主體方塊
      const body = new THREE.Mesh(
        new THREE.BoxGeometry(w, h, d),
        new THREE.MeshLambertMaterial({ color: wallColor })
      );
      body.position.y = h / 2;
      body.castShadow = true;
      body.receiveShadow = true;
      group.add(body);

      // 四角錐屋頂（ConeGeometry 設定 4 邊形就是四角錐）
      const roofH = h * 0.65;
      const roofRadius = Math.max(w, d) * 0.78;
      const roof = new THREE.Mesh(
        new THREE.ConeGeometry(roofRadius, roofH, 4),
        new THREE.MeshLambertMaterial({ color: roofColor })
      );
      roof.position.y = h + roofH / 2;
      roof.rotation.y = Math.PI / 4; // 旋轉 45 度讓底邊對齊牆壁
      roof.castShadow = true;
      group.add(roof);

      // 裝飾用大門
      const door = new THREE.Mesh(
        new THREE.BoxGeometry(1.1, 2.0, 0.15),
        new THREE.MeshLambertMaterial({ color: 0x5c3a21 })
      );
      door.position.y = 1.0;
      if (doorSide === 'south') door.position.z = d / 2 + 0.05;
      if (doorSide === 'north') door.position.z = -d / 2 - 0.05;
      if (doorSide === 'east')  { door.position.x = w / 2 + 0.05; door.rotation.y = Math.PI / 2; }
      if (doorSide === 'west')  { door.position.x = -w / 2 - 0.05; door.rotation.y = Math.PI / 2; }
      group.add(door);

      scene.add(group);

      // 加入碰撞箱
      colliders.push({
        minX: x - w / 2,
        maxX: x + w / 2,
        minZ: z - d / 2,
        maxZ: z + d / 2
      });
    }

    // 建立 3 棟不同顏色的一般房子（分布在道路四個象限其中三個）
    createHouse(-9.5, -9.5, 5.2, 3.6, 5.0, 0xf4a261, 0xe76f51, 'south'); // 暖橘色房子（西北區）
    createHouse(-9.5,  9.5, 5.0, 3.4, 5.2, 0x4ea8de, 0x1d3557, 'east');  // 天藍色房子（西南區）
    createHouse( 9.5,  9.5, 5.4, 3.8, 4.8, 0xf9c74f, 0x90be6d, 'west');  // 鵝黃色房子（東南區）

    // --- 建立第 4 棟：深紫色大電玩店（東北區，大門朝南面向十字路口） ---
    const ARCADE_X = 9.5;
    const ARCADE_Z = -9.5;
    const ARCADE_W = 7.2;
    const ARCADE_H = 4.6;
    const ARCADE_D = 6.2;

    const arcadeGroup = new THREE.Group();
    arcadeGroup.position.set(ARCADE_X, 0, ARCADE_Z);

    // 深紫色主體牆壁
    const arcadeBody = new THREE.Mesh(
      new THREE.BoxGeometry(ARCADE_W, ARCADE_H, ARCADE_D),
      new THREE.MeshLambertMaterial({ color: 0x3c1642 })
    );
    arcadeBody.position.y = ARCADE_H / 2;
    arcadeBody.castShadow = true;
    arcadeBody.receiveShadow = true;
    arcadeGroup.add(arcadeBody);

    // 電玩店四角錐屋頂
    const arcadeRoofH = 2.6;
    const arcadeRoof = new THREE.Mesh(
      new THREE.ConeGeometry(Math.max(ARCADE_W, ARCADE_D) * 0.78, arcadeRoofH, 4),
      new THREE.MeshLambertMaterial({ color: 0x240046 })
    );
    arcadeRoof.position.y = ARCADE_H + arcadeRoofH / 2;
    arcadeRoof.rotation.y = Math.PI / 4;
    arcadeRoof.castShadow = true;
    arcadeGroup.add(arcadeRoof);

    // 黑色門框底板（開門時看得到深色門內）
    const doorWidth = 1.5;
    const doorHeight = 2.5;
    const doorFrontZ = ARCADE_D / 2;
    const doorInside = new THREE.Mesh(
      new THREE.PlaneGeometry(doorWidth, doorHeight),
      new THREE.MeshBasicMaterial({ color: 0x09050d })
    );
    doorInside.position.set(0, doorHeight / 2, doorFrontZ + 0.02);
    arcadeGroup.add(doorInside);

    // 會繞著門邊轉開的門片（利用 Pivot 樞紐群組讓旋轉軸心在門的左側邊緣）
    const doorPivot = new THREE.Group();
    doorPivot.position.set(-doorWidth / 2, 0, doorFrontZ + 0.04); // 門鉸鏈在左側
    const doorMesh = new THREE.Mesh(
      new THREE.BoxGeometry(doorWidth, doorHeight, 0.14),
      new THREE.MeshLambertMaterial({ color: 0xff2a85 }) // 亮粉紅電玩店大門
    );
    doorMesh.position.set(doorWidth / 2, doorHeight / 2, 0); // 門板往右延伸
    doorMesh.castShadow = true;
    doorPivot.add(doorMesh);
    arcadeGroup.add(doorPivot);

    // 用 CanvasTexture 製作屋頂霓虹招牌「GAME 電玩店」
    function createArcadeSignTexture() {
      const canvas = document.createElement('canvas');
      canvas.width = 512;
      canvas.height = 192;
      const ctx = canvas.getContext('2d');

      // 深色招牌底板與外框
      ctx.fillStyle = '#140824';
      ctx.fillRect(0, 0, 512, 192);
      ctx.strokeStyle = '#ff4da6';
      ctx.lineWidth = 12;
      ctx.strokeRect(8, 8, 496, 176);

      // 霓虹粉紅發光文字
      ctx.fillStyle = '#ff66b3';
      ctx.shadowColor = '#ff1a8c';
      ctx.shadowBlur = 22;
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.font = 'bold 58px sans-serif';
      ctx.fillText('GAME', 256, 62);
      ctx.font = 'bold 54px "Microsoft JhengHei", sans-serif';
      ctx.fillText('電玩店', 256, 132);

      return new THREE.CanvasTexture(canvas);
    }

    const signBoard = new THREE.Mesh(
      new THREE.BoxGeometry(4.8, 1.8, 0.35),
      new THREE.MeshBasicMaterial({ map: createArcadeSignTexture() })
    );
    signBoard.position.set(0, ARCADE_H + 0.9, ARCADE_D / 2 + 0.25);
    arcadeGroup.add(signBoard);

    scene.add(arcadeGroup);

    // 電玩店加入碰撞箱
    colliders.push({
      minX: ARCADE_X - ARCADE_W / 2,
      maxX: ARCADE_X + ARCADE_W / 2,
      minZ: ARCADE_Z - ARCADE_D / 2,
      maxZ: ARCADE_Z + ARCADE_D / 2
    });

    // 電玩店門口世界座標（門正前方）
    const DOOR_WORLD_POS = new THREE.Vector3(ARCADE_X, 0, ARCADE_Z + ARCADE_D / 2 + 0.6);

    // --- 建立 8 棵樹（圓柱樹幹 + 圓錐樹冠） ---
    function createTree(x, z) {
      const tree = new THREE.Group();
      tree.position.set(x, 0, z);

      const trunk = new THREE.Mesh(
        new THREE.CylinderGeometry(0.25, 0.35, 1.5, 10),
        new THREE.MeshLambertMaterial({ color: 0x6f4e37 })
      );
      trunk.position.y = 0.75;
      trunk.castShadow = true;
      tree.add(trunk);

      const leaves = new THREE.Mesh(
        new THREE.ConeGeometry(1.3, 2.8, 12),
        new THREE.MeshLambertMaterial({ color: 0x2d6a4f })
      );
      leaves.position.y = 2.6;
      leaves.castShadow = true;
      tree.add(leaves);

      scene.add(tree);

      // 樹幹碰撞箱
      colliders.push({
        minX: x - 0.45,
        maxX: x + 0.45,
        minZ: z - 0.45,
        maxZ: z + 0.45
      });
    }

    const treePositions = [
      [-4.2, -5.0], [-15.0, -4.5], [-4.5, -15.5],
      [ 4.2, -5.0], [ 15.5, -5.5],
      [-4.5,  5.0], [-15.0, 15.0],
      [ 4.5,  5.0]
    ];
    treePositions.forEach(([tx, tz]) => createTree(tx, tz));

    // =========================================================================
    // 4. 建立主角（方塊身體、球形頭、圓柱手腳、紅色帽子）
    // =========================================================================
    const hero = new THREE.Group();
    hero.position.set(0, 0, 4); // 初始站在十字路口偏南處

    // 身體（藍色方塊）
    const torso = new THREE.Mesh(
      new THREE.BoxGeometry(0.7, 0.85, 0.42),
      new THREE.MeshLambertMaterial({ color: 0x2b7de9 })
    );
    torso.position.y = 1.05;
    torso.castShadow = true;
    hero.add(torso);

    // 頭部（膚色球體）
    const head = new THREE.Mesh(
      new THREE.SphereGeometry(0.34, 16, 16),
      new THREE.MeshLambertMaterial({ color: 0xffddb3 })
    );
    head.position.y = 1.82;
    head.castShadow = true;
    hero.add(head);

    // 紅色帽子（圓柱帽冠 + 扁圓柱帽簷）
    const hatGroup = new THREE.Group();
    hatGroup.position.set(0, 2.05, 0);
    const hatTop = new THREE.Mesh(
      new THREE.CylinderGeometry(0.31, 0.34, 0.24, 16),
      new THREE.MeshLambertMaterial({ color: 0xe63946 })
    );
    hatGroup.add(hatTop);
    const hatBrim = new THREE.Mesh(
      new THREE.CylinderGeometry(0.45, 0.45, 0.05, 16),
      new THREE.MeshLambertMaterial({ color: 0xd62828 })
    );
    hatBrim.position.set(0, -0.1, 0.08);
    hatGroup.add(hatBrim);
    hero.add(hatGroup);

    // 輔助函式：建立可擺動的手臂與腿（使用樞紐 Group 讓關節在肩膀與髖部）
    function createLimb(x, y, radius, length, color) {
      const pivot = new THREE.Group();
      pivot.position.set(x, y, 0);
      const mesh = new THREE.Mesh(
        new THREE.CylinderGeometry(radius, radius, length, 10),
        new THREE.MeshLambertMaterial({ color })
      );
      mesh.position.y = -length / 2;
      mesh.castShadow = true;
      pivot.add(mesh);
      return pivot;
    }

    const leftArm  = createLimb(-0.48, 1.42, 0.11, 0.65, 0xffddb3);
    const rightArm = createLimb( 0.48, 1.42, 0.11, 0.65, 0xffddb3);
    const leftLeg  = createLimb(-0.20, 0.65, 0.13, 0.65, 0x1d3557);
    const rightLeg = createLimb( 0.20, 0.65, 0.13, 0.65, 0x1d3557);

    hero.add(leftArm, rightArm, leftLeg, rightLeg);
    scene.add(hero);

    // =========================================================================
    // 5. 控制系統（鍵盤 WASD/方向鍵、滑鼠點擊地面移動、手機觸控按鈕）
    // =========================================================================
    const keys = { up: false, down: false, left: false, right: false };
    let clickTarget = null; // 滑鼠點擊地面的目標座標

    // 鍵盤按下與放開事件
    window.addEventListener('keydown', (e) => {
      if (state !== 'EXPLORE') return;
      const k = e.key.toLowerCase();
      if (e.key === 'ArrowUp' || k === 'w')    { keys.up = true; clickTarget = null; }
      if (e.key === 'ArrowDown' || k === 's')  { keys.down = true; clickTarget = null; }
      if (e.key === 'ArrowLeft' || k === 'a')  { keys.left = true; clickTarget = null; }
      if (e.key === 'ArrowRight' || k === 'd') { keys.right = true; clickTarget = null; }
      if (k === 'e') tryOpenDoor();
    });

    window.addEventListener('keyup', (e) => {
      const k = e.key.toLowerCase();
      if (e.key === 'ArrowUp' || k === 'w')    keys.up = false;
      if (e.key === 'ArrowDown' || k === 's')  keys.down = false;
      if (e.key === 'ArrowLeft' || k === 'a')  keys.left = false;
      if (e.key === 'ArrowRight' || k === 'd') keys.right = false;
    });

    // 手機觸控按鈕綁定
    function bindTouchBtn(id, keyName) {
      const btn = document.getElementById(id);
      const start = (e) => { e.preventDefault(); if (state === 'EXPLORE') { keys[keyName] = true; clickTarget = null; btn.classList.add('active'); } };
      const end   = (e) => { e.preventDefault(); keys[keyName] = false; btn.classList.remove('active'); };
      btn.addEventListener('touchstart', start, { passive: false });
      btn.addEventListener('touchend', end);
      btn.addEventListener('mousedown', start);
      btn.addEventListener('mouseup', end);
      btn.addEventListener('mouseleave', end);
    }
    bindTouchBtn('btn-up', 'up');
    bindTouchBtn('btn-down', 'down');
    bindTouchBtn('btn-left', 'left');
    bindTouchBtn('btn-right', 'right');

    // 手機「E」開門按鈕
    const btnAction = document.getElementById('btn-action');
    btnAction.addEventListener('touchstart', (e) => { e.preventDefault(); if (state === 'EXPLORE') tryOpenDoor(); }, { passive: false });
    btnAction.addEventListener('click', () => { if (state === 'EXPLORE') tryOpenDoor(); });

    // 滑鼠點擊小鎮地面移動（使用 Raycaster 射線偵測）
    const raycaster = new THREE.Raycaster();
    const pointer = new THREE.Vector2();
    renderer.domElement.addEventListener('pointerdown', (e) => {
      if (state !== 'EXPLORE') return;
      if (e.target !== renderer.domElement) return;
      pointer.x = (e.clientX / window.innerWidth) * 2 - 1;
      pointer.y = -(e.clientY / window.innerHeight) * 2 + 1;
      raycaster.setFromCamera(pointer, camera);
      const hits = raycaster.intersectObject(grass);
      if (hits.length > 0) {
        clickTarget = hits[0].point.clone();
        clickTarget.y = 0;
      }
    });

    // =========================================================================
    // 6. 狀態機與進店 / 出店 / postMessage 遊戲連動邏輯
    // =========================================================================
    // 狀態種類：EXPLORE(小鎮探索) | ENTERING(開門走進店裡) | IN_GAME(玩p5遊戲) | EXITING(過關跑出來歡呼)
    let state = 'EXPLORE';
    let stateTimer = 0;
    let doorAngle = 0;
    let walkTime = 0;

    const promptMsg = document.getElementById('prompt-msg');
    const clearBanner = document.getElementById('clear-banner');
    const fadeOverlay = document.getElementById('fade-overlay');
    const gameFrame = document.getElementById('game-frame');

    // 檢查主角是否在電玩店門口 2 公尺內
    function isNearArcadeDoor() {
      return hero.position.distanceTo(DOOR_WORLD_POS) <= 2.0;
    }

    // 按下 E 嘗試開門
    function tryOpenDoor() {
      if (!isNearArcadeDoor()) return;
      state = 'ENTERING';
      stateTimer = 0;
      clickTarget = null;
      keys.up = keys.down = keys.left = keys.right = false;
      promptMsg.style.display = 'none';
    }

    // 監聽來自 game/index.html 的過關訊息 { type: "game-cleared", score }
    window.addEventListener('message', (event) => {
      if (event.data && event.data.type === 'game-cleared') {
        const score = event.data.score ?? 0;
        // 關閉 iframe 遊戲畫面
        gameFrame.style.display = 'none';
        gameFrame.src = 'about:blank';

        // 顯示上方過關得分橫幅
        clearBanner.textContent = `闖關完成！得分 ${score} / 3`;
        clearBanner.style.display = 'block';

        // 讓主角從電玩店門內準備往外跑出來
        hero.position.set(ARCADE_X, 0, ARCADE_Z + ARCADE_D / 2 - 0.5);
        hero.rotation.y = 0; // 朝向南方（門外）
        doorAngle = -Math.PI * 0.55; // 門保持打開狀態
        doorPivot.rotation.y = doorAngle;

        fadeOverlay.style.opacity = '0';
        state = 'EXITING';
        stateTimer = 0;
      }
    });

    // =========================================================================
    // 7. 碰撞偵測與主動畫迴圈
    // =========================================================================
    const HERO_RADIUS = 0.45;
    const BOUNDARY = TOWN_SIZE / 2 - 0.6; // 小鎮邊界限制

    // 檢查某個位置是否會撞到房子、樹或走出小鎮
    function canMoveTo(nx, nz) {
      if (nx < -BOUNDARY || nx > BOUNDARY || nz < -BOUNDARY || nz > BOUNDARY) return false;
      for (const box of colliders) {
        if (
          nx + HERO_RADIUS > box.minX &&
          nx - HERO_RADIUS < box.maxX &&
          nz + HERO_RADIUS > box.minZ &&
          nz - HERO_RADIUS < box.maxZ
        ) {
          return false;
        }
      }
      return true;
    }

    // 讓手腳隨步伐擺動
    function animateLimbs(isMoving, dt) {
      if (isMoving) {
        walkTime += dt * 10;
        const swing = Math.sin(walkTime) * 0.65;
        leftLeg.rotation.x = swing;
        rightLeg.rotation.x = -swing;
        leftArm.rotation.x = -swing;
        rightArm.rotation.x = swing;
      } else {
        // 站立時手腳自然垂下
        leftLeg.rotation.x *= 0.8;
        rightLeg.rotation.x *= 0.8;
        leftArm.rotation.x *= 0.8;
        rightArm.rotation.x *= 0.8;
      }
    }

    const clock = new THREE.Clock();

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);

      if (state === 'EXPLORE') {
        const moveSpeed = 5.5;
        const turnSpeed = 3.2;
        let isMoving = false;

        // 1. 鍵盤 / 手機按鈕控制（前後移動 + 左右轉彎）
        if (keys.left)  hero.rotation.y += turnSpeed * dt;
        if (keys.right) hero.rotation.y -= turnSpeed * dt;

        let forward = 0;
        if (keys.up)   forward += 1;
        if (keys.down) forward -= 1;

        if (forward !== 0) {
          const dirX = Math.sin(hero.rotation.y) * forward;
          const dirZ = Math.cos(hero.rotation.y) * forward;
          const nextX = hero.position.x + dirX * moveSpeed * dt;
          const nextZ = hero.position.z + dirZ * moveSpeed * dt;

          // 分軸檢查碰撞，讓角色碰到牆壁時能順著牆邊滑動而不是卡死
          if (canMoveTo(nextX, hero.position.z)) hero.position.x = nextX;
          if (canMoveTo(hero.position.x, nextZ)) hero.position.z = nextZ;
          isMoving = true;
        }
        // 2. 滑鼠點擊地面自動走過去
        else if (clickTarget) {
          const dx = clickTarget.x - hero.position.x;
          const dz = clickTarget.z - hero.position.z;
          const dist = Math.hypot(dx, dz);
          if (dist > 0.15) {
            hero.rotation.y = Math.atan2(dx, dz);
            const step = Math.min(moveSpeed * dt, dist);
            const nextX = hero.position.x + (dx / dist) * step;
            const nextZ = hero.position.z + (dz / dist) * step;
            if (canMoveTo(nextX, nextZ)) {
              hero.position.x = nextX;
              hero.position.z = nextZ;
              isMoving = true;
            } else {
              clickTarget = null; // 撞到障礙物就停下來
            }
          } else {
            clickTarget = null;
          }
        }

        animateLimbs(isMoving, dt);

        // 靠近電玩店門口 2 公尺內顯示「按 E 開門」提示
        promptMsg.style.display = isNearArcadeDoor() ? 'block' : 'none';
      }

      // ===== 進店動畫：門轉開 -> 主角走進去 -> 畫面變黑 -> 載入 p5.js 遊戲 =====
      else if (state === 'ENTERING') {
        stateTimer += dt;

        // 0 ~ 0.7 秒：門繞著門邊向外轉開
        if (stateTimer < 0.7) {
          doorAngle = -Math.PI * 0.55 * (stateTimer / 0.7);
          doorPivot.rotation.y = doorAngle;
          hero.rotation.y = Math.PI; // 主角面向門內（北方）
        }
        // 0.7 ~ 1.6 秒：主角走進門裡，同時畫面漸黑
        else if (stateTimer < 1.6) {
          hero.position.z -= 2.4 * dt;
          animateLimbs(true, dt);
          if (stateTimer > 1.0) fadeOverlay.style.opacity = '1';
        }
        // 1.6 秒後：顯示全螢幕遊戲 iframe 並取得鍵盤焦點
        else {
          state = 'IN_GAME';
          gameFrame.style.display = 'block';
          gameFrame.src = 'game/index.html';
          gameFrame.onload = () => {
            gameFrame.contentWindow.focus();
          };
        }
      }

      // ===== 出店動畫：主角從門裡往外跑 -> 跳一下舉起雙手 -> 門關上 -> 恢復自由走動 =====
      else if (state === 'EXITING') {
        stateTimer += dt;

        // 0 ~ 0.8 秒：主角從門裡往外跑到門口空地
        if (stateTimer < 0.8) {
          hero.position.z += 2.6 * dt;
          animateLimbs(true, dt);
        }
        // 0.8 ~ 1.6 秒：開心地跳一下並高舉雙手
        else if (stateTimer < 1.6) {
          const jumpT = (stateTimer - 0.8) / 0.8;
          hero.position.y = Math.sin(jumpT * Math.PI) * 0.85; // 拋物線跳躍
          leftArm.rotation.x = Math.PI * 0.85;  // 高舉左手
          rightArm.rotation.x = Math.PI * 0.85; // 高舉右手
          leftLeg.rotation.x = 0;
          rightLeg.rotation.x = 0;
        }
        // 1.6 ~ 2.2 秒：落地、放下雙手、門慢慢關上
        else if (stateTimer < 2.2) {
          hero.position.y = 0;
          leftArm.rotation.x = 0;
          rightArm.rotation.x = 0;
          const closeT = 1 - (stateTimer - 1.6) / 0.6;
          doorPivot.rotation.y = -Math.PI * 0.55 * closeT;
        }
        // 2.2 秒後：門完全關好，恢復自由探索
        else {
          doorPivot.rotation.y = 0;
          state = 'EXPLORE';
        }
      }

      // ===== 相機跟隨：平滑跟在主角後上方 =====
      const camDistance = 6.2;
      const camHeight = 3.8;
      const targetCamX = hero.position.x - Math.sin(hero.rotation.y) * camDistance;
      const targetCamZ = hero.position.z - Math.cos(hero.rotation.y) * camDistance;

      camera.position.lerp(new THREE.Vector3(targetCamX, camHeight, targetCamZ), 0.12);
      camera.lookAt(hero.position.x, hero.position.y + 1.4, hero.position.z);

      renderer.render(scene, camera);
    }

    // 視窗大小改變時自動調整畫面比例
    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    animate();
  </script>
</body>
</html>
```
:::
::::

![貼圖_1]()

---

## 詢問AI_2

> 需求卡｜結果：成功｜2026/12/17 14:43:36

:::success
```tex!
可以產生一些3D動物 和一些人物在上面走動

【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_2
::::spoiler 按下顯示_程式碼_2
:::info
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>小鎮電玩店</title>
  <style>
    /* ===== 全局樣式設定：全螢幕無捲軸、防止手機誤觸反白 ===== */
    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
    }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: #111;
      font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
    }

    /* 3D 畫布容器 */
    #canvas-container {
      width: 100%;
      height: 100%;
      display: block;
    }

    /* ===== 提示文字（電腦版預設在畫面下方中央） ===== */
    #prompt-msg {
      position: fixed;
      bottom: 40px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(0, 0, 0, 0.78);
      color: #fff;
      padding: 12px 26px;
      border-radius: 30px;
      font-size: 20px;
      font-weight: bold;
      letter-spacing: 1px;
      border: 2px solid #ff4da6;
      box-shadow: 0 0 15px rgba(255, 77, 166, 0.6);
      display: none;
      z-index: 20;
      white-space: nowrap;
    }

    /* ===== 過關橫幅（畫面上方中央） ===== */
    #clear-banner {
      position: fixed;
      top: 28px;
      left: 50%;
      transform: translateX(-50%);
      background: linear-gradient(135deg, #ff2a85, #7b2cbf);
      color: #fff;
      padding: 14px 32px;
      border-radius: 16px;
      font-size: 24px;
      font-weight: bold;
      border: 3px solid #ffe066;
      box-shadow: 0 6px 24px rgba(0, 0, 0, 0.5);
      display: none;
      z-index: 25;
      white-space: nowrap;
    }

    /* ===== 轉場黑幕（進店與出店時的淡入淡出） ===== */
    #fade-overlay {
      position: fixed;
      inset: 0;
      background: #000;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.6s ease;
      z-index: 30;
    }

    /* ===== p5.js 電動玩具遊戲全螢幕 iframe ===== */
    #game-frame {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      border: none;
      display: none;
      z-index: 40;
      background: #000;
    }

    /* ===== 手機觸控按鈕群組（寬螢幕隱藏，手機或窄螢幕時顯示） ===== */
    #mobile-controls {
      display: none;
    }

    /* 左下角方向鍵十字盤 */
    #dpad {
      position: fixed;
      bottom: 24px;
      left: 24px;
      width: 156px;
      height: 156px;
      z-index: 22;
    }
    .dpad-btn {
      position: absolute;
      width: 50px;
      height: 50px;
      background: rgba(255, 255, 255, 0.35);
      border: 2px solid rgba(255, 255, 255, 0.8);
      border-radius: 12px;
      color: #fff;
      font-size: 22px;
      font-weight: bold;
      display: flex;
      align-items: center;
      justify-content: center;
      touch-action: none;
    }
    .dpad-btn:active, .dpad-btn.active {
      background: rgba(255, 77, 166, 0.75);
    }
    #btn-up    { top: 0; left: 53px; }
    #btn-down  { bottom: 0; left: 53px; }
    #btn-left  { top: 53px; left: 0; }
    #btn-right { top: 53px; right: 0; }

    /* 右下角圓形 E 開門按鈕 */
    #btn-action {
      position: fixed;
      bottom: 36px;
      right: 28px;
      width: 76px;
      height: 76px;
      border-radius: 50%;
      background: rgba(255, 42, 133, 0.75);
      border: 3px solid #fff;
      color: #fff;
      font-size: 28px;
      font-weight: bold;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.4);
      z-index: 22;
      touch-action: none;
    }
    #btn-action:active {
      transform: scale(0.92);
      background: rgba(255, 42, 133, 1);
    }

    /* ===== 手機版版面調整（螢幕寬度 <= 900px 或觸控裝置） ===== */
    @media (max-width: 900px), (pointer: coarse) {
      #mobile-controls {
        display: block;
      }
      /* 手機時提示文字改放畫面上方，避免被手指擋住 */
      #prompt-msg {
        bottom: auto;
        top: 84px;
        font-size: 18px;
        padding: 10px 20px;
      }
      #clear-banner {
        top: 20px;
        font-size: 18px;
        padding: 10px 20px;
      }
    }
  </style>

  <!-- 設定 importmap，讓程式直接載入本機的 lib/three.module.js -->
  <script type="importmap">
    {
      "imports": {
        "three": "./lib/three.module.js"
      }
    }
  </script>
</head>
<body>
  <!-- 3D 畫布與 UI 介面 -->
  <div id="canvas-container"></div>
  <div id="prompt-msg">按 E 開門</div>
  <div id="clear-banner">闖關完成！得分 0 / 3</div>
  <div id="fade-overlay"></div>

  <!-- 內嵌 p5.js 遊戲的 iframe -->
  <iframe id="game-frame" title="角色闖關測驗"></iframe>

  <!-- 手機觸控按鈕 -->
  <div id="mobile-controls">
    <div id="dpad">
      <button class="dpad-btn" id="btn-up">↑</button>
      <button class="dpad-btn" id="btn-down">↓</button>
      <button class="dpad-btn" id="btn-left">←</button>
      <button class="dpad-btn" id="btn-right">→</button>
    </div>
    <button id="btn-action">E</button>
  </div>

  <script type="module">
    import * as THREE from 'three';

    // =========================================================================
    // 1. 基本場景、相機與渲染器初始化
    // =========================================================================
    const container = document.getElementById('canvas-container');
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x87ceeb); // 晴朗天空藍
    scene.fog = new THREE.Fog(0x87ceeb, 25, 65);  // 遠景微霧增加立體感

    // 透視相機：視角 60 度
    const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 100);

    // WebGL 渲染器：開啟抗鋸齒與陰影
    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    container.appendChild(renderer.domElement);

    // 環境光與太陽光（平行光，負責產生影子）
    const ambientLight = new THREE.AmbientLight(0xffffff, 0.65);
    scene.add(ambientLight);

    const dirLight = new THREE.DirectionalLight(0xffffff, 0.9);
    dirLight.position.set(15, 25, 18);
    dirLight.castShadow = true;
    dirLight.shadow.mapSize.width = 1024;
    dirLight.shadow.mapSize.height = 1024;
    dirLight.shadow.camera.near = 1;
    dirLight.shadow.camera.far = 60;
    const d = 22;
    dirLight.shadow.camera.left = -d;
    dirLight.shadow.camera.right = d;
    dirLight.shadow.camera.top = d;
    dirLight.shadow.camera.bottom = -d;
    scene.add(dirLight);

    // =========================================================================
    // 2. 打造 40x40 小鎮地面與十字道路
    // =========================================================================
    const TOWN_SIZE = 40; // 小鎮總寬度 40 公尺（座標範圍 -20 ~ +20）

    // 40x40 綠色草地
    const grassGeo = new THREE.PlaneGeometry(TOWN_SIZE, TOWN_SIZE);
    const grassMat = new THREE.MeshLambertMaterial({ color: 0x5cb85c });
    const grass = new THREE.Mesh(grassGeo, grassMat);
    grass.rotation.x = -Math.PI / 2;
    grass.receiveShadow = true;
    scene.add(grass);

    // 十字柏油道路（稍微抬高 y=0.02 避免跟草地重疊閃爍）
    const roadMat = new THREE.MeshLambertMaterial({ color: 0x3b3b42 });
    const roadNS = new THREE.Mesh(new THREE.PlaneGeometry(4.4, TOWN_SIZE), roadMat);
    roadNS.rotation.x = -Math.PI / 2;
    roadNS.position.y = 0.02;
    roadNS.receiveShadow = true;
    scene.add(roadNS);

    const roadEW = new THREE.Mesh(new THREE.PlaneGeometry(TOWN_SIZE, 4.4), roadMat);
    roadEW.rotation.x = -Math.PI / 2;
    roadEW.position.y = 0.02;
    roadEW.receiveShadow = true;
    scene.add(roadEW);

    // 道路中央白色虛線
    const lineMat = new THREE.MeshBasicMaterial({ color: 0xffffff });
    for (let i = -18; i <= 18; i += 3) {
      if (Math.abs(i) < 2.5) continue; // 十字路口中央留空
      const dashNS = new THREE.Mesh(new THREE.PlaneGeometry(0.18, 1.4), lineMat);
      dashNS.rotation.x = -Math.PI / 2;
      dashNS.position.set(0, 0.03, i);
      scene.add(dashNS);

      const dashEW = new THREE.Mesh(new THREE.PlaneGeometry(1.4, 0.18), lineMat);
      dashEW.rotation.x = -Math.PI / 2;
      dashEW.position.set(i, 0.03, 0);
      scene.add(dashEW);
    }

    // =========================================================================
    // 3. 建造 4 棟房子（含深紫色電玩店與會轉開的門）與 8 棵樹
    // =========================================================================
    // 碰撞箱陣列：記錄每棟房子與樹的矩形範圍 { minX, maxX, minZ, maxZ }
    const colliders = [];

    // 輔助函式：建立一般小屋（方塊身體 + 四角錐屋頂 + 裝飾門）
    function createHouse(x, z, w, h, d, wallColor, roofColor, doorSide) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);

      // 房子主體方塊
      const body = new THREE.Mesh(
        new THREE.BoxGeometry(w, h, d),
        new THREE.MeshLambertMaterial({ color: wallColor })
      );
      body.position.y = h / 2;
      body.castShadow = true;
      body.receiveShadow = true;
      group.add(body);

      // 四角錐屋頂（ConeGeometry 設定 4 邊形就是四角錐）
      const roofH = h * 0.65;
      const roofRadius = Math.max(w, d) * 0.78;
      const roof = new THREE.Mesh(
        new THREE.ConeGeometry(roofRadius, roofH, 4),
        new THREE.MeshLambertMaterial({ color: roofColor })
      );
      roof.position.y = h + roofH / 2;
      roof.rotation.y = Math.PI / 4; // 旋轉 45 度讓底邊對齊牆壁
      roof.castShadow = true;
      group.add(roof);

      // 裝飾用大門
      const door = new THREE.Mesh(
        new THREE.BoxGeometry(1.1, 2.0, 0.15),
        new THREE.MeshLambertMaterial({ color: 0x5c3a21 })
      );
      door.position.y = 1.0;
      if (doorSide === 'south') door.position.z = d / 2 + 0.05;
      if (doorSide === 'north') door.position.z = -d / 2 - 0.05;
      if (doorSide === 'east')  { door.position.x = w / 2 + 0.05; door.rotation.y = Math.PI / 2; }
      if (doorSide === 'west')  { door.position.x = -w / 2 - 0.05; door.rotation.y = Math.PI / 2; }
      group.add(door);

      scene.add(group);

      // 加入碰撞箱
      colliders.push({
        minX: x - w / 2,
        maxX: x + w / 2,
        minZ: z - d / 2,
        maxZ: z + d / 2
      });
    }

    // 建立 3 棟不同顏色的一般房子（分布在道路四個象限其中三個）
    createHouse(-9.5, -9.5, 5.2, 3.6, 5.0, 0xf4a261, 0xe76f51, 'south'); // 暖橘色房子（西北區）
    createHouse(-9.5,  9.5, 5.0, 3.4, 5.2, 0x4ea8de, 0x1d3557, 'east');  // 天藍色房子（西南區）
    createHouse( 9.5,  9.5, 5.4, 3.8, 4.8, 0xf9c74f, 0x90be6d, 'west');  // 鵝黃色房子（東南區）

    // --- 建立第 4 棟：深紫色大電玩店（東北區，大門朝南面向十字路口） ---
    const ARCADE_X = 9.5;
    const ARCADE_Z = -9.5;
    const ARCADE_W = 7.2;
    const ARCADE_H = 4.6;
    const ARCADE_D = 6.2;

    const arcadeGroup = new THREE.Group();
    arcadeGroup.position.set(ARCADE_X, 0, ARCADE_Z);

    // 深紫色主體牆壁
    const arcadeBody = new THREE.Mesh(
      new THREE.BoxGeometry(ARCADE_W, ARCADE_H, ARCADE_D),
      new THREE.MeshLambertMaterial({ color: 0x3c1642 })
    );
    arcadeBody.position.y = ARCADE_H / 2;
    arcadeBody.castShadow = true;
    arcadeBody.receiveShadow = true;
    arcadeGroup.add(arcadeBody);

    // 電玩店四角錐屋頂
    const arcadeRoofH = 2.6;
    const arcadeRoof = new THREE.Mesh(
      new THREE.ConeGeometry(Math.max(ARCADE_W, ARCADE_D) * 0.78, arcadeRoofH, 4),
      new THREE.MeshLambertMaterial({ color: 0x240046 })
    );
    arcadeRoof.position.y = ARCADE_H + arcadeRoofH / 2;
    arcadeRoof.rotation.y = Math.PI / 4;
    arcadeRoof.castShadow = true;
    arcadeGroup.add(arcadeRoof);

    // 黑色門框底板（開門時看得到深色門內）
    const doorWidth = 1.5;
    const doorHeight = 2.5;
    const doorFrontZ = ARCADE_D / 2;
    const doorInside = new THREE.Mesh(
      new THREE.PlaneGeometry(doorWidth, doorHeight),
      new THREE.MeshBasicMaterial({ color: 0x09050d })
    );
    doorInside.position.set(0, doorHeight / 2, doorFrontZ + 0.02);
    arcadeGroup.add(doorInside);

    // 會繞著門邊轉開的門片（利用 Pivot 樞紐群組讓旋轉軸心在門的左側邊緣）
    const doorPivot = new THREE.Group();
    doorPivot.position.set(-doorWidth / 2, 0, doorFrontZ + 0.04); // 門鉸鏈在左側
    const doorMesh = new THREE.Mesh(
      new THREE.BoxGeometry(doorWidth, doorHeight, 0.14),
      new THREE.MeshLambertMaterial({ color: 0xff2a85 }) // 亮粉紅電玩店大門
    );
    doorMesh.position.set(doorWidth / 2, doorHeight / 2, 0); // 門板往右延伸
    doorMesh.castShadow = true;
    doorPivot.add(doorMesh);
    arcadeGroup.add(doorPivot);

    // 用 CanvasTexture 製作屋頂霓虹招牌「GAME 電玩店」
    function createArcadeSignTexture() {
      const canvas = document.createElement('canvas');
      canvas.width = 512;
      canvas.height = 192;
      const ctx = canvas.getContext('2d');

      // 深色招牌底板與外框
      ctx.fillStyle = '#140824';
      ctx.fillRect(0, 0, 512, 192);
      ctx.strokeStyle = '#ff4da6';
      ctx.lineWidth = 12;
      ctx.strokeRect(8, 8, 496, 176);

      // 霓虹粉紅發光文字
      ctx.fillStyle = '#ff66b3';
      ctx.shadowColor = '#ff1a8c';
      ctx.shadowBlur = 22;
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.font = 'bold 58px sans-serif';
      ctx.fillText('GAME', 256, 62);
      ctx.font = 'bold 54px "Microsoft JhengHei", sans-serif';
      ctx.fillText('電玩店', 256, 132);

      return new THREE.CanvasTexture(canvas);
    }

    const signBoard = new THREE.Mesh(
      new THREE.BoxGeometry(4.8, 1.8, 0.35),
      new THREE.MeshBasicMaterial({ map: createArcadeSignTexture() })
    );
    signBoard.position.set(0, ARCADE_H + 0.9, ARCADE_D / 2 + 0.25);
    arcadeGroup.add(signBoard);

    scene.add(arcadeGroup);

    // 電玩店加入碰撞箱
    colliders.push({
      minX: ARCADE_X - ARCADE_W / 2,
      maxX: ARCADE_X + ARCADE_W / 2,
      minZ: ARCADE_Z - ARCADE_D / 2,
      maxZ: ARCADE_Z + ARCADE_D / 2
    });

    // 電玩店門口世界座標（門正前方）
    const DOOR_WORLD_POS = new THREE.Vector3(ARCADE_X, 0, ARCADE_Z + ARCADE_D / 2 + 0.6);

    // --- 建立 8 棵樹（圓柱樹幹 + 圓錐樹冠） ---
    function createTree(x, z) {
      const tree = new THREE.Group();
      tree.position.set(x, 0, z);

      const trunk = new THREE.Mesh(
        new THREE.CylinderGeometry(0.25, 0.35, 1.5, 10),
        new THREE.MeshLambertMaterial({ color: 0x6f4e37 })
      );
      trunk.position.y = 0.75;
      trunk.castShadow = true;
      tree.add(trunk);

      const leaves = new THREE.Mesh(
        new THREE.ConeGeometry(1.3, 2.8, 12),
        new THREE.MeshLambertMaterial({ color: 0x2d6a4f })
      );
      leaves.position.y = 2.6;
      leaves.castShadow = true;
      tree.add(leaves);

      scene.add(tree);

      // 樹幹碰撞箱
      colliders.push({
        minX: x - 0.45,
        maxX: x + 0.45,
        minZ: z - 0.45,
        maxZ: z + 0.45
      });
    }

    const treePositions = [
      [-4.2, -5.0], [-15.0, -4.5], [-4.5, -15.5],
      [ 4.2, -5.0], [ 15.5, -5.5],
      [-4.5,  5.0], [-15.0, 15.0],
      [ 4.5,  5.0]
    ];
    treePositions.forEach(([tx, tz]) => createTree(tx, tz));

    // =========================================================================
    // 4. 建立主角（方塊身體、球形頭、圓柱手腳、紅色帽子）
    // =========================================================================
    const hero = new THREE.Group();
    hero.position.set(0, 0, 4); // 初始站在十字路口偏南處

    // 身體（藍色方塊）
    const torso = new THREE.Mesh(
      new THREE.BoxGeometry(0.7, 0.85, 0.42),
      new THREE.MeshLambertMaterial({ color: 0x2b7de9 })
    );
    torso.position.y = 1.05;
    torso.castShadow = true;
    hero.add(torso);

    // 頭部（膚色球體）
    const head = new THREE.Mesh(
      new THREE.SphereGeometry(0.34, 16, 16),
      new THREE.MeshLambertMaterial({ color: 0xffddb3 })
    );
    head.position.y = 1.82;
    head.castShadow = true;
    hero.add(head);

    // 紅色帽子（圓柱帽冠 + 扁圓柱帽簷）
    const hatGroup = new THREE.Group();
    hatGroup.position.set(0, 2.05, 0);
    const hatTop = new THREE.Mesh(
      new THREE.CylinderGeometry(0.31, 0.34, 0.24, 16),
      new THREE.MeshLambertMaterial({ color: 0xe63946 })
    );
    hatGroup.add(hatTop);
    const hatBrim = new THREE.Mesh(
      new THREE.CylinderGeometry(0.45, 0.45, 0.05, 16),
      new THREE.MeshLambertMaterial({ color: 0xd62828 })
    );
    hatBrim.position.set(0, -0.1, 0.08);
    hatGroup.add(hatBrim);
    hero.add(hatGroup);

    // 輔助函式：建立可擺動的手臂與腿（使用樞紐 Group 讓關節在肩膀與髖部）
    function createLimb(x, y, radius, length, color) {
      const pivot = new THREE.Group();
      pivot.position.set(x, y, 0);
      const mesh = new THREE.Mesh(
        new THREE.CylinderGeometry(radius, radius, length, 10),
        new THREE.MeshLambertMaterial({ color })
      );
      mesh.position.y = -length / 2;
      mesh.castShadow = true;
      pivot.add(mesh);
      return pivot;
    }

    const leftArm  = createLimb(-0.48, 1.42, 0.11, 0.65, 0xffddb3);
    const rightArm = createLimb( 0.48, 1.42, 0.11, 0.65, 0xffddb3);
    const leftLeg  = createLimb(-0.20, 0.65, 0.13, 0.65, 0x1d3557);
    const rightLeg = createLimb( 0.20, 0.65, 0.13, 0.65, 0x1d3557);

    hero.add(leftArm, rightArm, leftLeg, rightLeg);
    scene.add(hero);

    // =========================================================================
    // 5. 建立小鎮裡自由走動的 3D 動物（小狗、小羊）與路人 NPC
    // =========================================================================
    const wanderers = []; // 存放所有會在小鎮散步的動物與路人

    // 輔助函式：建立四腳動物（小狗或小羊）
    function createAnimal(type, x, z) {
      const animal = new THREE.Group();
      animal.position.set(x, 0, z);

      const isDog = type === 'dog';
      const bodyColor = isDog ? 0xc68642 : 0xf8f9fa; // 棕色小狗 / 白色小羊
      const earColor  = isDog ? 0x6f4e37 : 0xadb5bd;

      // 身體方塊
      const body = new THREE.Mesh(
        new THREE.BoxGeometry(0.45, 0.4, 0.85),
        new THREE.MeshLambertMaterial({ color: bodyColor })
      );
      body.position.y = 0.45;
      body.castShadow = true;
      animal.add(body);

      // 頭部方塊
      const headMesh = new THREE.Mesh(
        new THREE.BoxGeometry(0.38, 0.36, 0.4),
        new THREE.MeshLambertMaterial({ color: bodyColor })
      );
      headMesh.position.set(0, 0.68, 0.48);
      headMesh.castShadow = true;
      animal.add(headMesh);

      // 兩隻小耳朵
      const earGeo = new THREE.BoxGeometry(0.1, 0.18, 0.1);
      const earMat = new THREE.MeshLambertMaterial({ color: earColor });
      const earL = new THREE.Mesh(earGeo, earMat);
      earL.position.set(-0.15, 0.9, 0.45);
      const earR = new THREE.Mesh(earGeo, earMat);
      earR.position.set( 0.15, 0.9, 0.45);
      animal.add(earL, earR);

      // 小尾巴
      const tail = new THREE.Mesh(
        new THREE.BoxGeometry(0.1, 0.1, 0.25),
        new THREE.MeshLambertMaterial({ color: earColor })
      );
      tail.position.set(0, 0.58, -0.48);
      tail.rotation.x = 0.5;
      animal.add(tail);

      // 四隻腳（使用樞紐方便走路前後擺動）
      const legFL = createLimb(-0.14, 0.3, 0.06, 0.3, earColor);
      legFL.position.z = 0.28;
      const legFR = createLimb( 0.14, 0.3, 0.06, 0.3, earColor);
      legFR.position.z = 0.28;
      const legBL = createLimb(-0.14, 0.3, 0.06, 0.3, earColor);
      legBL.position.z = -0.28;
      const legBR = createLimb( 0.14, 0.3, 0.06, 0.3, earColor);
      legBR.position.z = -0.28;
      animal.add(legFL, legFR, legBL, legBR);

      scene.add(animal);

      wanderers.push({
        group: animal,
        kind: 'animal',
        limbs: [legFL, legFR, legBL, legBR],
        tail,
        speed: isDog ? 2.1 : 1.3,
        dirAngle: Math.random() * Math.PI * 2,
        changeTimer: 1 + Math.random() * 3,
        walkPhase: Math.random() * 6
      });
    }

    // 輔助函式：建立在小鎮散步的路人 NPC（不同衣服與帽子顏色）
    function createTownNPC(x, z, shirtColor, pantsColor, hatColor) {
      const npc = new THREE.Group();
      npc.position.set(x, 0, z);

      const npcTorso = new THREE.Mesh(
        new THREE.BoxGeometry(0.66, 0.82, 0.4),
        new THREE.MeshLambertMaterial({ color: shirtColor })
      );
      npcTorso.position.y = 1.02;
      npcTorso.castShadow = true;
      npc.add(npcTorso);

      const npcHead = new THREE.Mesh(
        new THREE.SphereGeometry(0.32, 14, 14),
        new THREE.MeshLambertMaterial({ color: 0xffe0bd })
      );
      npcHead.position.y = 1.76;
      npcHead.castShadow = true;
      npc.add(npcHead);

      // 小圓帽或髮飾
      const cap = new THREE.Mesh(
        new THREE.CylinderGeometry(0.28, 0.32, 0.18, 14),
        new THREE.MeshLambertMaterial({ color: hatColor })
      );
      cap.position.y = 2.02;
      npc.add(cap);

      const nArmL = createLimb(-0.45, 1.38, 0.1, 0.6, 0xffe0bd);
      const nArmR = createLimb( 0.45, 1.38, 0.1, 0.6, 0xffe0bd);
      const nLegL = createLimb(-0.18, 0.62, 0.12, 0.62, pantsColor);
      const nLegR = createLimb( 0.18, 0.62, 0.12, 0.62, pantsColor);
      npc.add(nArmL, nArmR, nLegL, nLegR);

      scene.add(npc);

      wanderers.push({
        group: npc,
        kind: 'human',
        limbs: [nArmL, nArmR, nLegL, nLegR],
        speed: 1.8 + Math.random() * 0.6,
        dirAngle: Math.random() * Math.PI * 2,
        changeTimer: 1.5 + Math.random() * 3,
        walkPhase: Math.random() * 6
      });
    }

    // 產生 4 隻 3D 動物（2 隻小狗、2 隻小羊）與 3 位小鎮居民
    createAnimal('dog', -3.5, -2.5);
    createAnimal('dog',  6.5,  3.5);
    createAnimal('sheep', -12.5,  2.8);
    createAnimal('sheep',  12.5, -2.2);

    createTownNPC(-1.2, -7.0, 0x38b000, 0x2b2d42, 0xffbe0b); // 綠衣黃帽路人
    createTownNPC( 1.4,  8.5, 0xff758f, 0x3d405b, 0xffffff); // 粉衣白帽路人
    createTownNPC(-7.5,  1.2, 0x9b5de5, 0x22223b, 0x00bbf9); // 紫衣藍帽路人

    // 更新所有動物與路人的自主散步、避障與四肢擺動
    function updateWanderers(dt) {
      for (const w of wanderers) {
        w.changeTimer -= dt;
        // 定時隨機換個方向散步
        if (w.changeTimer <= 0) {
          w.dirAngle += (Math.random() - 0.5) * Math.PI * 1.4;
          w.changeTimer = 2.0 + Math.random() * 3.0;
        }

        const vx = Math.sin(w.dirAngle) * w.speed * dt;
        const vz = Math.cos(w.dirAngle) * w.speed * dt;
        const nx = w.group.position.x + vx;
        const nz = w.group.position.z + vz;

        // 檢查是否會撞到房子、樹、電玩店門口或走出邊界
        const nearDoor = Math.hypot(nx - DOOR_WORLD_POS.x, nz - DOOR_WORLD_POS.z) < 2.4;
        if (canMoveTo(nx, nz) && !nearDoor) {
          w.group.position.x = nx;
          w.group.position.z = nz;
        } else {
          // 遇到障礙物就轉向
          w.dirAngle += Math.PI * 0.65 + (Math.random() - 0.5) * 0.5;
          w.changeTimer = 1.5;
        }

        w.group.rotation.y = w.dirAngle;
        w.walkPhase += dt * w.speed * 5.5;
        const swing = Math.sin(w.walkPhase) * 0.55;

        if (w.kind === 'animal') {
          // 四腳動物對角線步伐擺動 + 搖尾巴
          w.limbs[0].rotation.x = swing;
          w.limbs[3].rotation.x = swing;
          w.limbs[1].rotation.x = -swing;
          w.limbs[2].rotation.x = -swing;
          if (w.tail) w.tail.rotation.y = Math.sin(w.walkPhase * 1.8) * 0.45;
        } else {
          // 路人手腳反向擺動
          w.limbs[0].rotation.x = -swing;
          w.limbs[1].rotation.x = swing;
          w.limbs[2].rotation.x = swing;
          w.limbs[3].rotation.x = -swing;
        }
      }
    }

    // =========================================================================
    // 6. 控制系統（鍵盤 WASD/方向鍵、滑鼠點擊地面移動、手機觸控按鈕）
    // =========================================================================
    const keys = { up: false, down: false, left: false, right: false };
    let clickTarget = null; // 滑鼠點擊地面的目標座標

    // 鍵盤按下與放開事件
    window.addEventListener('keydown', (e) => {
      if (state !== 'EXPLORE') return;
      const k = e.key.toLowerCase();
      if (e.key === 'ArrowUp' || k === 'w')    { keys.up = true; clickTarget = null; }
      if (e.key === 'ArrowDown' || k === 's')  { keys.down = true; clickTarget = null; }
      if (e.key === 'ArrowLeft' || k === 'a')  { keys.left = true; clickTarget = null; }
      if (e.key === 'ArrowRight' || k === 'd') { keys.right = true; clickTarget = null; }
      if (k === 'e') tryOpenDoor();
    });

    window.addEventListener('keyup', (e) => {
      const k = e.key.toLowerCase();
      if (e.key === 'ArrowUp' || k === 'w')    keys.up = false;
      if (e.key === 'ArrowDown' || k === 's')  keys.down = false;
      if (e.key === 'ArrowLeft' || k === 'a')  keys.left = false;
      if (e.key === 'ArrowRight' || k === 'd') keys.right = false;
    });

    // 手機觸控按鈕綁定
    function bindTouchBtn(id, keyName) {
      const btn = document.getElementById(id);
      const start = (e) => { e.preventDefault(); if (state === 'EXPLORE') { keys[keyName] = true; clickTarget = null; btn.classList.add('active'); } };
      const end   = (e) => { e.preventDefault(); keys[keyName] = false; btn.classList.remove('active'); };
      btn.addEventListener('touchstart', start, { passive: false });
      btn.addEventListener('touchend', end);
      btn.addEventListener('mousedown', start);
      btn.addEventListener('mouseup', end);
      btn.addEventListener('mouseleave', end);
    }
    bindTouchBtn('btn-up', 'up');
    bindTouchBtn('btn-down', 'down');
    bindTouchBtn('btn-left', 'left');
    bindTouchBtn('btn-right', 'right');

    // 手機「E」開門按鈕
    const btnAction = document.getElementById('btn-action');
    btnAction.addEventListener('touchstart', (e) => { e.preventDefault(); if (state === 'EXPLORE') tryOpenDoor(); }, { passive: false });
    btnAction.addEventListener('click', () => { if (state === 'EXPLORE') tryOpenDoor(); });

    // 滑鼠點擊小鎮地面移動（使用 Raycaster 射線偵測）
    const raycaster = new THREE.Raycaster();
    const pointer = new THREE.Vector2();
    renderer.domElement.addEventListener('pointerdown', (e) => {
      if (state !== 'EXPLORE') return;
      if (e.target !== renderer.domElement) return;
      pointer.x = (e.clientX / window.innerWidth) * 2 - 1;
      pointer.y = -(e.clientY / window.innerHeight) * 2 + 1;
      raycaster.setFromCamera(pointer, camera);
      const hits = raycaster.intersectObject(grass);
      if (hits.length > 0) {
        clickTarget = hits[0].point.clone();
        clickTarget.y = 0;
      }
    });

    // =========================================================================
    // 7. 狀態機與進店 / 出店 / postMessage 遊戲連動邏輯
    // =========================================================================
    // 狀態種類：EXPLORE(小鎮探索) | ENTERING(開門走進店裡) | IN_GAME(玩p5遊戲) | EXITING(過關跑出來歡呼)
    let state = 'EXPLORE';
    let stateTimer = 0;
    let doorAngle = 0;
    let walkTime = 0;

    const promptMsg = document.getElementById('prompt-msg');
    const clearBanner = document.getElementById('clear-banner');
    const fadeOverlay = document.getElementById('fade-overlay');
    const gameFrame = document.getElementById('game-frame');

    // 檢查主角是否在電玩店門口 2 公尺內
    function isNearArcadeDoor() {
      return hero.position.distanceTo(DOOR_WORLD_POS) <= 2.0;
    }

    // 按下 E 嘗試開門
    function tryOpenDoor() {
      if (!isNearArcadeDoor()) return;
      state = 'ENTERING';
      stateTimer = 0;
      clickTarget = null;
      keys.up = keys.down = keys.left = keys.right = false;
      promptMsg.style.display = 'none';
    }

    // 監聽來自 game/index.html 的過關訊息 { type: "game-cleared", score }
    window.addEventListener('message', (event) => {
      if (event.data && event.data.type === 'game-cleared') {
        const score = event.data.score ?? 0;
        // 關閉 iframe 遊戲畫面
        gameFrame.style.display = 'none';
        gameFrame.src = 'about:blank';

        // 顯示上方過關得分橫幅
        clearBanner.textContent = `闖關完成！得分 ${score} / 3`;
        clearBanner.style.display = 'block';

        // 讓主角從電玩店門內準備往外跑出來
        hero.position.set(ARCADE_X, 0, ARCADE_Z + ARCADE_D / 2 - 0.5);
        hero.rotation.y = 0; // 朝向南方（門外）
        doorAngle = -Math.PI * 0.55; // 門保持打開狀態
        doorPivot.rotation.y = doorAngle;

        fadeOverlay.style.opacity = '0';
        state = 'EXITING';
        stateTimer = 0;
      }
    });

    // =========================================================================
    // 8. 碰撞偵測與主動畫迴圈
    // =========================================================================
    const HERO_RADIUS = 0.45;
    const BOUNDARY = TOWN_SIZE / 2 - 0.6; // 小鎮邊界限制

    // 檢查某個位置是否會撞到房子、樹或走出小鎮
    function canMoveTo(nx, nz) {
      if (nx < -BOUNDARY || nx > BOUNDARY || nz < -BOUNDARY || nz > BOUNDARY) return false;
      for (const box of colliders) {
        if (
          nx + HERO_RADIUS > box.minX &&
          nx - HERO_RADIUS < box.maxX &&
          nz + HERO_RADIUS > box.minZ &&
          nz - HERO_RADIUS < box.maxZ
        ) {
          return false;
        }
      }
      return true;
    }

    // 讓主角手腳隨步伐擺動
    function animateLimbs(isMoving, dt) {
      if (isMoving) {
        walkTime += dt * 10;
        const swing = Math.sin(walkTime) * 0.65;
        leftLeg.rotation.x = swing;
        rightLeg.rotation.x = -swing;
        leftArm.rotation.x = -swing;
        rightArm.rotation.x = swing;
      } else {
        // 站立時手腳自然垂下
        leftLeg.rotation.x *= 0.8;
        rightLeg.rotation.x *= 0.8;
        leftArm.rotation.x *= 0.8;
        rightArm.rotation.x *= 0.8;
      }
    }

    const clock = new THREE.Clock();

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);

      // 更新小鎮上的 3D 動物與路人走動
      updateWanderers(dt);

      if (state === 'EXPLORE') {
        const moveSpeed = 5.5;
        const turnSpeed = 3.2;
        let isMoving = false;

        // 1. 鍵盤 / 手機按鈕控制（前後移動 + 左右轉彎）
        if (keys.left)  hero.rotation.y += turnSpeed * dt;
        if (keys.right) hero.rotation.y -= turnSpeed * dt;

        let forward = 0;
        if (keys.up)   forward += 1;
        if (keys.down) forward -= 1;

        if (forward !== 0) {
          const dirX = Math.sin(hero.rotation.y) * forward;
          const dirZ = Math.cos(hero.rotation.y) * forward;
          const nextX = hero.position.x + dirX * moveSpeed * dt;
          const nextZ = hero.position.z + dirZ * moveSpeed * dt;

          // 分軸檢查碰撞，讓角色碰到牆壁時能順著牆邊滑動而不是卡死
          if (canMoveTo(nextX, hero.position.z)) hero.position.x = nextX;
          if (canMoveTo(hero.position.x, nextZ)) hero.position.z = nextZ;
          isMoving = true;
        }
        // 2. 滑鼠點擊地面自動走過去
        else if (clickTarget) {
          const dx = clickTarget.x - hero.position.x;
          const dz = clickTarget.z - hero.position.z;
          const dist = Math.hypot(dx, dz);
          if (dist > 0.15) {
            hero.rotation.y = Math.atan2(dx, dz);
            const step = Math.min(moveSpeed * dt, dist);
            const nextX = hero.position.x + (dx / dist) * step;
            const nextZ = hero.position.z + (dz / dist) * step;
            if (canMoveTo(nextX, nextZ)) {
              hero.position.x = nextX;
              hero.position.z = nextZ;
              isMoving = true;
            } else {
              clickTarget = null; // 撞到障礙物就停下來
            }
          } else {
            clickTarget = null;
          }
        }

        animateLimbs(isMoving, dt);

        // 靠近電玩店門口 2 公尺內顯示「按 E 開門」提示
        promptMsg.style.display = isNearArcadeDoor() ? 'block' : 'none';
      }

      // ===== 進店動畫：門轉開 -> 主角走進去 -> 畫面變黑 -> 載入 p5.js 遊戲 =====
      else if (state === 'ENTERING') {
        stateTimer += dt;

        // 0 ~ 0.7 秒：門繞著門邊向外轉開
        if (stateTimer < 0.7) {
          doorAngle = -Math.PI * 0.55 * (stateTimer / 0.7);
          doorPivot.rotation.y = doorAngle;
          hero.rotation.y = Math.PI; // 主角面向門內（北方）
        }
        // 0.7 ~ 1.6 秒：主角走進門裡，同時畫面漸黑
        else if (stateTimer < 1.6) {
          hero.position.z -= 2.4 * dt;
          animateLimbs(true, dt);
          if (stateTimer > 1.0) fadeOverlay.style.opacity = '1';
        }
        // 1.6 秒後：顯示全螢幕遊戲 iframe 並取得鍵盤焦點
        else {
          state = 'IN_GAME';
          gameFrame.style.display = 'block';
          gameFrame.src = 'game/index.html';
          gameFrame.onload = () => {
            gameFrame.contentWindow.focus();
          };
        }
      }

      // ===== 出店動畫：主角從門裡往外跑 -> 跳一下舉起雙手 -> 門關上 -> 恢復自由走動 =====
      else if (state === 'EXITING') {
        stateTimer += dt;

        // 0 ~ 0.8 秒：主角從門裡往外跑到門口空地
        if (stateTimer < 0.8) {
          hero.position.z += 2.6 * dt;
          animateLimbs(true, dt);
        }
        // 0.8 ~ 1.6 秒：開心地跳一下並高舉雙手
        else if (stateTimer < 1.6) {
          const jumpT = (stateTimer - 0.8) / 0.8;
          hero.position.y = Math.sin(jumpT * Math.PI) * 0.85; // 拋物線跳躍
          leftArm.rotation.x = Math.PI * 0.85;  // 高舉左手
          rightArm.rotation.x = Math.PI * 0.85; // 高舉右手
          leftLeg.rotation.x = 0;
          rightLeg.rotation.x = 0;
        }
        // 1.6 ~ 2.2 秒：落地、放下雙手、門慢慢關上
        else if (stateTimer < 2.2) {
          hero.position.y = 0;
          leftArm.rotation.x = 0;
          rightArm.rotation.x = 0;
          const closeT = 1 - (stateTimer - 1.6) / 0.6;
          doorPivot.rotation.y = -Math.PI * 0.55 * closeT;
        }
        // 2.2 秒後：門完全關好，恢復自由探索
        else {
          doorPivot.rotation.y = 0;
          state = 'EXPLORE';
        }
      }

      // ===== 相機跟隨：平滑跟在主角後上方 =====
      const camDistance = 6.2;
      const camHeight = 3.8;
      const targetCamX = hero.position.x - Math.sin(hero.rotation.y) * camDistance;
      const targetCamZ = hero.position.z - Math.cos(hero.rotation.y) * camDistance;

      camera.position.lerp(new THREE.Vector3(targetCamX, camHeight, targetCamZ), 0.12);
      camera.lookAt(hero.position.x, hero.position.y + 1.4, hero.position.z);

      renderer.render(scene, camera);
    }

    // 視窗大小改變時自動調整畫面比例
    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    animate();
  </script>
</body>
</html>
```
:::
::::

![貼圖_2]()

---

## 詢問AI_3

> 需求卡｜結果：成功｜2026/12/17 14:52:07

:::success
```tex!
在加一間書店 按E進去 要答題3道簡單數學題 成功後就會出來(進去便2D)

【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_3
::::spoiler 按下顯示_程式碼_3
:::info
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>小鎮電玩店與書店</title>
  <style>
    /* ===== 全局樣式設定：全螢幕無捲軸、防止手機誤觸反白 ===== */
    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
    }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: #111;
      font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
    }

    /* 3D 畫布容器 */
    #canvas-container {
      width: 100%;
      height: 100%;
      display: block;
    }

    /* ===== 提示文字（電腦版預設在畫面下方中央） ===== */
    #prompt-msg {
      position: fixed;
      bottom: 40px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(0, 0, 0, 0.78);
      color: #fff;
      padding: 12px 26px;
      border-radius: 30px;
      font-size: 20px;
      font-weight: bold;
      letter-spacing: 1px;
      border: 2px solid #ff4da6;
      box-shadow: 0 0 15px rgba(255, 77, 166, 0.6);
      display: none;
      z-index: 20;
      white-space: nowrap;
    }

    /* ===== 過關橫幅（畫面上方中央） ===== */
    #clear-banner {
      position: fixed;
      top: 28px;
      left: 50%;
      transform: translateX(-50%);
      background: linear-gradient(135deg, #ff2a85, #7b2cbf);
      color: #fff;
      padding: 14px 32px;
      border-radius: 16px;
      font-size: 24px;
      font-weight: bold;
      border: 3px solid #ffe066;
      box-shadow: 0 6px 24px rgba(0, 0, 0, 0.5);
      display: none;
      z-index: 25;
      white-space: nowrap;
    }

    /* ===== 轉場黑幕（進店與出店時的淡入淡出） ===== */
    #fade-overlay {
      position: fixed;
      inset: 0;
      background: #000;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.6s ease;
      z-index: 30;
    }

    /* ===== p5.js 電動玩具遊戲全螢幕 iframe ===== */
    #game-frame {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      border: none;
      display: none;
      z-index: 40;
      background: #000;
    }

    /* ===== 書店 2D 數學測驗畫面（進書店後變成 2D 互動介面） ===== */
    #bookstore-2d-modal {
      position: fixed;
      inset: 0;
      display: none;
      align-items: center;
      justify-content: center;
      background: radial-gradient(circle at top, #3b2818 0%, #1b120b 100%);
      z-index: 42;
      padding: 20px;
    }
    .book-card {
      width: 100%;
      max-width: 540px;
      background: #fdf6e3;
      color: #2c1e12;
      border: 6px solid #8c5828;
      border-radius: 18px;
      padding: 26px 28px;
      box-shadow: 0 14px 40px rgba(0, 0, 0, 0.65);
      text-align: center;
    }
    .book-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 16px;
      font-weight: bold;
      color: #6b4226;
      margin-bottom: 12px;
    }
    .book-title {
      font-size: 24px;
      font-weight: bold;
      color: #4a2c11;
      margin: 6px 0 14px;
    }
    .math-question {
      font-size: 36px;
      font-weight: bold;
      background: #fffdf7;
      border: 2px dashed #b07d4f;
      border-radius: 12px;
      padding: 18px 12px;
      margin: 14px 0 20px;
      color: #1f140a;
    }
    .math-options {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 14px;
    }
    .math-opt-btn {
      padding: 14px 10px;
      font-size: 22px;
      font-weight: bold;
      background: #e9d5b3;
      color: #2c1e12;
      border: 2px solid #8c5828;
      border-radius: 12px;
      cursor: pointer;
      transition: transform 0.12s ease, background 0.15s ease;
    }
    .math-opt-btn:hover {
      background: #f4c95d;
      transform: translateY(-2px);
    }
    .math-feedback {
      min-height: 28px;
      margin-top: 16px;
      font-size: 18px;
      font-weight: bold;
      color: #c1121f;
    }
    .math-feedback.ok {
      color: #2b9348;
    }

    /* ===== 手機觸控按鈕群組（寬螢幕隱藏，手機或窄螢幕時顯示） ===== */
    #mobile-controls {
      display: none;
    }

    /* 左下角方向鍵十字盤 */
    #dpad {
      position: fixed;
      bottom: 24px;
      left: 24px;
      width: 156px;
      height: 156px;
      z-index: 22;
    }
    .dpad-btn {
      position: absolute;
      width: 50px;
      height: 50px;
      background: rgba(255, 255, 255, 0.35);
      border: 2px solid rgba(255, 255, 255, 0.8);
      border-radius: 12px;
      color: #fff;
      font-size: 22px;
      font-weight: bold;
      display: flex;
      align-items: center;
      justify-content: center;
      touch-action: none;
    }
    .dpad-btn:active, .dpad-btn.active {
      background: rgba(255, 77, 166, 0.75);
    }
    #btn-up    { top: 0; left: 53px; }
    #btn-down  { bottom: 0; left: 53px; }
    #btn-left  { top: 53px; left: 0; }
    #btn-right { top: 53px; right: 0; }

    /* 右下角圓形 E 開門按鈕 */
    #btn-action {
      position: fixed;
      bottom: 36px;
      right: 28px;
      width: 76px;
      height: 76px;
      border-radius: 50%;
      background: rgba(255, 42, 133, 0.75);
      border: 3px solid #fff;
      color: #fff;
      font-size: 28px;
      font-weight: bold;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.4);
      z-index: 22;
      touch-action: none;
    }
    #btn-action:active {
      transform: scale(0.92);
      background: rgba(255, 42, 133, 1);
    }

    /* ===== 手機版版面調整（螢幕寬度 <= 900px 或觸控裝置） ===== */
    @media (max-width: 900px), (pointer: coarse) {
      #mobile-controls {
        display: block;
      }
      /* 手機時提示文字改放畫面上方，避免被手指擋住 */
      #prompt-msg {
        bottom: auto;
        top: 84px;
        font-size: 18px;
        padding: 10px 20px;
      }
      #clear-banner {
        top: 20px;
        font-size: 18px;
        padding: 10px 20px;
      }
      .math-question {
        font-size: 28px;
      }
      .math-opt-btn {
        font-size: 20px;
      }
    }
  </style>

  <!-- 設定 importmap，讓程式直接載入本機的 lib/three.module.js -->
  <script type="importmap">
    {
      "imports": {
        "three": "./lib/three.module.js"
      }
    }
  </script>
</head>
<body>
  <!-- 3D 畫布與 UI 介面 -->
  <div id="canvas-container"></div>
  <div id="prompt-msg">按 E 開門</div>
  <div id="clear-banner">闖關完成！得分 0 / 3</div>
  <div id="fade-overlay"></div>

  <!-- 內嵌 p5.js 遊戲的 iframe（電玩店用） -->
  <iframe id="game-frame" title="角色闖關測驗"></iframe>

  <!-- 2D 書店數學測驗介面（書店用） -->
  <div id="bookstore-2d-modal" role="dialog" aria-label="書店 2D 數學測驗">
    <div class="book-card">
      <div class="book-header">
        <span>2D 書店小測驗</span>
        <span id="math-progress">第 1 / 3 題</span>
      </div>
      <div class="book-title">答對 3 道簡單數學題即可走出書店！</div>
      <div class="math-question" id="math-question-text">8 + 5 = ?</div>
      <div class="math-options" id="math-options-box"></div>
      <div class="math-feedback" id="math-feedback-text"></div>
    </div>
  </div>

  <!-- 手機觸控按鈕 -->
  <div id="mobile-controls">
    <div id="dpad">
      <button class="dpad-btn" id="btn-up">↑</button>
      <button class="dpad-btn" id="btn-down">↓</button>
      <button class="dpad-btn" id="btn-left">←</button>
      <button class="dpad-btn" id="btn-right">→</button>
    </div>
    <button id="btn-action">E</button>
  </div>

  <script type="module">
    import * as THREE from 'three';

    // =========================================================================
    // 1. 基本場景、相機與渲染器初始化
    // =========================================================================
    const container = document.getElementById('canvas-container');
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x87ceeb); // 晴朗天空藍
    scene.fog = new THREE.Fog(0x87ceeb, 25, 65);  // 遠景微霧增加立體感

    // 透視相機：視角 60 度
    const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 100);

    // WebGL 渲染器：開啟抗鋸齒與陰影
    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    container.appendChild(renderer.domElement);

    // 環境光與太陽光（平行光，負責產生影子）
    const ambientLight = new THREE.AmbientLight(0xffffff, 0.65);
    scene.add(ambientLight);

    const dirLight = new THREE.DirectionalLight(0xffffff, 0.9);
    dirLight.position.set(15, 25, 18);
    dirLight.castShadow = true;
    dirLight.shadow.mapSize.width = 1024;
    dirLight.shadow.mapSize.height = 1024;
    dirLight.shadow.camera.near = 1;
    dirLight.shadow.camera.far = 60;
    const d = 22;
    dirLight.shadow.camera.left = -d;
    dirLight.shadow.camera.right = d;
    dirLight.shadow.camera.top = d;
    dirLight.shadow.camera.bottom = -d;
    scene.add(dirLight);

    // =========================================================================
    // 2. 打造 40x40 小鎮地面與十字道路
    // =========================================================================
    const TOWN_SIZE = 40; // 小鎮總寬度 40 公尺（座標範圍 -20 ~ +20）

    // 40x40 綠色草地
    const grassGeo = new THREE.PlaneGeometry(TOWN_SIZE, TOWN_SIZE);
    const grassMat = new THREE.MeshLambertMaterial({ color: 0x5cb85c });
    const grass = new THREE.Mesh(grassGeo, grassMat);
    grass.rotation.x = -Math.PI / 2;
    grass.receiveShadow = true;
    scene.add(grass);

    // 十字柏油道路（稍微抬高 y=0.02 避免跟草地重疊閃爍）
    const roadMat = new THREE.MeshLambertMaterial({ color: 0x3b3b42 });
    const roadNS = new THREE.Mesh(new THREE.PlaneGeometry(4.4, TOWN_SIZE), roadMat);
    roadNS.rotation.x = -Math.PI / 2;
    roadNS.position.y = 0.02;
    roadNS.receiveShadow = true;
    scene.add(roadNS);

    const roadEW = new THREE.Mesh(new THREE.PlaneGeometry(TOWN_SIZE, 4.4), roadMat);
    roadEW.rotation.x = -Math.PI / 2;
    roadEW.position.y = 0.02;
    roadEW.receiveShadow = true;
    scene.add(roadEW);

    // 道路中央白色虛線
    const lineMat = new THREE.MeshBasicMaterial({ color: 0xffffff });
    for (let i = -18; i <= 18; i += 3) {
      if (Math.abs(i) < 2.5) continue; // 十字路口中央留空
      const dashNS = new THREE.Mesh(new THREE.PlaneGeometry(0.18, 1.4), lineMat);
      dashNS.rotation.x = -Math.PI / 2;
      dashNS.position.set(0, 0.03, i);
      scene.add(dashNS);

      const dashEW = new THREE.Mesh(new THREE.PlaneGeometry(1.4, 0.18), lineMat);
      dashEW.rotation.x = -Math.PI / 2;
      dashEW.position.set(i, 0.03, 0);
      scene.add(dashEW);
    }

    // =========================================================================
    // 3. 建造房子（含深紫色電玩店、暖棕書店與會轉開的門）與 8 棵樹
    // =========================================================================
    // 碰撞箱陣列：記錄每棟房子與樹的矩形範圍 { minX, maxX, minZ, maxZ }
    const colliders = [];

    // 輔助函式：建立一般小屋（方塊身體 + 四角錐屋頂 + 裝飾門）
    function createHouse(x, z, w, h, d, wallColor, roofColor, doorSide) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);

      // 房子主體方塊
      const body = new THREE.Mesh(
        new THREE.BoxGeometry(w, h, d),
        new THREE.MeshLambertMaterial({ color: wallColor })
      );
      body.position.y = h / 2;
      body.castShadow = true;
      body.receiveShadow = true;
      group.add(body);

      // 四角錐屋頂（ConeGeometry 設定 4 邊形就是四角錐）
      const roofH = h * 0.65;
      const roofRadius = Math.max(w, d) * 0.78;
      const roof = new THREE.Mesh(
        new THREE.ConeGeometry(roofRadius, roofH, 4),
        new THREE.MeshLambertMaterial({ color: roofColor })
      );
      roof.position.y = h + roofH / 2;
      roof.rotation.y = Math.PI / 4; // 旋轉 45 度讓底邊對齊牆壁
      roof.castShadow = true;
      group.add(roof);

      // 裝飾用大門
      const door = new THREE.Mesh(
        new THREE.BoxGeometry(1.1, 2.0, 0.15),
        new THREE.MeshLambertMaterial({ color: 0x5c3a21 })
      );
      door.position.y = 1.0;
      if (doorSide === 'south') door.position.z = d / 2 + 0.05;
      if (doorSide === 'north') door.position.z = -d / 2 - 0.05;
      if (doorSide === 'east')  { door.position.x = w / 2 + 0.05; door.rotation.y = Math.PI / 2; }
      if (doorSide === 'west')  { door.position.x = -w / 2 - 0.05; door.rotation.y = Math.PI / 2; }
      group.add(door);

      scene.add(group);

      // 加入碰撞箱
      colliders.push({
        minX: x - w / 2,
        maxX: x + w / 2,
        minZ: z - d / 2,
        maxZ: z + d / 2
      });
    }

    // 建立 2 棟一般彩色小屋與 1 棟可進入的「書店」（西北區）
    createHouse(-9.5,  9.5, 5.0, 3.4, 5.2, 0x4ea8de, 0x1d3557, 'east');  // 天藍色房子（西南區）
    createHouse( 9.5,  9.5, 5.4, 3.8, 4.8, 0xf9c74f, 0x90be6d, 'west');  // 鵝黃色房子（東南區）

    // --- 建立「書店」（西北區 -9.5, -9.5，大門朝南面向十字路口，按 E 進 2D 數學測驗） ---
    const BOOK_X = -9.5;
    const BOOK_Z = -9.5;
    const BOOK_W = 6.2;
    const BOOK_H = 4.0;
    const BOOK_D = 5.4;

    const bookGroup = new THREE.Group();
    bookGroup.position.set(BOOK_X, 0, BOOK_Z);

    // 書店木質暖棕主體牆壁
    const bookBody = new THREE.Mesh(
      new THREE.BoxGeometry(BOOK_W, BOOK_H, BOOK_D),
      new THREE.MeshLambertMaterial({ color: 0x8d5b34 })
    );
    bookBody.position.y = BOOK_H / 2;
    bookBody.castShadow = true;
    bookBody.receiveShadow = true;
    bookGroup.add(bookBody);

    // 書店四角錐屋頂
    const bookRoofH = 2.2;
    const bookRoof = new THREE.Mesh(
      new THREE.ConeGeometry(Math.max(BOOK_W, BOOK_D) * 0.78, bookRoofH, 4),
      new THREE.MeshLambertMaterial({ color: 0x2b593f })
    );
    bookRoof.position.y = BOOK_H + bookRoofH / 2;
    bookRoof.rotation.y = Math.PI / 4;
    bookRoof.castShadow = true;
    bookGroup.add(bookRoof);

    // 書店門內暗底與可轉開的木門
    const bookDoorW = 1.35;
    const bookDoorH = 2.2;
    const bookDoorZ = BOOK_D / 2;
    const bookDoorInside = new THREE.Mesh(
      new THREE.PlaneGeometry(bookDoorW, bookDoorH),
      new THREE.MeshBasicMaterial({ color: 0x1a110a })
    );
    bookDoorInside.position.set(0, bookDoorH / 2, bookDoorZ + 0.02);
    bookGroup.add(bookDoorInside);

    const bookDoorPivot = new THREE.Group();
    bookDoorPivot.position.set(-bookDoorW / 2, 0, bookDoorZ + 0.04);
    const bookDoorMesh = new THREE.Mesh(
      new THREE.BoxGeometry(bookDoorW, bookDoorH, 0.14),
      new THREE.MeshLambertMaterial({ color: 0xd99b52 })
    );
    bookDoorMesh.position.set(bookDoorW / 2, bookDoorH / 2, 0);
    bookDoorMesh.castShadow = true;
    bookDoorPivot.add(bookDoorMesh);
    bookGroup.add(bookDoorPivot);

    // 用 CanvasTexture 製作書店招牌「BOOK 書店」
    function createBookSignTexture() {
      const canvas = document.createElement('canvas');
      canvas.width = 512;
      canvas.height = 192;
      const ctx = canvas.getContext('2d');

      ctx.fillStyle = '#26180d';
      ctx.fillRect(0, 0, 512, 192);
      ctx.strokeStyle = '#f4c95d';
      ctx.lineWidth = 12;
      ctx.strokeRect(8, 8, 496, 176);

      ctx.fillStyle = '#ffe699';
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.font = 'bold 54px sans-serif';
      ctx.fillText('BOOK', 256, 62);
      ctx.font = 'bold 52px "Microsoft JhengHei", sans-serif';
      ctx.fillText('書店', 256, 132);

      return new THREE.CanvasTexture(canvas);
    }

    const bookSignBoard = new THREE.Mesh(
      new THREE.BoxGeometry(4.4, 1.65, 0.32),
      new THREE.MeshBasicMaterial({ map: createBookSignTexture() })
    );
    bookSignBoard.position.set(0, BOOK_H + 0.8, BOOK_D / 2 + 0.25);
    bookGroup.add(bookSignBoard);

    scene.add(bookGroup);

    colliders.push({
      minX: BOOK_X - BOOK_W / 2,
      maxX: BOOK_X + BOOK_W / 2,
      minZ: BOOK_Z - BOOK_D / 2,
      maxZ: BOOK_Z + BOOK_D / 2
    });

    const BOOK_DOOR_POS = new THREE.Vector3(BOOK_X, 0, BOOK_Z + BOOK_D / 2 + 0.6);

    // --- 建立第 4 棟：深紫色大電玩店（東北區，大門朝南面向十字路口） ---
    const ARCADE_X = 9.5;
    const ARCADE_Z = -9.5;
    const ARCADE_W = 7.2;
    const ARCADE_H = 4.6;
    const ARCADE_D = 6.2;

    const arcadeGroup = new THREE.Group();
    arcadeGroup.position.set(ARCADE_X, 0, ARCADE_Z);

    // 深紫色主體牆壁
    const arcadeBody = new THREE.Mesh(
      new THREE.BoxGeometry(ARCADE_W, ARCADE_H, ARCADE_D),
      new THREE.MeshLambertMaterial({ color: 0x3c1642 })
    );
    arcadeBody.position.y = ARCADE_H / 2;
    arcadeBody.castShadow = true;
    arcadeBody.receiveShadow = true;
    arcadeGroup.add(arcadeBody);

    // 電玩店四角錐屋頂
    const arcadeRoofH = 2.6;
    const arcadeRoof = new THREE.Mesh(
      new THREE.ConeGeometry(Math.max(ARCADE_W, ARCADE_D) * 0.78, arcadeRoofH, 4),
      new THREE.MeshLambertMaterial({ color: 0x240046 })
    );
    arcadeRoof.position.y = ARCADE_H + arcadeRoofH / 2;
    arcadeRoof.rotation.y = Math.PI / 4;
    arcadeRoof.castShadow = true;
    arcadeGroup.add(arcadeRoof);

    // 黑色門框底板（開門時看得到深色門內）
    const doorWidth = 1.5;
    const doorHeight = 2.5;
    const doorFrontZ = ARCADE_D / 2;
    const doorInside = new THREE.Mesh(
      new THREE.PlaneGeometry(doorWidth, doorHeight),
      new THREE.MeshBasicMaterial({ color: 0x09050d })
    );
    doorInside.position.set(0, doorHeight / 2, doorFrontZ + 0.02);
    arcadeGroup.add(doorInside);

    // 會繞著門邊轉開的門片（利用 Pivot 樞紐群組讓旋轉軸心在門的左側邊緣）
    const doorPivot = new THREE.Group();
    doorPivot.position.set(-doorWidth / 2, 0, doorFrontZ + 0.04); // 門鉸鏈在左側
    const doorMesh = new THREE.Mesh(
      new THREE.BoxGeometry(doorWidth, doorHeight, 0.14),
      new THREE.MeshLambertMaterial({ color: 0xff2a85 }) // 亮粉紅電玩店大門
    );
    doorMesh.position.set(doorWidth / 2, doorHeight / 2, 0); // 門板往右延伸
    doorMesh.castShadow = true;
    doorPivot.add(doorMesh);
    arcadeGroup.add(doorPivot);

    // 用 CanvasTexture 製作屋頂霓虹招牌「GAME 電玩店」
    function createArcadeSignTexture() {
      const canvas = document.createElement('canvas');
      canvas.width = 512;
      canvas.height = 192;
      const ctx = canvas.getContext('2d');

      // 深色招牌底板與外框
      ctx.fillStyle = '#140824';
      ctx.fillRect(0, 0, 512, 192);
      ctx.strokeStyle = '#ff4da6';
      ctx.lineWidth = 12;
      ctx.strokeRect(8, 8, 496, 176);

      // 霓虹粉紅發光文字
      ctx.fillStyle = '#ff66b3';
      ctx.shadowColor = '#ff1a8c';
      ctx.shadowBlur = 22;
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.font = 'bold 58px sans-serif';
      ctx.fillText('GAME', 256, 62);
      ctx.font = 'bold 54px "Microsoft JhengHei", sans-serif';
      ctx.fillText('電玩店', 256, 132);

      return new THREE.CanvasTexture(canvas);
    }

    const signBoard = new THREE.Mesh(
      new THREE.BoxGeometry(4.8, 1.8, 0.35),
      new THREE.MeshBasicMaterial({ map: createArcadeSignTexture() })
    );
    signBoard.position.set(0, ARCADE_H + 0.9, ARCADE_D / 2 + 0.25);
    arcadeGroup.add(signBoard);

    scene.add(arcadeGroup);

    // 電玩店加入碰撞箱
    colliders.push({
      minX: ARCADE_X - ARCADE_W / 2,
      maxX: ARCADE_X + ARCADE_W / 2,
      minZ: ARCADE_Z - ARCADE_D / 2,
      maxZ: ARCADE_Z + ARCADE_D / 2
    });

    // 電玩店門口世界座標（門正前方）
    const DOOR_WORLD_POS = new THREE.Vector3(ARCADE_X, 0, ARCADE_Z + ARCADE_D / 2 + 0.6);

    // --- 建立 8 棵樹（圓柱樹幹 + 圓錐樹冠） ---
    function createTree(x, z) {
      const tree = new THREE.Group();
      tree.position.set(x, 0, z);

      const trunk = new THREE.Mesh(
        new THREE.CylinderGeometry(0.25, 0.35, 1.5, 10),
        new THREE.MeshLambertMaterial({ color: 0x6f4e37 })
      );
      trunk.position.y = 0.75;
      trunk.castShadow = true;
      tree.add(trunk);

      const leaves = new THREE.Mesh(
        new THREE.ConeGeometry(1.3, 2.8, 12),
        new THREE.MeshLambertMaterial({ color: 0x2d6a4f })
      );
      leaves.position.y = 2.6;
      leaves.castShadow = true;
      tree.add(leaves);

      scene.add(tree);

      // 樹幹碰撞箱
      colliders.push({
        minX: x - 0.45,
        maxX: x + 0.45,
        minZ: z - 0.45,
        maxZ: z + 0.45
      });
    }

    const treePositions = [
      [-4.2, -5.0], [-15.0, -4.5], [-4.5, -15.5],
      [ 4.2, -5.0], [ 15.5, -5.5],
      [-4.5,  5.0], [-15.0, 15.0],
      [ 4.5,  5.0]
    ];
    treePositions.forEach(([tx, tz]) => createTree(tx, tz));

    // =========================================================================
    // 4. 建立主角（方塊身體、球形頭、圓柱手腳、紅色帽子）
    // =========================================================================
    const hero = new THREE.Group();
    hero.position.set(0, 0, 4); // 初始站在十字路口偏南處

    // 身體（藍色方塊）
    const torso = new THREE.Mesh(
      new THREE.BoxGeometry(0.7, 0.85, 0.42),
      new THREE.MeshLambertMaterial({ color: 0x2b7de9 })
    );
    torso.position.y = 1.05;
    torso.castShadow = true;
    hero.add(torso);

    // 頭部（膚色球體）
    const head = new THREE.Mesh(
      new THREE.SphereGeometry(0.34, 16, 16),
      new THREE.MeshLambertMaterial({ color: 0xffddb3 })
    );
    head.position.y = 1.82;
    head.castShadow = true;
    hero.add(head);

    // 紅色帽子（圓柱帽冠 + 扁圓柱帽簷）
    const hatGroup = new THREE.Group();
    hatGroup.position.set(0, 2.05, 0);
    const hatTop = new THREE.Mesh(
      new THREE.CylinderGeometry(0.31, 0.34, 0.24, 16),
      new THREE.MeshLambertMaterial({ color: 0xe63946 })
    );
    hatGroup.add(hatTop);
    const hatBrim = new THREE.Mesh(
      new THREE.CylinderGeometry(0.45, 0.45, 0.05, 16),
      new THREE.MeshLambertMaterial({ color: 0xd62828 })
    );
    hatBrim.position.set(0, -0.1, 0.08);
    hatGroup.add(hatBrim);
    hero.add(hatGroup);

    // 輔助函式：建立可擺動的手臂與腿（使用樞紐 Group 讓關節在肩膀與髖部）
    function createLimb(x, y, radius, length, color) {
      const pivot = new THREE.Group();
      pivot.position.set(x, y, 0);
      const mesh = new THREE.Mesh(
        new THREE.CylinderGeometry(radius, radius, length, 10),
        new THREE.MeshLambertMaterial({ color })
      );
      mesh.position.y = -length / 2;
      mesh.castShadow = true;
      pivot.add(mesh);
      return pivot;
    }

    const leftArm  = createLimb(-0.48, 1.42, 0.11, 0.65, 0xffddb3);
    const rightArm = createLimb( 0.48, 1.42, 0.11, 0.65, 0xffddb3);
    const leftLeg  = createLimb(-0.20, 0.65, 0.13, 0.65, 0x1d3557);
    const rightLeg = createLimb( 0.20, 0.65, 0.13, 0.65, 0x1d3557);

    hero.add(leftArm, rightArm, leftLeg, rightLeg);
    scene.add(hero);

    // =========================================================================
    // 5. 建立小鎮裡自由走動的 3D 動物（小狗、小羊）與路人 NPC
    // =========================================================================
    const wanderers = []; // 存放所有會在小鎮散步的動物與路人

    // 輔助函式：建立四腳動物（小狗或小羊）
    function createAnimal(type, x, z) {
      const animal = new THREE.Group();
      animal.position.set(x, 0, z);

      const isDog = type === 'dog';
      const bodyColor = isDog ? 0xc68642 : 0xf8f9fa; // 棕色小狗 / 白色小羊
      const earColor  = isDog ? 0x6f4e37 : 0xadb5bd;

      // 身體方塊
      const body = new THREE.Mesh(
        new THREE.BoxGeometry(0.45, 0.4, 0.85),
        new THREE.MeshLambertMaterial({ color: bodyColor })
      );
      body.position.y = 0.45;
      body.castShadow = true;
      animal.add(body);

      // 頭部方塊
      const headMesh = new THREE.Mesh(
        new THREE.BoxGeometry(0.38, 0.36, 0.4),
        new THREE.MeshLambertMaterial({ color: bodyColor })
      );
      headMesh.position.set(0, 0.68, 0.48);
      headMesh.castShadow = true;
      animal.add(headMesh);

      // 兩隻小耳朵
      const earGeo = new THREE.BoxGeometry(0.1, 0.18, 0.1);
      const earMat = new THREE.MeshLambertMaterial({ color: earColor });
      const earL = new THREE.Mesh(earGeo, earMat);
      earL.position.set(-0.15, 0.9, 0.45);
      const earR = new THREE.Mesh(earGeo, earMat);
      earR.position.set( 0.15, 0.9, 0.45);
      animal.add(earL, earR);

      // 小尾巴
      const tail = new THREE.Mesh(
        new THREE.BoxGeometry(0.1, 0.1, 0.25),
        new THREE.MeshLambertMaterial({ color: earColor })
      );
      tail.position.set(0, 0.58, -0.48);
      tail.rotation.x = 0.5;
      animal.add(tail);

      // 四隻腳（使用樞紐方便走路前後擺動）
      const legFL = createLimb(-0.14, 0.3, 0.06, 0.3, earColor);
      legFL.position.z = 0.28;
      const legFR = createLimb( 0.14, 0.3, 0.06, 0.3, earColor);
      legFR.position.z = 0.28;
      const legBL = createLimb(-0.14, 0.3, 0.06, 0.3, earColor);
      legBL.position.z = -0.28;
      const legBR = createLimb( 0.14, 0.3, 0.06, 0.3, earColor);
      legBR.position.z = -0.28;
      animal.add(legFL, legFR, legBL, legBR);

      scene.add(animal);

      wanderers.push({
        group: animal,
        kind: 'animal',
        limbs: [legFL, legFR, legBL, legBR],
        tail,
        speed: isDog ? 2.1 : 1.3,
        dirAngle: Math.random() * Math.PI * 2,
        changeTimer: 1 + Math.random() * 3,
        walkPhase: Math.random() * 6
      });
    }

    // 輔助函式：建立在小鎮散步的路人 NPC（不同衣服與帽子顏色）
    function createTownNPC(x, z, shirtColor, pantsColor, hatColor) {
      const npc = new THREE.Group();
      npc.position.set(x, 0, z);

      const npcTorso = new THREE.Mesh(
        new THREE.BoxGeometry(0.66, 0.82, 0.4),
        new THREE.MeshLambertMaterial({ color: shirtColor })
      );
      npcTorso.position.y = 1.02;
      npcTorso.castShadow = true;
      npc.add(npcTorso);

      const npcHead = new THREE.Mesh(
        new THREE.SphereGeometry(0.32, 14, 14),
        new THREE.MeshLambertMaterial({ color: 0xffe0bd })
      );
      npcHead.position.y = 1.76;
      npcHead.castShadow = true;
      npc.add(npcHead);

      // 小圓帽或髮飾
      const cap = new THREE.Mesh(
        new THREE.CylinderGeometry(0.28, 0.32, 0.18, 14),
        new THREE.MeshLambertMaterial({ color: hatColor })
      );
      cap.position.y = 2.02;
      npc.add(cap);

      const nArmL = createLimb(-0.45, 1.38, 0.1, 0.6, 0xffe0bd);
      const nArmR = createLimb( 0.45, 1.38, 0.1, 0.6, 0xffe0bd);
      const nLegL = createLimb(-0.18, 0.62, 0.12, 0.62, pantsColor);
      const nLegR = createLimb( 0.18, 0.62, 0.12, 0.62, pantsColor);
      npc.add(nArmL, nArmR, nLegL, nLegR);

      scene.add(npc);

      wanderers.push({
        group: npc,
        kind: 'human',
        limbs: [nArmL, nArmR, nLegL, nLegR],
        speed: 1.8 + Math.random() * 0.6,
        dirAngle: Math.random() * Math.PI * 2,
        changeTimer: 1.5 + Math.random() * 3,
        walkPhase: Math.random() * 6
      });
    }

    // 產生 4 隻 3D 動物（2 隻小狗、2 隻小羊）與 3 位小鎮居民
    createAnimal('dog', -3.5, -2.5);
    createAnimal('dog',  6.5,  3.5);
    createAnimal('sheep', -12.5,  2.8);
    createAnimal('sheep',  12.5, -2.2);

    createTownNPC(-1.2, -7.0, 0x38b000, 0x2b2d42, 0xffbe0b); // 綠衣黃帽路人
    createTownNPC( 1.4,  8.5, 0xff758f, 0x3d405b, 0xffffff); // 粉衣白帽路人
    createTownNPC(-7.5,  1.2, 0x9b5de5, 0x22223b, 0x00bbf9); // 紫衣藍帽路人

    // 更新所有動物與路人的自主散步、避障與四肢擺動
    function updateWanderers(dt) {
      for (const w of wanderers) {
        w.changeTimer -= dt;
        // 定時隨機換個方向散步
        if (w.changeTimer <= 0) {
          w.dirAngle += (Math.random() - 0.5) * Math.PI * 1.4;
          w.changeTimer = 2.0 + Math.random() * 3.0;
        }

        const vx = Math.sin(w.dirAngle) * w.speed * dt;
        const vz = Math.cos(w.dirAngle) * w.speed * dt;
        const nx = w.group.position.x + vx;
        const nz = w.group.position.z + vz;

        // 檢查是否會撞到房子、樹、店門口或走出邊界
        const nearArcade = Math.hypot(nx - DOOR_WORLD_POS.x, nz - DOOR_WORLD_POS.z) < 2.4;
        const nearBook   = Math.hypot(nx - BOOK_DOOR_POS.x, nz - BOOK_DOOR_POS.z) < 2.4;
        if (canMoveTo(nx, nz) && !nearArcade && !nearBook) {
          w.group.position.x = nx;
          w.group.position.z = nz;
        } else {
          // 遇到障礙物就轉向
          w.dirAngle += Math.PI * 0.65 + (Math.random() - 0.5) * 0.5;
          w.changeTimer = 1.5;
        }

        w.group.rotation.y = w.dirAngle;
        w.walkPhase += dt * w.speed * 5.5;
        const swing = Math.sin(w.walkPhase) * 0.55;

        if (w.kind === 'animal') {
          // 四腳動物對角線步伐擺動 + 搖尾巴
          w.limbs[0].rotation.x = swing;
          w.limbs[3].rotation.x = swing;
          w.limbs[1].rotation.x = -swing;
          w.limbs[2].rotation.x = -swing;
          if (w.tail) w.tail.rotation.y = Math.sin(w.walkPhase * 1.8) * 0.45;
        } else {
          // 路人手腳反向擺動
          w.limbs[0].rotation.x = -swing;
          w.limbs[1].rotation.x = swing;
          w.limbs[2].rotation.x = swing;
          w.limbs[3].rotation.x = -swing;
        }
      }
    }

    // =========================================================================
    // 6. 控制系統（鍵盤 WASD/方向鍵、滑鼠點擊地面移動、手機觸控按鈕）
    // =========================================================================
    const keys = { up: false, down: false, left: false, right: false };
    let clickTarget = null; // 滑鼠點擊地面的目標座標

    // 鍵盤按下與放開事件
    window.addEventListener('keydown', (e) => {
      if (state !== 'EXPLORE') return;
      const k = e.key.toLowerCase();
      if (e.key === 'ArrowUp' || k === 'w')    { keys.up = true; clickTarget = null; }
      if (e.key === 'ArrowDown' || k === 's')  { keys.down = true; clickTarget = null; }
      if (e.key === 'ArrowLeft' || k === 'a')  { keys.left = true; clickTarget = null; }
      if (e.key === 'ArrowRight' || k === 'd') { keys.right = true; clickTarget = null; }
      if (k === 'e') tryInteractDoor();
    });

    window.addEventListener('keyup', (e) => {
      const k = e.key.toLowerCase();
      if (e.key === 'ArrowUp' || k === 'w')    keys.up = false;
      if (e.key === 'ArrowDown' || k === 's')  keys.down = false;
      if (e.key === 'ArrowLeft' || k === 'a')  keys.left = false;
      if (e.key === 'ArrowRight' || k === 'd') keys.right = false;
    });

    // 手機觸控按鈕綁定
    function bindTouchBtn(id, keyName) {
      const btn = document.getElementById(id);
      const start = (e) => { e.preventDefault(); if (state === 'EXPLORE') { keys[keyName] = true; clickTarget = null; btn.classList.add('active'); } };
      const end   = (e) => { e.preventDefault(); keys[keyName] = false; btn.classList.remove('active'); };
      btn.addEventListener('touchstart', start, { passive: false });
      btn.addEventListener('touchend', end);
      btn.addEventListener('mousedown', start);
      btn.addEventListener('mouseup', end);
      btn.addEventListener('mouseleave', end);
    }
    bindTouchBtn('btn-up', 'up');
    bindTouchBtn('btn-down', 'down');
    bindTouchBtn('btn-left', 'left');
    bindTouchBtn('btn-right', 'right');

    // 手機「E」開門按鈕
    const btnAction = document.getElementById('btn-action');
    btnAction.addEventListener('touchstart', (e) => { e.preventDefault(); if (state === 'EXPLORE') tryInteractDoor(); }, { passive: false });
    btnAction.addEventListener('click', () => { if (state === 'EXPLORE') tryInteractDoor(); });

    // 滑鼠點擊小鎮地面移動（使用 Raycaster 射線偵測）
    const raycaster = new THREE.Raycaster();
    const pointer = new THREE.Vector2();
    renderer.domElement.addEventListener('pointerdown', (e) => {
      if (state !== 'EXPLORE') return;
      if (e.target !== renderer.domElement) return;
      pointer.x = (e.clientX / window.innerWidth) * 2 - 1;
      pointer.y = -(e.clientY / window.innerHeight) * 2 + 1;
      raycaster.setFromCamera(pointer, camera);
      const hits = raycaster.intersectObject(grass);
      if (hits.length > 0) {
        clickTarget = hits[0].point.clone();
        clickTarget.y = 0;
      }
    });

    // =========================================================================
    // 7. 書店 2D 簡單數學測驗系統（3 道題，全答對才能走出書店）
    // =========================================================================
    const bookstoreModal = document.getElementById('bookstore-2d-modal');
    const mathProgressEl = document.getElementById('math-progress');
    const mathQuestionEl = document.getElementById('math-question-text');
    const mathOptionsEl = document.getElementById('math-options-box');
    const mathFeedbackEl = document.getElementById('math-feedback-text');

    let mathQuestions = [];
    let mathIndex = 0;
    let mathLocked = false;

    // 隨機產生 3 道簡單的加減乘數學題與四個選項
    function generateMathQuestions() {
      const qs = [];
      for (let i = 0; i < 3; i++) {
        const mode = i % 3;
        let a, b, op, ans;
        if (mode === 0) {
          a = Math.floor(Math.random() * 12) + 3;
          b = Math.floor(Math.random() * 12) + 2;
          op = '+';
          ans = a + b;
        } else if (mode === 1) {
          a = Math.floor(Math.random() * 12) + 10;
          b = Math.floor(Math.random() * 8) + 2;
          op = '-';
          ans = a - b;
        } else {
          a = Math.floor(Math.random() * 7) + 2;
          b = Math.floor(Math.random() * 6) + 2;
          op = '×';
          ans = a * b;
        }

        const optSet = new Set([ans]);
        while (optSet.size < 4) {
          const offset = Math.floor(Math.random() * 7) - 3;
          const candidate = ans + (offset === 0 ? 2 : offset);
          if (candidate >= 0) optSet.add(candidate);
        }
        const options = Array.from(optSet).sort(() => Math.random() - 0.5);
        qs.push({ text: `${a} ${op} ${b} = ?`, ans, options });
      }
      return qs;
    }

    // 開啟 2D 書店測驗畫面
    function startBookstore2DQuiz() {
      mathQuestions = generateMathQuestions();
      mathIndex = 0;
      mathLocked = false;
      mathFeedbackEl.textContent = '';
      mathFeedbackEl.className = 'math-feedback';
      bookstoreModal.style.display = 'flex';
      renderMathQuestion();
    }

    // 渲染目前題目與選項按鈕
    function renderMathQuestion() {
      const q = mathQuestions[mathIndex];
      mathProgressEl.textContent = `第 ${mathIndex + 1} / 3 題`;
      mathQuestionEl.textContent = q.text;
      mathOptionsEl.innerHTML = '';

      q.options.forEach((optVal) => {
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className = 'math-opt-btn';
        btn.textContent = String(optVal);
        btn.addEventListener('click', () => handleMathAnswer(optVal));
        mathOptionsEl.appendChild(btn);
      });
    }

    // 處理作答結果（答對進入下一題，答完 3 題就退出 2D 書店回到 3D 小鎮）
    function handleMathAnswer(chosen) {
      if (mathLocked) return;
      const q = mathQuestions[mathIndex];

      if (chosen === q.ans) {
        mathLocked = true;
        mathFeedbackEl.textContent = '答對了！';
        mathFeedbackEl.className = 'math-feedback ok';

        setTimeout(() => {
          mathIndex++;
          if (mathIndex < mathQuestions.length) {
            mathLocked = false;
            mathFeedbackEl.textContent = '';
            mathFeedbackEl.className = 'math-feedback';
            renderMathQuestion();
          } else {
            // 3 題全部答對，關閉 2D 書店畫面並讓主角走出書店
            bookstoreModal.style.display = 'none';
            clearBanner.textContent = '書店數學挑戰成功！3 / 3 全對';
            clearBanner.style.display = 'block';

            hero.position.set(BOOK_X, 0, BOOK_Z + BOOK_D / 2 - 0.5);
            hero.rotation.y = 0;
            bookDoorPivot.rotation.y = -Math.PI * 0.55;

            fadeOverlay.style.opacity = '0';
            state = 'EXITING_BOOK';
            stateTimer = 0;
          }
        }, 450);
      } else {
        mathFeedbackEl.textContent = '再算算看，選錯囉！';
        mathFeedbackEl.className = 'math-feedback';
      }
    }

    // =========================================================================
    // 8. 狀態機與進店 / 出店 / postMessage 遊戲連動邏輯
    // =========================================================================
    // 狀態種類：
    // EXPLORE(小鎮探索) | ENTERING_ARCADE(進電玩店) | IN_GAME(玩p5遊戲) | EXITING(過關跑出來歡呼)
    // ENTERING_BOOK(進書店) | IN_BOOK_2D(2D書店答題) | EXITING_BOOK(書店答對跑出來)
    let state = 'EXPLORE';
    let stateTimer = 0;
    let doorAngle = 0;
    let walkTime = 0;

    const promptMsg = document.getElementById('prompt-msg');
    const clearBanner = document.getElementById('clear-banner');
    const fadeOverlay = document.getElementById('fade-overlay');
    const gameFrame = document.getElementById('game-frame');

    // 檢查主角是否在電玩店或書店門口 2 公尺內，回傳 'arcade'、'book' 或 null
    function getNearbyShop() {
      if (hero.position.distanceTo(DOOR_WORLD_POS) <= 2.0) return 'arcade';
      if (hero.position.distanceTo(BOOK_DOOR_POS) <= 2.0) return 'book';
      return null;
    }

    // 按下 E 嘗試開門進入附近的商店
    function tryInteractDoor() {
      const shop = getNearbyShop();
      if (!shop) return;
      clickTarget = null;
      keys.up = keys.down = keys.left = keys.right = false;
      promptMsg.style.display = 'none';
      stateTimer = 0;

      if (shop === 'arcade') {
        state = 'ENTERING_ARCADE';
      } else if (shop === 'book') {
        state = 'ENTERING_BOOK';
      }
    }

    // 監聽來自 game/index.html 的過關訊息 { type: "game-cleared", score }
    window.addEventListener('message', (event) => {
      if (event.data && event.data.type === 'game-cleared') {
        const score = event.data.score ?? 0;
        // 關閉 iframe 遊戲畫面
        gameFrame.style.display = 'none';
        gameFrame.src = 'about:blank';

        // 顯示上方過關得分橫幅
        clearBanner.textContent = `闖關完成！得分 ${score} / 3`;
        clearBanner.style.display = 'block';

        // 讓主角從電玩店門內準備往外跑出來
        hero.position.set(ARCADE_X, 0, ARCADE_Z + ARCADE_D / 2 - 0.5);
        hero.rotation.y = 0; // 朝向南方（門外）
        doorAngle = -Math.PI * 0.55; // 門保持打開狀態
        doorPivot.rotation.y = doorAngle;

        fadeOverlay.style.opacity = '0';
        state = 'EXITING';
        stateTimer = 0;
      }
    });

    // =========================================================================
    // 9. 碰撞偵測與主動畫迴圈
    // =========================================================================
    const HERO_RADIUS = 0.45;
    const BOUNDARY = TOWN_SIZE / 2 - 0.6; // 小鎮邊界限制

    // 檢查某個位置是否會撞到房子、樹或走出小鎮
    function canMoveTo(nx, nz) {
      if (nx < -BOUNDARY || nx > BOUNDARY || nz < -BOUNDARY || nz > BOUNDARY) return false;
      for (const box of colliders) {
        if (
          nx + HERO_RADIUS > box.minX &&
          nx - HERO_RADIUS < box.maxX &&
          nz + HERO_RADIUS > box.minZ &&
          nz - HERO_RADIUS < box.maxZ
        ) {
          return false;
        }
      }
      return true;
    }

    // 讓主角手腳隨步伐擺動
    function animateLimbs(isMoving, dt) {
      if (isMoving) {
        walkTime += dt * 10;
        const swing = Math.sin(walkTime) * 0.65;
        leftLeg.rotation.x = swing;
        rightLeg.rotation.x = -swing;
        leftArm.rotation.x = -swing;
        rightArm.rotation.x = swing;
      } else {
        // 站立時手腳自然垂下
        leftLeg.rotation.x *= 0.8;
        rightLeg.rotation.x *= 0.8;
        leftArm.rotation.x *= 0.8;
        rightArm.rotation.x *= 0.8;
      }
    }

    const clock = new THREE.Clock();

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);

      // 更新小鎮上的 3D 動物與路人走動
      updateWanderers(dt);

      if (state === 'EXPLORE') {
        const moveSpeed = 5.5;
        const turnSpeed = 3.2;
        let isMoving = false;

        // 1. 鍵盤 / 手機按鈕控制（前後移動 + 左右轉彎）
        if (keys.left)  hero.rotation.y += turnSpeed * dt;
        if (keys.right) hero.rotation.y -= turnSpeed * dt;

        let forward = 0;
        if (keys.up)   forward += 1;
        if (keys.down) forward -= 1;

        if (forward !== 0) {
          const dirX = Math.sin(hero.rotation.y) * forward;
          const dirZ = Math.cos(hero.rotation.y) * forward;
          const nextX = hero.position.x + dirX * moveSpeed * dt;
          const nextZ = hero.position.z + dirZ * moveSpeed * dt;

          // 分軸檢查碰撞，讓角色碰到牆壁時能順著牆邊滑動而不是卡死
          if (canMoveTo(nextX, hero.position.z)) hero.position.x = nextX;
          if (canMoveTo(hero.position.x, nextZ)) hero.position.z = nextZ;
          isMoving = true;
        }
        // 2. 滑鼠點擊地面自動走過去
        else if (clickTarget) {
          const dx = clickTarget.x - hero.position.x;
          const dz = clickTarget.z - hero.position.z;
          const dist = Math.hypot(dx, dz);
          if (dist > 0.15) {
            hero.rotation.y = Math.atan2(dx, dz);
            const step = Math.min(moveSpeed * dt, dist);
            const nextX = hero.position.x + (dx / dist) * step;
            const nextZ = hero.position.z + (dz / dist) * step;
            if (canMoveTo(nextX, nextZ)) {
              hero.position.x = nextX;
              hero.position.z = nextZ;
              isMoving = true;
            } else {
              clickTarget = null; // 撞到障礙物就停下來
            }
          } else {
            clickTarget = null;
          }
        }

        animateLimbs(isMoving, dt);

        // 靠近電玩店或書店門口 2 公尺內顯示「按 E 開門」提示
        const nearShop = getNearbyShop();
        if (nearShop === 'arcade') {
          promptMsg.textContent = '按 E 開門（電玩店）';
          promptMsg.style.display = 'block';
        } else if (nearShop === 'book') {
          promptMsg.textContent = '按 E 開門（書店）';
          promptMsg.style.display = 'block';
        } else {
          promptMsg.style.display = 'none';
        }
      }

      // ===== 進電玩店動畫：門轉開 -> 主角走進去 -> 畫面變黑 -> 載入 p5.js 遊戲 =====
      else if (state === 'ENTERING_ARCADE') {
        stateTimer += dt;

        // 0 ~ 0.7 秒：門繞著門邊向外轉開
        if (stateTimer < 0.7) {
          doorAngle = -Math.PI * 0.55 * (stateTimer / 0.7);
          doorPivot.rotation.y = doorAngle;
          hero.rotation.y = Math.PI; // 主角面向門內（北方）
        }
        // 0.7 ~ 1.6 秒：主角走進門裡，同時畫面漸黑
        else if (stateTimer < 1.6) {
          hero.position.z -= 2.4 * dt;
          animateLimbs(true, dt);
          if (stateTimer > 1.0) fadeOverlay.style.opacity = '1';
        }
        // 1.6 秒後：顯示全螢幕遊戲 iframe 並取得鍵盤焦點
        else {
          state = 'IN_GAME';
          gameFrame.style.display = 'block';
          gameFrame.src = 'game/index.html';
          gameFrame.onload = () => {
            gameFrame.contentWindow.focus();
          };
        }
      }

      // ===== 進書店動畫：木門轉開 -> 主角走進去 -> 變成 2D 數學測驗畫面 =====
      else if (state === 'ENTERING_BOOK') {
        stateTimer += dt;

        if (stateTimer < 0.7) {
          bookDoorPivot.rotation.y = -Math.PI * 0.55 * (stateTimer / 0.7);
          hero.rotation.y = Math.PI;
        } else if (stateTimer < 1.5) {
          hero.position.z -= 2.3 * dt;
          animateLimbs(true, dt);
          if (stateTimer > 0.9) fadeOverlay.style.opacity = '1';
        } else {
          state = 'IN_BOOK_2D';
          startBookstore2DQuiz();
        }
      }

      // ===== 書店答對 3 題後出店動畫：主角跑出來 -> 跳一下舉雙手 -> 關門 =====
      else if (state === 'EXITING_BOOK') {
        stateTimer += dt;

        if (stateTimer < 0.8) {
          hero.position.z += 2.6 * dt;
          animateLimbs(true, dt);
        } else if (stateTimer < 1.6) {
          const jumpT = (stateTimer - 0.8) / 0.8;
          hero.position.y = Math.sin(jumpT * Math.PI) * 0.85;
          leftArm.rotation.x = Math.PI * 0.85;
          rightArm.rotation.x = Math.PI * 0.85;
          leftLeg.rotation.x = 0;
          rightLeg.rotation.x = 0;
        } else if (stateTimer < 2.2) {
          hero.position.y = 0;
          leftArm.rotation.x = 0;
          rightArm.rotation.x = 0;
          const closeT = 1 - (stateTimer - 1.6) / 0.6;
          bookDoorPivot.rotation.y = -Math.PI * 0.55 * closeT;
        } else {
          bookDoorPivot.rotation.y = 0;
          state = 'EXPLORE';
        }
      }

      // ===== 電玩店出店動畫：主角從門裡往外跑 -> 跳一下舉起雙手 -> 門關上 -> 恢復自由走動 =====
      else if (state === 'EXITING') {
        stateTimer += dt;

        // 0 ~ 0.8 秒：主角從門裡往外跑到門口空地
        if (stateTimer < 0.8) {
          hero.position.z += 2.6 * dt;
          animateLimbs(true, dt);
        }
        // 0.8 ~ 1.6 秒：開心地跳一下並高舉雙手
        else if (stateTimer < 1.6) {
          const jumpT = (stateTimer - 0.8) / 0.8;
          hero.position.y = Math.sin(jumpT * Math.PI) * 0.85; // 拋物線跳躍
          leftArm.rotation.x = Math.PI * 0.85;  // 高舉左手
          rightArm.rotation.x = Math.PI * 0.85; // 高舉右手
          leftLeg.rotation.x = 0;
          rightLeg.rotation.x = 0;
        }
        // 1.6 ~ 2.2 秒：落地、放下雙手、門慢慢關上
        else if (stateTimer < 2.2) {
          hero.position.y = 0;
          leftArm.rotation.x = 0;
          rightArm.rotation.x = 0;
          const closeT = 1 - (stateTimer - 1.6) / 0.6;
          doorPivot.rotation.y = -Math.PI * 0.55 * closeT;
        }
        // 2.2 秒後：門完全關好，恢復自由探索
        else {
          doorPivot.rotation.y = 0;
          state = 'EXPLORE';
        }
      }

      // ===== 相機跟隨：平滑跟在主角後上方 =====
      const camDistance = 6.2;
      const camHeight = 3.8;
      const targetCamX = hero.position.x - Math.sin(hero.rotation.y) * camDistance;
      const targetCamZ = hero.position.z - Math.cos(hero.rotation.y) * camDistance;

      camera.position.lerp(new THREE.Vector3(targetCamX, camHeight, targetCamZ), 0.12);
      camera.lookAt(hero.position.x, hero.position.y + 1.4, hero.position.z);

      renderer.render(scene, camera);
    }

    // 視窗大小改變時自動調整畫面比例
    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    animate();
  </script>
</body>
</html>
```
:::
::::

![貼圖_3]()

---


## 作業檢核清單

> 完成 2 / 8 項（打包時間：2026/12/17 15:26:15）

- [x] 有詢問 AI 的筆記紀錄（3 段）
- [x] 驗收條件全部通過（5 / 5）
- [ ] 筆記有網頁截圖（0 張）
- [ ] 反思三題都寫了（0 / 3）
- [ ] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [ ] 程式每一段都有中文註解　*自行勾選*
- [ ] 筆記裡有每一次詢問 AI 的提示和截圖　*自行勾選*
- [ ] 繳交資料夾已上傳到學校作業區　*自行勾選*
