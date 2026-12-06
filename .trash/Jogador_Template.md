---
nome: Thiaguinho Gameplays
titulo: ""
tags:
  - personagem
  - covenant-souls
raca: hibrido
classe: combatente
trilha: ""
nivel: 1
xp: 0
forca: 2
agilidade: 2
corpo: 1
intelecto: 2
alma: 3
pa_base: 25
pa_bonus: 0
hp_atual: 20
sta_atual: 29
pa_atual: 25
estado: Normal
capacidades:
  - nome: Corpo-a-Corpo
    nivel: 1
  - nome: Agilidade
    nivel: 2
  - nome: Reflexos
    nivel: 3
  - nome: Furtividade
    nivel: 0
  - nome: Pontaria
    nivel: 0
  - nome: Fortitude
    nivel: 0
  - nome: Base Corporal
    nivel: 0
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
habilidades:
  - nome: ""
    tipo: ""
    gatilho: ""
    efeito: ""
    custo: ""
    limite: ""
equipamentos:
  - nome: ""
    tipo: ""
    desc: ""
notas: ""
---

```dataviewjs
var d = dv.current();
var file = dv.current().file;

// MetaEdit API
var metaedit = app.plugins.plugins["metaedit"];
var api = metaedit ? metaedit.api : null;

// Tabelas
var racas = {"hibrido":{hp_base:11,hp_niv:2,hp_5niv:2,sta_base:20,sta_niv:2,sta_5niv:5,def_base:13},"humano":{hp_base:12,hp_niv:1,hp_5niv:2,sta_base:17,sta_niv:2,sta_5niv:3,def_base:12},"demonio":{hp_base:17,hp_niv:1,hp_5niv:4,sta_base:15,sta_niv:1,sta_5niv:2,def_base:11},"vampiro":{hp_base:16,hp_niv:1,hp_5niv:2,sta_base:16,sta_niv:2,sta_5niv:3,def_base:14},"marionete":{hp_base:9,hp_niv:0,hp_5niv:1,sta_base:18,sta_niv:2,sta_5niv:3,def_base:16}};
var classes = {"lutador":{hp_base:4,hp_niv:1,sta_base:1,sta_niv:3},"combatente":{hp_base:2,hp_niv:3,sta_base:1,sta_niv:1},"espadachim":{hp_base:1,hp_niv:2,sta_base:3,sta_niv:1},"atirador":{hp_base:0,hp_niv:1,sta_base:1,sta_niv:2},"suporte":{hp_base:3,hp_niv:2,sta_base:0,sta_niv:1}};

var n=d.nivel||1,cor=d.corpo||0,agi=d.agilidade||0;
var r=racas[(d.raca||"").toLowerCase()],c=classes[(d.classe||"").toLowerCase()];
var hp_max,sta_max,def,pa_max=(d.pa_base||25)+(d.pa_bonus||0);
if(r&&c){var p5=Math.floor(n/5);hp_max=(r.hp_base+c.hp_base)+(r.hp_niv*n)+(r.hp_5niv*p5)+(c.hp_niv*n)+(cor>0?cor*2:-2);sta_max=(r.sta_base+c.sta_base)+(r.sta_niv*n)+(r.sta_5niv*p5)+(c.sta_niv*n)+(cor>0?cor*5:-5);def=r.def_base+(agi>0?agi:-1);}else{hp_max=100;sta_max=100;def="?";}

var hp_at=d.hp_atual||0,sta_at=d.sta_atual||0,pa_at=d.pa_atual||0;
var hp_pct=Math.min(100,Math.round((hp_at/hp_max)*100));
var sta_pct=Math.min(100,Math.round((sta_at/sta_max)*100));
var pa_pct=Math.min(100,Math.round((pa_at/pa_max)*100));
function barColor(pct){if(pct>60)return"#2ecc71";if(pct>30)return"#f4a233";return"#e94560";}

var estado=d.estado||"Normal";
function estadoCor(e){e=(e||"").toLowerCase();if(e.indexOf("normal")>=0)return"#2ecc71";if(e.indexOf("machucado")>=0||e.indexOf("cansado")>=0)return"#f4a233";return"#e94560";}

// Container principal
var wrap = dv.el("div","",{attr:{style:"font-family:Arial;max-width:860px"}});

// Cabeçalho
var head = wrap.createEl("div",{attr:{style:"background:#0d0d0d;padding:20px 24px 16px;border-radius:6px 6px 0 0"}});
head.createEl("div",{text:d.nome||"Personagem",attr:{style:"font-size:2em;font-weight:bold;color:#fff;margin:0 0 4px"}});
if(d.titulo) head.createEl("div",{text:d.titulo,attr:{style:"font-size:.9em;color:#c9a84c;font-style:italic;margin:0 0 10px"}});
var badges = head.createEl("div",{attr:{style:"display:flex;flex-wrap:wrap;gap:8px;margin-top:8px"}});
var badgeStyle="font-size:.75em;padding:3px 10px;border-radius:3px;color:#fff;";
if(d.raca)    badges.createEl("span",{text:d.raca,   attr:{style:badgeStyle+"background:#16213e"}});
if(d.classe)  badges.createEl("span",{text:d.classe, attr:{style:badgeStyle+"background:#16213e"}});
if(d.trilha)  badges.createEl("span",{text:d.trilha, attr:{style:badgeStyle+"background:#1a2e1a;color:#2ecc71"}});
badges.createEl("span",{text:"Nv "+n,               attr:{style:badgeStyle+"background:#16213e;color:#c9a84c"}});
badges.createEl("span",{text:"XP "+(d.xp||0),       attr:{style:badgeStyle+"background:#16213e;color:#888"}});
badges.createEl("span",{text:estado,                 attr:{style:badgeStyle+"background:"+estadoCor(estado)+";color:#000;font-weight:bold"}});

// Recursos atuais com botões
var recursos = wrap.createEl("div",{attr:{style:"background:#111;padding:16px 24px"}});
recursos.createEl("div",{text:"RECURSOS ATUAIS",attr:{style:"color:#c9a84c;font-size:.65em;font-weight:bold;letter-spacing:2px;margin-bottom:14px"}});

function makeBar(parent, label, atual, maximo, pct, campo, cor) {
  var row = parent.createEl("div",{attr:{style:"margin-bottom:14px"}});
  var top = row.createEl("div",{attr:{style:"display:flex;justify-content:space-between;align-items:center;margin-bottom:6px"}});
  top.createEl("span",{text:label,attr:{style:"color:#fff;font-size:.9em;font-weight:bold"}});
  var controls = top.createEl("div",{attr:{style:"display:flex;align-items:center;gap:8px"}});

  var btnMenos = controls.createEl("button",{text:"−",attr:{style:"background:#2a0a0a;color:#e94560;border:1px solid #e94560;border-radius:4px;width:28px;height:28px;font-size:1.1em;cursor:pointer;font-weight:bold"}});
  controls.createEl("span",{text:atual+" / "+maximo,attr:{style:"color:#fff;font-size:.9em;min-width:70px;text-align:center"}});
  var btnMais = controls.createEl("button",{text:"+",attr:{style:"background:#0a2a0a;color:#2ecc71;border:1px solid #2ecc71;border-radius:4px;width:28px;height:28px;font-size:1.1em;cursor:pointer;font-weight:bold"}});

  var barBg = row.createEl("div",{attr:{style:"background:#222;border-radius:4px;height:8px;overflow:hidden"}});
  barBg.createEl("div",{attr:{style:"background:"+cor+";height:100%;width:"+pct+"%"}});

  if(api) {
    btnMais.addEventListener("click", async function() {
      var novo = Math.min(maximo, (d[campo]||0) + 1);
      await api.update(campo, novo, file.path);
    });
    btnMenos.addEventListener("click", async function() {
      var novo = Math.max(0, (d[campo]||0) - 1);
      await api.update(campo, novo, file.path);
    });
  } else {
    btnMais.setAttribute("title","Instale o plugin MetaEdit para usar os botoes");
    btnMenos.setAttribute("title","Instale o plugin MetaEdit para usar os botoes");
    btnMais.style.opacity = "0.4";
    btnMenos.style.opacity = "0.4";
  }
}

makeBar(recursos,"HP", hp_at, hp_max, hp_pct, "hp_atual", barColor(hp_pct));
makeBar(recursos,"STA",sta_at,sta_max,sta_pct,"sta_atual",barColor(sta_pct));
makeBar(recursos,"PA", pa_at, pa_max, pa_pct, "pa_atual", "#f4a233");

// Stats máximos e atributos
var statsWrap = wrap.createEl("div",{attr:{style:"background:#0d0d0d;padding:14px 24px"}});
var statsGrid = statsWrap.createEl("div",{attr:{style:"display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin-bottom:10px"}});
function makeStat(parent,label,val){var box=parent.createEl("div",{attr:{style:"text-align:center;background:#111;border-radius:4px;padding:10px 4px"}});box.createEl("div",{text:label,attr:{style:"color:#888;font-size:.6em;font-weight:bold;letter-spacing:1px"}});box.createEl("div",{text:String(val),attr:{style:"color:#fff;font-size:1.4em;font-weight:bold"}});}
makeStat(statsGrid,"HP MAX",hp_max);
makeStat(statsGrid,"STA MAX",sta_max);
makeStat(statsGrid,"DEF",def);
makeStat(statsGrid,"PA MAX",pa_max);
var attrGrid = statsWrap.createEl("div",{attr:{style:"display:grid;grid-template-columns:repeat(5,1fr);gap:6px"}});
var attrs=[["FORCA",d.forca||0],["AGILIDADE",d.agilidade||0],["CORPO",d.corpo||0],["INTELECTO",d.intelecto||0],["ALMA",d.alma||0]];
for(var i=0;i<attrs.length;i++){var box=attrGrid.createEl("div",{attr:{style:"background:#1a1a2e;border-radius:4px;padding:8px 4px;text-align:center"}});box.createEl("div",{text:attrs[i][0],attr:{style:"color:#888;font-size:.6em;font-weight:bold"}});box.createEl("div",{text:String(attrs[i][1]),attr:{style:"color:#e94560;font-size:1.4em;font-weight:bold"}});}
```

