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
sta_atual: 38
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
    efeito: A cada ponto extra alocado no atributo de força, o dano de golpes físicos aumentam um dado a mais
    custo: +1 dado em todos os testes de ataque por 2 rodadas.
    limite: Uma vez por combate. Não acumula com Limiar Ativo.
equipamentos:
  - nome: Atadura de Combate
    tipo: Item
    desc: Ataduras parcialmente sujas e com gotas de sangue, utilizadas para amenizar calos nas mãos em lutas
  - nome: "Garrafa de Saquê usada"
    tipo: "Miscelâneo"
    desc: "Uma garrafa de lacre ja violado e com metade ja vazia, o dono provavelmente ama beber"
notas: ""
---

```dataviewjs
var d=dv.current(),file=dv.current().file;
var me=app.plugins.plugins["metaedit"],api=me?me.api:null;
var racas={"hibrido":{hp_base:11,hp_niv:2,hp_5niv:2,sta_base:20,sta_niv:2,sta_5niv:5,def_base:13},"humano":{hp_base:12,hp_niv:1,hp_5niv:2,sta_base:17,sta_niv:2,sta_5niv:3,def_base:12},"demonio":{hp_base:17,hp_niv:1,hp_5niv:4,sta_base:15,sta_niv:1,sta_5niv:2,def_base:11},"vampiro":{hp_base:16,hp_niv:1,hp_5niv:2,sta_base:16,sta_niv:2,sta_5niv:3,def_base:14},"marionete":{hp_base:9,hp_niv:0,hp_5niv:1,sta_base:18,sta_niv:2,sta_5niv:3,def_base:16}};
var classes={"lutador":{hp_base:4,hp_niv:1,sta_base:1,sta_niv:3},"combatente":{hp_base:2,hp_niv:3,sta_base:1,sta_niv:1},"espadachim":{hp_base:1,hp_niv:2,sta_base:3,sta_niv:1},"atirador":{hp_base:0,hp_niv:1,sta_base:1,sta_niv:2},"suporte":{hp_base:3,hp_niv:2,sta_base:0,sta_niv:1}};
var n=d.nivel||1,cor=d.corpo||0,agi=d.agilidade||0;
var r=racas[(d.raca||"").toLowerCase()],c=classes[(d.classe||"").toLowerCase()];
var hm,sm,def,pm=(d.pa_base||25)+(d.pa_bonus||0);
if(r&&c){var p5=Math.floor(n/5);hm=(r.hp_base+c.hp_base)+(r.hp_niv*n)+(r.hp_5niv*p5)+(c.hp_niv*n)+(cor>0?cor*2:-2);sm=(r.sta_base+c.sta_base)+(r.sta_niv*n)+(r.sta_5niv*p5)+(c.sta_niv*n)+(cor>0?cor*5:-5);def=r.def_base+(agi>0?agi:-1);}else{hm=100;sm=100;def="?";}
var ha=d.hp_atual||0,sa=d.sta_atual||0,pa=d.pa_atual||0;
function pct(a,m){return Math.min(100,Math.round((a/m)*100));}
function barC(p){return p>60?"#2ecc71":p>30?"#f4a233":"#e94560";}
function eC(e){e=(e||"").toLowerCase();if(e.indexOf("normal")>=0)return"#2ecc71";if(e.indexOf("machucado")>=0||e.indexOf("cansado")>=0)return"#f4a233";return"#e94560";}
function almaC(a){a=(a||"").toLowerCase();if(a.indexOf("desperta")>=0)return"#f4a233";if(a.indexOf("ruptura")>=0)return"#ff6b00";return"#2e75b6";}
var estado=d.estado||"Normal",alma=d.status_alma||"Hibernando";
var wrap=dv.el("div","",{attr:{style:"font-family:Arial;max-width:860px"}});
var head=wrap.createEl("div",{attr:{style:"background:#0d0d0d;padding:20px 24px 16px;border-radius:6px 6px 0 0"}});
head.createEl("div",{text:d.nome||"Personagem",attr:{style:"font-size:2em;font-weight:bold;color:#fff;margin:0 0 4px"}});
if(d.titulo)head.createEl("div",{text:d.titulo,attr:{style:"font-size:.9em;color:#c9a84c;font-style:italic;margin:0 0 10px"}});
var badges=head.createEl("div",{attr:{style:"display:flex;flex-wrap:wrap;gap:8px;margin-top:8px"}});
var bs="font-size:.75em;padding:3px 10px;border-radius:3px;color:#fff;background:#16213e";
if(d.raca)badges.createEl("span",{text:d.raca,attr:{style:bs}});
if(d.classe)badges.createEl("span",{text:d.classe,attr:{style:bs}});
if(d.trilha)badges.createEl("span",{text:d.trilha,attr:{style:"font-size:.75em;padding:3px 10px;border-radius:3px;color:#2ecc71;background:#1a2e1a"}});
badges.createEl("span",{text:"Nv "+n,attr:{style:"font-size:.75em;padding:3px 10px;border-radius:3px;color:#c9a84c;background:#16213e"}});
badges.createEl("span",{text:"XP "+(d.xp||0),attr:{style:"font-size:.75em;padding:3px 10px;border-radius:3px;color:#888;background:#16213e"}});
badges.createEl("span",{text:estado,attr:{style:"font-size:.75em;padding:3px 10px;border-radius:3px;color:#000;font-weight:bold;background:"+eC(estado)}});
badges.createEl("span",{text:"Alma: "+alma,attr:{style:"font-size:.75em;padding:3px 10px;border-radius:3px;color:#000;font-weight:bold;background:"+almaC(alma)}});
var rec=wrap.createEl("div",{attr:{style:"background:#111;padding:16px 24px"}});
rec.createEl("div",{text:"RECURSOS ATUAIS",attr:{style:"color:#c9a84c;font-size:.65em;font-weight:bold;letter-spacing:2px;margin-bottom:14px"}});
function makeBar(parent,label,atual,maximo,campo,barCor){
  var row=parent.createEl("div",{attr:{style:"margin-bottom:14px"}});
  var top=row.createEl("div",{attr:{style:"display:flex;justify-content:space-between;align-items:center;margin-bottom:6px"}});
  top.createEl("span",{text:label,attr:{style:"color:#fff;font-size:.9em;font-weight:bold"}});
  var ctrl=top.createEl("div",{attr:{style:"display:flex;align-items:center;gap:8px"}});
  var bm=ctrl.createEl("button",{text:"−",attr:{style:"background:#2a0a0a;color:#e94560;border:1px solid #e94560;border-radius:4px;width:28px;height:28px;font-size:1.1em;cursor:pointer;font-weight:bold"}});
  ctrl.createEl("span",{text:atual+" / "+maximo,attr:{style:"color:#fff;font-size:.9em;min-width:70px;text-align:center"}});
  var bp=ctrl.createEl("button",{text:"+",attr:{style:"background:#0a2a0a;color:#2ecc71;border:1px solid #2ecc71;border-radius:4px;width:28px;height:28px;font-size:1.1em;cursor:pointer;font-weight:bold"}});
  var bg=row.createEl("div",{attr:{style:"background:#222;border-radius:4px;height:8px;overflow:hidden"}});
  bg.createEl("div",{attr:{style:"background:"+barCor+";height:100%;width:"+pct(atual,maximo)+"%"}});
  if(api){bp.addEventListener("click",async function(){await api.update(campo,Math.min(maximo,(d[campo]||0)+1),file.path);});bm.addEventListener("click",async function(){await api.update(campo,Math.max(0,(d[campo]||0)-1),file.path);});}else{bp.style.opacity="0.4";bm.style.opacity="0.4";}
}
makeBar(rec,"HP",ha,hm,"hp_atual",barC(pct(ha,hm)));
makeBar(rec,"STA",sa,sm,"sta_atual",barC(pct(sa,sm)));
makeBar(rec,"PA",pa,pm,"pa_atual","#f4a233");
var sw=wrap.createEl("div",{attr:{style:"background:#0d0d0d;padding:14px 24px"}});
var sg=sw.createEl("div",{attr:{style:"display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin-bottom:10px"}});
function mStat(p,l,v){var b=p.createEl("div",{attr:{style:"text-align:center;background:#111;border-radius:4px;padding:10px 4px"}});b.createEl("div",{text:l,attr:{style:"color:#888;font-size:.6em;font-weight:bold;letter-spacing:1px"}});b.createEl("div",{text:String(v),attr:{style:"color:#fff;font-size:1.4em;font-weight:bold"}});}
mStat(sg,"HP MAX",hm);mStat(sg,"STA MAX",sm);mStat(sg,"DEF",def);mStat(sg,"PA MAX",pm);
var ag=sw.createEl("div",{attr:{style:"display:grid;grid-template-columns:repeat(5,1fr);gap:6px"}});
var attrs=[["FORCA",d.forca||0],["AGILIDADE",d.agilidade||0],["CORPO",d.corpo||0],["INTELECTO",d.intelecto||0],["ALMA",d.alma||0]];
for(var i=0;i<attrs.length;i++){var ab=ag.createEl("div",{attr:{style:"background:#1a1a2e;border-radius:4px;padding:8px 4px;text-align:center"}});ab.createEl("div",{text:attrs[i][0],attr:{style:"color:#888;font-size:.6em;font-weight:bold"}});ab.createEl("div",{text:String(attrs[i][1]),attr:{style:"color:#e94560;font-size:1.4em;font-weight:bold"}});}
var rw=wrap.createEl("div",{attr:{style:"background:#111;padding:14px 24px;margin-top:1px"}});
rw.createEl("div",{text:"RESISTENCIAS",attr:{style:"color:#c9a84c;font-size:.65em;font-weight:bold;letter-spacing:2px;margin-bottom:12px"}});
var rg=rw.createEl("div",{attr:{style:"display:grid;grid-template-columns:repeat(5,1fr);gap:6px"}});
var res=[["CORTE",d.res_corte||0],["PERFURACAO",d.res_perfuracao||0],["IMPACTO",d.res_impacto||0],["BALISTICA",d.res_balistica||0],["ALMICA",d.res_almica||0]];
for(var j=0;j<res.length;j++){var rb=rg.createEl("div",{attr:{style:"background:#1a1a2e;border-radius:4px;padding:8px 4px;text-align:center"}});rb.createEl("div",{text:res[j][0],attr:{style:"color:#888;font-size:.6em;font-weight:bold"}});rb.createEl("div",{text:"+"+res[j][1],attr:{style:"color:#2e75b6;font-size:1.4em;font-weight:bold"}});}
```

