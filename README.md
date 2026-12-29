[index.html](https://github.com/user-attachments/files/36962805/index.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>云端飞行棋</title>
<style>
  :root {
    --font-main: "Microsoft YaHei", "PingFang SC", "Segoe UI", system-ui, sans-serif;
  }

  * {
    box-sizing: border-box;
  }

  html,
  body {
    margin: 0;
    min-height: 100%;
  }

  body {
    font-family: var(--font-main);
    background: #081f45;
    color: #17324e;
    overflow-x: hidden;
  }

  button,
  input {
    font-family: inherit;
  }

  button:focus-visible,
  input:focus-visible {
    outline: 3px solid #ffd166;
    outline-offset: 3px;
  }

  .screen {
    display: none;
    width: 100%;
    min-height: 100vh;
  }

  .screen.active {
    display: flex;
  }

  /* ---------- 通用按钮 ---------- */
  .btn {
    border: none;
    cursor: pointer;
    font-family: inherit;
    font-weight: 800;
    transition: transform 0.16s ease, box-shadow 0.16s ease,
      filter 0.16s ease, background 0.16s ease, opacity 0.16s ease;
  }

  .btn:hover:not(:disabled) {
    transform: translateY(-2px);
  }

  .btn:active:not(:disabled) {
    transform: translateY(1px) scale(0.99);
  }

  .btn:disabled {
    opacity: 0.55;
    cursor: not-allowed;
  }

  /* ---------- 主菜单 ---------- */
  .menu-screen {
    position: relative;
    align-items: center;
    justify-content: center;
    overflow: hidden;
    padding: 24px;
    text-align: center;
    color: #fff;
    background:
      radial-gradient(circle at 50% 18%, rgba(255, 255, 255, 0.17), transparent 40%),
      linear-gradient(165deg, #072657 0%, #1259ad 42%, #47b8ee 100%);
  }

  .sky-art {
    position: absolute;
    inset: 0;
    overflow: hidden;
    pointer-events: none;
  }

  .sun {
    position: absolute;
    top: 7%;
    right: 11%;
    width: 190px;
    height: 190px;
    border-radius: 50%;
    background: radial-gradient(circle, #fff8d8 0%, #ffe481 44%, rgba(255, 228, 129, 0) 72%);
    filter: blur(1px);
    opacity: 0.92;
  }

  .cloud {
    position: absolute;
    height: 48px;
    border-radius: 999px;
    background: rgba(255, 255, 255, 0.24);
    filter: blur(0.4px);
    animation: cloud-drift linear infinite;
  }

  .cloud::before,
  .cloud::after {
    content: "";
    position: absolute;
    border-radius: 50%;
    background: inherit;
  }

  .cloud::before {
    width: 74px;
    height: 74px;
    left: 22px;
    top: -34px;
  }

  .cloud::after {
    width: 96px;
    height: 96px;
    right: 24px;
    top: -52px;
  }

  .cloud-1 {
    top: 16%;
    left: -150px;
    width: 190px;
    opacity: 0.28;
    animation-duration: 48s;
  }

  .cloud-2 {
    top: 58%;
    left: -200px;
    width: 140px;
    opacity: 0.18;
    animation-duration: 62s;
    animation-delay: -20s;
  }

  .cloud-3 {
    top: 78%;
    left: -170px;
    width: 170px;
    opacity: 0.16;
    animation-duration: 55s;
    animation-delay: -35s;
  }

  @keyframes cloud-drift {
    from {
      transform: translateX(0);
    }
    to {
      transform: translateX(calc(100vw + 420px));
    }
  }

  .route-art {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    opacity: 0.65;
  }

  .route-art path {
    fill: none;
    stroke: rgba(255, 255, 255, 0.35);
    stroke-width: 4;
    stroke-dasharray: 14 18;
    stroke-linecap: round;
  }

  .hero-plane {
    position: absolute;
    top: 14%;
    left: 13%;
    width: 84px;
    height: 84px;
    color: #fff;
    opacity: 0.9;
    filter: drop-shadow(0 12px 20px rgba(0, 25, 80, 0.35));
    animation: plane-float 5s ease-in-out infinite;
  }

  .hero-plane svg {
    width: 100%;
    height: 100%;
    fill: currentColor;
    transform: rotate(38deg);
  }

  @keyframes plane-float {
    0%,
    100% {
      transform: translateY(0) translateX(0);
    }
    50% {
      transform: translateY(-14px) translateX(8px);
    }
  }

  .menu-inner {
    position: relative;
    z-index: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    width: 100%;
    max-width: 820px;
    animation: menu-in 0.6s ease both;
  }

  @keyframes menu-in {
    from {
      opacity: 0;
      transform: translateY(16px);
    }
    to {
      opacity: 1;
      transform: translateY(0);
    }
  }

  .menu-badge {
    margin-bottom: 24px;
    padding: 9px 20px;
    border: 1px solid rgba(255, 255, 255, 0.28);
    border-radius: 999px;
    background: rgba(255, 255, 255, 0.14);
    backdrop-filter: blur(8px);
    font-size: 14px;
    letter-spacing: 0.18em;
  }

  .menu-title {
    margin: 0;
    font-size: clamp(56px, 10vw, 108px);
    font-weight: 900;
    line-height: 1;
    letter-spacing: 0.08em;
    color: transparent;
    background: linear-gradient(180deg, #ffffff 5%, #d9f2ff 60%, #9bd6ff 100%);
    -webkit-background-clip: text;
    background-clip: text;
    -webkit-text-fill-color: transparent;
    filter: drop-shadow(0 14px 28px rgba(0, 20, 70, 0.35));
  }

  .menu-sub {
    margin: 22px 0 48px;
    color: rgba(255, 255, 255, 0.88);
    font-size: clamp(16px, 2.2vw, 22px);
    letter-spacing: 0.16em;
  }

  .menu-actions {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 16px;
    width: 100%;
  }

  .btn-start {
    width: min(360px, 88vw);
    padding: 21px 36px;
    border-radius: 22px;
    color: #3d2600;
    background: linear-gradient(135deg, #ffe38d 0%, #ffb447 55%, #ff8f3d 100%);
    box-shadow:
      0 18px 38px rgba(0, 20, 70, 0.36),
      inset 0 2px 0 rgba(255, 255, 255, 0.75);
    font-size: clamp(22px, 3vw, 28px);
    font-weight: 900;
    letter-spacing: 0.12em;
  }

  .btn-start:hover {
    box-shadow:
      0 24px 48px rgba(0, 20, 70, 0.42),
      inset 0 2px 0 rgba(255, 255, 255, 0.85);
    filter: brightness(1.04);
  }

  .btn-settings {
    width: 196px;
    padding: 13px 28px;
    border: 1px solid rgba(255, 255, 255, 0.45);
    border-radius: 15px;
    color: #fff;
    background: rgba(255, 255, 255, 0.12);
    backdrop-filter: blur(10px);
    box-shadow: 0 10px 24px rgba(0, 20, 70, 0.16);
    font-size: 17px;
    letter-spacing: 0.12em;
  }

  .btn-settings:hover {
    background: rgba(255, 255, 255, 0.2);
  }

  /* ---------- 地图选择 ---------- */
  .map-screen {
    align-items: center;
    justify-content: center;
    padding: 28px 20px 40px;
    color: #fff;
    background:
      radial-gradient(circle at 15% 6%, rgba(80, 175, 255, 0.32), transparent 38%),
      radial-gradient(circle at 90% 90%, rgba(103, 88, 210, 0.28), transparent 42%),
      linear-gradient(160deg, #071c40 0%, #0d3970 52%, #16639c 100%);
  }

  .map-inner {
    width: 100%;
    max-width: 1080px;
    margin: 0 auto;
  }

  .map-top {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 16px;
  }

  .btn-on-dark {
    padding: 10px 18px;
    border: 1px solid rgba(255, 255, 255, 0.28);
    border-radius: 999px;
    color: #fff;
    background: rgba(255, 255, 255, 0.11);
    backdrop-filter: blur(8px);
    font-size: 14px;
    white-space: nowrap;
  }

  .btn-on-dark:hover {
    background: rgba(255, 255, 255, 0.18);
  }

  .map-heading {
    text-align: center;
  }

  .eyebrow {
    margin: 0 0 6px;
    color: #9fd6ff;
    font-size: 12px;
    font-weight: 700;
    letter-spacing: 0.24em;
  }

  .map-heading h2 {
    margin: 0;
    font-size: clamp(26px, 4vw, 38px);
    letter-spacing: 0.1em;
  }

  .map-top-spacer {
    width: 92px;
  }

  .map-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 18px;
    margin-top: 28px;
  }

  .map-card {
    position: relative;
    display: flex;
    flex-direction: column;
    gap: 8px;
    width: 100%;
    padding: 22px;
    overflow: hidden;
    border: 1px solid rgba(255, 255, 255, 0.2);
    border-radius: 22px;
    color: #fff;
    background: linear-gradient(160deg, rgba(255, 255, 255, 0.16), rgba(255, 255, 255, 0.07));
    box-shadow: 0 14px 30px rgba(0, 0, 8, 0.2);
    text-align: left;
    font-family: inherit;
    cursor: pointer;
    transition: transform 0.18s ease, box-shadow 0.18s ease,
      border-color 0.18s ease, background 0.18s ease;
  }

  .map-card::before {
    content: "";
    position: absolute;
    top: -64px;
    right: -54px;
    width: 170px;
    height: 170px;
    border-radius: 50%;
    background: var(--card-glow, rgba(255, 255, 255, 0.18));
    filter: blur(8px);
    pointer-events: none;
  }

  .map-card[data-map="easy"] {
    --card-glow: rgba(255, 214, 112, 0.42);
  }

  .map-card[data-map="normal"] {
    --card-glow: rgba(150, 130, 255, 0.42);
  }

  .map-card[data-map="hard"] {
    --card-glow: rgba(255, 104, 82, 0.4);
  }

  .map-card:hover {
    transform: translateY(-5px);
    background: linear-gradient(160deg, rgba(255, 255, 255, 0.21), rgba(255, 255, 255, 0.09));
    box-shadow: 0 22px 42px rgba(0, 0, 10, 0.28);
  }

  .map-card.selected {
    border-color: #ffd166;
    background: linear-gradient(160deg, rgba(255, 226, 143, 0.23), rgba(255, 255, 255, 0.1));
    box-shadow:
      0 0 0 2px rgba(255, 209, 102, 0.55),
      0 22px 44px rgba(0, 0, 10, 0.28);
  }

  .map-card.selected::after {
    content: "✓";
    position: absolute;
    top: 14px;
    right: 14px;
    display: grid;
    place-items: center;
    width: 30px;
    height: 30px;
    border-radius: 50%;
    color: #473000;
    background: #ffd166;
    font-size: 16px;
    font-weight: 900;
  }

  .map-icon {
    display: block;
    font-size: 44px;
    line-height: 1;
  }

  .map-name {
    display: block;
    margin-top: 4px;
    font-size: 26px;
    font-weight: 900;
    letter-spacing: 0.06em;
  }

  .map-sub {
    display: block;
    color: #b7dcff;
    font-size: 13px;
    letter-spacing: 0.08em;
  }

  .map-desc {
    display: block;
    min-height: 46px;
    margin: 5px 0 7px;
    color: rgba(255, 255, 255, 0.84);
    font-size: 14px;
    line-height: 1.65;
  }

  .map-stats {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 8px;
    width: 100%;
  }

  .map-stat {
    display: block;
    padding: 9px 10px;
    border: 1px solid rgba(255, 255, 255, 0.08);
    border-radius: 12px;
    background: rgba(0, 0, 0, 0.18);
  }

  .map-stat span {
    display: block;
    margin-bottom: 2px;
    color: #a9cbea;
    font-size: 11px;
  }

  .map-stat b {
    display: block;
    font-size: 16px;
    font-weight: 800;
  }

  .map-foot {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    margin-top: 8px;
    font-size: 13px;
  }

  .map-stars {
    color: #ffd166;
    letter-spacing: 0.12em;
  }

  .map-level {
    color: #cfe6ff;
  }

  .map-footer {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 13px;
    margin-top: 24px;
  }

  .map-tip {
    margin: 0;
    color: #a9cbea;
    font-size: 13px;
    line-height: 1.6;
    text-align: center;
  }

  .btn-map-start {
    padding: 15px 44px;
    border-radius: 16px;
    color: #402900;
    background: linear-gradient(135deg, #ffe38d, #ffb447);
    box-shadow: 0 12px 28px rgba(0, 0, 10, 0.28);
    font-size: 18px;
    letter-spacing: 0.06em;
  }

  /* ---------- 游戏界面主题 ---------- */
  .game-screen {
    flex-direction: column;
    align-items: center;
    padding: 16px 20px 26px;
    background: var(--bg);
    color: var(--text);
    transition: background 0.3s ease, color 0.3s ease;
  }

  .game-screen[data-map="easy"] {
    --bg: radial-gradient(circle at 12% 8%, rgba(255, 255, 255, 0.85), transparent 34%),
      linear-gradient(155deg, #dcf5ff 0%, #bce7ff 46%, #d3f4e7 100%);
    --panel-bg: rgba(255, 255, 255, 0.84);
    --panel-border: rgba(255, 255, 255, 0.9);
    --text: #10324d;
    --muted: #52758f;
    --accent: #1685e5;
    --accent-dark: #0c65c4;
    --accent-2: #24c7a7;
    --tile-bg: rgba(255, 255, 255, 0.86);
    --tile-border: rgba(42, 129, 190, 0.24);
    --tile-text: #244b66;
    --tile-num: #57768f;
    --board-bg: rgba(255, 255, 255, 0.38);
    --board-shadow: rgba(11, 71, 125, 0.18);
  }

  .game-screen[data-map="normal"] {
    --bg: radial-gradient(circle at 88% 6%, rgba(255, 239, 194, 0.9), transparent 36%),
      linear-gradient(155deg, #e4eeff 0%, #ffe5c8 64%, #ffd0b7 100%);
    --panel-bg: rgba(255, 255, 255, 0.84);
    --panel-border: rgba(255, 255, 255, 0.9);
    --text: #243056;
    --muted: #687394;
    --accent: #6a5ae0;
    --accent-dark: #5141c7;
    --accent-2: #ff8a5c;
    --tile-bg: rgba(255, 255, 255, 0.86);
    --tile-border: rgba(121, 105, 205, 0.23);
    --tile-text: #3e446f;
    --tile-num: #6d739b;
    --board-bg: rgba(255, 255, 255, 0.4);
    --board-shadow: rgba(84, 61, 145, 0.17);
  }

  .game-screen[data-map="hard"] {
    --bg: radial-gradient(circle at 18% 8%, rgba(107, 78, 198, 0.35), transparent 36%),
      radial-gradient(circle at 88% 88%, rgba(216, 76, 65, 0.2), transparent 38%),
      linear-gradient(155deg, #13162f 0%, #201a43 54%, #141d3f 100%);
    --panel-bg: rgba(23, 28, 58, 0.86);
    --panel-border: rgba(142, 157, 255, 0.22);
    --text: #f1f5ff;
    --muted: #a8b4da;
    --accent: #e0563b;
    --accent-dark: #b53d26;
    --accent-2: #ffb24d;
    --tile-bg: rgba(50, 61, 104, 0.84);
    --tile-border: rgba(145, 165, 255, 0.22);
    --tile-text: #dce5ff;
    --tile-num: #93a4d6;
    --board-bg: rgba(11, 15, 36, 0.58);
    --board-shadow: rgba(0, 0, 0, 0.4);
  }

  .game-inner {
    display: flex;
    flex-direction: column;
    gap: 14px;
    width: 100%;
    max-width: 1280px;
    margin: 0 auto;
  }

  .game-top {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    flex-wrap: wrap;
  }

  .btn-top-back {
    padding: 9px 15px;
    border: 1px solid var(--panel-border);
    border-radius: 999px;
    color: var(--text);
    background: var(--panel-bg);
    backdrop-filter: blur(10px);
    font-size: 14px;
    white-space: nowrap;
  }

  .game-title-wrap {
    display: flex;
    align-items: center;
    gap: 9px;
  }

  .game-title-wrap h2 {
    margin: 0;
    font-size: clamp(18px, 2vw, 24px);
    letter-spacing: 0.1em;
  }

  .game-logo {
    display: grid;
    place-items: center;
    width: 34px;
    height: 34px;
    border-radius: 50%;
    color: #fff;
    background: linear-gradient(135deg, var(--accent), var(--accent-dark));
    box-shadow: 0 6px 14px rgba(0, 0, 0, 0.16);
    font-size: 17px;
  }

  .game-meta {
    display: flex;
    align-items: center;
    gap: 8px;
    flex-wrap: wrap;
  }

  .pill {
    padding: 7px 12px;
    border: 1px solid var(--panel-border);
    border-radius: 999px;
    color: var(--text);
    background: var(--panel-bg);
    backdrop-filter: blur(10px);
    font-size: 13px;
    white-space: nowrap;
  }

  .pill-map {
    border-color: transparent;
    color: #fff;
    background: var(--accent-dark);
    font-weight: 800;
  }

  .game-main {
    display: grid;
    grid-template-columns: minmax(0, 1fr) 282px;
    gap: 18px;
    align-items: start;
  }

  .board-section {
    min-width: 0;
  }

  .board-scroll {
    overflow-x: auto;
    padding: 4px;
    border-radius: 24px;
  }

  .board {
    display: grid;
    grid-template-columns: repeat(15, minmax(0, 1fr));
    grid-template-rows: repeat(10, minmax(0, 1fr));
    gap: 4px;
    width: 100%;
    min-width: 820px;
    aspect-ratio: 15 / 7.35;
    padding: 10px;
    border: 1px solid var(--panel-border);
    border-radius: 22px;
    background: var(--board-bg);
    box-shadow:
      0 18px 44px var(--board-shadow),
      inset 0 1px 0 rgba(255, 255, 255, 0.3);
    backdrop-filter: blur(10px);
  }

  .tile {
    position: relative;
    display: flex;
    align-items: center;
    justify-content: center;
    min-width: 0;
    min-height: 0;
    overflow: hidden;
    border: 1px solid var(--tile-border);
    border-radius: 9px;
    color: var(--tile-text);
    background: var(--tile-bg);
    transition: transform 0.15s ease, box-shadow 0.15s ease,
      filter 0.15s ease, background 0.2s ease;
  }

  .tile:hover {
    filter: brightness(1.04);
  }

  .tile-num {
    position: absolute;
    top: 3px;
    left: 5px;
    color: var(--tile-num);
    font-size: clamp(8px, 0.85vw, 11px);
    font-weight: 700;
    line-height: 1;
    opacity: 0.9;
  }

  .tile-mark {
    position: absolute;
    right: 4px;
    bottom: 3px;
    font-size: clamp(9px, 0.95vw, 12px);
    font-weight: 900;
    line-height: 1;
    letter-spacing: -0.02em;
  }

  .tile.boost {
    border-color: #2fbf73;
    color: #075e35;
    background: linear-gradient(135deg, #c5f8d4, #55dd92);
  }

  .tile.penalty {
    border-color: #e95a4e;
    color: #7a120a;
    background: linear-gradient(135deg, #ffd3cb, #ff8b80);
  }

  .tile.extra {
    border-color: #e2b12c;
    color: #684700;
    background: linear-gradient(135deg, #fff4ad, #ffd457);
  }

  .tile.finish {
    border-color: #e2a000;
    color: #5c3600;
    background: linear-gradient(135deg, #ffe38c, #ffb305);
  }

  .tile.boost .tile-num,
  .tile.penalty .tile-num,
  .tile.extra .tile-num,
  .tile.finish .tile-num {
    color: inherit;
    opacity: 0.72;
  }

  .tile.current {
    z-index: 2;
    transform: scale(1.06);
    animation: current-pulse 1.15s ease-in-out infinite;
  }

  @keyframes current-pulse {
    0%,
    100% {
      box-shadow: 0 0 0 2px #fff, 0 0 0 4px rgba(22, 133, 229, 0.45),
        0 0 18px rgba(22, 133, 229, 0.45);
    }
    50% {
      box-shadow: 0 0 0 2px #fff, 0 0 0 5px rgba(22, 133, 229, 0.65),
        0 0 24px rgba(22, 133, 229, 0.72);
    }
  }

  .plane-token {
    position: absolute;
    top: 46%;
    left: 50%;
    z-index: 4;
    display: flex;
    align-items: center;
    justify-content: center;
    width: clamp(19px, 2.15vw, 27px);
    height: clamp(19px, 2.15vw, 27px);
    border: 2px solid #1769d2;
    border-radius: 50%;
    color: #145fb4;
    background: linear-gradient(145deg, #ffffff, #d6ebff);
    box-shadow: 0 6px 14px rgba(0, 0, 0, 0.35);
    transform: translate(-50%, -50%);
    pointer-events: none;
  }

  .plane-token svg {
    width: 62%;
    height: 62%;
    fill: currentColor;
  }

  .legend {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 8px 18px;
    padding: 11px 4px 0;
    color: var(--muted);
    font-size: 13px;
  }

  .legend-item {
    display: inline-flex;
    align-items: center;
    gap: 6px;
  }

  .legend-dot {
    display: inline-block;
    width: 12px;
    height: 12px;
    border-radius: 4px;
  }

  .legend-dot.boost {
    background: linear-gradient(135deg, #c5f8d4, #55dd92);
  }

  .legend-dot.penalty {
    background: linear-gradient(135deg, #ffd3cb, #ff8b80);
  }

  .legend-dot.extra {
    background: linear-gradient(135deg, #fff4ad, #ffd457);
  }

  .legend-dot.finish {
    background: linear-gradient(135deg, #ffe38c, #ffb305);
  }

  .control-panel {
    display: flex;
    flex-direction: column;
    gap: 12px;
  }

  .panel-card {
    padding: 16px;
    border: 1px solid var(--panel-border);
    border-radius: 20px;
    color: var(--text);
    background: var(--panel-bg);
    box-shadow: 0 14px 34px rgba(0, 0, 0, 0.12);
    backdrop-filter: blur(12px);
  }

  .progress-head {
    display: flex;
    align-items: baseline;
    justify-content: space-between;
    gap: 10px;
    font-size: 14px;
  }

  .progress-head span {
    color: var(--muted);
  }

  .progress-head strong {
    font-size: 19px;
    font-weight: 900;
  }

  .progress-track {
    height: 10px;
    margin: 13px 0 9px;
    overflow: hidden;
    border-radius: 999px;
    background: rgba(128, 150, 180, 0.22);
  }

  .progress-fill {
    width: 0%;
    height: 100%;
    border-radius: inherit;
    background: linear-gradient(90deg, var(--accent), var(--accent-2));
    transition: width 0.18s ease;
  }

  .progress-foot {
    display: flex;
    justify-content: space-between;
    gap: 8px;
    color: var(--muted);
    font-size: 12px;
  }

  .dice-card {
    display: flex;
    flex-direction: column;
    align-items: center;
  }

  .dice-stage {
    display: grid;
    place-items: center;
    width: 104px;
    height: 104px;
    margin-bottom: 4px;
  }

  .dice {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-template-rows: repeat(3, 1fr);
    gap: 3px;
    width: 76px;
    height: 76px;
    padding: 9px;
    border-radius: 18px;
    background: linear-gradient(145deg, #ffffff, #e7f0ff);
    box-shadow:
      0 10px 20px rgba(16, 51, 92, 0.24),
      inset 0 -3px 0 rgba(120, 150, 190, 0.25);
  }

  .dice.rolling {
    animation: dice-roll 0.14s linear infinite;
  }

  @keyframes dice-roll {
    0% {
      transform: rotate(-7deg) scale(1.04);
    }
    50% {
      transform: rotate(7deg) scale(0.97);
    }
    100% {
      transform: rotate(-7deg) scale(1.04);
    }
  }

  .dot {
    align-self: center;
    justify-self: center;
    width: 11px;
    height: 11px;
    border-radius: 50%;
    background: transparent;
  }

  .dot.on {
    background: #18345c;
    box-shadow: inset 0 1px 2px rgba(255, 255, 255, 0.35);
  }

  .btn-roll {
    width: 100%;
    padding: 14px 18px;
    border-radius: 15px;
    color: #fff;
    background: linear-gradient(135deg, var(--accent), var(--accent-dark));
    box-shadow: 0 10px 22px rgba(0, 0, 0, 0.18);
    font-size: 19px;
    letter-spacing: 0.08em;
  }

  .btn-roll.glow {
    animation: roll-glow 1s ease-in-out infinite;
  }

  @keyframes roll-glow {
    0%,
    100% {
      box-shadow: 0 10px 22px rgba(0, 0, 0, 0.18);
    }
    50% {
      box-shadow: 0 0 0 4px rgba(255, 209, 102, 0.35),
        0 12px 26px rgba(0, 0, 0, 0.22);
    }
  }

  .roll-hint {
    min-height: 20px;
    margin: 10px 0 0;
    color: var(--muted);
    font-size: 12px;
    line-height: 1.55;
    text-align: center;
  }

  .message-card {
    display: flex;
    align-items: flex-start;
    gap: 9px;
    min-height: 74px;
  }

  .message-icon {
    flex: 0 0 auto;
    font-size: 21px;
    line-height: 1.2;
  }

  .message-card p {
    margin: 0;
    font-size: 13px;
    line-height: 1.65;
  }

  .message-card.flash {
    animation: message-flash 0.4s ease;
  }

  @keyframes message-flash {
    0% {
      transform: scale(0.98);
      filter: brightness(1.12);
    }
    100% {
      transform: scale(1);
      filter: brightness(1);
    }
  }

  /* ---------- 弹窗 ---------- */
  .modal-overlay {
    position: fixed;
    inset: 0;
    z-index: 100;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 20px;
    background: rgba(4, 16, 40, 0.6);
    backdrop-filter: blur(8px);
    animation: overlay-in 0.2s ease;
  }

  .modal-overlay[hidden] {
    display: none;
  }

  @keyframes overlay-in {
    from {
      opacity: 0;
    }
    to {
      opacity: 1;
    }
  }

  .modal-card {
    width: min(440px, 100%);
    padding: 26px 28px 28px;
    border-radius: 24px;
    color: #17324e;
    background: #fff;
    box-shadow: 0 24px 70px rgba(0, 0, 0, 0.38);
    animation: pop-in 0.22s ease;
  }

  @keyframes pop-in {
    from {
      opacity: 0;
      transform: translateY(12px) scale(0.97);
    }
    to {
      opacity: 1;
      transform: translateY(0) scale(1);
    }
  }

  .modal-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
  }

  .modal-header h3 {
    margin: 0;
    font-size: 23px;
    letter-spacing: 0.05em;
  }

  .icon-btn {
    display: grid;
    place-items: center;
    width: 34px;
    height: 34px;
    border: none;
    border-radius: 50%;
    color: #52708e;
    background: #eef4fb;
    font-size: 15px;
    font-weight: 800;
    cursor: pointer;
    transition: background 0.15s ease, transform 0.15s ease;
  }

  .icon-btn:hover {
    background: #e0ebf7;
    transform: scale(1.05);
  }

  .setting-item {
    margin-top: 20px;
  }

  .setting-item label {
    display: block;
    margin-bottom: 13px;
    color: #163250;
    font-size: 15px;
    font-weight: 800;
  }

  .volume-row {
    display: flex;
    align-items: center;
    gap: 12px;
  }

  .volume-icon {
    width: 24px;
    color: #1f7fe8;
    font-size: 22px;
    text-align: center;
  }

  #musicVolume {
    flex: 1;
    height: 6px;
    accent-color: #1f7fe8;
    cursor: pointer;
  }

  .volume-value {
    min-width: 48px;
    color: #1f7fe8;
    font-weight: 800;
    font-variant-numeric: tabular-nums;
    text-align: right;
  }

  .setting-note {
    margin: 12px 0 22px;
    color: #6a8199;
    font-size: 13px;
    line-height: 1.65;
  }

  .btn-modal-primary {
    width: 100%;
    padding: 13px 20px;
    border-radius: 14px;
    color: #fff;
    background: linear-gradient(135deg, #2f9bff, #1769d2);
    box-shadow: 0 8px 20px rgba(23, 105, 210, 0.28);
    font-size: 16px;
  }

  .win-card {
    width: min(470px, 100%);
    text-align: center;
  }

  .win-emoji {
    font-size: 58px;
    line-height: 1;
  }

  .win-card h3 {
    margin: 13px 0 6px;
    color: #17324e;
    font-size: 27px;
  }

  .win-stats {
    margin: 0 0 22px;
    color: #5d7690;
    font-size: 14px;
    line-height: 1.7;
  }

  .win-actions {
    display: flex;
    gap: 10px;
    flex-wrap: wrap;
  }

  .win-actions .btn {
    flex: 1;
    min-width: 128px;
  }

  .btn-secondary {
    padding: 13px 20px;
    border: 1px solid #d6e4f2;
    border-radius: 14px;
    color: #274565;
    background: #eef4fb;
    font-size: 16px;
  }

  .btn-secondary:hover {
    background: #e4eef9;
  }

  /* ---------- 彩带 ---------- */
  .confetti-piece {
    position: fixed;
    top: -24px;
    z-index: 110;
    width: 10px;
    height: 16px;
    border-radius: 3px;
    pointer-events: none;
    animation: confetti-fall linear forwards;
  }

  @keyframes confetti-fall {
    0% {
      transform: translateY(0) rotate(0);
      opacity: 1;
    }
    100% {
      transform: translateY(110vh) rotate(760deg);
      opacity: 0.9;
    }
  }

  /* ---------- 响应式 ---------- */
  @media (max-width: 980px) {
    .game-main {
      grid-template-columns: 1fr;
    }

    .control-panel {
      display: grid;
      grid-template-columns: 1fr 1fr;
      align-items: stretch;
    }

    .message-card {
      grid-column: 1 / -1;
      min-height: 0;
    }
  }

  @media (max-width: 820px) {
    .map-grid {
      grid-template-columns: 1fr;
    }

    .map-top-spacer {
      display: none;
    }

    .map-top {
      justify-content: flex-start;
    }

    .map-heading {
      flex: 1;
      text-align: left;
    }

    .map-card {
      padding: 19px;
    }

    .map-desc {
      min-height: 0;
    }
  }

  @media (max-width: 620px) {
    .hero-plane {
      top: 8%;
      left: 6%;
      width: 62px;
      height: 62px;
    }

    .sun {
      top: 4%;
      right: 2%;
      width: 140px;
      height: 140px;
    }

    .menu-sub {
      letter-spacing: 0.08em;
    }

    .game-top {
      gap: 8px;
    }

    .game-title-wrap {
      order: 3;
      width: 100%;
      justify-content: center;
    }

    .control-panel {
      grid-template-columns: 1fr;
    }

    .message-card {
      grid-column: auto;
    }

    .modal-card {
      padding: 22px 20px 24px;
    }
  }
</style>
</head>
<body>
  <!-- 主菜单 -->
  <section id="menuScreen" class="screen menu-screen active">
    <div class="sky-art" aria-hidden="true">
      <div class="sun"></div>
      <div class="cloud cloud-1"></div>
      <div class="cloud cloud-2"></div>
      <div class="cloud cloud-3"></div>
      <svg class="route-art" viewBox="0 0 1440 900" preserveAspectRatio="xMidYMid slice">
        <path d="M-60 730 C 230 520, 470 860, 810 620 S 1170 240, 1510 330"></path>
      </svg>
      <div class="hero-plane">
        <svg viewBox="0 0 24 24">
          <path d="M21 16v-2l-8-5V3.5C13 2.67 12.33 2 11.5 2S10 2.67 10 3.5V9l-8 5v2l8-2.5V19l-2 1.5V22l3.5-1 3.5 1v-1.5L13 19v-5.5l8 2.5z"></path>
        </svg>
      </div>
    </div>

    <div class="menu-inner">
      <div class="menu-badge">150 格云端冒险</div>
      <h1 class="menu-title">云端飞行棋</h1>
      <p class="menu-sub">摇动骰子 · 穿越云层 · 直达终点</p>
      <div class="menu-actions">
        <button id="btnStart" class="btn btn-start" type="button">✈ 开始游戏</button>
        <button id="btnSettings" class="btn btn-settings" type="button">⚙ 设置</button>
      </div>
    </div>
  </section>

  <!-- 地图选择 -->
  <section id="mapScreen" class="screen map-screen">
    <div class="map-inner">
      <header class="map-top">
        <button id="btnMapBack" class="btn btn-on-dark" type="button">← 返回</button>
        <div class="map-heading">
          <p class="eyebrow">选择你的航线</p>
          <h2>地图选择</h2>
        </div>
        <div class="map-top-spacer" aria-hidden="true"></div>
      </header>

      <div id="mapGrid" class="map-grid"></div>

      <div class="map-footer">
        <p class="map-tip">每条航线全长 150 格，落在特殊格上会立即触发一次效果。</p>
        <button id="btnMapStart" class="btn btn-map-start" type="button">开始飞行 · 普通版</button>
      </div>
    </div>
  </section>

  <!-- 游戏界面 -->
  <section id="gameScreen" class="screen game-screen" data-map="normal">
    <div class="game-inner">
      <header class="game-top">
        <button id="btnBackMenu" class="btn btn-top-back" type="button">← 返回主菜单</button>
        <div class="game-title-wrap">
          <span class="game-logo" aria-hidden="true">✈</span>
          <h2>云端飞行棋</h2>
        </div>
        <div class="game-meta">
          <span id="mapBadge" class="pill pill-map">普通版</span>
          <span class="pill">第 <strong id="turnCount">0</strong> 回合</span>
        </div>
      </header>

      <main class="game-main">
        <section class="board-section">
          <div class="board-scroll">
            <div id="board" class="board" aria-label="150格飞行棋盘"></div>
          </div>
          <div class="legend">
            <span class="legend-item"><span class="legend-dot boost"></span>顺风奖励（前进）</span>
            <span class="legend-item"><span class="legend-dot penalty"></span>逆风惩罚（后退）</span>
            <span class="legend-item"><span class="legend-dot extra"></span>幸运再掷</span>
            <span class="legend-item"><span class="legend-dot finish"></span>终点</span>
          </div>
        </section>

        <aside class="control-panel">
          <div class="panel-card progress-card">
            <div class="progress-head">
              <span>当前进度</span>
              <strong id="posLabel">起点</strong>
            </div>
            <div class="progress-track">
              <div id="progressFill" class="progress-fill"></div>
            </div>
            <div class="progress-foot">
              <span id="progressText">0 / 150 格</span>
              <span id="remainText">剩余 150 格</span>
            </div>
          </div>

          <div class="panel-card dice-card">
            <div class="dice-stage">
              <div id="dice" class="dice" aria-label="骰子"></div>
            </div>
            <button id="btnRoll" class="btn btn-roll" type="button">摇骰子</button>
            <p id="rollHint" class="roll-hint">点击按钮开始你的第一次投掷</p>
          </div>

          <div id="messageCard" class="panel-card message-card">
            <span id="messageIcon" class="message-icon" aria-hidden="true">🛫</span>
            <p id="messageText">准备起飞！</p>
          </div>
        </aside>
      </main>
    </div>
  </section>

  <!-- 设置弹窗 -->
  <div id="settingsModal" class="modal-overlay" hidden>
    <div class="modal-card" role="dialog" aria-modal="true" aria-labelledby="settingsTitle">
      <div class="modal-header">
        <h3 id="settingsTitle">游戏设置</h3>
        <button id="btnCloseSettings" class="icon-btn" type="button" aria-label="关闭设置">✕</button>
      </div>
      <div class="setting-item">
        <label for="musicVolume">游戏音乐音量</label>
        <div class="volume-row">
          <span class="volume-icon" aria-hidden="true">♪</span>
          <input id="musicVolume" type="range" min="0" max="100" step="1" value="40">
          <span id="volumeValue" class="volume-value">40%</span>
        </div>
        <p class="setting-note">拖动滑块调节背景音乐，调到 0 即为静音。</p>
      </div>
      <button id="btnSettingsDone" class="btn btn-modal-primary" type="button">完成</button>
    </div>
  </div>

  <!-- 胜利弹窗 -->
  <div id="winModal" class="modal-overlay" hidden>
    <div class="modal-card win-card" role="dialog" aria-modal="true" aria-labelledby="winTitle">
      <div class="win-emoji" aria-hidden="true">🏆</div>
      <h3 id="winTitle">成功抵达终点！</h3>
      <p id="winStats" class="win-stats"></p>
      <div class="win-actions">
        <button id="btnPlayAgain" class="btn btn-modal-primary" type="button">再飞一次</button>
        <button id="btnWinMenu" class="btn btn-secondary" type="button">返回主菜单</button>
      </div>
    </div>
  </div>

  <script>
    (function () {
      "use strict";

      /* ==================== 地图数据 ==================== */
      const PATH_LENGTH = 150;
      const COLS = 15;
      const ROWS = 10;

      const MAP_DEFS = {
        easy: {
          name: "简单版",
          skyName: "晴空航线",
          icon: "☀️",
          stars: 1,
          level: "轻松",
          desc: "阳光正好，奖励点多、惩罚轻，适合第一次起飞。",
          boosts: {
            4: 2, 8: 3, 13: 2, 21: 4, 26: 3, 34: 2, 39: 4, 47: 3,
            53: 2, 61: 5, 67: 3, 74: 2, 81: 4, 88: 3, 95: 2,
            102: 5, 109: 3, 116: 2, 124: 4, 131: 3, 139: 2, 145: 4
          },
          extras: [17, 45, 78, 112],
          penalties: {
            30: 1, 58: 2, 84: 1, 106: 3, 128: 1, 143: 2
          }
        },
        normal: {
          name: "普通版",
          skyName: "云海巡航",
          icon: "⛅",
          stars: 2,
          level: "标准",
          desc: "奖励与惩罚均衡，考验一点运气和心态。",
          boosts: {
            5: 2, 16: 3, 29: 4, 42: 2, 55: 5, 68: 3,
            83: 4, 97: 2, 111: 5, 122: 3, 134: 4, 144: 6
          },
          extras: [24, 72, 119],
          penalties: {
            10: 2, 22: 3, 36: 2, 50: 4, 63: 3, 77: 5,
            89: 2, 101: 4, 114: 3, 126: 6, 138: 4, 147: 3
          }
        },
        hard: {
          name: "困难版",
          skyName: "雷暴空域",
          icon: "⛈️",
          stars: 3,
          level: "困难",
          desc: "雷雨密集、逆风强劲，只有真正的王牌飞行员才能穿越。",
          boosts: {
            7: 2, 19: 3, 33: 2, 48: 4, 64: 2, 82: 3, 104: 2, 127: 4
          },
          extras: [25, 91],
          penalties: {
            4: 3, 11: 4, 16: 5, 22: 3, 29: 4, 38: 6,
            45: 3, 52: 5, 58: 4, 67: 6, 73: 3, 79: 5,
            87: 8, 95: 4, 101: 6, 110: 9, 118: 5, 124: 10,
            133: 6, 139: 8, 144: 4, 148: 10
          }
        }
      };

      const MAPS = {};
      Object.entries(MAP_DEFS).forEach(function (entry) {
        const key = entry[0];
        const def = entry[1];
        const specials = {};

        Object.entries(def.boosts).forEach(function (item) {
          specials[Number(item[0])] = { type: "boost", amount: item[1] };
        });
        Object.entries(def.penalties).forEach(function (item) {
          specials[Number(item[0])] = { type: "penalty", amount: item[1] };
        });
        def.extras.forEach(function (pos) {
          specials[pos] = { type: "extra", amount: 0 };
        });

        MAPS[key] = {
          key: key,
          name: def.name,
          skyName: def.skyName,
          icon: def.icon,
          stars: def.stars,
          level: def.level,
          desc: def.desc,
          boosts: def.boosts,
          extras: def.extras,
          penalties: def.penalties,
          specials: specials
        };
      });

      /* ==================== 元素引用 ==================== */
      const screens = {
        menuScreen: document.getElementById("menuScreen"),
        mapScreen: document.getElementById("mapScreen"),
        gameScreen: document.getElementById("gameScreen")
      };

      const btnStart = document.getElementById("btnStart");
      const btnSettings = document.getElementById("btnSettings");
      const btnMapBack = document.getElementById("btnMapBack");
      const btnMapStart = document.getElementById("btnMapStart");
      const mapGrid = document.getElementById("mapGrid");
      const btnBackMenu = document.getElementById("btnBackMenu");
      const mapBadge = document.getElementById("mapBadge");
      const turnCount = document.getElementById("turnCount");
      const board = document.getElementById("board");
      const posLabel = document.getElementById("posLabel");
      const progressFill = document.getElementById("progressFill");
      const progressText = document.getElementById("progressText");
      const remainText = document.getElementById("remainText");
      const dice = document.getElementById("dice");
      const btnRoll = document.getElementById("btnRoll");
      const rollHint = document.getElementById("rollHint");
      const messageCard = document.getElementById("messageCard");
      const messageIcon = document.getElementById("messageIcon");
      const messageText = document.getElementById("messageText");

      const settingsModal = document.getElementById("settingsModal");
      const btnCloseSettings = document.getElementById("btnCloseSettings");
      const btnSettingsDone = document.getElementById("btnSettingsDone");
      const musicVolume = document.getElementById("musicVolume");
      const volumeValue = document.getElementById("volumeValue");

      const winModal = document.getElementById("winModal");
      const winStats = document.getElementById("winStats");
      const btnPlayAgain = document.getElementById("btnPlayAgain");
      const btnWinMenu = document.getElementById("btnWinMenu");

      /* ==================== 游戏状态 ==================== */
      let selectedMapKey = "normal";
      let tiles = [];
      let planeToken = null;
      let lastHighlight = null;

      let state = {
        mapKey: null,
        map: null,
        pos: 0,
        turns: 0,
        busy: false,
        gameOver: false
      };

      /* ==================== 音乐设置 ==================== */
      let musicVolumeValue = 40;
      try {
        const saved = localStorage.getItem("cloud-flight-volume");
        if (saved !== null && !Number.isNaN(Number(saved))) {
          musicVolumeValue = Math.max(0, Math.min(100, Number(saved)));
        }
      } catch (err) {
        // file:// 或隐私模式下可能无法访问 localStorage，忽略即可
      }

      let audioCtx = null;
      let masterGain = null;
      let musicTimer = null;
      let musicStep = 0;

      // C 大调简单循环旋律（MIDI 音高）
      const MELODY = [
        72, 76, 79, 84, 79, 76, 72, 79,
        69, 72, 76, 81, 76, 72, 69, 76,
        77, 81, 84, 81, 79, 77, 76, 74,
        74, 79, 83, 79, 76, 74, 71, 74
      ];
      const BASS_ROOTS = [48, 45, 41, 43]; // C, Am, F, G

      function midiToFreq(midi) {
        return 440 * Math.pow(2, (midi - 69) / 12);
      }

      function applyMusicVolume() {
        if (masterGain && audioCtx) {
          const target = (musicVolumeValue / 100) * 0.9;
          masterGain.gain.setTargetAtTime(target, audioCtx.currentTime, 0.04);
        }
      }

      function playMusicNote(freq, duration, type, peak) {
        if (!audioCtx || !masterGain || audioCtx.state !== "running") {
          return;
        }
        const now = audioCtx.currentTime;
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();

        osc.type = type;
        osc.frequency.setValueAtTime(freq, now);

        gain.gain.setValueAtTime(0.0001, now);
        gain.gain.linearRampToValueAtTime(peak, now + 0.025);
        gain.gain.exponentialRampToValueAtTime(0.0001, now + duration);

        osc.connect(gain);
        gain.connect(masterGain);
        osc.start(now);
        osc.stop(now + duration + 0.03);
      }

      function musicTick() {
        if (!audioCtx || audioCtx.state !== "running") {
          return;
        }

        const step = musicStep % MELODY.length;
        const section = Math.floor(step / 8);
        const inSection = step % 8;

        if (inSection === 0 || inSection === 4) {
          playMusicNote(midiToFreq(BASS_ROOTS[section]), 0.55, "sine", 0.075);
        }
        playMusicNote(midiToFreq(MELODY[step]), 0.2, "triangle", 0.095);

        musicStep = (musicStep + 1) % MELODY.length;
      }

      function ensureMusic() {
        if (!audioCtx) {
          const AudioCtor = window.AudioContext || window.webkitAudioContext;
          if (!AudioCtor) {
            return;
          }
          audioCtx = new AudioCtor();
          masterGain = audioCtx.createGain();
          masterGain.gain.value = (musicVolumeValue / 100) * 0.9;
          masterGain.connect(audioCtx.destination);
          musicTimer = window.setInterval(musicTick, 250);
        }
        if (audioCtx.state === "suspended") {
          audioCtx.resume();
        }
      }

      /* ==================== 界面切换 ==================== */
      function showScreen(id) {
        Object.keys(screens).forEach(function (key) {
          screens[key].classList.toggle("active", key === id);
        });
        window.scrollTo(0, 0);
        if (id === "mapScreen") {
          renderMapCards();
        }
      }

      function getMapStats(map) {
        const boostCount = Object.keys(map.boosts).length;
        const rewardCount = boostCount + map.extras.length;
        const penaltyCount = Object.keys(map.penalties).length;
        const maxBoost = Math.max.apply(null, Object.values(map.boosts));
        const maxPenalty = Math.max.apply(null, Object.values(map.penalties));
        return {
          rewardCount: rewardCount,
          penaltyCount: penaltyCount,
          maxBoost: maxBoost,
          maxPenalty: maxPenalty
        };
      }

      function renderMapCards() {
        mapGrid.innerHTML = "";
        Object.values(MAPS).forEach(function (map) {
          const stats = getMapStats(map);
          const card = document.createElement("button");
          card.type = "button";
          card.className = "map-card" + (map.key === selectedMapKey ? " selected" : "");
          card.dataset.map = map.key;
          card.innerHTML =
            '<span class="map-icon" aria-hidden="true">' + map.icon + "</span>" +
            '<span class="map-name">' + map.name + "</span>" +
            '<span class="map-sub">' + map.skyName + " · 150 格</span>" +
            '<span class="map-desc">' + map.desc + "</span>" +
            '<span class="map-stats">' +
              '<span class="map-stat"><span>奖励点</span><b>' + stats.rewardCount + " 处</b></span>" +
              '<span class="map-stat"><span>惩罚点</span><b>' + stats.penaltyCount + " 处</b></span>" +
              '<span class="map-stat"><span>最大前进</span><b>+' + stats.maxBoost + " 格</b></span>" +
              '<span class="map-stat"><span>最大后退</span><b>−' + stats.maxPenalty + " 格</b></span>" +
            "</span>" +
            '<span class="map-foot">' +
              '<span class="map-stars" aria-hidden="true">' +
                "★".repeat(map.stars) + "☆".repeat(3 - map.stars) +
              "</span>" +
              '<span class="map-level">' + map.level + "</span>" +
            "</span>";

          card.addEventListener("click", function () {
            selectedMapKey = map.key;
            document.querySelectorAll(".map-card").forEach(function (item) {
              item.classList.toggle("selected", item.dataset.map === selectedMapKey);
            });
            btnMapStart.textContent = "开始飞行 · " + MAPS[selectedMapKey].name;
          });

          mapGrid.appendChild(card);
        });
        btnMapStart.textContent = "开始飞行 · " + MAPS[selectedMapKey].name;
      }

      /* ==================== 棋盘 ==================== */
      function getTileCoords(pos) {
        const index = pos - 1;
        const row = Math.floor(index / COLS);
        const offset = index % COLS;
        const col = row % 2 === 0 ? offset : COLS - 1 - offset;
        return { row: row, col: col };
      }

      function renderBoard() {
        board.innerHTML = "";
        tiles = [];
        lastHighlight = null;

        for (let pos = 1; pos <= PATH_LENGTH; pos++) {
          const tile = document.createElement("div");
          const coords = getTileCoords(pos);
          const special = state.map.specials[pos];
          let mark = "";
          let title = "第 " + pos + " 格";

          tile.style.gridRowStart = String(coords.row + 1);
          tile.style.gridColumnStart = String(coords.col + 1);
          tile.className = "tile";
          tile.dataset.pos = String(pos);

          if (pos === PATH_LENGTH) {
            tile.classList.add("finish");
            mark = '<span class="tile-mark">终点</span>';
            title = "第 150 格：终点";
          } else if (special) {
            tile.classList.add(special.type);
            if (special.type === "boost") {
              mark = '<span class="tile-mark">+' + special.amount + "</span>";
              title += "：顺风奖励，前进 " + special.amount + " 格";
            } else if (special.type === "penalty") {
              mark = '<span class="tile-mark">−' + special.amount + "</span>";
              title += "：逆风惩罚，后退 " + special.amount + " 格";
            } else {
              mark = '<span class="tile-mark">再掷</span>';
              title += "：幸运星，再投掷一次";
            }
          }

          tile.title = title;
          tile.setAttribute("aria-label", title);
          tile.innerHTML = '<span class="tile-num">' + pos + "</span>" + mark;
          tiles[pos] = tile;
          board.appendChild(tile);
        }

        planeToken = document.createElement("span");
        planeToken.className = "plane-token";
        planeToken.title = "你的飞机";
        planeToken.innerHTML =
          '<svg viewBox="0 0 24 24" aria-hidden="true">' +
            '<path d="M21 16v-2l-8-5V3.5C13 2.67 12.33 2 11.5 2S10 2.67 10 3.5V9l-8 5v2l8-2.5V19l-2 1.5V22l3.5-1 3.5 1v-1.5L13 19v-5.5l8 2.5z"></path>' +
          "</svg>";
      }

      function showTokenAt(pos) {
        if (lastHighlight) {
          lastHighlight.classList.remove("current");
          lastHighlight = null;
        }
        if (planeToken && planeToken.parentNode) {
          planeToken.parentNode.removeChild(planeToken);
        }
        if (pos >= 1 && tiles[pos]) {
          tiles[pos].appendChild(planeToken);
          tiles[pos].classList.add("current");
          lastHighlight = tiles[pos];
        }

        posLabel.textContent = pos === 0 ? "起点" : "第 " + pos + " 格";
        progressFill.style.width = (pos / PATH_LENGTH) * 100 + "%";
        progressText.textContent = pos + " / " + PATH_LENGTH + " 格";
        remainText.textContent = "剩余 " + Math.max(0, PATH_LENGTH - pos) + " 格";
      }

      function updateHUD() {
        mapBadge.textContent = state.map.name;
        turnCount.textContent = String(state.turns);
        showTokenAt(state.pos);
      }

      function setMessage(icon, text) {
        messageIcon.textContent = icon;
        messageText.textContent = text;
        messageCard.classList.remove("flash");
        void messageCard.offsetWidth;
        messageCard.classList.add("flash");
      }

      /* ==================== 骰子 ==================== */
      const DICE_DOTS = {
        1: [4],
        2: [0, 8],
        3: [0, 4, 8],
        4: [0, 2, 6, 8],
        5: [0, 2, 4, 6, 8],
        6: [0, 2, 3, 5, 6, 8]
      };

      function setDiceFace(value) {
        const dots = DICE_DOTS[value] || DICE_DOTS[1];
        let html = "";
        for (let i = 0; i < 9; i++) {
          html += '<span class="dot' + (dots.indexOf(i) !== -1 ? " on" : "") + '"></span>';
        }
        dice.innerHTML = html;
        dice.setAttribute("aria-label", "骰子：" + value + " 点");
      }

      function wait(ms) {
        return new Promise(function (resolve) {
          window.setTimeout(resolve, ms);
        });
      }

      function animateDice(finalValue) {
        return new Promise(function (resolve) {
          dice.classList.add("rolling");
          let count = 0;
          const timer = window.setInterval(function () {
            setDiceFace(Math.floor(Math.random() * 6) + 1);
            count++;
            if (count >= 10) {
              window.clearInterval(timer);
              setDiceFace(finalValue);
              dice.classList.remove("rolling");
              resolve();
            }
          }, 70);
        });
      }

      async function animateMove(from, to) {
        if (from === to) {
          showTokenAt(to);
          return;
        }
        const direction = to > from ? 1 : -1;
        const count = Math.abs(to - from);
        const stepDelay = count > 6 ? 65 : 92;

        if (direction > 0) {
          for (let p = from + 1; p <= to; p++) {
            showTokenAt(p);
            await wait(stepDelay);
          }
        } else {
          for (let p = from - 1; p >= to; p--) {
            showTokenAt(p);
            await wait(stepDelay);
          }
        }
      }

      /* ==================== 游戏流程 ==================== */
      function readyToRoll(extra) {
        state.busy = false;
        btnRoll.disabled = false;
        btnBackMenu.disabled = false;
        btnRoll.textContent = extra ? "再摇一次" : "摇骰子";
        btnRoll.classList.toggle("glow", Boolean(extra));
        rollHint.textContent = extra
          ? "幸运加成！点击再摇一次骰子"
          : "点击按钮继续向前飞行";
        updateHUD();
      }

      function startGame(key) {
        selectedMapKey = key;
        state = {
          mapKey: key,
          map: MAPS[key],
          pos: 0,
          turns: 0,
          busy: false,
          gameOver: false
        };

        gameScreen.dataset.map = key;
        renderBoard();
        setDiceFace(1);
        btnRoll.disabled = false;
        btnBackMenu.disabled = false;
        btnRoll.textContent = "摇骰子";
        btnRoll.classList.remove("glow");
        rollHint.textContent = "点击按钮开始你的第一次投掷";
        setMessage("🛫", "准备起飞！落在特殊格上会立即触发效果。");
        winModal.hidden = true;
        clearConfetti();
        updateHUD();
        showScreen("gameScreen");
      }

      async function rollDice() {
        if (state.busy || state.gameOver || !state.map) {
          return;
        }

        state.busy = true;
        btnRoll.disabled = true;
        btnBackMenu.disabled = true;
        btnRoll.textContent = "骰子滚动中…";
        btnRoll.classList.remove("glow");
        rollHint.textContent = "骰子滚动中，请稍候…";
        setMessage("🎲", "骰子滚动中……");

        const value = Math.floor(Math.random() * 6) + 1;
        await animateDice(value);

        state.turns++;
        turnCount.textContent = String(state.turns);

        const from = state.pos;
        const to = Math.min(PATH_LENGTH, from + value);

        setMessage("✈️", "摇出 " + value + " 点，前进到第 " + to + " 格。");
        await animateMove(from, to);

        state.pos = to;
        updateHUD();

        if (to >= PATH_LENGTH) {
          finishGame();
          return;
        }

        await wait(220);
        const special = state.map.specials[to];
        if (!special) {
          setMessage("🌤️", "平稳飞行！你停在第 " + to + " 格。");
          readyToRoll(false);
          return;
        }

        if (special.type === "extra") {
          setMessage("✨", "幸运星！停在第 " + to + " 格，获得一次额外投掷机会！");
          readyToRoll(true);
          return;
        }

        let target;
        let icon;
        let text;

        if (special.type === "boost") {
          target = Math.min(PATH_LENGTH, to + special.amount);
          icon = "🎈";
          text = "顺风奖励！第 " + to + " 格让你前进 " + special.amount +
            " 格，来到第 " + target + " 格。";
        } else {
          target = Math.max(0, to - special.amount);
          icon = "⚡";
          text = "逆风惩罚！第 " + to + " 格让你后退 " + special.amount +
            " 格，回到第 " + target + " 格。";
        }

        setMessage(icon, text);
        await wait(320);
        await animateMove(to, target);

        state.pos = target;
        updateHUD();

        if (target >= PATH_LENGTH) {
          finishGame();
          return;
        }

        readyToRoll(false);
      }

      function finishGame() {
        state.busy = false;
        state.gameOver = true;
        btnRoll.disabled = true;
        btnBackMenu.disabled = false;
        btnRoll.textContent = "已抵达";
        btnRoll.classList.remove("glow");
        rollHint.textContent = "恭喜你成功抵达终点！";
        setMessage(
          "🏆",
          "抵达终点！共用 " + state.turns + " 回合完成 " + state.map.name + " 航线。"
        );
        winStats.textContent =
          state.map.icon + " " + state.map.name + " · 第 " + state.turns +
          " 回合抵达终点 · 全程 " + PATH_LENGTH + " 格";
        winModal.hidden = false;
        launchConfetti();
        updateHUD();
      }

      /* ==================== 彩带 ==================== */
      function launchConfetti() {
        clearConfetti();
        const colors = ["#ffd166", "#ff7a59", "#5ad1ff", "#7de39f", "#b49bff", "#ffffff"];
        for (let i = 0; i < 46; i++) {
          const piece = document.createElement("span");
          piece.className = "confetti-piece";
          piece.style.left = Math.random() * 100 + "vw";
          piece.style.background = colors[i % colors.length];
          piece.style.width = 7 + Math.random() * 7 + "px";
          piece.style.height = 11 + Math.random() * 10 + "px";
          piece.style.animationDuration = 2 + Math.random() * 1.8 + "s";
          piece.style.animationDelay = Math.random() * 0.5 + "s";
          piece.dataset.confetti = "1";
          document.body.appendChild(piece);
        }
        window.setTimeout(clearConfetti, 4300);
      }

      function clearConfetti() {
        document.querySelectorAll('[data-confetti="1"]').forEach(function (piece) {
          piece.remove();
        });
      }

      /* ==================== 设置 ==================== */
      function syncVolumeUI() {
        musicVolume.value = String(musicVolumeValue);
        volumeValue.textContent = musicVolumeValue + "%";
      }

      function openSettings() {
        syncVolumeUI();
        settingsModal.hidden = false;
        ensureMusic();
        btnCloseSettings.focus();
      }

      function closeSettings() {
        settingsModal.hidden = true;
        btnSettings.focus();
      }

      musicVolume.addEventListener("input", function () {
        musicVolumeValue = Number(musicVolume.value);
        volumeValue.textContent = musicVolumeValue + "%";
        ensureMusic();
        applyMusicVolume();
        try {
          localStorage.setItem("cloud-flight-volume", String(musicVolumeValue));
        } catch (err) {
          // 忽略无法写入 localStorage 的情况
        }
      });

      btnSettings.addEventListener("click", function () {
        ensureMusic();
        openSettings();
      });
      btnCloseSettings.addEventListener("click", closeSettings);
      btnSettingsDone.addEventListener("click", closeSettings);
      settingsModal.addEventListener("click", function (event) {
        if (event.target === settingsModal) {
          closeSettings();
        }
      });

      document.addEventListener("keydown", function (event) {
        if (event.key === "Escape" && !settingsModal.hidden) {
          closeSettings();
        }
      });

      /* ==================== 事件绑定 ==================== */
      btnStart.addEventListener("click", function () {
        ensureMusic();
        showScreen("mapScreen");
      });
      btnMapBack.addEventListener("click", function () {
        showScreen("menuScreen");
      });
      btnMapStart.addEventListener("click", function () {
        ensureMusic();
        startGame(selectedMapKey);
      });
      btnBackMenu.addEventListener("click", function () {
        if (state.busy) {
          return;
        }
        winModal.hidden = true;
        clearConfetti();
        showScreen("menuScreen");
      });
      btnRoll.addEventListener("click", rollDice);
      btnPlayAgain.addEventListener("click", function () {
        startGame(state.mapKey);
      });
      btnWinMenu.addEventListener("click", function () {
        winModal.hidden = true;
        clearConfetti();
        showScreen("menuScreen");
      });

      window.addEventListener("pointerdown", ensureMusic, { once: true });

      /* ==================== 初始化 ==================== */
      syncVolumeUI();
      setDiceFace(1);
    })();
  </script>
</body>
</html>

