<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>燈謎猜猜樂</title>
<style>
:root{--bg:#a81f2d;--fg:#fff6df;--slip:#fff6df;--ink:#3b1410;--gold:#ffc83d}
@media(prefers-color-scheme:dark){:root{color-scheme:dark;--bg:#3d0d14;--slip:#f1e2bd}}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--fg);font-family:system-ui,"Noto Sans TC","Microsoft JhengHei",sans-serif}
main{max-width:760px;margin:auto;padding:20px 12px 120px;text-align:center}
h1{font-family:"Noto Serif TC","Songti TC",PMingLiU,serif;font-size:2.6rem;color:var(--gold);margin:8px 0 16px}
input,textarea,button{font:inherit;border-radius:8px;border:2px solid var(--gold);padding:9px 14px;background:var(--slip);color:var(--ink)}
button{cursor:pointer;background:transparent;color:var(--fg)}
button.go,#bar button{background:var(--gold);color:var(--ink);font-weight:700}
button:disabled{opacity:.5}
:focus-visible{outline:3px solid #fff}
textarea{width:100%;height:100px;margin:8px 0}
.row{display:flex;gap:8px;justify-content:center;flex-wrap:wrap;margin:8px 0}
#msg{min-height:1.6em;font-weight:700;font-size:1.15rem}
#board{display:grid;grid-template-columns:repeat(5,1fr);gap:7px}
#board button{position:relative;background:var(--slip);color:var(--ink);border-color:transparent;min-height:70px;padding:4px;overflow-wrap:anywhere}
#board button.sel{border-color:var(--gold);box-shadow:0 0 0 3px var(--gold)}
#board button.out{opacity:.35}
#board button.out::after{content:"✕";position:absolute;inset:0;display:grid;place-items:center;font-size:3rem;color:#a81f2d}
#board button.win{background:var(--gold);font-weight:800}
#bar{position:fixed;left:0;right:0;bottom:0;padding:12px 12px calc(12px + env(safe-area-inset-bottom));background:var(--ink)}
[hidden]{display:none!important}
@media(max-width:520px){#board{gap:4px}#board button{font-size:.85rem}}
</style>
</head>
<body>
<main>
<h1>燈謎猜猜樂</h1>
<div class="row">
  <input id="theme" placeholder="輸入任何主題" aria-label="主題">
  <button class="go" id="gen">掛上 35 張燈謎</button>
</div>
<p id="msg" aria-live="polite"></p>
<p>第一次出題時，可能會跳出 Puter 的免費登入視窗。</p>
<div id="backup" hidden>
  <p>自動出題失敗時：複製指令貼到任一 AI 聊天工具，再把清單貼回這裡。</p>
  <button id="copy">複製指令</button>
  <textarea id="paste" aria-label="清單" placeholder="至少 35 個，用換行或逗號分隔"></textarea>
  <button class="go" id="use">用這份清單開始</button>
</div>
<div class="row" id="tools" hidden>
  <button id="pick">自己指定謎底</button>
  <button id="reveal">公布答案</button>
  <button id="again">同清單再玩一局</button>
</div>
<div id="board"></div>
</main>
<div id="bar" class="row" hidden style="margin:0">
  <button id="cross">劃掉／復原</button>
  <button id="guess">猜它是謎底</button>
</div>
<script src="https://js.puter.com/v2/"></script>
<script>
const $=id=>document.getElementById(id);
let items=[],out=new Set(),answer,sel,done,picking,tries=0,sure=false;
const say=t=>$("msg").textContent=t;
const rnd=n=>crypto.getRandomValues(new Uint32Array(1))[0]%n;
const ask=t=>`請列出 40 個屬於「${t}」主題、真實存在、大家耳熟能詳且不重複的東西，使用繁體中文（台灣用語）。只輸出名稱，一行一個，不要編號、前言或說明。`;
const split=s=>[...new Set(s.split(/[\n,，、;；]+/).map(x=>x.replace(/^\s*(\d+[.、)]|[-*•])\s*/,"").trim()).filter(x=>x&&x.length<30))];
function draw(){
  $("board").replaceChildren(...items.map(n=>{
    const b=document.createElement("button");
    b.textContent=n;
    b.className=done&&n===answer?"win":out.has(n)?"out":n===sel?"sel":"";
    b.onclick=()=>{
      if(picking){answer=n;picking=false;say("謎底設定好了，換大家猜！")}
      else if(!done)sel=sel===n?null:n;
      draw();
    };
    return b;
  }));
  $("bar").hidden=!sel;
}
function round(){out.clear();sel=null;done=picking=sure=false;tries=0;answer=items[rnd(items.length)];$("reveal").textContent="公布答案";say("謎底藏好了，點一張燈謎開始猜！");draw()}
function start(list){
  if(list.length<35){say(`只有 ${list.length} 個，需要 35 個。`);return false}
  for(let i=list.length-1;i>0;i--){const j=rnd(i+1);[list[i],list[j]]=[list[j],list[i]]}
  items=list.slice(0,35);$("tools").hidden=false;$("backup").hidden=true;round();return true;
}
async function wikiGet(q){
  const r=await fetch("https://zh.wikipedia.org/w/api.php?"+new URLSearchParams({action:"query",format:"json",origin:"*",...q}));
  if(!r.ok)throw new Error("維基百科連線失敗 "+r.status);
  return (await r.json()).query||{};
}
async function fromWiki(t){
  const found=await wikiGet({titles:"Category:"+t,converttitles:1});
  const queue=[Object.values(found.pages||{})[0]?.title||"Category:"+t],names=new Set();
  for(let i=0;i<queue.length&&i<15&&names.size<80;i++){
    const q=await wikiGet({generator:"categorymembers",gcmtitle:queue[i],gcmtype:"page|subcat",gcmlimit:"200",prop:"info",inprop:"varianttitles"});
    for(const p of Object.values(q.pages||{})){
      if(p.ns===14)queue.push(p.title);
      else if(p.ns===0){
        const n=(p.varianttitles?.["zh-tw"]||p.title).replace(/\s*[（(].*?[)）]/g,"");
        if(n!==t&&!/列表|分類|歷史|文化|產業|協會|公司|[學史節]$/.test(n))names.add(n);
      }
    }
  }
  return [...names];
}
$("gen").onclick=async()=>{
  const t=$("theme").value.trim();
  if(!t)return say("請先輸入主題。");
  $("gen").disabled=true;say("出題中，請稍候…");
  try{
    if(!window.puter)throw new Error("出題服務沒有載入，請確認網路或關閉廣告阻擋器");
    const r=await puter.ai.chat(ask(t));
    const c=r?.message?.content;
    const text=Array.isArray(c)?c.map(x=>x.text||"").join(""):String(c??r);
    const list=split(text);
    if(!start(list))throw new Error("只取得 "+list.length+" 個項目");
  }catch(e){
    const why=e?.message||e?.error?.message||e?.msg||JSON.stringify(e);
    say("AI 出題失敗，改查維基百科…");
    try{
      const list=await fromWiki(t);
      if(!start(list))throw new Error("維基百科只找到 "+list.length+" 個");
      say("這局的清單來自維基百科，點一張燈謎開始猜！");
    }catch(e2){
      $("backup").hidden=false;
      say("出題失敗。AI："+why+"／維基百科："+e2.message);
    }
  }
  $("gen").disabled=false;
};
$("theme").onkeydown=e=>{if(e.key==="Enter"&&!e.isComposing&&!$("gen").disabled)$("gen").click()};
$("cross").onclick=()=>{out.has(sel)?out.delete(sel):out.add(sel);sel=null;draw()};
$("guess").onclick=()=>{
  tries++;
  if(sel===answer){done=true;say(`🎉 答對了！謎底是「${answer}」，共猜了 ${tries} 次`)}
  else{out.add(sel);say(`不是「${sel}」，剩 ${items.length-out.size} 個`)}
  sel=null;draw();
};
$("pick").onclick=()=>{round();picking=true;say("出題者請點一張（其他人先別看）")};
$("reveal").onclick=()=>{
  if(!sure){sure=true;$("reveal").textContent="確定公布？";return}
  done=true;picking=false;sel=null;say(`謎底是「${answer}」`);draw();
};
$("again").onclick=round;
$("copy").onclick=async()=>{
  const p=ask($("theme").value.trim()||"（填入主題）");
  try{await navigator.clipboard.writeText(p);say("指令已複製。")}catch(e){$("paste").value=p;say("請手動複製框內文字。")}
};
$("use").onclick=()=>start(split($("paste").value));
</script>
</body>
</html>
