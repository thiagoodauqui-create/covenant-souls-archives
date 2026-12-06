# 📊 Painel da Campanha — Covenant Souls

---

## ⚔️ Status dos Jogadores

```dataview
TABLE WITHOUT ID
  ("**" + nome + "**") AS "Personagem",
  (raca + " · " + classe) AS "Raça / Classe",
  ("Nv " + nivel) AS "Nível",
  (xp + " XP") AS "XP",
  (hp_atual + " / " + (10 + (corpo * 2)) ) AS "HP",
  (sta_atual) AS "STA",
  (pa_atual + " / " + pa_base) AS "PA",
  estado AS "Estado",
  status_alma AS "Alma"
FROM "Fichas de Jogadores"
WHERE nome != "TEMPLATE" AND nome != null
SORT nivel DESC
```

---

## 🔥 Recursos em Jogo

```dataview
TABLE WITHOUT ID
  ("**" + nome + "**") AS "Personagem",
  (hp_atual) AS "HP Atual",
  (sta_atual) AS "STA Atual",
  (pa_atual) AS "PA Atual",
  estado AS "Estado",
  status_alma AS "Alma"
FROM "Fichas de Jogadores"
WHERE nome != "TEMPLATE" AND nome != null
SORT nome ASC
```

---

## 🧬 Atributos

```dataview
TABLE WITHOUT ID
  ("**" + nome + "**") AS "Personagem",
  forca AS "FOR",
  agilidade AS "AGI",
  corpo AS "COR",
  intelecto AS "INT",
  alma AS "ALMA"
FROM "Fichas de Jogadores"
WHERE nome != "TEMPLATE" AND nome != null
SORT nome ASC
```

---

## 📈 Progressão

```dataview
TABLE WITHOUT ID
  ("**" + nome + "**") AS "Personagem",
  nivel AS "Nível",
  xp AS "XP Total",
  trilha AS "Trilha",
  status_alma AS "Status da Alma"
FROM "Fichas de Jogadores"
WHERE nome != "TEMPLATE" AND nome != null
SORT nivel DESC
```

---

## 🛡️ Resistências

```dataview
TABLE WITHOUT ID
  ("**" + nome + "**") AS "Personagem",
  res_corte AS "Corte",
  res_perfuracao AS "Perfuração",
  res_impacto AS "Impacto",
  res_balistica AS "Balística",
  res_almica AS "Álmica"
FROM "Fichas de Jogadores"
WHERE nome != "TEMPLATE" AND nome != null
SORT nome ASC
```

---

*Atualizado automaticamente via Dataview · Covenant Souls*
