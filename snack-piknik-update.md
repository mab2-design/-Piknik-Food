# Snack Piknik: 3 pastes into index.html

## 1. HEAD: replace your `<title>` and `<meta name="description">` with

```html
<title>Snack Piknik Marrakech | Pizza, Tacos, Burgers, Chawarma</title>
<meta name="description" content="Snack Piknik à Marrakech : pizza, pastichio, tacos, burgers, chawarma et salades. Commandez au 05 24 44 11 69.">
<meta property="og:type" content="website">
<meta property="og:title" content="Snack Piknik Marrakech">
<meta property="og:description" content="Pizza, tacos, burgers et chawarma. Tél. 05 24 44 11 69">
<script type="application/ld+json">{"@context":"https://schema.org","@type":"Restaurant","name":"Snack Piknik","telephone":"+212524441169","servesCuisine":["Pizza","Tacos","Burgers","Chawarma"],"address":{"@type":"PostalAddress","addressLocality":"Marrakech","addressCountry":"MA"}}</script>
```

## 2. CSS: paste just before `</style>`

```css
/* Section titles with lines */
h2,#catT{display:flex;align-items:center;justify-content:center;gap:14px;text-align:center}
#catT{font:800 24px var(--fd);color:var(--gold);padding-top:16px}
h2::before,h2::after,#catT::before,#catT::after{content:"";flex:1;max-width:120px;min-width:24px;height:1px;background:var(--gold);transform:scaleX(0);transition:transform .9s ease}
h2::before,#catT::before{transform-origin:right}h2::after,#catT::after{transform-origin:left}
[dir=rtl] h2::before,[dir=rtl] #catT::before{transform-origin:left}
[dir=rtl] h2::after,[dir=rtl] #catT::after{transform-origin:right}
.in::before,.in::after{transform:scaleX(1)!important}
.sub{margin-inline:auto;text-align:center}

/* Category backgrounds: replace these files with your images */
.card{position:relative;isolation:isolate}
.card::before{content:"";position:absolute;inset:0;border-radius:inherit;background:var(--bg) center/cover;opacity:.05;z-index:-1;pointer-events:none}
.card[data-c-bg=pizza]{--bg:url("img/bg/pizza.jpg")}
.card[data-c-bg=pates]{--bg:url("img/bg/pates.jpg")}
.card[data-c-bg=tacos]{--bg:url("img/bg/tacos.jpg")}
.card[data-c-bg=pasticcios]{--bg:url("img/bg/pastichio.jpg")}
.card[data-c-bg=burgers]{--bg:url("img/bg/burgers.jpg")}
.card[data-c-bg=sandwiches]{--bg:url("img/bg/sandwiches.jpg")}
.card[data-c-bg=chawarma]{--bg:url("img/bg/chawarma.jpg")}
.card[data-c-bg=calzone]{--bg:url("img/bg/calzone.jpg")}
.card[data-c-bg=texmex]{--bg:url("img/bg/texmex.jpg")}
.card[data-c-bg=baguetto]{--bg:url("img/bg/baguette.jpg")}
.card[data-c-bg=salades]{--bg:url("img/bg/salades.jpg")}
.card[data-c-bg=desserts]{--bg:url("img/bg/desserts.jpg")}
.card[data-c-bg=boissons]{--bg:url("img/bg/boissons.jpg")}

/* Half-and-half choice */
.half{display:grid;gap:8px;margin-top:10px}
.half select{font:inherit;min-height:46px;padding:0 12px;border-radius:12px;background:var(--green2);color:var(--cream);border:1px solid var(--gold)}

/* Mobile centering */
@media(max-width:699px){
.about,.pi,.note,.ct a.item div{text-align:center}
.about .logo{margin:auto}.ing{justify-content:center}
.row{display:grid;grid-template-columns:40px 1fr 40px;text-align:center}
.row span,.row b{grid-column:2}.row .add{grid-column:3;grid-row:1/span 2}
}
```

## 3. JS: paste just before the line `setLang(lang);` near the end

