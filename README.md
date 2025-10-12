<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>安全提示 — 演示页面</title>
<style>
  html,body {
    height:100%;
    margin:0;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    background:#0b0b0b;
    color:#fff;
    -webkit-text-size-adjust:100%;
  }
  .screen {
    height:100%;
    display:flex;
    align-items:center;
    justify-content:center;
    text-align:center;
    padding:24px;
    box-sizing:border-box;
    background: radial-gradient(circle at 20% 20%, rgba(255,0,0,0.12), transparent 5%),
                linear-gradient(180deg, rgba(0,0,0,0.85), rgba(10,10,10,0.95));
  }

  .card {
    width:100%;
    max-width:720px;
    border-radius:12px;
    padding:28px;
    box-sizing:border-box;
    background: linear-gradient(180deg, rgba(30,0,0,0.25), rgba(20,0,0,0.18));
    box-shadow: 0 8px 32px rgba(0,0,0,0.6), inset 0 1px 0 rgba(255,255,255,0.02);
  }

  .title {
    display:flex;
    align-items:center;
    justify-content:center;
    gap:14px;
    font-size:22px;
    letter-spacing:0.6px;
    margin-bottom:8px;
  }

  .big {
    font-size:38px;
    font-weight:700;
    margin:12px 0;
    color:#ff4d4d;
    text-shadow:0 4px 18px rgba(255,0,0,0.08);
  }

  .desc {
    font-size:16px;
    line-height:1.6;
    color:#ffdede;
    margin-bottom:18px;
  }

  .panic {
    font-family: monospace;
    background:rgba(0,0,0,0.35);
    padding:12px;
    border-radius:8px;
    text-align:left;
    max-height:160px;
    overflow:auto;
    color:#ffeeaa;
    margin-bottom:18px;
    box-shadow: inset 0 1px 0 rgba(255,255,255,0.02);
  }

  .actions {
    display:flex;
    gap:12px;
    justify-content:center;
    flex-wrap:wrap;
  }

  .btn {
    padding:10px 16px;
    border-radius:10px;
    border:0;
    font-weight:600;
    cursor:pointer;
    min-width:140px;
    box-shadow: 0 6px 16px rgba(0,0,0,0.45);
  }

  .btn-primary {
    background: linear-gradient(180deg,#ff6666,#ff3b3b);
    color:white;
  }

  .btn-safe {
    background: linear-gradient(180deg,#ffffff,#efefef);
    color:#111;
  }

  .small-note {
    margin-top:14px;
    font-size:13px;
    color:#ffdede;
    opacity:0.92;
  }

  .footer {
    margin-top:14px;
    font-size:13px;
    color:#ffdede;
    opacity:0.85;
    display:flex;
    justify-content:space-between;
    align-items:center;
    gap:12px;
    flex-wrap:wrap;
  }

  .demo-tag {
    background:rgba(255,255,255,0.06);
    padding:6px 10px;
    border-radius:999px;
    font-weight:700;
    color:#fff;
    display:inline-block;
  }

  .reveal {
    margin-top:18px;
    font-size:15px;
    color:#fff;
    text-decoration:underline;
    background:none;
    border:none;
    cursor:pointer;
  }

  @keyframes pulse {
    0% { transform: scale(1); opacity:1; }
    50% { transform: scale(1.04); opacity:0.9; }
    100% { transform: scale(1); opacity:1; }
  }

  .big-icon {
    width:56px;
    height:56px;
    border-radius:12px;
    background:linear-gradient(180deg,#330000,#220000);
    display:inline-flex;
    align-items:center;
    justify-content:center;
    color:#ff8b8b;
    font-weight:800;
    font-size:22px;
    box-shadow:0 8px 30px rgba(255,0,0,0.08);
    animation: pulse 1800ms infinite;
  }

  .disclaimer {
    font-size:12px;
    margin-top:12px;
    color:#ffecec;
    opacity:0.95;
  }

  @media (max-width:420px){
    .card{ padding:20px; border-radius:0; height:100vh; display:flex; flex-direction:column; justify-content:center;}
    .big{ font-size:34px; }
  }
</style>
</head>
<body>
  <div class="screen" role="main" aria-live="polite">
    <div class="card" role="article">
      <div class="title">
        <div class="big-icon">!</div>
        <div class="demo-tag">安全演示</div>
      </div>

      <div class="big">系统异常 — 安全告警</div>

      <div class="desc">
        检测到设备可能遭到远程入侵或恶意控制。部分应用权限被异常提升，系统数据访问异常。
      </div>

      <div class="panic" id="panicLog">
        [警告] 正在检测可疑网络会话……<br>
        [警告] 非法进程尝试获取相机与联系人权限……<br>
        [风险] 发现可疑远程控制会话（IP: 192.0.2.123）<br>
        [风险] 正在同步敏感数据到未知服务器……<br>
      </div>

      <div class="actions">
        <button class="btn btn-primary" id="btnHelp">立即断网并重启</button>
        <button class="btn btn-safe" id="btnReveal">显示这是个演示/玩笑</button>
      </div>

      <div class="footer">
        <div class="small-note">若你确实遇到设备异常，请断开网络并联系厂商或安全专家。</div>
        <div class="disclaimer">本页面仅为模拟演示，不会访问或窃取你的任何数据。</div>
      </div>

      <button class="reveal" id="showMore" aria-expanded="false">为什么会看到这个界面？</button>
      <div id="more" style="display:none;margin-top:10px;color:#ffdede;font-size:14px;line-height:1.5;">
        这是一个用于演示安全意识的页面：它仅改变了浏览器显示，不会执行任何系统层面的操作。请勿在未经许可的情况下对他人使用类似演示。
      </div>
    </div>
  </div>

<script>
  const panicEl = document.getElementById('panicLog');
  const btnHelp = document.getElementById('btnHelp');
  const btnReveal = document.getElementById('btnReveal');
  const showMore = document.getElementById('showMore');
  const more = document.getElementById('more');

  const events = [
    '[警告] 发现未知后台服务在驻留内存……',
    '[警告] 当前会话权限提升已被触发。',
    '[风险] 发现敏感文件访问请求。',
    '[风险] 正在阻止异常外发连接……',
    '[注意] 建议断开网络并执行设备安全扫描。',
  ];
  let idx = 0;
  setInterval(()=> {
    idx = (idx + 1) % events.length;
    const node = document.createElement('div');
    node.textContent = events[idx];
    panicEl.appendChild(node);
    if (panicEl.children.length > 8) panicEl.removeChild(panicEl.children[0]);
    panicEl.scrollTop = panicEl.scrollHeight;
  }, 2200);

  btnHelp.addEventListener('click', ()=> {
    alert('演示提示：请立即断开网络并重启设备以确保安全（如果是真实情况请遵循厂商建议）。');
  });

  btnReveal.addEventListener('click', ()=> {
    const tag = document.querySelector('.demo-tag');
    tag.textContent = '演示/玩笑';
    tag.style.background = 'rgba(255,255,255,0.08)';
    document.querySelector('.desc').textContent = '温馨提示：这是一个无害的演示界面，旨在提高安全意识。';
  });

  showMore.addEventListener('click', ()=>{
    const expanded = showMore.getAttribute('aria-expanded') === 'true';
    showMore.setAttribute('aria-expanded', String(!expanded));
    more.style.display = expanded ? 'none' : 'block';
  });

  if (window.top !== window.self) {
    window.top.location = window.location;
  }
</script>
</body>
</html>
