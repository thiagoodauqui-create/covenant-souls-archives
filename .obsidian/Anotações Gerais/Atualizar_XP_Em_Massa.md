<%*
// ============================================
// ATUALIZAR XP DE TODOS OS JOGADORES
// Covenant Souls — Script Templater
// ============================================

const pasta = "Fichas de Jogadores";
const quantidade = await tp.system.prompt("Quantos XP adicionar a todos?", "0");
const xpGanho = parseInt(quantidade);

if (isNaN(xpGanho) || xpGanho < 0) {
    new Notice("❌ Valor inválido. Digite um número positivo.");
    return;
}

const arquivos = app.vault.getMarkdownFiles().filter(f => f.path.startsWith(pasta) && !f.name.includes("TEMPLATE") && !f.name.includes("Template"));

if (arquivos.length === 0) {
    new Notice("❌ Nenhuma ficha encontrada na pasta: " + pasta);
    return;
}

let atualizados = [];

for (const arquivo of arquivos) {
    const conteudo = await app.vault.read(arquivo);
    const cache = app.metadataCache.getFileCache(arquivo);
    const fm = cache?.frontmatter;

    if (!fm || fm.xp === undefined || fm.nivel === undefined) continue;

    const xpAtual = parseInt(fm.xp) || 0;
    const novoXp = xpAtual + xpGanho;

    const novoConteudo = conteudo.replace(
        /^xp:\s*\d+/m,
        `xp: ${novoXp}`
    );

    await app.vault.modify(arquivo, novoConteudo);
    atualizados.push(`✅ ${arquivo.basename}: ${xpAtual} → ${novoXp} XP`);
}

const resumo = atualizados.length > 0
    ? `XP atualizado com sucesso!\n\n${atualizados.join("\n")}`
    : "Nenhuma ficha foi atualizada.";

new Notice(`✅ ${atualizados.length} ficha(s) atualizada(s)!`);
await tp.system.prompt("Resumo da atualização", resumo, true);
%>
