---
nome: Gin
titulo: O Maior Shinobi do Mundo
nivel_estimado: 70–85
natureza: Humano Puro
grupo: Mentores & Aliados
hp: 180
sta: 200
def: 155
forca: 4
agilidade: 5
corpo: 3
intelecto: 4
alma: 2
pa: 25
contexto: >
  Gin é 100% humano. Essa é a escolha mais importante que define quem ele é.
  Num mundo de almas despertas, híbridos e vampiros, o maior shinobi do mundo
  nunca acessou o sobrenatural — só dominou o humano até o limite. O clã e a
  guarda foram queimados vivos pelo clã rival. Gin invadiu e matou todos. Perdeu
  um braço no processo — não por arrependimento, como registro. Houve uma aprendiz
  antes de Hiro. Houve uma ruptura. Gin entende. Ainda dói.
personalidade: >
  Severo mas justo. Quieto. Fala pelo exemplo mais do que pela palavra. Quando
  fala, é direto sem crueldade. Não suaviza o que não precisa ser suavizado.
  O silêncio é informação — se Gin está quieto, preste atenção no que ele faz.
habilidades:
  - nome: Shinobi Completo
    tipo: Trilha
    gatilho: Passiva — sempre ativa
    efeito: Sem penalidades por ter um braço. Vantagem em testes de Furtividade e Agilidade.
    custo: Nenhum
    limite: Permanente
  - nome: Máxima Eficiência
    tipo: Trilha
    gatilho: Uma vez por turno
    efeito: Realiza uma ação de reação sem gastar STA.
    custo: Nenhum
    limite: 1x por turno
  - nome: Linha de Contenção
    tipo: Técnica
    gatilho: Quando um aliado sofre um ataque
    efeito: Intercepta o ataque direcionado ao aliado sem gastar turno próprio. Teste de Agilidade vs. ataque do inimigo.
    custo: 2 STA
    limite: 1x por rodada
  - nome: Leitura de Combate
    tipo: Técnica
    gatilho: Ação principal do turno, com observação prévia do oponente
    efeito: Declara qual ação o inimigo vai realizar no próximo turno. Se correto, cancela a ação automaticamente.
    custo: 3 STA
    limite: 1x por cena
  - nome: Passo Mínimo
    tipo: Técnica
    gatilho: Ação de movimento
    efeito: Deslocamento não provoca ataques de oportunidade. Pode agir logo após se reposicionar sem custo adicional.
    custo: 1 STA
    limite: Sem limite
relacoes:
  - personagem: Hiro Yamada Bushi
    tipo: Aprendiz atual
    desc: Gin exige muito porque respeita o potencial — e faz questão de que Hiro sinta isso mesmo quando a exigência dói.
  - personagem: Aprendiz Anterior
    tipo: Ruptura — nome a definir
    desc: Ela sofreu uma quase morte, viu brutalidade demais. Gin entende por que foi. Ainda sente o peso disso.
  - personagem: Convergência
    tipo: Aliado externo
    desc: Orbita o grupo sem pertencer formalmente a ele. Está quando importa.