```dataviewjs
var d=dv.current(),file=dv.current().file;
var me=app.plugins.plugins["metaedit"],api=me?me.api:null;
var wrap=dv.el("div","",{attr:{style:"font-family:Arial;margin-top:8px"}});
if(d.personalidade){
  wrap.createEl("div",{text:"PERSONALIDADE",attr:{style:"color:#c9a84c;font-size:.75em;font-weight:bold;letter-spacing:2px;border-bottom:2px solid #c9a84c;padding-bottom:5px;margin-bottom:12px"}});
  wrap.createEl("div",{text:d.personalidade,attr:{style:"background:#1a1a2e;border-left:4px solid #c9a84c;padding:12px 16px;font-size:.88em;color:#ddd;border-radius:0 4px 4px 0;margin-bottom:20px;line-height:1.6"}});
}
if(d.backstory){
  wrap.createEl("div",{text:"BACKSTORY",attr:{style:"color:#c9a84c;font-size:.75em;font-weight:bold;letter-spacing:2px;border-bottom:2px solid #c9a84c;padding-bottom:5px;margin-bottom:12px"}});
  wrap.createEl("div",{text:d.backstory,attr:{style:"background:#0d0d0d;border:1px solid #333;padding:14px 18px;font-size:.88em;color:#ccc;border-radius:4px;margin-bottom:20px;line-height:1.8"}});
}
var stacks=d.stacks||[];
if(stacks.length>0&&stacks[0].nome){
  wrap.createEl("div",{text:"STACKS",attr:{style:"color:#c9a84c;font-size:.75em;font-weight:bold;letter-spacing:2px;border-bottom:2px solid #c9a84c;padding-bottom:5px;margin-bottom:12px"}});
  for(var i=0;i<stacks.length;i++){
    var st=stacks[i];
    if(!st.nome)continue;
    var atual=st.atual||0,max=st.max||5;
    var card=wrap.createEl("div",{attr:{style:"background:#1a1a2e;border-radius:4px;padding:12px 16px;margin-bottom:8px"}});
    var top=card.createEl("div",{attr:{style:"display:flex;justify-content:space-between;align-items:center;margin-bottom:10px"}});
    top.createEl("span",{text:st.nome,attr:{style:"color:#fff;font-weight:bold;font-size:.95em"}});
    var ctrl=top.createEl("div",{attr:{style:"display:flex;align-items:center;gap:8px"}});
    var bm=ctrl.createEl("button",{text:"−",attr:{style:"background:#2a0a0a;color:#e94560;border:1px solid #e94560;border-radius:4px;width:28px;height:28px;font-size:1.1em;cursor:pointer;font-weight:bold"}});
    ctrl.createEl("span",{text:atual+" / "+max,attr:{style:"color:#fff;font-size:.9em;min-width:50px;text-align:center"}});
    var bp=ctrl.createEl("button",{text:"+",attr:{style:"background:#0a2a0a;color:#2ecc71;border:1px solid #2ecc71;border-radius:4px;width:28px;height:28px;font-size:1.1em;cursor:pointer;font-weight:bold"}});
    var dots=card.createEl("div",{attr:{style:"display:flex;gap:5px"}});
    for(var j=0;j<max;j++){dots.createEl("div",{attr:{style:"width:18px;height:18px;border-radius:50%;background:"+(j<atual?"#f4a233":"#333")+";border:1px solid "+(j<atual?"#f4a233":"#555")}});}
    if(api){
      (function(idx,cur,mx){
        bp.addEventListener("click",async function(){
          var stks=d.stacks||[];
          stks[idx].atual=Math.min(mx,(stks[idx].atual||0)+1);
          await api.update("stacks",stks,file.path);
        });
        bm.addEventListener("click",async function(){
          var stks=d.stacks||[];
          stks[idx].atual=Math.max(0,(stks[idx].atual||0)-1);
          await api.update("stacks",stks,file.path);
        });
      })(i,atual,max);
    }else{bp.style.opacity="0.4";bm.style.opacity="0.4";}
  }
}
```

