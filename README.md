# Opex Skills

Instruções reutilizáveis para agentes que trabalham com o Opex. Cada pasta contém uma skill completa, com `SKILL.md` e arquivos de apoio em Markdown.

## [planejar-epico](planejar-epico/SKILL.md)

Transforma uma ideia em entregas que uma pessoa consegue experimentar e avaliar separadamente. Organiza decisões, dependências, critérios de aceite e telemetria. Com autorização, orienta o cadastro e a conferência dos vínculos no Opex e no GitHub.

Exemplos de pedido:

- “Planeje um épico para campanhas cooperativas. Primeiro quero decidir o escopo.”
- “Revise esta divisão: quais tarefas estão pequenas demais, grandes demais ou bloqueadas sem necessidade?”
- “Cadastre a distribuição aprovada, sem iniciar as mesas.”
- “Amplie este épico sem alterar a entrega em andamento. A arquitetura da coleta ainda será decidida.”
- “Analise os dados de uso das entregas publicadas e proponha melhorias, sem criar tarefas.”

O [fluxo de evolução contínua](planejar-epico/references/evolucao-continua.md) separa a saúde do produto do andamento das mesas. Uma análise pode originar novas entregas após aprovação. O relatório permanece fora da fila, mesmo quando o Opex ainda não oferece um objeto próprio para ele.

O [guia de telemetria](planejar-epico/references/telemetria.md) orienta a reutilização de sinais, o vínculo com versões pelos deploys e a leitura de agregados pelos agentes. O Opex é o piloto; confirme os recursos disponíveis em cada projeto antes de incluí-los nas entregas.

**Origem para importação:** `nandobfer/opex-skills` ou [pasta da skill](https://github.com/nandobfer/opex-skills/tree/main/planejar-epico). Preserve a pasta completa. O Agente Opex lê a origem GitHub; no OpenCode use o importador de skills disponível ou uma pasta de skills reconhecida pelo agente.

A skill contém apenas instruções e modelos. Não instala serviços, não concede acesso ao Opex e não agenda análises. O planejamento funciona sem ferramentas de escrita. Cadastro e consulta de telemetria dependem dos acessos disponíveis na sessão.

Veja os [exemplos de divisão](planejar-epico/references/exemplos-de-epicos.md) e os [casos de verificação](VERIFICACAO.md).