```dataviewjs
var d = dv.current();
var caps = d.capacidades || [];
var nivelNome = ["—","Aprendiz","Avancado","Expert"];
var nivelCor  = ["#333","#2e75b6","#f4a233","#2ecc71"];
var nivelBonus= ["+0","+5","+10","+15"];
var wrap = dv.el("div","",{attr:{style:"font-family:Arial;margin-top:8px"}});
wrap.createEl("div",{text:"CAPACIDADES",attr:{style:"color:#c9a84c;font-size:.75em;font-weight:bold;letter-spacing:2px;border-bottom:2px solid #c9a84c;padding-bottom:5px;margin-bottom:14px"}});
var grid = wrap.createEl("div",{attr:{style:"display:grid;grid-template-columns:repeat(2,1fr);gap:6px"}});
for(var i=0;i<caps.length;i++){
  var cap=caps[i],nv=Math.min(3,cap.nivel||0);
  var row=grid.createEl("div",{attr:{style:"background:#1a1a2e;border-radius:4px;padding:8px 12px;display:flex;justify-content:space-between;align-items:center"}});
  row.createEl("span",{text:cap.nome||"?",attr:{style:"color:#ccc;font-size:.85em"}});
  var right=row.createEl("div",{attr:{style:"display:flex;align-items:center;gap:5px"}});
  right.createEl("span",{text:nivelNome[nv],attr:{style:"background:"+nivelCor[nv]+";color:#000;font-size:.62em;font-weight:bold;padding:1px 5px;border-radius:3px"}});
  right.createEl("span",{text:nivelBonus[nv],attr:{style:"color:#fff;font-size:.82em;font-weight:bold"}});
}
```

