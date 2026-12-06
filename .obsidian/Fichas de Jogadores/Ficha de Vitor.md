---
nome: Futashi Jin
titulo: O Bebado da Capoeira
tags:
  - personagem
  - covenant-souls
raca: humano
classe: lutador
trilha: Pé de Aço
nivel: 1
xp: 0
forca: 3
agilidade: 2
corpo: 3
intelecto: 1
alma: 1
pa_base: 25
pa_bonus: 0
hp_atual: 24
sta_atual: 8
pa_atual: 25
estado: Normal
status_alma: Hibernando
res_corte: 0
res_perfuracao: 0
res_impacto: 0
res_balistica: 0
res_almica: 0
personalidade:
backstory: Jin dava aula de capoeira num galpão alugado em Salvador há onze anos. Não era academia chique — era o tipo de espaço que existe porque alguém acreditou o suficiente para alugar um lugar ruim e transformá-lo em algo que importava. Os alunos eram em maioria crianças do bairro que pagavam o que podiam e às vezes não pagavam nada. Jin cobrava o que dava. Quando não dava, deixava passar. Isso explica parte da dívida. A força sobrenatural que entrou no galpão naquela noite não tinha motivo claro. O que sabe é que havia alunos dentro quando aconteceu, que ele chegou depois, e que o que encontrou ao abrir a porta transformou permanentemente a forma como ele processa imagens. Fugiu para o Japão porque era longe o suficiente e porque havia uma dívida que ficaria mais perigosa que qualquer coisa sobrenatural se ele ficasse. O japonês foi aprendido na necessidade. A capoeira ficou no corpo porque o corpo não esquece o que a cabeça tenta abandonar. Sobreviveu como conseguiu — trabalhos que não perguntavam sobre documentação, lugares para dormir sem contrato, e a cachaça que entrou na categoria de essencial num determinado ponto do caminho. A Vigilância da Segurança o encontrou num estado que Jin descreveria como funcional. Viram o que havia sobrado — alguém que tinha visto o sobrenatural de perto, sobrevivido, e ainda estava de pé mesmo que o de pé fosse relativo. Foi contratado. As ordens chegam, ele cumpre, recebe o suficiente para pagar parte do que deve e manter o nível de cachaça necessário para que os dias sejam navegáveis. O olho morto é de quem já viu o suficiente para saber que pode sempre ficar pior. E a capoeira ainda está lá, nos reflexos e no gingado que aparece quando a situação exige, lembrando a todos que aquele homem de aparência cansada foi, em algum lugar e em algum tempo, algo considerável.
stacks:
  - nome: ""
    atual: 5
    max: 7
capacidades:
  - nome: Corpo-a-Corpo
    nivel: 1
  - nome: Agilidade
    nivel: 1
  - nome: Reflexos
    nivel: 1
  - nome: Furtividade
    nivel: 0
  - nome: Pontaria
    nivel: 0
  - nome: Fortitude
    nivel: 0
  - nome: Base Corporal
    nivel: 1
  - nome: Resiliencia
    nivel: 0
  - nome: Analisar
    nivel: 0
  - nome: Medicina
    nivel: 0
  - nome: Sanidade
    nivel: 0
  - nome: Tecnologia
    nivel: 0
  - nome: Presenca
    nivel: 0
  - nome: Energia de Alma
    nivel: 0
trilha_habilidades:
  - nome: ""
    desbloqueada: true
    desc: ""
habilidades:
  - nome: Músculos Reforçados
    tipo: Passiva
    gatilho: Nenhum
    efeito: A cada ponto extra alocado no atributo de força, o dano de golpes físicos aumentam um dado a mais
    custo: Nenhum
    limite: Nenhum
  - nome: Adrenalina
    tipo: Fundacional
    gatilho: Ao entrar em combate com HP abaixo de 50%
    efeito: +1 dado em todos os testes de ataque por 2 rodadas.
    custo: Nenhum
    limite: Uma vez por combate. Não acumula com Limiar Ativo.
