# Telemetria desde a primeira entrega

## Especificar a coleta na filha

Pergunte o que mudaria a próxima decisão. Comece com um resultado de uso e um risco técnico. Se uma métrica existente responder à pergunta, indique como consultá-la. Se faltar instrumentação, incorpore a coleta mínima à própria experiência. Exija teste de emissão em sucesso e falha, sem gerar carga no servidor.

Quando a arquitetura ainda estiver em discussão, separe sinais desejados de fontes disponíveis. Documente o que já pode ser medido com os recursos do projeto e o que depende de decisão. Mantenha a coleta independente de um fornecedor até existir escolha confirmada. Uma solução compartilhada futura não deve bloquear uma entrega que já consegue medir o comportamento com segurança.

| Pergunta | Sinal útil | Contexto da comparação |
|---|---|---|
| A pessoa conclui o fluxo? | Tentativas, conclusões e falhas por etapa; taxa com denominador explícito | Versão, ambiente e entrada no fluxo |
| A interação responde rápido? | Distribuição da duração, p50/p95 se a amostra suportar, erros e timeouts | Tamanho do conjunto, dispositivo por classe e versão |
| A sincronização degrada? | Atraso de confirmação, volume agregado e reconexões por hora de sessão | Participantes por faixa e duração |
| Há gasto evitável de IA? | Latência, tokens, custo conhecido e reuso por resultado aceito | Operação e modelo; separar falhas e tentativas |
| O jogo perde fluidez? | Tempo de quadro agregado, pausas e quedas por intervalo | Cena, faixa de entidades e capacidade do dispositivo |

Para cada sinal indique: definição, unidade, origem, versão implantada, ambiente, período, regra de amostragem, agregação, retenção, quem consulta e como associar à entrega. Prefira chaves estáveis de funcionalidade/operação e um mapa de versões para entregas. Evite uma etiqueta nova para cada usuário, sessão ou requisição. Uma operação compartilhada pode afetar várias tarefas.

Use a infraestrutura existente. Agregue eventos frequentes em janelas, limite frequência e volume, descarte excedentes com contagem de perdas e impeça que a indisponibilidade da coleta bloqueie o produto. Não grave por quadro, movimento ou tecla. Separe tráfego de desenvolvimento, teste e produção. Documente a cobertura e o custo da coleta. Nunca inclua segredos, conteúdo de conversas, áudio, prompts, documentos, valores de formulário ou dados pessoais desnecessários.

## Analisar em leitura, fora da mesa

1. Identifique versão publicada, momento de exposição, grupo que usou o recurso, intervalo e referência comparável. Confirme que a coleta funcionou. Um merge não prova que houve publicação ou uso.
2. Defina suficiência pelo volume, variedade de contextos, janela e risco do sinal. Use metas aprovadas ou uma linha de base observada. Não invente limites, percentis ou conclusões de estabilidade. Se a coleta falhar, descreva a lacuna e como resolvê-la.
3. Compare taxas com seus denominadores, latência com a distribuição e custos por resultado. Não misture versões diferentes, não tire média de percentis e não atribua causalidade apenas por coincidência temporal. Distingua medições, hipóteses e evidência contraditória.
4. Classifique a saúde observada por entrega, com justificativa, confiança, data e intervalo. Preserve o estado de desenvolvimento. Uma entrega concluída pode apresentar problema em produção.

| Sinal de saúde sugerido | Critério |
|---|---|
| Não avaliada | Nenhuma avaliação foi realizada para a entrega. |
| Aguardando dados | Não houve uso suficiente, há lacuna de coleta ou a evidência ficou desatualizada. |
| Estável | Evidência suficiente dentro do esperado, sem regressão relevante nos sinais cobertos. |
| Pode melhorar | Oportunidade mensurável com fluxo ainda utilizável; descreva o ganho possível. |
| Atenção | Há sinal preocupante de degradação; explicite a incerteza ou o impacto ainda por confirmar. |
| Com problema | Evidência de falha, degradação relevante ou quebra de meta; registre impacto e urgência. |
| Em reavaliação | Uma mudança corretiva foi publicada e ainda precisa de uso comparável. Preserve o diagnóstico anterior. |

5. Se a atribuição for incerta, mantenha o achado no épico e liste as hipóteses. Entregue o [relatório de análise](../templates/analise-de-telemetria.md). Não altere o grafo sem capacidade e autorização para isso.
6. Compare cada recomendação com tarefas abertas, decisões descartadas e análises anteriores. Vincule a um item existente quando aplicável. Proponha só melhorias concretas com benefício, custo/risco qualitativo e indicador de sucesso. O dono pode aprovar apenas parte delas.
7. Após as mudanças aprovadas entrarem em uso, compare com a linha de base preservada. Classifique o achado como resolvido, parcialmente resolvido, persistente, regressão ou inconclusivo. Uma consulta que falhou não apaga o histórico. Sem novidade relevante, encerre o relatório sem criar trabalho. Respeite a cadência autorizada e evite repetir propostas.
