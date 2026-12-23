# Dependências e paralelismo

1. Desenhe `A → B` se B precisa de um resultado concreto de A. Pergunte: “Com as demais entregas prontas, o que impede concluir B hoje sem A?” Se faltar motivo, remova a seta. Ordem editorial, afinidade e prioridade são informações diferentes.
2. Registre o motivo na dependente. Separe filiação da relação de bloqueio: a raiz organiza, nunca bloqueia as filhas. Identifique dependências externas com projeto, issue e critério de liberação.
3. Rejeite autorreferência, duplicação e ciclos. Para um ciclo, encontre a menor experiência completa que estabelece o contrato necessário às duas partes. Em `A → B → C`, omita `A → C` quando o caminho existente já expressar todo o requisito.
4. Monte as ondas retirando, por rodada, os nós sem pré-requisitos restantes. Se sobrarem nós internos e nenhum elegível, revise os ciclos. Marque bloqueios externos desconhecidos em separado. Confira o grafo contra a tabela.
5. Para candidatas a trabalho paralelo, verifique contratos, dados compartilhados, migrações e arquivos concorrentes. Combine o contrato na primeira entrega que o usa. Conflito provável de edição pode exigir escalonamento, sem criar dependência de produto fictícia.
6. As ondas ajudam a planejar. Uma sucessora fica elegível assim que seus próprios pré-requisitos forem incorporados, mesmo que outro ramo da onda ainda esteja aberto. Elegibilidade não concede autorização de início.

## Liberação de desenvolvimento

Confira o PR da entrega e o merge na branch de destino da respectiva central, inclusive para outros repositórios. Coluna de conclusão, issue fechada, simples menção no texto do PR ou PR encerrado sem merge são evidências insuficientes por si sós. Com dados incompletos ou cancelamento, explicite o impedimento e aguarde decisão. Respeite qualquer fluxo específico aprovado pelo dono.

## Análises e novas entregas

No desenho, diferencie setas de análise das dependências de código. Uma análise pode originar várias propostas independentes. Mostre-as lado a lado após a análise de origem. Se uma correção precisar tecnicamente de outra, registre o bloqueio real. Não invente uma issue para representar o relatório. Na ausência de vínculo nativo de análise, use a referência do relatório na descrição da proposta aprovada.