arco_aparicao: Presente desde o início. Referência constante de combate e mentor central de Hiro.
dicas: "Gin fala pouco e move muito. A linha 'Agressivo. Previsível. Tente de novo.' captura o tom dele. O braço que falta não é fraqueza — é contexto. Gin é o único que viu o que os PJs ainda não são."
spoilers: Gin conhece o teto de cada personagem antes que eles mesmos saibam. A aprendiz anterior pode retornar como arco secundário. Sua humanidade pura num mundo sobrenatural é uma declaração — não uma limitação.
---
```dataviewjs
var d = dv.current();
var hp = d.hp || "?";
var sta = d.sta || "?";
var def = d.def || "?";
var pa = d.pa || 25;

var el = dv.el("div", "");
el.innerHTML = `
<div style='background:#0d0d0d;padding:20px;border-radius:6px;font-family:Arial'>

  <div style='display:flex;align-items:flex-start;justify-content:space-between;flex-wrap:wrap;gap:8px;margin-bottom:10px'>
    <div>
      <h1 style='color:#fff;margin:0 0 4px'>${d.nome || "NPC"}</h1>
      <p style='color:#c9a84c;margin:0;font-style:italic'>${d.titulo || ""}</p>
    </div>
    <div style='display:flex;flex-direction:column;align-items:flex-end;gap:4px'>
      ${d.grupo ? `<span style='background:#16213e;color:#aac;font-size:.72em;padding:3px 9px;border-radius:3px;font-weight:bold;letter-spacing:1px'>${d.grupo.toUpperCase()}</span>` : ""}
      ${d.nivel_estimado ? `<span style='background:#1a0a00;color:#ff6b00;font-size:.78em;padding:3px 9px;border-radius:3px'>Nível ${d.nivel_estimado}</span>` : ""}
      ${d.natureza ? `<span style='background:#111;color:#888;font-size:.72em;padding:3px 9px;border-radius:3px'>${d.natureza}</span>` : ""}
    </div>
  </div>

  <div style='display:grid;grid-template-columns:repeat(4,1fr);background:#111;margin:14px 0;border-radius:4px'>
    <div style='text-align:center;padding:12px;border-right:1px solid #333'>
      <div style='color:#c9a84c;font-size:.65em;font-weight:bold'>HP</div>
      <div style='color:#fff;font-size:1.8em;font-weight:bold'>${hp}</div>
    </div>
    <div style='text-align:center;padding:12px;border-right:1px solid #333'>
      <div style='color:#c9a84c;font-size:.65em;font-weight:bold'>STA</div>
      <div style='color:#fff;font-size:1.8em;font-weight:bold'>${sta}</div>
    </div>
    <div style='text-align:center;padding:12px;border-right:1px solid #333'>
      <div style='color:#c9a84c;font-size:.65em;font-weight:bold'>DEF</div>
      <div style='color:#fff;font-size:1.8em;font-weight:bold'>${def}</div>
    </div>
    <div style='text-align:center;padding:12px'>
      <div style='color:#c9a84c;font-size:.65em;font-weight:bold'>PA</div>
      <div style='color:#fff;font-size:1.8em;font-weight:bold'>${pa}</div>
    </div>
  </div>

  <div style='display:grid;grid-template-columns:repeat(5,1fr);gap:6px'>
    <div style='background:#1a1a2e;border-radius:4px;padding:8px;text-align:center'>
      <div style='color:#888;font-size:.6em;font-weight:bold'>FORÇA</div>
      <div style='color:#e94560;font-size:1.5em;font-weight:bold'>${d.forca || 0}</div>
    </div>
    <div style='background:#1a1a2e;border-radius:4px;padding:8px;text-align:center'>
      <div style='color:#888;font-size:.6em;font-weight:bold'>AGILIDADE</div>
      <div style='color:#e94560;font-size:1.5em;font-weight:bold'>${d.agilidade || 0}</div>
    </div>
    <div style='background:#1a1a2e;border-radius:4px;padding:8px;text-align:center'>
      <div style='color:#888;font-size:.6em;font-weight:bold'>CORPO</div>
      <div style='color:#e94560;font-size:1.5em;font-weight:bold'>${d.corpo || 0}</div>
    </div>
    <div style='background:#1a1a2e;border-radius:4px;padding:8px;text-align:center'>
      <div style='color:#888;font-size:.6em;font-weight:bold'>INTELECTO</div>
      <div style='color:#e94560;font-size:1.5em;font-weight:bold'>${d.intelecto || 0}</div>
    </div>
    <div style='background:#1a1a2e;border-radius:4px;padding:8px;text-align:center'>
      <div style='color:#888;font-size:.6em;font-weight:bold'>ALMA</div>
      <div style='color:#e94560;font-size:1.5em;font-weight:bold'>${d.alma || 0}</div>
    </div>
  </div>
  <p style='color:#555;font-size:.72em;margin:8px 0 0'>* Valores fixos — ajuste conforme o nível da campanha</p>
</div>`;
```

```dataviewjs
var d = dv.current();
var html = "<div style='font-family:Arial;margin-top:8px'>";

if (d.contexto) {
  html += "<div style='color:#c9a84c;font-size:.75em;font-weight:bold;letter-spacing:2px;border-bottom:2px solid #c9a84c;padding-bottom:5px;margin-bottom:14px'>CONTEXTO & LORE</div>";
  html += "<div style='background:#0f0f0f;border-left:4px solid #c9a84c;padding:12px 16px;border-radius:0 4px 4px 0;color:#ccc;font-size:.88em;line-height:1.7;margin-bottom:18px'>" + d.contexto + "</div>";
}

if (d.personalidade) {
  html += "<div style='color:#c9a84c;font-size:.75em;font-weight:bold;letter-spacing:2px;border-bottom:2px solid #c9a84c;padding-bottom:5px;margin-bottom:14px'>PERSONALIDADE</div>";
  html += "<div style='background:#0f0f0f;border-left:4px solid #2e75b6;padding:12px 16px;border-radius:0 4px 4px 0;color:#ccc;font-size:.88em;line-height:1.7'>" + d.personalidade + "</div>";
}

html += "</div>";
var el = dv.el("div", ""); el.innerHTML = html;
```

