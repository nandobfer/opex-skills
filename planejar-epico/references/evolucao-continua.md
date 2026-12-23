# Ampliar um épico e acompanhar resultados

## Expansão em andamento

1. Confirme a raiz, índice, relações formais, tarefas já concluídas, mesas, fila e modo de execução. Reconcilie por ID: uma entrega continua no épico depois de sair da coluna. Se o novo escopo continua o mesmo objetivo, acrescente um ramo ao épico atual. Não crie outra raiz apenas porque o primeiro ramo começou.
2. Registre quais itens ficam intactos, quais mudam e quais são novos. Preserve as decisões, critérios e restrições das tarefas existentes. Não reescreva um plano ativo, mova uma mesa ou altere o histórico de uma entrega por causa do novo total. Use a raiz como índice atualizado; explique nela qualquer numeração histórica preservada.
3. Para uma decisão de arquitetura pendente, descreva o resultado observável, riscos, perguntas de telemetria e limites operacionais. Indique quais detalhes faltam definir e quais entregas independentes podem prosseguir. Não assuma fornecedor, biblioteca, banco, transporte, topologia, credenciais ou implantação.
4. Um ramo sem dependências de código pode aguardar decisão do dono. Preserve a pendência no índice e nas filhas afetadas. Diferencie aviso textual de trava efetiva. Se o modo automático puder iniciar uma tarefa nova, confirme um mecanismo seguro de retenção antes de cadastrá-la. Sem essa garantia, entregue os textos e sinalize o impedimento. Não invente uma issue bloqueadora.
5. Depois da decisão, atualize os itens afetados com a escolha e sua justificativa, remova apenas as pendências resolvidas e confira novamente vínculos, condições de início e instruções reutilizáveis. Não altere templates de projeto para instalar uma tecnologia ainda em discussão.

## Da análise à próxima entrega

Uma tarefa para **construir** o recurso de análise é desenvolvimento. Cada **execução** do Agente Prognóstico gera um relatório próprio, fora da contagem, fila, mesa, triagem, revisão e PR. Confira as capacidades reais da instância. Sem suporte nativo, use um relatório no chat e referências textuais verificáveis.

Cada análise é independente, com escopo, janela, fontes agregadas, versões e diagnóstico próprios. Pode avaliar um subconjunto publicado mesmo com outras mesas em andamento. Compare com o histórico consolidado sem sobrescrever análises passadas. O monitoramento é configurado por épico, com autorização explícita para ativar, pausar ou retomar. Uma consulta avulsa não ativa recorrência. Toda proposta aguarda aprovação manual do dono antes de virar tarefa, inclusive em épicos com execução automática.

### Motor do Agente Prognóstico

- O plano prevê **Opex** (provedores por API) e **OpenCode no host** (sessão isolada). Como nos agentes rotineiros, escolha o motor antes de selecionar provedor, modelo e variante disponíveis. Confira a capacidade real da instância. O uso do host por si só não garante cobrança por assinatura.
- Respeite o padrão do agente e a configuração específica do épico. Uma escolha avulsa vale apenas para aquela análise. Registre a configuração efetiva no início de cada execução, inclusive nas recorrentes.
- Os dois motores usam as mesmas evidências autorizadas em leitura e o mesmo formato de relatório. No host, restrinja a sessão aos dados e operações da análise. Se faltar isolamento ou acesso autorizado, sinalize o bloqueio. Nunca compense com terminal, acesso direto às fontes ou permissões gerais do host.
- Respeite limites de tempo, passos, tokens, orçamento e cotas conhecidas. Distingua assinatura, crédito, preço de tabela e custo efetivo. Indique valores desconhecidos. Diante de indisponibilidade ou cota esgotada, explique o motivo e preserve o relatório anterior. Não troque de motor ou fonte de cobrança automaticamente.

| Relação | Significado | Efeito sobre a execução |
|---|---|---|
| Raiz → filha | Filiação | Organiza o épico. |
| Entrega → análise | Escopo observado | Identifica o que foi medido; não exige concluir ramos independentes. |
| Análise → proposta | Origem do achado | Sugestão pendente, sem código, issue ou mesa. |
| Análise → filha aprovada | Origem da mudança | A nova tarefa aparece após a análise; a origem não é um bloqueador de código. |
| Tarefa → tarefa | Dependência de implementação | Exige o resultado técnico da primeira. |

Na proposta visual, mostre análises como nós próprios e sugestões pendentes com traço distinto. Exiba a saúde ao lado do estado de desenvolvimento. Preserve ambos ao agrupar ciclos. Mostre a origem das propostas aprovadas mesmo que os ciclos anteriores estejam recolhidos.

Exemplo: a análise encontra lentidão de abertura e falha ao salvar. As duas correções aprovadas saem em paralelo da análise. Se a segunda precisar de um contrato entregue pela primeira, registre somente esse bloqueio técnico no GitHub. Uma terceira sugestão descartada fica no histórico. Não crie uma tarefa para medir as correções.

## Novo ciclo

- Para cada proposta, registre a análise, o achado, a linha de base e a mudança esperada. Verifique duplicatas e decisões de descarte antes de sugerir trabalho. Só aprovar a criação de uma filha não autoriza iniciar sua mesa ou reativar a automação do épico.
- Diferencie conclusão do desenvolvimento, saúde observada e acompanhamento. Um épico entregue pode continuar monitorado. Trate a retomada, inclusive de uma coluna removida, como decisão explícita. Nunca reabra uma tarefa concluída só para mudar a indicação de saúde.
- Se o acompanhamento estiver disponível e autorizado, registre gatilho, ambiente, janela, intervalo mínimo, amostra, orçamento e alertas. Antes de uma execução paga, confira publicação, dados novos comparáveis, cobertura, limite de custo e análise equivalente em curso. Sem material novo, preserve o resultado e explique o motivo da espera.
- Reavalie após uso da versão alterada. Compare cada achado com a evidência anterior e registre o desfecho. Um ciclo pode terminar sem novas propostas.