```js
/* ===== MENU UPDATE ===== */
const L3=(fr,en,ar)=>[fr,en,ar];
Object.assign(ING,{
 toms:L3("Sauce tomate","Tomato sauce","صلصة الطماطم"),blanche:L3("Sauce blanche","White sauce","صلصة بيضاء"),
 thym:L3("Thym","Thyme","زعتر"),olive:L3("Olive","Olives","زيتون"),champ:L3("Champignon","Mushroom","فطر"),
 poivr:L3("Poivron","Bell pepper","فلفل"),vh:L3("Viande hachée","Minced beef","لحم مفروم"),
 rouge:L3("Fromage rouge","Red cheese","جبن أحمر"),bleu:L3("Fromage bleu","Blue cheese","جبن أزرق"),
 chevre:L3("Chèvre","Goat cheese","جبن الماعز"),cheddar:L3("Fromage cheddar","Cheddar cheese","جبن شيدر"),
 salV:L3("Salade verte","Lettuce","خس"),tom:L3("Tomate","Tomato","طماطم"),courg:L3("Courgette","Zucchini","كوسة"),
 auber:L3("Aubergine","Eggplant","باذنجان"),mais:L3("Maïs","Sweet corn","ذرة"),
 tomc:L3("Tomates cerises","Cherry tomatoes","طماطم كرزية"),andal:L3("Sauce andalouse","Andalusian sauce","صلصة أندلسية"),
 basil:L3("Basilic","Basil","ريحان"),basilS:L3("Sauce basilic","Basil sauce","صلصة الريحان"),
 pita:L3("Sauce pita","Pita sauce","صلصة بيتا"),ail:L3("Sauce à l'ail","Garlic sauce","صلصة الثوم"),
 pates:L3("Pâtes","Pasta","معكرونة"),frites:L3("Frites","Fries","بطاطس مقلية")});

/* Full names instead of V.H / PL */
Object.values(M).flat().forEach(x=>x[0]=x[0].replace(/V\.H|VH/,'Viande hachée').replace('PL','Poulet'));

const PZ={"Margherita":['toms','mozza','thym'],
 "Poulet":['toms','mozza','poulet','poivr','olive','thym','champ'],
 "Viande hachée":['toms','mozza','vh','poivr','olive','thym','champ'],
 "Royal":['vh','poulet','crev','calam'],
 "5 Fromages":['blanche','mozza','rouge','bleu','chevre','cheddar','thym'],
 "Végétarienne":['toms','mozza','mais','salV','tom','oignon','courg','auber','thym','olive'],
 "Moitié Moitié":[]};
PZ["Végétarien"]=PZ["Végétarienne"];
const CES=['salV','pates','mais','crispyp','dinde','oeuf','tomc','basilS','pita'];
const STH=CES.map(x=>x==='crispyp'?'thon':x).concat('oignon');
Object.assign(SAL,{"Salade César":CES,"Salade Thon":STH,"Salade Royal":CES.concat('thon','crev','calam'),
 "Salade Fruits de mer":STH.flatMap(x=>x==='dinde'?['crev','calam']:x)});
const oldIngs=ings;
ings=(c,i)=>{const n=M[c][i][0];
 if(c==='pizza'&&PZ[n])return PZ[n];
 if(c==='chawarma')return['salV','tom','ail'];
 if(c==='pasticcios')return['frites','pates','champ','mozza',...fill(n)];
 if(c==='baguetto'||c==='texmex')return[...new Set([...(PZ[n]||fill(n)),'mozza','andal','poivr','crispy','basil',...(c==='texmex'?['mais']:[])])];
 return oldIngs(c,i)};

/* Old notes that contradict the new ingredients */
['fr','en','ar'].forEach(l=>['salades','pasticcios','texmex','baguetto'].forEach(k=>delete NOTE[l][k]));
T.fr.cats.pasticcios="Pastichio";T.en.cats.pasticcios="Pastichio";T.fr.cats.baguetto="Baguette";T.en.cats.baguetto="Baguette";

/* Product names in English and Arabic */
const WORDS=[["Poulet crispy","Crispy chicken","دجاج كريسبي"],["Viande hachée","Minced beef","لحم مفروم"],["Dinde fumée","Smoked turkey","ديك رومي مدخن"],["Fruits de mer","Seafood","مأكولات بحرية"],["Moitié Moitié","Half and Half","نصف ونصف"],["Végétarienne","Vegetarian","نباتية"],["Végétarien","Vegetarian","نباتي"],["5 Fromages","5 Cheeses","5 أجبان"],["4 Saisons","4 Seasons","الفصول الأربعة"],["Poulet","Chicken","دجاج"],["Thon","Tuna","تونة"],["pain sandwich","sandwich bread","خبز ساندويتش"],["Plat","Platter","طبق"],["Spécial","Special","خاص"],["Chawarma","Shawarma","شاورما"],["Mixte","Mixed","مشكل"],["Fromage","Cheese","جبن"],["Mexicaine","Mexican","مكسيكية"],["César","Caesar","سيزر"],["Royal","Royal","رويال"],["Carottes","Carrot","جزر"],["Betterave","Beetroot","شمندر"],["Concombre","Cucumber","خيار"],["Exotique","Exotic","استوائي"],["Boissons canettes","Canned drinks","مشروبات معلبة"],["pistache","pistachio","فستق"],["fraise","strawberry","فراولة"]];
function nm(n){if(lang==='fr')return n;
 n=n.replace(/^Salade (.*)/,lang==='en'?'$1 Salad':'سلطة $1');
 return WORDS.reduce((s,w)=>s.replace(w[0],w[lang==='en'?1:2]),n)}

const card=$('#menu .card');
card.insertAdjacentHTML('afterbegin','<h3 id="catT"></h3>');
const oldList=renderList;
renderList=()=>{oldList();card.dataset.cBg=cat;$('#catT').textContent=T[lang].cats[cat];
 $$('#list .row').forEach(r=>{const n=nm(M[cat][r.dataset.i][0]);$('span',r).textContent=n;$('.add',r).setAttribute('aria-label',T[lang].view+': '+n)})};

/* Half and half */
const HALF={fr:["Choisissez deux ingrédients ou deux garnitures que vous aimez pour composer votre pizza.","Choix"],en:["Choose two ingredients or toppings you love to build your pizza.","Choice"],ar:["اختر مكوّنين أو حشوتين تحبهما لتحضير البيتزا.","الاختيار"]};
const OPT=['poulet','vh','thon','mer','dinde','champ','olive','poivr','mais','rouge'];
const isHalf=()=>P&&P.c==='pizza'&&M.pizza[P.i][0]==='Moitié Moitié';
const oldP=renderP;
renderP=()=>{const keep=$$('.half select').map(s=>s.value);oldP();$$('.half').forEach(e=>e.remove());if(!P)return;
 $('#pmT').textContent=nm(M[P.c][P.i][0]);
 if(!isHalf())return;
 $('#pmD').textContent=HALF[lang][0];$('#pmI').innerHTML='';
 $('#pmI').insertAdjacentHTML('afterend','<div class="half">'+[1,2].map(k=>`<select aria-label="${HALF[lang][1]} ${k}"><option value="">${HALF[lang][1]} ${k}</option>${OPT.map(x=>`<option value="${x}">${ING[x][LI[lang]]}</option>`).join('')}</select>`).join('')+'</div>');
 $$('.half select').forEach((s,j)=>s.value=keep[j]||'')};
const oldAdd=$('#addc').onclick;
$('#addc').onclick=()=>{if(!isHalf())return oldAdd();
 const v=$$('.half select').map(s=>s.value);if(!v[0]||!v[1])return toast(HALF[lang][0]);
 const k=P.c+':'+P.i+':'+v.join('.');cart[k]=(cart[k]||0)+q;saveCart();closeP();cartUI(true);toast(T[lang].added)};
const oldCart=renderCart;
renderCart=()=>{oldCart();Object.keys(cart).forEach((k,j)=>{const[c,i,h]=k.split(':'),el=$$('#ctL .ci>div:first-child')[j];
 el.firstChild.textContent=nm(M[c][i][0])+(h?' ('+h.split('.').map(x=>ING[x][LI[lang]]).join(' + ')+')':'')})};

/* Exactly two images per product */
const oldSlides=slides;
slides=(c,i)=>oldSlides(c,i);
addPhotos=(c,i)=>{Promise.all((PHOTOS[c+':'+i]||[]).map(u=>new Promise(ok=>{const im=new Image();im.onload=()=>ok(u);im.onerror=()=>ok('');im.src=encodeURI(u)}))).then(list=>{
 if(!P||P.c!==c||P.i!==i)return;const real=list.filter(Boolean).slice(0,2);if(!real.length)return;
 const t=document.createElement('div');t.innerHTML=oldSlides(c,i);
 const html=real.map(u=>`<div><i role="img" aria-label="${nm(M[c][i][0])}" style="background:url('${encodeURI(u)}') center/cover"></i></div>`);
 if(html.length<2)html.push(t.children[0].outerHTML);
 trk.innerHTML=html.join('');trk.scrollLeft=0;$('#dots').innerHTML='<span></span><span></span>';dot()})};

/* Title animation, gallery text, SEO per language */
const io=new IntersectionObserver(es=>es.forEach(e=>{if(e.isIntersecting){e.target.classList.add('in');io.unobserve(e.target)}}));
$$('h2,#catT').forEach(h=>io.observe(h));
const oldLang=setLang;
setLang=l=>{oldLang(l);
 document.title={fr:"Snack Piknik Marrakech | Pizza, Tacos, Burgers, Chawarma",en:"Snack Piknik Marrakech | Pizza, Tacos, Burgers, Shawarma",ar:"سناك بيكنيك مراكش | بيتزا، تاكوس، برغر، شاورما"}[l];
 $$('.shot').forEach(s=>{const i=$('img',s),n=i.getAttribute('src').includes('chawrma')?nm('Chawarma'):$('span',s).textContent;$('span',s).textContent=n;i.alt=n+' - Snack Piknik Marrakech'})};

/* Fix the broken Instagram link (https:https://) */
$$('a[href^="https:https:"]').forEach(a=>a.href=a.getAttribute('href').replace('https:',''));
```
