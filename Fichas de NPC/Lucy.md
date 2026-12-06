---
nome: Lucy
titulo: CEO Absoluta do Inferno
versao: Presente desde o Inicio
raca: demonio
classe: ""
trilha: ""
nivel: 85
forca: 2
agilidade: 3
corpo: 4
intelecto: 5
alma: 5
pa_base: 25
pa_bonus: 80
tipo_ficha: lore
natureza: Demonio de alto escalao — CEO Absoluta do Inferno por capacidade intelectual e manobra politica
essencia: A unica a ter descido a Setima Camada da Caveira de Norskov e voltado. Nao fala sobre o que encontrou.
marca: Nenhuma visivel. A presenca dela e a marca.
motivacao: Alguem complexo que quer amar alguem que nao pode ser amado.
papel_narrativo: Ponto de autoridade no substrato, aliada da Convergencia por afeto genuino a Dark. Fonte de informacao e recursos sem igual.
habilidades:
  - nome: Autoridade Absoluta
    tipo: Institucional
    gatilho: Quando Lucy fala com qualquer demonio ou ser do substrato que reconheca a hierarquia do Inferno
    efeito: Sua palavra tem peso de lei. Testes de Presenca e Intimidacao sao automaticamente bem-sucedidos contra demônios de patente menor. Demônios de patente igual ou superior ainda resistem, mas com desvantagem.
    custo: "—"
    limite: Nao funciona contra seres do Abismo ou entidades primordiais.
  - nome: Rede Onisciente
    tipo: Passiva
    gatilho: Passiva — sempre ativa
    efeito: Lucy tem acesso a uma rede de capangas e informantes que transforma projetos de anos em semanas. Qualquer informacao sobre o substrato mundial pode ser obtida por ela em tempo narrativo — o GM define o prazo com base na raridade da informacao.
    custo: "—"
    limite: Informacoes da Setima Camada e do Abismo nao estao na rede.
  - nome: Sangue Transformador
    tipo: Alma
    gatilho: Acao deliberada — Lucy oferece o proprio sangue a alguem
    efeito: O sangue de Lucy tem propriedades transformadoras. Quem o consome pode desenvolver caracteristicas demonioaces sem escolher. Lucy conhece as consequencias e escolhe quando e para quem oferece.
    custo: 10 PA
    limite: Uso extremamente raro — Lucy so faz isso quando sente algo que nao consegue expressar de outra forma.
  - nome: Vislumbre do Abismo
    tipo: Manifestacao
    gatilho: Quando Lucy decide encerrar uma discussao ou confronto de forma definitiva
    efeito: Exibe por um instante o que ela viu na Setima Camada. Todos presentes (aliados e inimigos) fazem teste de Sanidade CD 23. Falha — estado Confuso por 2 rodadas e penalidade narrativa a criterio do GM. Sucesso — impressao permanente de que ha algo muito maior e muito mais antigo do que eles.
    custo: 15 PA
    limite: 1x por sessao. Lucy nao usa isso levianamente.
relacoes:
  - personagem: Dark Akomoshi
    tipo: Amizade genuina — sentimentos reprimidos
    desc: Desenvolveu sentimentos por ele. Reprimiu pela idade e pelo relacionamento com Lara. Como agradecimento por ele ter mostrado seu lado mais humano, deu sangue a ele — a unica forma de dar algo real sem explicar o que sentia.
  - personagem: David
    tipo: Relacao entre realeza — sem performance
    desc: Duas pessoas de nobreza extrema que se conhecem bem e dispensam performance entre si. Amigavel. Funcional.
  - personagem: Convergencia
    tipo: Aliada por afeto — nao por obrigacao
    desc: Apoia a Convergencia por causa de Dark. O afeto e genuino mas os limites sao claros.
arco_aparicao: Presente desde o inicio como ponto de contato com o Inferno. O backstory do sangue que transformou Dark e revelado gradualmente.
dicas: Simplista, estrategista, elegante. Flertativa de forma seletiva — flerte como ferramenta de avaliacao. Age com o conhecimento a mais. Sabe de quase tudo. Quando nao sabe, ja mandou alguem buscar.
spoilers: Lucy sabia que o sangue tornaria Dark hibrido. Tinha razoes verdadeiras mas incompletas para nao avisar. A Setima Camada — o que ela viu la e misterio de lore a revelar no momento certo. Nao e uma revelacao de arco menor.
---