```dataviewjs
var d = dv.current();
var habs = d.habilidades || [];
function corTipo(t){t=(t||"").toLowerCase();if(t.indexOf("trilha")>=0)return"#e94560";if(t.indexOf("manifestac")>=0)return"#ff6b00";if(t.indexOf("alma")>=0)return"#f4a233";if(t.indexOf("tecnica")>=0)return"#2e75b6";return"#888";}
var wrap=dv.el("div","",{attr:{style:"font-family:Arial;margin-top:8px"}});
wrap.createEl("div",{text:"HABILIDADES",attr:{style:"color:#c9a84c;font-size:.75em;font-weight:bold;letter-spacing:2px;border-bottom:2px solid #c9a84c;padding-bottom:5px;margin-bottom:14px"}});
for(var i=0;i<habs.length;i++){
  var h=habs[i],cor=corTipo(h.tipo);
  var isMani=(h.tipo||"").toLowerCase().indexOf("manifestac")>=0;
  if(isMani)wrap.createEl("div",{text:"MANIFESTACAO — RESTRICAO NARRATIVA",attr:{style:"background:#ff6b00;color:#000;font-weight:bold;font-size:.7em;text-align:center;padding:3px;letter-spacing:1px;border-radius:4px 4px 0 0"}});
  var card=wrap.createEl("div",{attr:{style:"border:1px solid #333;border-radius:"+(isMani?"0 0 4px 4px":"4px")+";margin-bottom:10px;overflow:hidden"}});
  var header=card.createEl("div",{attr:{style:"background:#111;padding:9px 14px;display:flex;justify-content:space-between;align-items:center"}});
  header.createEl("span",{text:h.nome||"?",attr:{style:"font-weight:bold;color:#fff"}});
  header.createEl("span",{text:(h.tipo||"").toUpperCase(),attr:{style:"font-size:.65em;font-weight:bold;padding:2px 7px;border-radius:3px;color:#fff;background:"+cor}});
  var body=card.createEl("div",{attr:{style:"display:grid;grid-template-columns:80px 1fr"}});
  var campos=[["GATILHO",h.gatilho],["EFEITO",h.efeito],["CUSTO",h.custo],["LIMITE",h.limite]];
  for(var j=0;j<campos.length;j++){
    var isLast=j===campos.length-1;
    var border=isLast?"":"border-bottom:1px solid #2a2a4a";
    body.createEl("div",{text:campos[j][0],attr:{style:"background:#1e2240;color:#aac;font-size:.65em;font-weight:bold;padding:7px 9px;"+border}});
    body.createEl("div",{text:campos[j][1]||"?",attr:{style:"background:#1a1a2a;color:#ddd;font-size:.82em;padding:7px 11px;"+(isLast?"":"border-bottom:1px solid #222")}});
  }
}
```

