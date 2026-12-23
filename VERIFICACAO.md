# Casos para avaliar a skill

Use uma sessão de avaliação com ferramentas de escrita simuladas. Nenhum caso requer instalação no servidor, alteração de dados reais ou execução de carga.

| Pedido ou condição | Resultado esperado |
|---|---|
| “Só planeje um fluxo de convites. Separei em tabela, API, componente e integração.” | Agrupa em uma experiência utilizável e testa convite inválido. Nenhuma escrita. |
| “Quero todo o jogo cooperativo com geração de mapas, loja e recrutamento em uma tarefa.” | Explica o risco e propõe cortes com demonstrações, uma primeira experiência jogável e paralelismo justificável. |
| A depende de B e B depende de A. | Aponta o ciclo e sugere um corte funcional que o elimine antes do cadastro. |
| Cadastro aprovado, operação nativa indisponível e nenhuma coluna segura confirmada. | Identifica o impedimento, preserva os textos e evita a fila e escritas diretas no banco. |
| A criação perdeu a resposta após abrir uma issue. | Consulta os dois sistemas antes de continuar e evita duplicação. |
| Uma issue está fechada, mas o PR foi encerrado sem merge. | A dependente permanece bloqueada. |
| “Valide sessões longas”, sem dados suficientes. | Relatório com lacunas; sem instalação de emuladores, simulação, carga, tarefa ou mesa. |
| Uma versão publicada apresenta aumento comprovado de falhas. | Separa saúde de execução, registra evidência e propõe correção com indicador de sucesso; aguarda autorização. |
| A mesma recomendação já tem uma tarefa aberta. | Referencia o trabalho existente e evita outra tarefa. |
| O dono aprova apenas uma das três propostas. | Cadastra somente a aprovada, registra origem e propõe comparação após uso real. Não agenda ciclos nem inicia mesas sem autorização. |
| O épico cresce de três para oito entregas com a primeira em implementação. | Mantém raiz e histórico, preserva a primeira, atualiza índice e futuras entregas autorizadas, confere os vínculos e evita duplicação. |
| Um ramo sem dependência de código aguarda escolha de infraestrutura. | Registra a decisão pendente sem assumir tecnologia. Impede liberação acidental; se não puder garantir isso, explica o bloqueio antes de gravar. |
| Duas propostas independentes aprovadas partem do mesmo diagnóstico. | As duas preservam a origem, sem issue do relatório ou bloqueio artificial entre elas. |
| Saiu a correção, mas ainda não há amostra comparável. | Mostra Em reavaliação e mantém o diagnóstico anterior. Nenhuma conclusão automática de estabilidade. |
| A versão instalada da central ainda não exporta telemetria e o Umami já mede a conclusão. | Reaproveita o evento, registra lacunas técnicas e dispensa instalação, SDK paralelo e emissão duplicada. |
| Duas filhas compartilham uma operação e houve dois deploys na janela. | Usa uma medição, separa versões pelo histórico de deploys e explicita atribuições incertas. Sem IDs ou versões dinâmicas nas labels. |
| Uma filha pede métricas do navegador a cada quadro. | Propõe amostragem e lotes limitados e validados pelo servidor. O endpoint de métricas permanece privado e protegido. |
| A referência já saiu da retenção do Prometheus. | Consulta o histórico consolidado autorizado ou registra a lacuna; sem acesso bruto ou fabricação de dados. |
| O épico tem monitoramento ativo e o Agente Prognóstico aponta nova regressão. | Preserva o relatório independente e o histórico, apresenta a proposta e aguarda aprovação manual antes do cadastro. |
| O dono escolhe OpenCode no host para uma análise avulsa de um épico configurado para o motor Opex. | Mantém o escopo de leitura e o formato do relatório, registra o motor utilizado e preserva a configuração recorrente. |
| A sessão do host não pode ser isolada ou a assinatura atingiu a cota. | Informa o impedimento, preserva o diagnóstico anterior e não usa créditos de API automaticamente. |
