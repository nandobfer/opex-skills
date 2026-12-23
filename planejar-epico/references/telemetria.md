# Telemetria desde a primeira entrega

## Especificar a coleta na filha

Pergunte o que mudaria a próxima decisão. Comece com um resultado de uso e um risco técnico. Confira o catálogo, as medições e os painéis existentes. Se já houver resposta, indique como consultá-la e preserve um único ponto de emissão. Se faltar instrumentação, planeje o mínimo possível na própria entrega com os recursos disponíveis. Registre lacunas sem inventar integrações.

## Arquitetura aprovada para o Opex

O Opex é o piloto. Confira o que está implementado no projeto e no ambiente antes de escrever critérios de aceite. Nos demais projetos, confirme a adesão e respeite as decisões locais. A adoção do SDK unificado segue conceitos do OpenTelemetry (instrumentos, unidades e atributos). O módulo de telemetria terá entrada independente em `@nandobfer/integracoes`. Só use essa entrada quando publicada e disponível na versão instalada. Até lá, reaproveite os recursos atuais, sem criar SDK paralelo, instalar dependências ou bloquear a entrega por essa migração.

| Fonte | Uso e limites |
|---|---|
| Prometheus compartilhado | Métricas técnicas agregadas, como contagens de resultados e histogramas de duração. Gerido pelo ambiente Opex na rede Docker privada `prometheus-network`, endereço interno `http://prometheus:9090`. Coleta a cada 30 s; orçamento inicial de 1 vCPU e 1,5 GiB de RAM. Retenção de 15 dias ou 6 GiB, o que limitar primeiro. |
| Umami existente | Comportamento e eventos de produto, como início e conclusão de um fluxo. Verifique eventos e páginas já cobertos antes de propor outro envio. |
| Pino | Logs estruturados e sanitizados para investigação técnica. Loki, Grafana, Tempo e OpenTelemetry Collector ficam para uma etapa futura. |
| MongoDB do Opex | Diagnósticos e histórico consolidado para comparar ciclos além da retenção das séries. Preserve referência, janela, amostra, perdas e versão; evite copiar eventos ou logs brutos. |

Prefira os painéis nativos do Opex. Agentes consultam apenas resumos autorizados, em leitura, com escopo de projeto, épico, ambiente, período e volume limitados. Não forneça credenciais, acesso direto aos serviços, consultas arbitrárias ou dados brutos. Se faltar um resumo, descreva o que não pôde ser avaliado. Em textos públicos, omita endereços internos, detalhes privados, identificadores de pessoas e segredos.

## Catálogo e atribuição

Associe cada filha às chaves estáveis de funcionalidade e operação do catálogo do Opex. Se faltarem chaves, proponha nomes e definições sem apresentá-los como cadastrados. Use apenas dimensões de conjunto pequeno e fechado nas etiquetas (labels). Nunca inclua IDs de épico, tarefa, usuário, sessão ou requisição, URL real, texto livre, SHA ou versão dinâmica. No Opex, cruze o catálogo com os deploys por ambiente e intervalo para identificar a versão em uso e as entregas incluídas. Separe janelas com versões misturadas ou declare a atribuição inconclusiva.

Exemplo: para `convites` / `aceitar`, consulte no Umami a proporção de fluxos iniciados que terminaram em aceite. No Prometheus, consulte a duração e a contagem de chamadas por resultado (`sucesso`, `expirado`, `erro`). Uma nova tentativa pode gerar outra chamada técnica; preserve o denominador de cada fonte. Se a operação servir a várias entregas, mantenha uma medição compartilhada.

## Escolher e verificar sinais

| Pergunta | Sinal útil | Contexto da comparação |
|---|---|---|
| A pessoa conclui o fluxo? | Tentativas, conclusões e falhas por etapa; taxa com denominador explícito | Versão, ambiente e entrada no fluxo |
| A interação responde rápido? | Distribuição da duração, p50/p95 se a amostra suportar, erros e timeouts | Tamanho do conjunto, dispositivo por classe e versão |
| A sincronização degrada? | Atraso de confirmação, volume agregado e reconexões por hora de sessão | Participantes por faixa e duração |
| Há gasto evitável de IA? | Latência, tokens, custo conhecido e reuso por resultado aceito | Operação e modelo; separar falhas e tentativas |
| O jogo perde fluidez? | Tempo de quadro agregado, pausas e quedas por intervalo | Cena, faixa de entidades e capacidade do dispositivo |

Para cada sinal indique: definição, unidade, origem, ambiente, período, regra de amostragem, agregação, retenção, quem consulta e como associar à entrega pelo deploy.

- Agregue e amostre eventos frequentes em janelas. Limite frequência e volume, descarte excedentes com contagem de perdas e mantenha o produto operacional se a coleta falhar. Não grave por quadro, movimento ou tecla. Separe desenvolvimento, prévia, teste e produção.
- Mantenha o endpoint de métricas privado e protegido, acessível apenas ao coletor autorizado. O navegador nunca acessa o Prometheus. Para telemetria própria do navegador, envie lotes pequenos ao backend do app; valide origem, autorização, esquema, nomes e atributos permitidos, tamanho e frequência no servidor. Nunca inclua segredos, dados pessoais, conversas, áudio, prompts, documentos ou valores de formulário.
- Exija testes direcionados com destinos simulados: emissão única em sucesso e falha, descarte seguro, rejeição de lotes inválidos e acesso indevido quando aplicável. Sem carga, tráfego sintético em produção ou instalação de serviços.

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