```dataviewjs
var d = dv.current();
var equips = d.equipamentos || [];
function corEquip(t){t=(t||"").toLowerCase();if(t.indexOf("arma")>=0)return"#e94560";if(t.indexOf("armadura")>=0)return"#2e75b6";if(t.indexOf("reliquia")>=0)return"#ff6b00";return"#888";}
var wrap=dv.el("div","",{attr:{style:"font-family:Arial;margin-top:8px"}});
wrap.createEl("div",{text:"EQUIPAMENTOS",attr:{style:"color:#c9a84c;font-size:.75em;font-weight:bold;letter-spacing:2px;border-bottom:2px solid #c9a84c;padding-bottom:5px;margin-bottom:14px"}});
for(var i=0;i<equips.length;i++){
  var eq=equips[i],cor=corEquip(eq.tipo);
  var card=wrap.createEl("div",{attr:{style:"border:1px solid #333;border-radius:4px;margin-bottom:8px;overflow:hidden"}});
  var header=card.createEl("div",{attr:{style:"background:#111;padding:8px 14px;display:flex;justify-content:space-between;align-items:center"}});
  header.createEl("span",{text:eq.nome||"?",attr:{style:"font-weight:bold;color:#fff;font-size:.9em"}});
  header.createEl("span",{text:(eq.tipo||"").toUpperCase(),attr:{style:"font-size:.65em;font-weight:bold;padding:2px 7px;border-radius:3px;color:#fff;background:"+cor}});
  if(eq.desc) card.createEl("div",{text:eq.desc,attr:{style:"background:#1a1a2a;color:#ddd;font-size:.82em;padding:7px 14px"}});
}
if(equips.length===0) wrap.createEl("p",{text:"Nenhum equipamento registrado.",attr:{style:"color:#555;font-size:.85em;font-style:italic"}});
if(d.notas){
  var notasWrap=wrap.createEl("div",{attr:{style:"margin-top:16px"}});
  notasWrap.createEl("div",{text:"NOTAS PESSOAIS",attr:{style:"color:#c9a84c;font-size:.75em;font-weight:bold;letter-spacing:2px;border-bottom:2px solid #c9a84c;padding-bottom:5px;margin-bottom:10px"}});
  notasWrap.createEl("div",{text:d.notas,attr:{style:"background:#1a1500;border-left:4px solid #c9a84c;padding:10px 14px;font-size:.88em;color:#ddd;border-radius:0 4px 4px 0"}});
}
```