```dataviewjs
var d=dv.current();
var caps=d.capacidades||[];
var nn=["—","Aprendiz","Avancado","Expert"];
var nc=["#333","#2e75b6","#f4a233","#2ecc71"];
var nb=["+0","+5","+10","+15"];
var wrap=dv.el("div","",{attr:{style:"font-family:Arial;margin-top:8px"}});
wrap.createEl("div",{text:"CAPACIDADES",attr:{style:"color:#c9a84c;font-size:.75em;font-weight:bold;letter-spacing:2px;border-bottom:2px solid #c9a84c;padding-bottom:5px;margin-bottom:14px"}});
var grid=wrap.createEl("div",{attr:{style:"display:grid;grid-template-columns:repeat(2,1fr);gap:6px"}});
for(var i=0;i<caps.length;i++){
  var cap=caps[i],nv=Math.min(3,cap.nivel||0);
  var row=grid.createEl("div",{attr:{style:"background:#1a1a2e;border-radius:4px;padding:8px 12px;display:flex;justify-content:space-between;align-items:center"}});
  row.createEl("span",{text:cap.nome||"?",attr:{style:"color:#ccc;font-size:.85em"}});
  var right=row.createEl("div",{attr:{style:"display:flex;align-items:center;gap:5px"}});
  right.createEl("span",{text:nn[nv],attr:{style:"background:"+nc[nv]+";color:#000;font-size:.62em;font-weight:bold;padding:1px 5px;border-radius:3px"}});
  right.createEl("span",{text:nb[nv],attr:{style:"color:#fff;font-size:.82em;font-weight:bold"}});
}
var th=d.trilha_habilidades||[];
if(th.length>0&&th[0].nome){
  wrap.createEl("div",{text:"TRILHA — "+(d.trilha||"").toUpperCase(),attr:{style:"color:#c9a84c;font-size:.75em;font-weight:bold;letter-spacing:2px;border-bottom:2px solid #c9a84c;padding-bottom:5px;margin:20px 0 14px"}});
  for(var j=0;j<th.length;j++){
    var hab=th[j];
    if(!hab.nome)continue;
    var desbloqueada=hab.desbloqueada!==false;
    var card=wrap.createEl("div",{attr:{style:"border:1px solid "+(desbloqueada?"#2ecc71":"#333")+";border-radius:4px;margin-bottom:8px;overflow:hidden;opacity:"+(desbloqueada?"1":"0.45")}});
    var hh=card.createEl("div",{attr:{style:"background:"+(desbloqueada?"#0a2a0a":"#111")+";padding:8px 14px;display:flex;justify-content:space-between;align-items:center"}});
    hh.createEl("span",{text:hab.nome,attr:{style:"font-weight:bold;color:#fff;font-size:.9em"}});
    hh.createEl("span",{text:desbloqueada?"DESBLOQUEADA":"BLOQUEADA",attr:{style:"font-size:.62em;font-weight:bold;padding:2px 7px;border-radius:3px;color:#000;background:"+(desbloqueada?"#2ecc71":"#555")}});
    if(hab.desc)card.createEl("div",{text:hab.desc,attr:{style:"background:#1a1a2a;color:#ddd;font-size:.82em;padding:7px 14px"}});
  }
}
var habs=d.habilidades||[];
function corTipo(t){t=(t||"").toLowerCase();if(t.indexOf("trilha")>=0)return"#e94560";if(t.indexOf("manifestac")>=0)return"#ff6b00";if(t.indexOf("alma")>=0)return"#f4a233";if(t.indexOf("tecnica")>=0)return"#2e75b6";return"#888";}
if(habs.length>0&&habs[0].nome){
  wrap.createEl("div",{text:"HABILIDADES",attr:{style:"color:#c9a84c;font-size:.75em;font-weight:bold;letter-spacing:2px;border-bottom:2px solid #c9a84c;padding-bottom:5px;margin:20px 0 14px"}});
  for(var k=0;k<habs.length;k++){
    var h=habs[k],cor=corTipo(h.tipo);
    var isMani=(h.tipo||"").toLowerCase().indexOf("manifestac")>=0;
    if(isMani)wrap.createEl("div",{text:"MANIFESTACAO — RESTRICAO NARRATIVA",attr:{style:"background:#ff6b00;color:#000;font-weight:bold;font-size:.7em;text-align:center;padding:3px;letter-spacing:1px;border-radius:4px 4px 0 0"}});
    var hcard=wrap.createEl("div",{attr:{style:"border:1px solid #333;border-radius:"+(isMani?"0 0 4px 4px":"4px")+";margin-bottom:10px;overflow:hidden"}});
    var hhead=hcard.createEl("div",{attr:{style:"background:#111;padding:9px 14px;display:flex;justify-content:space-between;align-items:center"}});
    hhead.createEl("span",{text:h.nome||"?",attr:{style:"font-weight:bold;color:#fff"}});
    hhead.createEl("span",{text:(h.tipo||"").toUpperCase(),attr:{style:"font-size:.65em;font-weight:bold;padding:2px 7px;border-radius:3px;color:#fff;background:"+cor}});
    var hbody=hcard.createEl("div",{attr:{style:"display:grid;grid-template-columns:80px 1fr"}});
    var campos=[["GATILHO",h.gatilho],["EFEITO",h.efeito],["CUSTO",h.custo],["LIMITE",h.limite]];
    for(var m=0;m<campos.length;m++){
      var isLast=m===campos.length-1;
      hbody.createEl("div",{text:campos[m][0],attr:{style:"background:#1e2240;color:#aac;font-size:.65em;font-weight:bold;padding:7px 9px;"+(isLast?"":"border-bottom:1px solid #2a2a4a")}});
      hbody.createEl("div",{text:campos[m][1]||"?",attr:{style:"background:#1a1a2a;color:#ddd;font-size:.82em;padding:7px 11px;"+(isLast?"":"border-bottom:1px solid #222")}});
    }
  }
}
var equips=d.equipamentos||[];
function corEquip(t){t=(t||"").toLowerCase();if(t.indexOf("arma")>=0)return"#e94560";if(t.indexOf("armadura")>=0)return"#2e75b6";if(t.indexOf("reliquia")>=0)return"#ff6b00";return"#888";}
if(equips.length>0&&equips[0].nome){
  wrap.createEl("div",{text:"EQUIPAMENTOS",attr:{style:"color:#c9a84c;font-size:.75em;font-weight:bold;letter-spacing:2px;border-bottom:2px solid #c9a84c;padding-bottom:5px;margin:20px 0 14px"}});
  for(var e=0;e<equips.length;e++){
    var eq=equips[e],ec=corEquip(eq.tipo);
    var ecard=wrap.createEl("div",{attr:{style:"border:1px solid #333;border-radius:4px;margin-bottom:8px;overflow:hidden"}});
    var eh=ecard.createEl("div",{attr:{style:"background:#111;padding:8px 14px;display:flex;justify-content:space-between;align-items:center"}});
    eh.createEl("span",{text:eq.nome||"?",attr:{style:"font-weight:bold;color:#fff;font-size:.9em"}});
    eh.createEl("span",{text:(eq.tipo||"").toUpperCase(),attr:{style:"font-size:.65em;font-weight:bold;padding:2px 7px;border-radius:3px;color:#fff;background:"+ec}});
    if(eq.desc)ecard.createEl("div",{text:eq.desc,attr:{style:"background:#1a1a2a;color:#ddd;font-size:.82em;padding:7px 14px"}});
  }
}
if(d.notas){
  wrap.createEl("div",{text:"NOTAS PESSOAIS",attr:{style:"color:#c9a84c;font-size:.75em;font-weight:bold;letter-spacing:2px;border-bottom:2px solid #c9a84c;padding-bottom:5px;margin:20px 0 10px"}});
  wrap.createEl("div",{text:d.notas,attr:{style:"background:#1a1500;border-left:4px solid #c9a84c;padding:10px 14px;font-size:.88em;color:#ddd;border-radius:0 4px 4px 0"}});
}
```