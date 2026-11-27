# chat-bot
<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Chatbot</title>
<style>
:root{--a:#0f766e;--bg:#f4f2ee;--s:#fff;--t:#1d2326;--m:#6b7478;--b:#e2ded5}
@media(prefers-color-scheme:dark){:root{--bg:#14181a;--s:#1e2427;--t:#eceff0;--m:#8b979c;--b:#2b3337}}
*{box-sizing:border-box}html,body{height:100%;margin:0}
body{background:var(--bg);color:var(--t);font:16px/1.55 system-ui,-apple-system,"Segoe UI",Tahoma,Arial,sans-serif;display:flex;justify-content:center}
#app{width:100%;max-width:480px;height:100dvh;display:flex;flex-direction:column;background:var(--bg)}
header{display:flex;align-items:center;gap:12px;padding:calc(12px + env(safe-area-inset-top,0px)) 16px 12px;background:var(--a);color:#fff}
.av{width:40px;height:40px;border-radius:50%;background:rgba(255,255,255,.2);display:grid;place-items:center;font-weight:700;font-size:18px}
#nm{font-weight:700;font-size:17px;user-select:none}
.on{font-size:12px;opacity:.85}.on:before{content:"";display:inline-block;width:8px;height:8px;border-radius:50%;background:#7CFFB2;margin-inline-end:5px}
#log{flex:1;overflow-y:auto;padding:16px;display:flex;flex-direction:column;gap:6px}
.m{max-width:85%;padding:9px 13px;border-radius:16px;word-wrap:break-word;overflow-wrap:anywhere}
.u{background:var(--a);color:#fff;align-self:flex-end;border-bottom-right-radius:4px}
.b{background:var(--s);border:1px solid var(--b);align-self:flex-start;border-bottom-left-radius:4px}
.m a{color:inherit;text-decoration:underline}
.wa{display:inline-block;margin-top:8px;padding:6px 12px;border-radius:999px;background:#25D366;color:#fff!important;text-decoration:none!important;font-weight:600;font-size:14px}
.dots span{display:inline-block;width:7px;height:7px;margin:0 2px;border-radius:50%;background:var(--m);animation:d 1s infinite}
.dots span:nth-child(2){animation-delay:.15s}.dots span:nth-child(3){animation-delay:.3s}
@keyframes d{0%,60%,100%{opacity:.25;transform:none}30%{opacity:1;transform:translateY(-3px)}}
@media(prefers-reduced-motion:reduce){.dots span{animation:none}}
#chips{display:flex;gap:8px;overflow-x:auto;padding:4px 16px 8px;scrollbar-width:none}
#chips button{flex:none;border:1px solid var(--a);color:var(--a);background:transparent;border-radius:999px;padding:7px 14px;font:inherit;font-size:14px;cursor:pointer}
#chips button:active{background:var(--a);color:#fff}
#f{display:flex;gap:8px;padding:8px 12px calc(10px + env(safe-area-inset-bottom,0px));border-top:1px solid var(--b);background:var(--s)}
#in{flex:1;min-width:0;border:1px solid var(--b);background:var(--bg);color:var(--t);border-radius:999px;padding:11px 16px;font:inherit}
#in:focus,button:focus-visible{outline:2px solid var(--a);outline-offset:1px}
#f button{width:46px;border:0;border-radius:50%;background:var(--a);color:#fff;font-size:18px;cursor:pointer}
#f button:disabled,#in:disabled{opacity:.4}
#adm{position:fixed;inset:0;background:var(--bg);overflow-y:auto;z-index:9;padding-bottom:40px}
.ah{position:sticky;top:0;display:flex;justify-content:space-between;align-items:center;padding:calc(12px + env(safe-area-inset-top,0px)) 16px 12px;background:var(--a);color:#fff;z-index:2}
.ah button{background:none;border:0;color:#fff;font-size:22px}
.ab{max-width:640px;margin:0 auto;padding:12px 16px}
.ab label{display:block;font-size:13px;color:var(--m);margin:12px 0 4px}
.ab input,.ab textarea{width:100%;border:1px solid var(--b);background:var(--s);color:var(--t);border-radius:10px;padding:10px;font:inherit;font-size:15px}
.ab input[type=color]{height:44px;padding:3px}
.ab textarea{min-height:70px}
.card{border:1px solid var(--b);background:var(--s);border-radius:14px;padding:4px 12px 12px;margin:14px 0}
.btn{border:0;border-radius:10px;padding:10px 14px;font:inherit;font-weight:600;background:var(--a);color:#fff;margin:6px 6px 0 0;cursor:pointer}
.btn.g{background:transparent;color:var(--a);border:1px solid var(--a)}.btn.r{background:#b3261e}
.ab h3{margin:22px 0 4px}.ab p.h{font-size:13px;color:var(--m);margin:2px 0}
</style>
</head>
<body>
<div id="app">
<header><div class="av" id="av"></div><div><div id="nm"></div><div class="on" id="on"></div></div></header>
<main id="log" aria-live="polite"></main>
<div id="chips"></div>
<form id="f"><input id="in" dir="auto" autocomplete="off" enterkeyhint="send"><button id="sb" aria-label="send">➤</button></form>
</div>
<script>
/* =====================================================================
   CONFIG — الإعدادات الافتراضية. صاحب المتجر يعدلها من لوحة التحكم
   أو تعدلها هنا / config.json.
   تنسيق النصوص متعددة اللغات:   ar: نص عربي   (سطر جديد)   en: English text
   ===================================================================== */
const DEFAULT = {
  name: "متجر النور | Al Noor Store",
  color: "#0f766e",
  admin: "1234",                 // غيّر كلمة المرور
  whatsapp: "",                  // مثال: 962791234567 (بدون + وبدون 00)
  license: { url: "", id: "demo", expires: "" },
  welcome: "ar: أهلاً وسهلاً! كيف أقدر أساعدك اليوم؟\nen: Welcome! How can I help you today?\nfr: Bienvenue ! Comment puis-je vous aider ?\nes: ¡Bienvenido! ¿En qué puedo ayudarte?",
  fallback: "ar: ما فهمت سؤالك تماماً، جرّب تكتبه بطريقة ثانية أو تواصل معنا مباشرة.\nen: I didn't quite get that. Try rephrasing or contact us directly.\nfr: Je n'ai pas bien compris. Reformulez ou contactez-nous.\nes: No lo entendí bien. Reformula o contáctanos.",
  entries: [
    { k: "مرحبا, اهلا, هلا, السلام عليكم, صباح الخير, مساء الخير, hello, hi, hey, bonjour, salut, hola, buenas, merhaba, hallo",
      a: "ar: أهلاً فيك! تفضل اسألني عن الأسعار أو التوصيل أو الدوام.\nen: Hello! Ask me about prices, delivery or opening hours.\nfr: Bonjour ! Demandez-moi les prix, la livraison ou les horaires.\nes: ¡Hola! Pregúntame por precios, envíos u horarios.",
      q: "" },
    { k: "سعر, اسعار, بكم, كم ثمن, price, prices, cost, how much, prix, combien, precio, cuanto, fiyat",
      a: "ar: أسعارنا تبدأ من 10$. أرسل لنا اسم المنتج وبنعطيك السعر بالتفصيل.\nen: Our prices start from $10. Send us the product name for exact pricing.\nfr: Nos prix commencent à 10 $. Envoyez le nom du produit.\nes: Nuestros precios empiezan en $10. Envíanos el nombre del producto.",
      q: "ar: الأسعار\nen: Prices\nfr: Prix\nes: Precios" },
    { k: "توصيل, شحن, delivery, shipping, ship, livraison, envio, kargo, versand",
      a: "ar: نوصّل لكل المدن خلال 2-4 أيام عمل. التوصيل مجاني للطلبات فوق 50$.\nen: We deliver to all cities in 2-4 business days. Free delivery over $50.\nfr: Livraison en 2 à 4 jours ouvrables. Gratuite dès 50 $.\nes: Enviamos en 2-4 días hábiles. Gratis desde $50.",
      q: "ar: التوصيل\nen: Delivery\nfr: Livraison\nes: Envíos" },
    { k: "دفع, ادفع, طرق الدفع, بطاقة, كاش, payment, pay, card, cash, paiement, payer, pago, pagar",
      a: "ar: ندعم الدفع كاش عند الاستلام والبطاقات البنكية.\nen: We accept cash on delivery and bank cards.\nfr: Paiement à la livraison et par carte bancaire.\nes: Aceptamos pago contra entrega y tarjeta.",
      q: "ar: طرق الدفع\nen: Payment" },
    { k: "دوام, ساعات العمل, مواعيد, مفتوح, hours, open, opening, horaires, ouvert, horario, abierto",
      a: "ar: دوامنا يومياً من 9 صباحاً حتى 9 مساءً، ما عدا الجمعة.\nen: We're open daily 9 AM – 9 PM, except Friday.\nfr: Ouvert tous les jours de 9h à 21h, sauf vendredi.\nes: Abierto a diario de 9 a 21, excepto viernes.",
      q: "ar: ساعات الدوام\nen: Opening hours" },
    { k: "موقع, عنوان, وين, فرع, location, address, where, adresse, où, ou, direccion, donde",
      a: "ar: موقعنا: شارع الجامعة، بجانب المول. الخريطة: https://maps.google.com\nen: Find us on University St., next to the mall. Map: https://maps.google.com",
      q: "ar: الموقع\nen: Location" },
    { k: "ارجاع, استرجاع, استبدال, return, refund, exchange, retour, rembourser, devolucion",
      a: "ar: ممكن الإرجاع أو الاستبدال خلال 7 أيام بشرط المنتج بحالته الأصلية.\nen: Returns/exchanges within 7 days if the item is unused.",
      q: "" },
    { k: "شكرا, يعطيك العافية, thanks, thank you, merci, gracias, tesekkurler, danke",
      a: "ar: العفو! نحن بخدمتك دائماً 🌷\nen: You're welcome! Happy to help 🌷\nfr: Avec plaisir !\nes: ¡De nada!",
      q: "" }
  ]
};

/* ------------------------- helpers ------------------------- */
const $=id=>document.getElementById(id);
const esc=s=>String(s??'').replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const ls={get:k=>{try{return localStorage.getItem(k)}catch(e){return null}},set:(k,v)=>{try{localStorage.setItem(k,v)}catch(e){}},del:k=>{try{localStorage.removeItem(k)}catch(e){}}};
const merge=o=>({...structuredClone(DEFAULT),...o});
let C=merge(JSON.parse(ls.get('botcfg')||'{}'));
let lang=(navigator.language||'en').slice(0,2).toLowerCase();
const UI={
 ar:{ph:"اكتب رسالتك…",on:"متصل الآن",off:"الخدمة متوقفة مؤقتاً. يرجى التواصل مع المتجر مباشرة.",wa:"تواصل واتساب"},
 en:{ph:"Type your message…",on:"Online",off:"This service is temporarily unavailable. Please contact the store directly.",wa:"Chat on WhatsApp"},
 fr:{ph:"Écrivez votre message…",on:"En ligne",off:"Service temporairement indisponible.",wa:"WhatsApp"},
 es:{ph:"Escribe tu mensaje…",on:"En línea",off:"Servicio temporalmente no disponible.",wa:"WhatsApp"},
 tr:{ph:"Mesajınızı yazın…",on:"Çevrimiçi",off:"Hizmet geçici olarak kapalı.",wa:"WhatsApp"},
 de:{ph:"Nachricht schreiben…",on:"Online",off:"Dienst vorübergehend nicht verfügbar.",wa:"WhatsApp"}
};
const u=k=>(UI[lang]||UI.en)[k];

/* نصوص متعددة اللغات  "ar: ..\nen: .." */
function ml(s){const o={};let k='_';String(s||'').split('\n').forEach(l=>{const m=l.match(/^([a-z]{2}):\s?(.*)$/);if(m){k=m[1];o[k]=m[2]}else o[k]=(o[k]!==undefined?o[k]+'\n':'')+l});return o}
function pick(s,l){const o=ml(s);return o[l]||o.en||o._||Object.values(o)[0]||''}

/* كشف لغة المستخدم */
function det(t){
 if(/[\u0600-\u06FF]/.test(t))return'ar';if(/[\u0590-\u05FF]/.test(t))return'he';if(/[\u0400-\u04FF]/.test(t))return'ru';
 if(/[\u3040-\u30ff]/.test(t))return'ja';if(/[\uac00-\ud7af]/.test(t))return'ko';if(/[\u4e00-\u9fff]/.test(t))return'zh';
 if(/[\u0900-\u097F]/.test(t))return'hi';if(/[\u0e00-\u0e7f]/.test(t))return'th';
 const h={fr:/\b(bonjour|salut|prix|livraison|merci|combien|vous|je)\b/i,es:/\b(hola|precio|envío|envio|gracias|cuánto|cuanto|quiero|buenas)\b/i,tr:/\b(merhaba|selam|fiyat|kargo|teşekkür|nerede|kaç)\b/i,de:/\b(hallo|preis|danke|versand|ich)\b/i};
 for(const k in h)if(h[k].test(t))return k;return'en'}

/* تطبيع النص: يوحّد الحروف العربية ويشيل التشكيل والرموز */
const norm=s=>String(s).toLowerCase().normalize('NFD').replace(/[\u064B-\u065F\u0670\u0300-\u036f]/g,'')
 .replace(/[أإآٱ]/g,'ا').replace(/ى/g,'ي').replace(/ة/g,'ه').replace(/ؤ/g,'و').replace(/ئ/g,'ي')
 .replace(/[^\p{L}\p{N}\s]/gu,' ').replace(/(^|\s)ال(?=\S{3})/g,'$1').replace(/\s+/g,' ').trim();
function lev(a,b){const m=[];for(let i=0;i<=a.length;i++)m[i]=[i];for(let j=1;j<=b.length;j++)m[0][j]=j;
 for(let i=1;i<=a.length;i++)for(let j=1;j<=b.length;j++)m[i][j]=Math.min(m[i-1][j]+1,m[i][j-1]+1,m[i-1][j-1]+(a[i-1]===b[j-1]?0:1));return m[a.length][b.length]}

/* محرك المطابقة */
const CJK=/[\u3040-\u30ff\u3400-\u9fff\u0e00-\u0e7f]/;
function score(e,t,tk){let s=0;const P=' '+t+' ';
 String(e.k||'').split(/[,،\n]/).map(norm).filter(Boolean).forEach(k=>{
  if(CJK.test(k)){if(t.includes(k))s+=3;return}
  if(P.includes(' '+k+' ')){s+=2+k.split(' ').length;return}
  if(k.includes(' '))return;
  tk.forEach(w=>{
   if(w.length>=4&&k.length>=4&&(w.startsWith(k)||k.startsWith(w)))s+=2;
   else if(k.length>=5&&w.length>=4&&lev(w,k)<=1)s+=1.5;
  });
 });return s}
function find(text){const t=norm(text),tk=t.split(' ');let best=null,bs=0;
 C.entries.forEach(e=>{const s=score(e,t,tk);if(s>bs){bs=s;best=e}});return bs>=1.5?best:null}

/* ------------------------- واجهة المحادثة ------------------------- */
const log=$('log');
const fmt=s=>esc(s).replace(/(https?:\/\/[^\s<]+)/g,'<a href="$1" target="_blank" rel="noopener">$1</a>').replace(/\n/g,'<br>');
function add(html,who){const d=document.createElement('div');d.className='m '+who;d.dir='auto';d.innerHTML=html;log.append(d);log.scrollTop=log.scrollHeight;return d}
function theme(){document.documentElement.style.setProperty('--a',C.color||'#0f766e');
 const n=pick(C.name,lang)||C.name;$('nm').textContent=n;$('av').textContent=[...n.trim()][0]||'?';
 $('on').textContent=u('on');$('in').placeholder=u('ph');document.title=n;
 const rtl=['ar','he'].includes(lang);document.documentElement.lang=lang;document.documentElement.dir=rtl?'rtl':'ltr'}
function chips(){const c=$('chips');c.innerHTML='';
 C.entries.forEach(e=>{const l=pick(e.q,lang);if(!l)return;const b=document.createElement('button');b.textContent=l;b.type='button';b.onclick=()=>send(l,e);c.append(b)})}
function reply(entry,text){
 const t=add('<span class="dots"><span></span><span></span><span></span></span>','b');
 const ans=entry?pick(entry.a,lang):pick(C.fallback,lang);
 setTimeout(()=>{t.innerHTML=fmt(ans);
  if(!entry&&C.whatsapp){t.innerHTML+='<br><a class="wa" target="_blank" rel="noopener" href="https://wa.me/'+esc(String(C.whatsapp).replace(/\D/g,''))+'?text='+encodeURIComponent(text)+'">'+esc(u('wa'))+'</a>'}
  log.scrollTop=log.scrollHeight},350+Math.min(900,ans.length*8))}
function send(text,entry){text=text.trim();if(!text)return;
 const l=det(text);if(l!==lang&&!entry){lang=l;theme();chips()}
 add(esc(text),'u');
 entry=entry||find(text);
 if(!entry){const k='botunk',a=JSON.parse(ls.get(k)||'[]');if(!a.includes(text)){a.unshift(text);ls.set(k,JSON.stringify(a.slice(0,50)))}}
 reply(entry,text)}
$('f').onsubmit=e=>{e.preventDefault();const i=$('in');send(i.value);i.value=''};

/* ------------------------- الاشتراك الشهري ------------------------- */
async function licensed(){const L=C.license||{};let ex=L.expires,act=true;
 if(L.url){try{const r=await fetch(L.url+(L.url.includes('?')?'&':'?')+'t='+Date.now(),{cache:'no-store'});
  if(r.ok){const x=(await r.json())[L.id];if(x){act=x.active!==false;ex=x.expires||ex}else act=false}}catch(e){/* بدون إنترنت: يكمل */}}
 return act&&(!ex||new Date(ex+'T23:59:59')>=new Date())}

/* ------------------------- لوحة التحكم ------------------------- */
let taps=0,tt;$('nm').onclick=()=>{taps++;clearTimeout(tt);tt=setTimeout(()=>taps=0,1500);if(taps>=5){taps=0;openAdmin()}};
function openAdmin(){
 if(prompt('Admin password / كلمة المرور')!==String(C.admin))return;
 const d=document.createElement('div');d.id='adm';document.body.append(d);
 const I=(id,l,v,t)=>`<label>${l}</label><input id="${id}" type="${t||'text'}" value="${esc(v)}">`;
 const T=(id,l,v,r)=>`<label>${l}</label><textarea id="${id}" rows="${r||3}">${esc(v)}</textarea>`;
 function read(){C.name=$('c_name').value;C.color=$('c_color').value;C.whatsapp=$('c_wa').value;C.admin=$('c_pw').value||C.admin;
  C.welcome=$('c_wel').value;C.fallback=$('c_fb').value;C.license={url:$('c_lu').value,id:$('c_li').value,expires:$('c_le').value};
  C.entries=[...d.querySelectorAll('.card')].map(c=>({k:c.querySelector('.k').value,a:c.querySelector('.a').value,q:c.querySelector('.q').value}))}
 function draw(){
  const unk=JSON.parse(ls.get('botunk')||'[]');
  d.innerHTML=`<div class="ah"><b>⚙ لوحة التحكم / Admin</b><button id="x" aria-label="close">✕</button></div><div class="ab">
  ${I('c_name','اسم المتجر / Store name',C.name)}${I('c_color','اللون / Color',C.color,'color')}
  ${I('c_wa','رقم واتساب (أرقام فقط مع رمز الدولة) / WhatsApp',C.whatsapp)}${I('c_pw','كلمة مرور اللوحة / Admin password',C.admin)}
  ${T('c_wel','رسالة الترحيب / Welcome',C.welcome,4)}${T('c_fb','الرد عند عدم الفهم / Fallback',C.fallback,4)}
  <p class="h">كل لغة في سطر:  ar: نص عربي  ثم سطر جديد  en: English  (يدعم أي رمز لغة من حرفين)</p>
  <h3>الردود / Replies (${C.entries.length})</h3>
  <p class="h">الكلمات المفتاحية: افصل بفاصلة، واكتبها بأي لغة. الزر السريع اختياري.</p>
  ${C.entries.map((e,i)=>`<div class="card" data-i="${i}">${T('k'+i,'الكلمات المفتاحية / Keywords',e.k,2).replace('<textarea','<textarea class="k"')}${T('a'+i,'الرد / Answer',e.a,4).replace('<textarea','<textarea class="a"')}${T('q'+i,'زر سريع (اختياري) / Quick button',e.q,2).replace('<textarea','<textarea class="q"')}<button type="button" class="btn r" data-del="${i}">حذف / Delete</button></div>`).join('')}
  <button class="btn g" id="add">＋ رد جديد / Add reply</button>
  <h3>أسئلة لم يفهمها البوت / Unanswered (${unk.length})</h3>
  ${unk.map((q,i)=>`<div class="card"><p>${esc(q)}</p><button type="button" class="btn g" data-ua="${i}">حوّلها لرد / Make reply</button></div>`).join('')||'<p class="h">—</p>'}
  <h3>الاشتراك / License</h3>
  ${I('c_lu','رابط license.json',C.license.url)}${I('c_li','معرّف العميل / Client ID',C.license.id)}${I('c_le','تاريخ الانتهاء YYYY-MM-DD',C.license.expires)}
  <h3>—</h3>
  <button class="btn" id="pub">🚀 نشر للجميع / Publish</button><button class="btn g" id="save">💾 حفظ / Save</button><button class="btn g" id="exp">نسخ الإعدادات / Export</button><button class="btn g" id="imp">استيراد / Import</button><button class="btn r" id="rst">إعادة ضبط / Reset</button>
  <p class="h">الحفظ يتم على هذا الجهاز للتجربة. لنشره للجميع: اضغط Export والصق النتيجة في ملف config.json على GitHub.</p></div>`;
  $('x').onclick=()=>d.remove();
  $('add').onclick=()=>{read();C.entries.push({k:'',a:'ar: \nen: ',q:''});draw();d.scrollTop=d.scrollHeight};
  d.querySelectorAll('[data-del]').forEach(b=>b.onclick=()=>{if(confirm('Delete?')){read();C.entries.splice(+b.dataset.del,1);draw()}});
  d.querySelectorAll('[data-ua]').forEach(b=>b.onclick=()=>{read();const a=JSON.parse(ls.get('botunk')||'[]'),q=a.splice(+b.dataset.ua,1)[0];ls.set('botunk',JSON.stringify(a));C.entries.push({k:q,a:'ar: \nen: ',q:''});draw();d.scrollTop=d.scrollHeight});
  $('save').onclick=()=>{read();ls.set('botcfg',JSON.stringify(C));d.remove();theme();chips();alert('✔ Saved')};
  $('pub').onclick=async()=>{read();ls.set('botcfg',JSON.stringify(C));
   const repo=ls.get('ghrepo')||prompt('GitHub repo  (username/repo)');if(!repo)return;
   const tok=ls.get('ghtok')||prompt('GitHub token');if(!tok)return;
   const url='https://api.github.com/repos/'+repo.trim()+'/contents/config.json',H={Authorization:'Bearer '+tok.trim(),Accept:'application/vnd.github+json'};
   try{let sha;const r=await fetch(url,{headers:H,cache:'no-store'});if(r.ok)sha=(await r.json()).sha;
    const pub={...C};delete pub.admin;delete pub.license;
    const p=await fetch(url,{method:'PUT',headers:H,body:JSON.stringify({message:'update bot',sha,content:btoa(unescape(encodeURIComponent(JSON.stringify(pub,null,1))))})});
    if(!p.ok)throw 0;ls.set('ghrepo',repo.trim());ls.set('ghtok',tok.trim());theme();chips();alert('✔ تم النشر، يظهر للزبائن خلال دقيقة / Published')}
   catch(e){ls.del('ghtok');alert('✖ فشل النشر: تأكد من اسم الـrepo والتوكن / Failed: check repo and token')}};
  $('exp').onclick=()=>{read();const j=JSON.stringify(C,null,1);(navigator.clipboard?navigator.clipboard.writeText(j):Promise.reject()).then(()=>alert('✔ Copied. الصقه في config.json'),()=>prompt('Copy:',j))};
  $('imp').onclick=()=>{const j=prompt('Paste JSON');if(!j)return;try{C=merge(JSON.parse(j));ls.set('botcfg',JSON.stringify(C));draw()}catch(e){alert('Invalid JSON')}};
  $('rst').onclick=()=>{if(confirm('Reset all?')){ls.del('botcfg');ls.del('botunk');location.reload()}};
 }
 draw()}

/* ------------------------- تشغيل ------------------------- */
(async function(){
 if(!ls.get('botcfg')){try{const r=await fetch('config.json',{cache:'no-store'});if(r.ok)C=merge(await r.json())}catch(e){}}
 theme();
 if(!(await licensed())){$('in').disabled=true;$('sb').disabled=true;add(esc(u('off')),'b');return}
 add(fmt(pick(C.welcome,lang)),'b');chips();
 if(/[?&]admin/.test(location.search))openAdmin();
})();
</script>
</body>
</html>
