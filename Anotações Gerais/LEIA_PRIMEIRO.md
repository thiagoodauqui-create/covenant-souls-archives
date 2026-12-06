# 📋 Instruções de Instalação — Covenant Souls Obsidian

---

## Arquivos desta pasta

| Arquivo | Função |
|---|---|
| `Painel_da_Campanha.md` | Dashboard com status de todos os jogadores em tempo real |
| `Atualizar_XP_Em_Massa.md` | Script que adiciona XP a todas as fichas de uma vez |

---

## Passo 1 — Instalar os plugins necessários

No Obsidian pelo PC:

1. Vá em **Configurações → Plugins da comunidade**
2. Desative o **Modo restrito**
3. Clique em **Procurar** e instale:
   - **Dataview** — para o painel funcionar
   - **Templater** — para o script de XP funcionar
   - **Better Export PDF** — para exportar fichas com JavaScript
4. Ative os três plugins após instalar

---

## Passo 2 — Configurar o Templater

1. Vá em **Configurações → Templater**
2. Em **"Template folder location"**, coloque o caminho da pasta onde você salvou o arquivo `Atualizar_XP_Em_Massa.md`
   - Exemplo: `Scripts` ou `Templates`
3. Ative **"Trigger Templater on new file creation"**

---

## Passo 3 — Adicionar os arquivos ao Vault

1. Coloque o `Painel_da_Campanha.md` na **raiz do Vault** ou numa pasta de fácil acesso
2. Coloque o `Atualizar_XP_Em_Massa.md` na pasta que você definiu no Templater

---

## Como usar o Painel

Abra o `Painel_da_Campanha.md` — ele atualiza automaticamente com os dados de todas as fichas da pasta `Fichas de Jogadores`.

> ⚠️ Se aparecer erro no Dataview, verifique se o nome da pasta está exatamente igual: `Fichas de Jogadores`

---

## Como usar o Script de XP

1. Abra qualquer nota
2. Pressione **Alt+E** (ou acesse pelo menu Templater)
3. Selecione **Atualizar_XP_Em_Massa**
4. Digite a quantidade de XP a adicionar
5. O script atualiza todas as fichas automaticamente e mostra um resumo

> ⚠️ O script ignora automaticamente o arquivo TEMPLATE.

---

## Como exportar fichas em PDF

1. Abra a ficha do jogador
2. Clique nos **três pontos (...)** no canto superior direito
3. Selecione **Better Export PDF**
4. Salve e envie no canal privado do jogador no Discord

---

*Covenant Souls — Sistema criado por Thiago Figueiredo*