```dataviewjs
var d=dv.current(), file=dv.current().file;
var me=app.plugins.plugins["metaedit"], api=me?me.api:null;

var fs=document.createElement("style");
fs.textContent="@import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@400;600;700&family=Crimson+Text:ital,wght@0,400;0,600;1,400&display=swap');";
document.head.appendChild(fs);

var G="#c9a84c",PU="#7b4fb5",BG="#080512",BG2="#0e0820",BG3="#13092a",BORDER="#2a1840",TEXT="#f0e8d8",MUT="#9a8aaa";
var isMob=window.innerWidth<680;

var racas={"hibrido":{hp_base:11,hp_niv:2,hp_5niv:2,sta_base:20,sta_niv:2,sta_5niv:5,def_base:13},"humano":{hp_base:12,hp_niv:1,hp_5niv:2,sta_base:17,sta_niv:2,sta_5niv:3,def_base:12},"demonio":{hp_base:17,hp_niv:1,hp_5niv:4,sta_base:15,sta_niv:1,sta_5niv:2,def_base:11},"vampiro":{hp_base:16,hp_niv:1,hp_5niv:2,sta_base:16,sta_niv:2,sta_5niv:3,def_base:14},"marionete":{hp_base:9,hp_niv:0,hp_5niv:1,sta_base:18,sta_niv:2,sta_5niv:3,def_base:16}};
var classes={"lutador":{hp_base:4,hp_niv:1,sta_base:1,sta_niv:3},"combatente":{hp_base:2,hp_niv:3,sta_base:1,sta_niv:1},"espadachim":{hp_base:1,hp_niv:2,sta_base:3,sta_niv:1},"atirador":{hp_base:0,hp_niv:1,sta_base:1,sta_niv:2},"suporte":{hp_base:3,hp_niv:2,sta_base:0,sta_niv:1}};
var n=d.nivel||1,cor=d.corpo||0,agi=d.agilidade||0;
var r=racas[(d.raca||"").toLowerCase()],c=classes[(d.classe||"").toLowerCase()];
var hm,sm,def,pm=(d.pa_base||25)+(d.pa_bonus||0);
if(r&&c){var p5=Math.floor(n/5);hm=(r.hp_base+c.hp_base)+(r.hp_niv*n)+(r.hp_5niv*p5)+(c.hp_niv*n)+(cor>0?cor*2:-2);sm=(r.sta_base+c.sta_base)+(r.sta_niv*n)+(r.sta_5niv*p5)+(c.sta_niv*n)+(cor>0?cor*5:-5);def=r.def_base+(agi>0?agi:-1);}else{hm=10;sm=15;def=10;}
var ha=d.hp_atual!==undefined?d.hp_atual:hm;
var sa=d.sta_atual!==undefined?d.sta_atual:sm;
var pa=d.pa_atual!==undefined?d.pa_atual:pm;
function pct(a,m){return m>0?Math.min(100,Math.round((a/m)*100)):100;}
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

var HW=isMob?72:90,HH=isMob?62:78;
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

var sheet=dv.el("div","",{attr:{style:"font-family:'Segoe UI',Arial,sans-serif;width:100%;box-sizing:border-box;max-width:900px;background:"+BG+";background-image:url('"+turl+"');border:1px solid "+G+"44;border-radius:10px;overflow:hidden;box-shadow:0 4px 40px #000d"}});
sheet.createEl("div",{attr:{style:"height:3px;background:linear-gradient(90deg,"+PU+","+G+","+PU+")"}});

var header=sheet.createEl("div",{attr:{style:"background:linear-gradient(135deg,"+BG2+"f2,"+BG3+"f2);padding:20px 28px 16px;border-bottom:1px solid "+BORDER+";display:flex;align-items:flex-start;gap:20px"}});
var portWrap=header.createEl("div",{attr:{style:"flex-shrink:0;position:relative;width:100px;height:86px"}});
portWrap.createEl("div",{attr:{style:"position:absolute;inset:0;clip-path:"+HCLIP+";background:linear-gradient(135deg,"+G+","+PU+")"}});
var pInner=portWrap.createEl("div",{attr:{style:"position:absolute;top:2px;left:2px;right:2px;bottom:2px;clip-path:"+HCLIP+";background:linear-gradient(160deg,"+BG3+","+BG2+");overflow:hidden;display:flex;align-items:center;justify-content:center"}});
if(d.imagem){try{var ip=app.vault.adapter.getResourcePath(d.imagem);pInner.createEl("img",{attr:{src:ip,style:"width:100%;height:100%;object-fit:cover"}});}catch(e){pInner.createEl("span",{text:"👤",attr:{style:"font-size:2.4em;opacity:.3;filter:grayscale(1)"}});}}else{pInner.createEl("span",{text:"👤",attr:{style:"font-size:2.4em;opacity:.3;filter:grayscale(1)"}});}
var hText=header.createEl("div",{attr:{style:"flex:1;min-width:0"}});
hText.createEl("div",{text:"COVENANT SOULS — NPC",attr:{style:"font-family:'Cinzel',serif;font-size:.58em;color:"+G+";letter-spacing:5px;opacity:.65;margin-bottom:3px"}});
hText.createEl("div",{text:d.nome||"",attr:{style:"font-family:'Cinzel',serif;font-size:1.7em;font-weight:700;color:"+TEXT+";letter-spacing:.5px;border-bottom:1px solid "+G+"44;padding-bottom:6px;margin-bottom:8px;text-shadow:0 0 20px "+G+"22;white-space:nowrap;overflow:hidden;text-overflow:ellipsis"}});
if(d.titulo)hText.createEl("div",{text:"— "+d.titulo+" —",attr:{style:"font-family:'Crimson Text',serif;font-size:.95em;color:"+G+";font-style:italic;opacity:.7;margin-bottom:10px"}});
var badges=hText.createEl("div",{attr:{style:"display:flex;flex-wrap:wrap;gap:6px"}});
var bs="font-size:.67em;padding:3px 11px;border-radius:20px;font-weight:600;letter-spacing:.5px";
if(d.versao)badges.createEl("span",{text:d.versao.toUpperCase(),attr:{style:bs+";color:#fff;background:#9a3200;border:1px solid #ff6b0066"}});
if(d.raca)badges.createEl("span",{text:d.raca.toUpperCase(),attr:{style:bs+";color:#a890d8;background:#1e0e38;border:1px solid #3a2058"}});
if(d.classe)badges.createEl("span",{text:d.classe.toUpperCase(),attr:{style:bs+";color:#a890d8;background:#1e0e38;border:1px solid #3a2058"}});
badges.createEl("span",{text:"NV "+n,attr:{style:bs+";color:#e8c870;background:#1e1608;border:1px solid "+G+"55"}});

var hexSec=sheet.createEl("div",{attr:{style:"background:"+BG2+"ee;padding:22px 28px 18px;border-bottom:1px solid "+BORDER}});
secHead(hexSec,"✨","ATRIBUTOS");
var hexOuter=hexSec.createEl("div",{attr:{style:"display:flex;justify-content:center"}});
var gap=isMob?8:12;
var hexContW=isMob?266:350,hexContH=isMob?128:150;
var hexWrap=hexOuter.createEl("div",{attr:{style:"position:relative;width:"+hexContW+"px;height:"+hexContH+"px"}});
hexWrap.createEl("div",{attr:{style:"position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);width:220px;height:180px;background:radial-gradient(ellipse,"+PU+"18 0%,transparent 70%);pointer-events:none;border-radius:50%"}});
var r1x=Math.floor((hexContW-(3*HW+2*gap))/2),r1y=0;
makeHex(hexWrap,"⚔️","FOR",d.forca||0,"#e94560",r1x,r1y);
makeHex(hexWrap,"💨","AGI",d.agilidade||0,"#f0a830",r1x+(HW+gap),r1y);
makeHex(hexWrap,"🧠","INT",d.intelecto||0,"#5ba8e0",r1x+2*(HW+gap),r1y);
var r2x=r1x+Math.floor((HW+gap)/2),r2y=Math.floor(HH*0.75);
makeHex(hexWrap,"🛡️","COR",d.corpo||0,"#3dd68c",r2x,r2y);
makeHex(hexWrap,"🔮","ALM",d.alma||0,G,r2x+(HW+gap),r2y);

var statsSec=sheet.createEl("div",{attr:{style:"background:"+BG+"ee;padding:16px 28px;border-bottom:1px solid "+BORDER}});
secHead(statsSec,"⚔️","ESTATÍSTICAS DE COMBATE");
var statsGrid=statsSec.createEl("div",{attr:{style:"display:grid;grid-template-columns:"+(isMob?"1fr 1fr":"1fr 1fr 1fr auto")+";gap:"+(isMob?"10px":"16px")+";align-items:start"}});
function makeStatBox(parent,label,atual,maximo,campo,gradient,ac){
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
  if(api&&campo){bp.addEventListener("click",async function(){await api.update(campo,Math.min(maximo,(d[campo]!==undefined?d[campo]:maximo)+1),file.path);});bm.addEventListener("click",async function(){await api.update(campo,Math.max(0,(d[campo]!==undefined?d[campo]:maximo)-1),file.path);});}else{bp.style.opacity="0.35";bm.style.opacity="0.35";}
}
makeStatBox(statsGrid,"HP",ha,hm,"hp_atual",barGrad(pct(ha,hm)),"#3dd68c");
makeStatBox(statsGrid,"STA",sa,sm,"sta_atual",barGrad(pct(sa,sm)),"#f0a830");
makeStatBox(statsGrid,"PA",pa,pm,"pa_atual","linear-gradient(90deg,"+PU+","+G+")",G);
var defBox=statsGrid.createEl("div",{attr:{style:"background:"+BG3+";border:1px solid "+BORDER+";border-top:2px solid "+PU+";border-radius:6px;padding:12px 16px;text-align:center"}});
defBox.createEl("div",{text:"🛡️",attr:{style:"font-size:1.2em;margin-bottom:2px"}});
defBox.createEl("div",{text:"DEF",attr:{style:"font-family:'Cinzel',serif;font-size:.5em;color:"+G+";letter-spacing:2px;margin-bottom:4px"}});
defBox.createEl("div",{text:String(def),attr:{style:"font-family:'Cinzel',serif;font-size:2em;font-weight:700;color:"+TEXT+";line-height:1"}});

var infoFields=[];
if(d.natureza)infoFields.push(["🧬","NATUREZA",d.natureza]);
if(d.essencia)infoFields.push(["✨","ESSÊNCIA",d.essencia]);
if(d.marca)infoFields.push(["🔆","MARCA",d.marca]);
if(d.motivacao)infoFields.push(["💬","MOTIVAÇÃO",d.motivacao]);
if(d.papel_narrativo)infoFields.push(["🎭","PAPEL",d.papel_narrativo]);
if(infoFields.length>0){
  var infoSec=sheet.createEl("div",{attr:{style:"background:"+BG2+"ee;padding:16px 28px;border-bottom:1px solid "+BORDER}});
  secHead(infoSec,"🔍","INFORMAÇÕES DO NPC");
  var infoGrid=infoSec.createEl("div",{attr:{style:"display:grid;grid-template-columns:"+(isMob?"1fr":"1fr 1fr")+";gap:8px"}});
  for(var ii=0;ii<infoFields.length;ii++){
    var inf=infoFields[ii];
    var ic=infoGrid.createEl("div",{attr:{style:"background:"+BG3+";border:1px solid "+BORDER+";border-left:3px solid "+G+"66;border-radius:4px;padding:9px 12px;display:flex;gap:10px;align-items:flex-start"}});
    ic.createEl("span",{text:inf[0],attr:{style:"font-size:1.1em;flex-shrink:0;margin-top:1px"}});
    var icT=ic.createEl("div",{});
    icT.createEl("div",{text:inf[1],attr:{style:"font-family:'Cinzel',serif;font-size:.5em;color:"+G+";letter-spacing:1.5px;margin-bottom:3px"}});
    icT.createEl("div",{text:inf[2],attr:{style:"font-family:'Crimson Text',serif;font-size:.92em;color:"+TEXT+";line-height:1.4"}});
  }
}

var body=sheet.createEl("div",{attr:{style:"display:grid;grid-template-columns:"+(isMob?"1fr":"1fr 1fr")+";border-top:1px solid "+BORDER}});
var LC=body.createEl("div",{attr:{style:"background:"+BG2+"ee;padding:16px 20px;"+(isMob?"border-bottom:1px solid "+BORDER:"border-right:1px solid "+BORDER)}});
var RC=body.createEl("div",{attr:{style:"background:"+BG+"ee;padding:16px 20px"}});

var habs=d.habilidades||[];
if(habs.length>0){
  secHead(LC,"⚡","HABILIDADES");
  function corTipo(t){t=(t||"").toLowerCase();if(t.indexOf("trilha")>=0)return"#e94560";if(t.indexOf("manifest")>=0)return"#ff6b00";if(t.indexOf("alma")>=0)return"#f0a830";if(t.indexOf("tecnica")>=0||t.indexOf("técnica")>=0)return"#5ba8e0";if(t.indexOf("passiva")>=0)return"#7b4fb5";if(t.indexOf("institucional")>=0)return"#2a8a60";if(t.indexOf("social")>=0)return"#c05080";return MUT;}
  for(var hi=0;hi<habs.length;hi++){
    var hab=habs[hi];if(!hab.nome)continue;
    var tc=corTipo(hab.tipo);
    var hCard=LC.createEl("div",{attr:{style:"background:"+BG3+";border:1px solid "+BORDER+";border-radius:6px;overflow:hidden;margin-bottom:10px"}});
    var hHead=hCard.createEl("div",{attr:{style:"background:#0b0618;padding:8px 12px;display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid "+BORDER}});
    hHead.createEl("span",{text:hab.nome||"—",attr:{style:"font-family:'Cinzel',serif;font-size:.72em;font-weight:600;color:"+TEXT}});
    hHead.createEl("span",{text:(hab.tipo||"").toUpperCase(),attr:{style:"font-size:.55em;font-weight:700;padding:2px 9px;border-radius:20px;color:#fff;background:"+tc}});
    var activeF=([["GATILHO",hab.gatilho],["EFEITO",hab.efeito],["CUSTO",hab.custo],["LIMITE",hab.limite]]).filter(function(f){return f[1];});
    var rWrap=hCard.createEl("div",{attr:{style:"display:grid;grid-template-columns:68px 1fr"}});
    for(var fi=0;fi<activeF.length;fi++){
      var fld=activeF[fi];
      var bb=fi<activeF.length-1?"border-bottom:1px solid #160c30;":"";
      rWrap.createEl("div",{text:fld[0],attr:{style:"background:#120828;color:"+MUT+";font-family:'Cinzel',serif;font-size:.5em;font-weight:600;padding:7px 9px;"+bb+"display:flex;align-items:center"}});
      rWrap.createEl("div",{text:fld[1],attr:{style:"background:"+BG3+";color:#d8c8a8;font-family:'Crimson Text',serif;font-size:.84em;padding:7px 11px;"+bb+"line-height:1.4"}});
    }
  }
}

var rels=d.relacoes||[];
if(rels.length>0){
  secHead(RC,"🔗","RELAÇÕES-CHAVE");
  for(var ri=0;ri<rels.length;ri++){
    var rel=rels[ri];
    var rCard=RC.createEl("div",{attr:{style:"background:"+BG3+";border:1px solid "+BORDER+";border-radius:4px;padding:9px 12px;margin-bottom:7px"}});
    var rTop=rCard.createEl("div",{attr:{style:"display:flex;justify-content:space-between;align-items:baseline;margin-bottom:5px"}});
    rTop.createEl("span",{text:rel.personagem||"?",attr:{style:"font-family:'Cinzel',serif;font-size:.7em;font-weight:600;color:#e94560"}});
    rTop.createEl("span",{text:rel.tipo||"",attr:{style:"font-size:.62em;color:"+MUT+";font-style:italic"}});
    if(rel.desc)rCard.createEl("div",{text:rel.desc,attr:{style:"font-family:'Crimson Text',serif;font-size:.87em;color:#c8b898;line-height:1.5;border-left:2px solid "+BORDER+";padding-left:8px"}});
  }
}
if(d.arco_aparicao||d.dicas){
  secHead(RC,"📋","NOTAS DO MESTRE");
  if(d.arco_aparicao){
    var arcBox=RC.createEl("div",{attr:{style:"display:flex;gap:8px;align-items:flex-start;margin-bottom:8px;background:"+BG3+";border:1px solid "+BORDER+";border-radius:4px;padding:9px 12px"}});
    arcBox.createEl("span",{text:"🗂️",attr:{style:"font-size:.9em;flex-shrink:0"}});
    var arcT=arcBox.createEl("div",{});
    arcT.createEl("div",{text:"ARCO DE APARIÇÃO",attr:{style:"font-family:'Cinzel',serif;font-size:.5em;color:"+G+";letter-spacing:1.5px;margin-bottom:3px"}});
    arcT.createEl("div",{text:d.arco_aparicao,attr:{style:"font-family:'Crimson Text',serif;font-size:.88em;color:"+TEXT+";line-height:1.4"}});
  }
  if(d.dicas)RC.createEl("div",{text:"▶ "+d.dicas,attr:{style:"background:#1a1500;border-left:3px solid "+G+";padding:10px 13px;font-family:'Crimson Text',serif;font-size:.88em;color:#ddd;border-radius:0 4px 4px 0;line-height:1.5"}});
}

if(d.spoilers){
  var spSec=sheet.createEl("div",{attr:{style:"background:"+BG2+"ee;padding:16px 28px;border-top:1px solid "+BORDER}});
  secHead(spSec,"⚠️","SPOILERS DO MESTRE");
  spSec.createEl("div",{text:d.spoilers,attr:{style:"background:#08040f;border:1px solid "+G+"44;border-radius:6px;padding:14px 18px;font-family:'Crimson Text',serif;font-size:.92em;color:#a89ab8;line-height:1.7"}});
}

sheet.createEl("div",{attr:{style:"height:3px;background:linear-gradient(90deg,"+PU+","+G+","+PU+")"}});
```