```dataviewjs
var d = dv.current();
var habs = d.habilidades || [];
function corTipo(t){t=(t||"").toLowerCase();if(t.indexOf("trilha")>=0)return"#e94560";if(t.indexOf("manifestac")>=0)return"#ff6b00";if(t.indexOf("alma")>=0)return"#f4a233";if(t.indexOf("tecnica")>=0||t.indexOf("técnica")>=0)return"#2e75b6";return"#888";}
var html="<div style='font-family:Arial;margin-top:8px'><div style='color:#c9a84c;font-size:.75em;font-weight:bold;letter-spacing:2px;border-bottom:2px solid #c9a84c;padding-bottom:5px;margin-bottom:14px'>HABILIDADES</div>";
for(var i=0;i<habs.length;i++){var h=habs[i];var cor=corTipo(h.tipo);html+="<div style='border:1px solid #333;border-radius:4px;margin-bottom:10px;overflow:hidden'><div style='background:#111;padding:9px 14px;display:flex;justify-content:space-between;align-items:center'><span style='font-weight:bold;color:#fff'>"+(h.nome||"—")+"</span><span style='font-size:.65em;font-weight:bold;padding:2px 7px;border-radius:3px;color:#fff;background:"+cor+"'>"+(h.tipo||"").toUpperCase()+"</span></div><div style='display:grid;grid-template-columns:80px 1fr'><div style='background:#1e2240;color:#aac;font-size:.65em;font-weight:bold;padding:7px 9px;border-bottom:1px solid #2a2a4a'>GATILHO</div><div style='background:#1a1a2a;color:#ddd;font-size:.82em;padding:7px 11px;border-bottom:1px solid #222'>"+(h.gatilho||"—")+"</div><div style='background:#1e2240;color:#aac;font-size:.65em;font-weight:bold;padding:7px 9px;border-bottom:1px solid #2a2a4a'>EFEITO</div><div style='background:#1a1a2a;color:#ddd;font-size:.82em;padding:7px 11px;border-bottom:1px solid #222'>"+(h.efeito||"—")+"</div><div style='background:#1e2240;color:#aac;font-size:.65em;font-weight:bold;padding:7px 9px;border-bottom:1px solid #2a2a4a'>CUSTO</div><div style='background:#1a1a2a;color:#ddd;font-size:.82em;padding:7px 11px;border-bottom:1px solid #222'>"+(h.custo||"—")+"</div><div style='background:#1e2240;color:#aac;font-size:.65em;font-weight:bold;padding:7px 9px'>LIMITE</div><div style='background:#1a1a2a;color:#ddd;font-size:.82em;padding:7px 11px'>"+(h.limite||"—")+"</div></div></div>";}
html+="</div>";
var el=dv.el("div","");el.innerHTML=html;
```

```dataviewjs
var d = dv.current();
var rels = d.relacoes || [];
var html = "<div style='font-family:Arial;margin-top:8px'>";
html += "<div style='color:#c9a84c;font-size:.75em;font-weight:bold;letter-spacing:2px;border-bottom:2px solid #c9a84c;padding-bottom:5px;margin-bottom:14px'>RELAÇÕES-CHAVE</div>";
html += "<table style='width:100%;border-collapse:collapse'><tr><th style='background:#16213e;color:#c9a84c;font-size:.68em;padding:7px 11px;text-align:left'>PERSONAGEM</th><th style='background:#16213e;color:#c9a84c;font-size:.68em;padding:7px 11px;text-align:left'>RELAÇÃO</th></tr>";
for(var i=0;i<rels.length;i++){var r=rels[i];var bg=i%2===0?"#1a1a2a":"#111";html+="<tr><td style='background:"+bg+";padding:7px 11px;border-bottom:1px solid #222;vertical-align:top'><span style='font-weight:bold;color:#e94560;font-size:.88em'>"+(r.personagem||"?")+"</span><br><span style='color:#666;font-size:.75em;font-style:italic'>"+(r.tipo||"")+"</span></td><td style='background:"+bg+";padding:7px 11px;border-bottom:1px solid #222;color:#ccc;font-size:.85em'>"+(r.desc||"?")+"</td></tr>";}
html += "</table>";

html += "<div style='color:#c9a84c;font-size:.75em;font-weight:bold;letter-spacing:2px;border-bottom:2px solid #c9a84c;padding-bottom:5px;margin:20px 0 14px'>NOTAS DO MESTRE</div>";
if(d.arco_aparicao) html+="<p style='color:#ccc;font-size:.88em'><strong style='color:#c9a84c'>Arco:</strong> "+d.arco_aparicao+"</p>";
if(d.dicas) html+="<div style='background:#1a1500;border-left:4px solid #c9a84c;padding:9px 13px;margin-bottom:8px;font-size:.85em;color:#ddd;border-radius:0 4px 4px 0'>&#9658; "+d.dicas+"</div>";
if(d.spoilers) html+="<div style='background:#0a0a1a;border:1px solid #c9a84c;border-radius:4px;padding:14px 18px;margin-top:8px'><div style='color:#c9a84c;font-weight:bold;font-size:.72em;letter-spacing:2px;margin-bottom:10px'>&#9888; SPOILERS DO MESTRE</div><p style='color:#aaa;font-size:.85em;margin:0;line-height:1.6'>"+d.spoilers+"</p></div>";
html += "</div>";
var el=dv.el("div","");el.innerHTML=html;
```
