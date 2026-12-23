# Fluxo de desenvolvimento

## Descoberta em leitura

Confira o repositório, branch de destino, central, colunas, convenções de tarefas e documentação. Procure a implementação real das referências citadas. Compare o pedido com entregas em andamento ou concluídas. Liste caminhos e símbolos apenas se conferidos. Em projetos com diferentes papéis, diga quem vê, modifica e recebe cada informação.

Uma filha passa por planejamento, implementação, revisão, avaliação humana do resultado, PR e integração conforme a central. O contexto da conversa pode se perder entre agentes. Registre no corpo da filha tudo que determina seu aceite. O índice na raiz serve à navegação.

## Cadastro com permissão

1. Descubra o catálogo na sessão. Exemplos de operações a conferir: `get_task_options`, `list_tasks`, `get_task`, `get_issue_dependencies`. Resolva projeto, colunas e vínculos por dados atuais. Confira inclusive itens arquivados e títulos parecidos antes de criar. Verifique qual coluna aciona a central: uma tarefa pode começar imediatamente ao entrar nela.
2. Prefira ferramentas nativas de épicos quando disponíveis. Verifique quais objetos elas criam por consequência. Não duplique colunas, tarefas, issues ou relações. Em conversões, apresente candidatos com origem e conflitos, inclusive filhas que já saíram da coluna. Preserve histórico, identificadores e mesas; só converta após autorização.
3. Sem cadastro nativo, use a coluna dedicada confirmada e uma tarefa de acompanhamento com aviso explícito de que nunca entra na fila. Se faltar uma operação necessária, entregue o material preparado e identifique o bloqueio. Uma coluna segura alternativa requer concordância. Nunca substitua a API por escrita direta no banco.
4. Cadastre raiz e filhas na ordem aprovada. Confira a resposta de cada criação e mantenha a correspondência entre etapa, ID, código, repositório e issue. Se `create_task` já abrir a issue, use essa issue. Defina prioridade e fluxo combinados; se o fluxo só puder ser editado depois, use `update_task` antes de qualquer liberação.
5. Use `get_task` para confirmar cada ID. Para links, use o código como texto e a URL da tarefa na instância confirmada (`/tarefas/<id>`). Relacione a issue separadamente. Atualize o índice e os links cruzados a partir dos textos completos preparados. Nunca regrave conteúdo a partir de uma resposta truncada.
6. Se necessário e disponível, `add_sub_issue` associa a filha à raiz e `add_issue_dependency` registra a dependente como bloqueada pelo pré-requisito. Inspecione primeiro os vínculos existentes. Não substitua o pai de outra série sem decisão. Se a ferramenta nativa já sincroniza, apenas confira o resultado. Registre divergências e dados incompletos.
7. Em timeout, conflito ou resposta ambígua, consulte Opex e GitHub antes de tentar novamente. Uma gravação parcial pode ter criado a issue ou a tarefa. Não repita em lote, não exclua registros automaticamente e não afirme sucesso de uma escrita sem confirmação.

## Limites entre ações

- Planejar, cadastrar, liberar a fila, autorizar execução automática e publicar resultados são decisões distintas. Respeite o escopo explicitamente autorizado.
- A raiz nunca ocupa mesa. Antes de iniciar uma filha autorizada, verifique dependências, branch, fila, mesa já existente e capacidade. Remover uma tarefa da fila não interrompe uma mesa já aberta.
- Uma análise de uso não depende de worktree, revisão de código, triagem ou PR. Só mudanças concretas aprovadas entram como novas filhas.