equipamentos:
  - nome: Atadura de Combate
    tipo: Item
    desc: Ataduras parcialmente sujas e com gotas de sangue, utilizadas para amenizar calos nas mãos em lutas
  - nome: Garrafa de Saquê usada
    tipo: Miscelâneo
    desc: Uma garrafa de lacre ja violado e com metade ja vazia, o dono provavelmente ama beber
notas: ""
---


---

```dataviewjs
var d=dv.current(), file=dv.current().file;
var me=app.plugins.plugins["metaedit"], api=me?me.api:null;

var fs=document.createElement("style");
fs.textContent="@import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@400;600;700&family=Crimson+Text:ital,wght@0,400;0,600;1,400&display=swap');";
document.head.appendChild(fs);

var G="#c9a84c",PU="#7b4fb5",BG="#080512",BG2="#0e0820",BG3="#13092a",BORDER="#2a1840",TEXT="#f0e8d8",MUT="#9a8aaa";

// ── DETECÇÃO MOBILE ──
var isMob=window.innerWidth<680;

var racas={"hibrido":{hp_base:11,hp_niv:2,hp_5niv:2,sta_base:20,sta_niv:2,sta_5niv:5,def_base:13},"humano":{hp_base:12,hp_niv:1,hp_5niv:2,sta_base:17,sta_niv:2,sta_5niv:3,def_base:12},"demonio":{hp_base:17,hp_niv:1,hp_5niv:4,sta_base:15,sta_niv:1,sta_5niv:2,def_base:11},"vampiro":{hp_base:16,hp_niv:1,hp_5niv:2,sta_base:16,sta_niv:2,sta_5niv:3,def_base:14},"marionete":{hp_base:9,hp_niv:0,hp_5niv:1,sta_base:18,sta_niv:2,sta_5niv:3,def_base:16}};
var classes={"lutador":{hp_base:4,hp_niv:1,sta_base:1,sta_niv:3},"combatente":{hp_base:2,hp_niv:3,sta_base:1,sta_niv:1},"espadachim":{hp_base:1,hp_niv:2,sta_base:3,sta_niv:1},"atirador":{hp_base:0,hp_niv:1,sta_base:1,sta_niv:2},"suporte":{hp_base:3,hp_niv:2,sta_base:0,sta_niv:1}};
var n=d.nivel||1,cor=d.corpo||0,agi=d.agilidade||0;
var r=racas[(d.raca||"").toLowerCase()],c=classes[(d.classe||"").toLowerCase()];
var hm,sm,def,pm=(d.pa_base||25)+(d.pa_bonus||0);
if(r&&c){var p5=Math.floor(n/5);hm=(r.hp_base+c.hp_base)+(r.hp_niv*n)+(r.hp_5niv*p5)+(c.hp_niv*n)+(cor>0?cor*2:-2);sm=(r.sta_base+c.sta_base)+(r.sta_niv*n)+(r.sta_5niv*p5)+(c.sta_niv*n)+(cor>0?cor*5:-5);def=r.def_base+(agi>0?agi:-1);}else{hm=d.hp_max||10;sm=d.sta_max||15;def=d.def_base||10;}
var ha=d.hp_atual||0,sa=d.sta_atual||0,pa=d.pa_atual||0;
function pct(a,m){return Math.min(100,Math.round((a/m)*100));}
function barGrad(p){return p>60?"linear-gradient(90deg,#1a4a2a,#3dd68c)":p>30?"linear-gradient(90deg,#4a3010,#f0a830)":"linear-gradient(90deg,#4a0818,#e94560)";}

var tsvg='<svg xmlns="http://www.w3.org/2000/svg" width="100" height="100"><circle cx="12" cy="18" r="1.2" fill="#c9a84c" opacity="0.18"/><circle cx="45" cy="7" r="0.8" fill="#c9a84c" opacity="0.13"/><circle cx="80" cy="35" r="1" fill="#7b4fb5" opacity="0.15"/><circle cx="30" cy="65" r="0.9" fill="#c9a84c" opacity="0.11"/><circle cx="70" cy="80" r="1.1" fill="#7b4fb5" opacity="0.12"/><circle cx="8" cy="82" r="0.7" fill="#7b4fb5" opacity="0.09"/><circle cx="90" cy="12" r="0.9" fill="#c9a84c" opacity="0.1"/><circle cx="55" cy="45" r="0.6" fill="#c9a84c" opacity="0.08"/><line x1="12" y1="18" x2="45" y2="7" stroke="#c9a84c" stroke-width="0.4" opacity="0.09"/><line x1="45" y1="7" x2="80" y2="35" stroke="#7b4fb5" stroke-width="0.4" opacity="0.07"/><line x1="80" y1="35" x2="70" y2="80" stroke="#7b4fb5" stroke-width="0.4" opacity="0.06"/><line x1="12" y1="18" x2="30" y2="65" stroke="#c9a84c" stroke-width="0.4" opacity="0.06"/><line x1="30" y1="65" x2="70" y2="80" stroke="#c9a84c" stroke-width="0.4" opacity="0.05"/></svg>';
var turl="data:image/svg+xml,"+encodeURIComponent(tsvg);

function secHead(parent,icon,text){
  var row=parent.createEl("div",{attr:{style:"display:flex;align-items:center;gap:8px;margin-bottom:12px"}});
  if(icon)row.createEl("span",{text:icon,attr:{style:"font-size:.9em"}});
  row.createEl("div",{attr:{style:"width:2px;height:14px;background:linear-gradient(to bottom,"+G+","+PU+");border-radius:2px"}});
  row.createEl("span",{text:text,attr:{style:"font-family:'Cinzel',serif;font-size:.6em;color:"+G+";letter-spacing:2.5px;font-weight:600"}});
  row.createEl("div",{attr:{style:"flex:1;height:1px;background:linear-gradient(to right,"+G+"55,transparent);margin-left:4px"}});
}

// ── HEX ATRIBUTO — tamanho responsivo ──
var HW=isMob?72:90, HH=isMob?62:78;
var HCLIP="polygon(25% 0%,75% 0%,100% 50%,75% 100%,25% 100%,0% 50%)";
function makeHex(parent,emoji,label,value,ac,pl,pt){
  var ps=(pl!==undefined)?"position:absolute;left:"+pl+"px;top:"+pt+"px;":"position:relative;display:inline-block;";
  var box=parent.createEl("div",{attr:{style:ps+"width:"+HW+"px;height:"+HH+"px"}});
  box.createEl("div",{attr:{style:"position:absolute;inset:0;clip-path:"+HCLIP+";background:linear-gradient(135deg,"+ac+"99,"+PU+"55)"}});
  var inner=box.createEl("div",{attr:{style:"position:absolute;top:2px;left:2px;right:2px;bottom:2px;clip-path:"+HCLIP+";background:linear-gradient(160deg,"+BG3+","+BG2+");display:flex;flex-direction:column;align-items:center;justify-content:center;gap:1px"}});
  inner.createEl("span",{text:emoji,attr:{style:"font-size:1.1em;line-height:1"}});
  inner.createEl("div",{text:String(value),attr:{style:"font-family:'Cinzel',serif;font-size:1.35em;font-weight:700;color:"+ac+";line-height:1;text-shadow:0 0 10px "+ac+"55"}});
  inner.createEl("div",{text:label,attr:{style:"font-family:'Cinzel',serif;font-size:.42em;color:"+MUT+";letter-spacing:1.5px"}});
}

var cs=document.createElement("style");
cs.textContent=".cst{width:100%;border-collapse:collapse;border:1px solid "+BORDER+";border-radius:6px;overflow:hidden;margin-bottom:16px}.cst th{background:#160c30;color:"+G+";font-family:'Cinzel',serif;font-size:.58em;letter-spacing:1.5px;padding:7px 10px;text-align:left;font-weight:600}.cst td{padding:6px 10px;font-size:.82em;color:#d8c8a8;border-bottom:1px solid #1a1030;font-family:'Crimson Text',serif}.cst tbody tr:last-child td{border-bottom:none}.cst tbody tr:hover{background:#120a22}";
document.head.appendChild(cs);

// ── SHEET — width:100% para respeitar o container mobile ──
var sheet=dv.el("div","",{attr:{style:"font-family:'Segoe UI',Arial,sans-serif;width:100%;box-sizing:border-box;max-width:900px;background:"+BG+";background-image:url('"+turl+"');border:1px solid "+G+"44;border-radius:10px;overflow:hidden;box-shadow:0 4px 40px #000d"}});
sheet.createEl("div",{attr:{style:"height:3px;background:linear-gradient(90deg,"+PU+","+G+","+PU+")"}});

// ════ HEADER ════
var header=sheet.createEl("div",{attr:{style:"background:linear-gradient(135deg,"+BG2+"f2,"+BG3+"f2);padding:20px 28px 16px;border-bottom:1px solid "+BORDER+";display:flex;align-items:flex-start;gap:20px"}});
var portWrap=header.createEl("div",{attr:{style:"flex-shrink:0;position:relative;width:100px;height:86px"}});
portWrap.createEl("div",{attr:{style:"position:absolute;inset:0;clip-path:"+HCLIP+";background:linear-gradient(135deg,"+G+","+PU+")"}});
var pInner=portWrap.createEl("div",{attr:{style:"position:absolute;top:2px;left:2px;right:2px;bottom:2px;clip-path:"+HCLIP+";background:linear-gradient(160deg,"+BG3+","+BG2+");overflow:hidden;display:flex;align-items:center;justify-content:center"}});
if(d.imagem){try{var ip=app.vault.adapter.getResourcePath(d.imagem);pInner.createEl("img",{attr:{src:ip,style:"width:100%;height:100%;object-fit:cover"}});}catch(e){pInner.createEl("span",{text:"👤",attr:{style:"font-size:2.4em;opacity:.3;filter:grayscale(1)"}});}}else{pInner.createEl("span",{text:"👤",attr:{style:"font-size:2.4em;opacity:.3;filter:grayscale(1)"}});}
var hText=header.createEl("div",{attr:{style:"flex:1;min-width:0"}});
hText.createEl("div",{text:"COVENANT SOULS",attr:{style:"font-family:'Cinzel',serif;font-size:.58em;color:"+G+";letter-spacing:5px;opacity:.65;margin-bottom:3px"}});
hText.createEl("div",{text:d.nome||"",attr:{style:"font-family:'Cinzel',serif;font-size:1.7em;font-weight:700;color:"+TEXT+";letter-spacing:.5px;border-bottom:1px solid "+G+"44;padding-bottom:6px;margin-bottom:8px;text-shadow:0 0 20px "+G+"22;white-space:nowrap;overflow:hidden;text-overflow:ellipsis"}});
if(d.titulo)hText.createEl("div",{text:"— "+d.titulo+" —",attr:{style:"font-family:'Crimson Text',serif;font-size:.95em;color:"+G+";font-style:italic;opacity:.7;margin-bottom:10px"}});
var badges=hText.createEl("div",{attr:{style:"display:flex;flex-wrap:wrap;gap:6px"}});
var bs="font-size:.67em;padding:3px 11px;border-radius:20px;font-weight:600;letter-spacing:.5px";
if(d.raca)badges.createEl("span",{text:d.raca.toUpperCase(),attr:{style:bs+";color:#a890d8;background:#1e0e38;border:1px solid #3a2058"}});
if(d.classe)badges.createEl("span",{text:d.classe.toUpperCase(),attr:{style:bs+";color:#a890d8;background:#1e0e38;border:1px solid #3a2058"}});
if(d.trilha)badges.createEl("span",{text:d.trilha.toUpperCase(),attr:{style:bs+";color:"+G+";background:#1e1608;border:1px solid "+G+"55"}});
badges.createEl("span",{text:"NV "+n,attr:{style:bs+";color:#e8c870;background:#1e1608;border:1px solid "+G+"55"}});
badges.createEl("span",{text:"XP "+(d.xp||0),attr:{style:bs+";color:#887060;background:#100a1c;border:1px solid "+BORDER}});
var estado=d.estado||"Normal";
var estC=estado.toLowerCase().indexOf("normal")>=0?"#3dd68c":estado.toLowerCase().indexOf("machucado")>=0||estado.toLowerCase().indexOf("cansado")>=0?"#f0a830":"#e94560";
badges.createEl("span",{text:estado.toUpperCase(),attr:{style:bs+";color:#080512;font-weight:700;background:"+estC}});
var alma=d.status_alma||"Hibernando";
var alC=alma.toLowerCase().indexOf("desperta")>=0?G:alma.toLowerCase().indexOf("ruptura")>=0?"#ff6b00":PU;
badges.createEl("span",{text:"🔮 "+alma.toUpperCase(),attr:{style:bs+";color:#080512;font-weight:700;background:"+alC}});

// ════ ATRIBUTOS — container responsivo ════
var hexSec=sheet.createEl("div",{attr:{style:"background:"+BG2+"ee;padding:22px 28px 18px;border-bottom:1px solid "+BORDER}});
secHead(hexSec,"✨","ATRIBUTOS");
var hexOuter=hexSec.createEl("div",{attr:{style:"display:flex;justify-content:center"}});
var gap=isMob?8:12;
var hexContW=isMob?266:350, hexContH=isMob?128:150;
var hexWrap=hexOuter.createEl("div",{attr:{style:"position:relative;width:"+hexContW+"px;height:"+hexContH+"px"}});
hexWrap.createEl("div",{attr:{style:"position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);width:220px;height:180px;background:radial-gradient(ellipse,"+PU+"18 0%,transparent 70%);pointer-events:none;border-radius:50%"}});
var r1x=Math.floor((hexContW-(3*HW+2*gap))/2), r1y=0;
makeHex(hexWrap,"⚔️","FOR",d.forca||0,"#e94560",r1x,r1y);
makeHex(hexWrap,"💨","AGI",d.agilidade||0,"#f0a830",r1x+(HW+gap),r1y);
makeHex(hexWrap,"🧠","INT",d.intelecto||0,"#5ba8e0",r1x+2*(HW+gap),r1y);
var r2x=r1x+Math.floor((HW+gap)/2), r2y=Math.floor(HH*0.75);
makeHex(hexWrap,"🛡️","COR",d.corpo||0,"#3dd68c",r2x,r2y);
makeHex(hexWrap,"🔮","ALM",d.alma||0,G,r2x+(HW+gap),r2y);

// ════ RECURSOS — 2 colunas em mobile, 4 em desktop ════
var resSec=sheet.createEl("div",{attr:{style:"background:"+BG+"ee;padding:16px 28px;border-bottom:1px solid "+BORDER}});
secHead(resSec,"💫","RECURSOS ATUAIS");
var resGrid=resSec.createEl("div",{attr:{style:"display:grid;grid-template-columns:"+(isMob?"1fr 1fr":"1fr 1fr 1fr auto")+";gap:"+(isMob?"10px":"16px")+";align-items:start"}});

function makeRes(parent,label,atual,maximo,campo,gradient,ac){
  var col=parent.createEl("div",{});
  var numRow=col.createEl("div",{attr:{style:"display:flex;align-items:baseline;gap:5px;margin-bottom:5px"}});
  numRow.createEl("span",{text:String(atual),attr:{style:"font-family:'Cinzel',serif;font-size:2.2em;font-weight:700;color:"+ac+";line-height:1;text-shadow:0 0 14px "+ac+"44"}});
  numRow.createEl("span",{text:"/ "+maximo,attr:{style:"font-size:.78em;color:"+MUT}});
  var ctrl=col.createEl("div",{attr:{style:"display:flex;justify-content:space-between;align-items:center;margin-bottom:6px"}});
  ctrl.createEl("span",{text:label,attr:{style:"font-family:'Cinzel',serif;font-size:.55em;color:"+G+";letter-spacing:2px"}});
  var btns=ctrl.createEl("div",{attr:{style:"display:flex;align-items:center;gap:4px"}});
  var bm=btns.createEl("button",{text:"−",attr:{style:"background:#200818;color:#e94560;border:1px solid #e9456055;border-radius:20px;width:22px;height:22px;font-size:.9em;cursor:pointer;font-weight:bold;line-height:1"}});
  var bp=btns.createEl("button",{text:"+",attr:{style:"background:#081820;color:#3dd68c;border:1px solid #3dd68c55;border-radius:20px;width:22px;height:22px;font-size:.9em;cursor:pointer;font-weight:bold;line-height:1"}});
  var bg=col.createEl("div",{attr:{style:"background:#1a1030;border-radius:2px;height:4px;overflow:hidden"}});
  bg.createEl("div",{attr:{style:"background:"+gradient+";height:100%;width:"+pct(atual,maximo)+"%"}});
  if(api){bp.addEventListener("click",async function(){await api.update(campo,Math.min(maximo,(d[campo]||0)+1),file.path);});bm.addEventListener("click",async function(){await api.update(campo,Math.max(0,(d[campo]||0)-1),file.path);});}else{bp.style.opacity="0.35";bm.style.opacity="0.35";}
}

makeRes(resGrid,"HP",ha,hm,"hp_atual",barGrad(pct(ha,hm)),"#3dd68c");
makeRes(resGrid,"STA",sa,sm,"sta_atual",barGrad(pct(sa,sm)),"#f0a830");
makeRes(resGrid,"PA",pa,pm,"pa_atual","linear-gradient(90deg,"+PU+","+G+")",G);
var defBox=resGrid.createEl("div",{attr:{style:"background:"+BG3+";border:1px solid "+BORDER+";border-top:2px solid "+PU+";border-radius:6px;padding:12px 16px;text-align:center"}});
defBox.createEl("div",{text:"🛡️",attr:{style:"font-size:1.2em;margin-bottom:2px"}});
defBox.createEl("div",{text:"DEF",attr:{style:"font-family:'Cinzel',serif;font-size:.5em;color:"+G+";letter-spacing:2px;margin-bottom:4px"}});
defBox.createEl("div",{text:String(def),attr:{style:"font-family:'Cinzel',serif;font-size:2em;font-weight:700;color:"+TEXT+";line-height:1"}});

// ════ CORPO — coluna única em mobile, duas em desktop ════
var body=sheet.createEl("div",{attr:{style:"display:grid;grid-template-columns:"+(isMob?"1fr":"1fr 1fr")+";border-top:1px solid "+BORDER}});
var LC=body.createEl("div",{attr:{style:"background:"+BG2+"ee;padding:16px 20px;"+(isMob?"border-bottom:1px solid "+BORDER:"border-right:1px solid "+BORDER)}});
var RC=body.createEl("div",{attr:{style:"background:"+BG+"ee;padding:16px 20px"}});

var caps=d.capacidades||[];
if(caps.length>0){
  secHead(LC,"📋","CAPACIDADES");
  var nn2=["—","Aprendiz","Avançado","Expert"],nb2=["+0","+5","+10","+15"];
  var nc2=["#2a1840","#0e2040","#2a1c00","#0a2010"],nt2=["#6a5080","#5ba8e0","#f0a830","#3dd68c"];
  var cList=LC.createEl("div",{attr:{style:"display:flex;flex-direction:column;gap:4px"}});
  for(var ci=0;ci<caps.length;ci++){
    var cap=caps[ci],nv=Math.min(3,cap.nivel||0);
    var crow=cList.createEl("div",{attr:{style:"background:"+BG3+";border:1px solid "+BORDER+";border-radius:4px;padding:5px 10px;display:flex;justify-content:space-between;align-items:center"}});
    crow.createEl("span",{text:cap.nome||"?",attr:{style:"color:#c8b898;font-size:.82em"}});
    var cr=crow.createEl("div",{attr:{style:"display:flex;align-items:center;gap:6px"}});
    cr.createEl("span",{text:nn2[nv],attr:{style:"background:"+nc2[nv]+";color:"+nt2[nv]+";font-size:.58em;font-weight:700;padding:1px 7px;border-radius:20px"}});
    cr.createEl("span",{text:nb2[nv],attr:{style:"color:"+nt2[nv]+";font-size:.78em;font-weight:700;min-width:24px;text-align:right"}});
  }
}

secHead(RC,"🔰","RESISTÊNCIAS");
var rDefs=[["CORTE",d.res_corte||0],["PERFURAÇÃO",d.res_perfuracao||0],["IMPACTO",d.res_impacto||0],["BALÍSTICA",d.res_balistica||0],["ÁLMICA",d.res_almica||0]];
var rList=RC.createEl("div",{attr:{style:"margin-bottom:16px"}});
for(var ri=0;ri<rDefs.length;ri++){
  var rrow=rList.createEl("div",{attr:{style:"display:flex;justify-content:space-between;align-items:center;padding:5px 10px;background:"+(ri%2===0?BG2:BG3)+";border-radius:3px;margin-bottom:2px"}});
  rrow.createEl("span",{text:rDefs[ri][0],attr:{style:"font-size:.8em;color:"+MUT}});
  var rv=rrow.createEl("div",{attr:{style:"display:flex;align-items:center;gap:8px"}});
  rv.createEl("div",{attr:{style:"width:40px;height:1px;background:"+BORDER}});
  rv.createEl("span",{text:"+"+(rDefs[ri][1]||0),attr:{style:"font-size:.85em;font-weight:700;color:"+PU}});
}
if(d.backstory){
  secHead(RC,"📖","BACKSTORY");
  RC.createEl("div",{text:d.backstory,attr:{style:"font-family:'Crimson Text',serif;background:"+BG3+";border-left:2px solid "+PU+";padding:10px 14px;font-size:.92em;color:#c8b898;line-height:1.8;margin-bottom:14px"}});
}
if(d.personalidade){
  secHead(RC,"🪄","PERSONALIDADE");
  RC.createEl("div",{text:d.personalidade,attr:{style:"font-family:'Crimson Text',serif;background:"+BG3+";border-left:2px solid "+G+";padding:10px 14px;font-size:.92em;color:#d8c8a8;line-height:1.8;margin-bottom:14px"}});
}
if(d.notas){
  secHead(RC,"📝","NOTAS");
  RC.createEl("div",{text:d.notas,attr:{style:"font-family:'Crimson Text',serif;background:"+BG3+";border-left:2px solid "+G+";padding:10px 14px;font-size:.92em;color:#d8c8a8;line-height:1.8"}});
}

// ════ RODAPÉ ════
var bottom=sheet.createEl("div",{attr:{style:"background:"+BG2+"ee;padding:16px 28px;border-top:1px solid "+BORDER}});

var habs=d.habilidades||[];
if(habs.length>0&&habs[0].nome){
  secHead(bottom,"⚡","HABILIDADES");
  var ht=bottom.createEl("table",{attr:{class:"cst"}});
  var htH=ht.createEl("thead").createEl("tr");
  ["NOME","TIPO","GATILHO","CUSTO","LIMITE"].forEach(function(h){htH.createEl("th",{text:h});});
  var htB=ht.createEl("tbody");
  for(var hi=0;hi<habs.length;hi++){
    var hab=habs[hi];if(!hab.nome)continue;
    var isMani=(hab.tipo||"").toLowerCase().indexOf("manifestac")>=0;
    var hr=htB.createEl("tr",{attr:{style:isMani?"border-left:3px solid #ff6b00":""}});
    hr.createEl("td",{text:hab.nome||"—",attr:{style:"font-weight:600;color:"+TEXT}});
    hr.createEl("td",{text:hab.tipo||"—"});hr.createEl("td",{text:hab.gatilho||"—"});
    hr.createEl("td",{text:hab.custo||"—"});hr.createEl("td",{text:hab.limite||"—"});
  }
}

var equips=d.equipamentos||[];
if(equips.length>0&&equips[0].nome){
  secHead(bottom,"🗡️","EQUIPAMENTOS");
  var et=bottom.createEl("table",{attr:{class:"cst"}});
  var etH=et.createEl("thead").createEl("tr");
  ["NOME","TIPO","EFEITOS"].forEach(function(h){etH.createEl("th",{text:h});});
  var etB=et.createEl("tbody");
  for(var ei=0;ei<equips.length;ei++){
    var eq=equips[ei];if(!eq.nome)continue;
    var er=etB.createEl("tr");
    er.createEl("td",{text:eq.nome||"—",attr:{style:"font-weight:600;color:"+TEXT}});
    er.createEl("td",{text:eq.tipo||"—"});er.createEl("td",{text:eq.desc||"—"});
  }
}

var stacks=d.stacks||[];
if(stacks.length>0&&stacks[0].nome){
  secHead(bottom,"🌀","STACKS");
  var stGrid=bottom.createEl("div",{attr:{style:"display:grid;grid-template-columns:repeat(2,1fr);gap:10px"}});
  for(var si=0;si<stacks.length;si++){
    var st=stacks[si];if(!st.nome)continue;
    var sa2=st.atual||0,sm2=st.max||5;
    var sr=Math.round((sa2/sm2)*100),stC=sr>=80?"#e94560":sr>=50?"#f0a830":G;
    var sc=stGrid.createEl("div",{attr:{style:"background:"+BG3+";border:1px solid "+BORDER+";border-top:2px solid "+stC+";border-radius:0 0 5px 5px;padding:10px 14px"}});
    var stTop=sc.createEl("div",{attr:{style:"display:flex;justify-content:space-between;align-items:center;margin-bottom:10px"}});
    stTop.createEl("span",{text:st.nome,attr:{style:"color:"+TEXT+";font-weight:600;font-size:.87em"}});
    var sCtrl=stTop.createEl("div",{attr:{style:"display:flex;align-items:center;gap:6px"}});
    var sbm=sCtrl.createEl("button",{text:"−",attr:{style:"background:#200818;color:#e94560;border:1px solid #e9456055;border-radius:20px;width:22px;height:22px;font-size:.9em;cursor:pointer;font-weight:bold;line-height:1"}});
    sCtrl.createEl("span",{text:sa2+" / "+sm2,attr:{style:"color:"+TEXT+";font-size:.85em;min-width:44px;text-align:center;font-weight:600"}});
    var sbp=sCtrl.createEl("button",{text:"+",attr:{style:"background:#081820;color:#3dd68c;border:1px solid #3dd68c55;border-radius:20px;width:22px;height:22px;font-size:.9em;cursor:pointer;font-weight:bold;line-height:1"}});
    var dots=sc.createEl("div",{attr:{style:"display:flex;gap:5px;flex-wrap:wrap"}});
    for(var sj=0;sj<sm2;sj++){dots.createEl("div",{attr:{style:"width:18px;height:18px;border-radius:50%;background:"+(sj<sa2?stC:"#1e1030")+";border:1px solid "+(sj<sa2?stC+"99":"#3a2058")+";box-shadow:"+(sj<sa2?"0 0 6px "+stC+"44":"none")}});}
    if(api){
      (function(idx,mx){
        sbp.addEventListener("click",async function(){var stks=d.stacks||[];stks[idx].atual=Math.min(mx,(stks[idx].atual||0)+1);await api.update("stacks",stks,file.path);});
        sbm.addEventListener("click",async function(){var stks=d.stacks||[];stks[idx].atual=Math.max(0,(stks[idx].atual||0)-1);await api.update("stacks",stks,file.path);});
      })(si,sm2);
    }else{sbp.style.opacity="0.35";sbm.style.opacity="0.35";}
  }
}

sheet.createEl("div",{attr:{style:"height:3px;background:linear-gradient(90deg,"+PU+","+G+","+PU+")"}});