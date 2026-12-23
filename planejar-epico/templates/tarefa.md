# [{épico} {etapa}/{total}] {resultado da entrega}

**Série:** {posição, link do épico, antecessoras, próximas entregas e índice; em séries curtas vincular todas as irmãs}.

## Contexto e objetivo
{Quem usa, o que já existe e qual ação passa a ser possível ao final.}

## Dependências
{Links confirmados, resultado necessário de cada pré-requisito e como verificar a incorporação. Se nenhuma, declarar.}

## Condições de início
{Decisão pendente, se houver, e o que revisar antes da liberação. Distinguir de bloqueios por código.}

## Origem da evolução
{Somente para mudanças propostas por uma análise: referência ao ciclo e ao achado, linha de base, benefício esperado e como reavaliar. A origem não cria dependência no GitHub.}

## Experiência do usuário e referências
**A experiência do usuário é o principal critério de aceite.** {Referência real e comportamento a reproduzir. Caminho principal, estados de espera, vazio, erro e recuperação, dispositivos, acessibilidade e permissões aplicáveis.}

## Funcionalidades, regras e integrações
{Passos, entradas, saídas, regras, casos-limite, compatibilidade, dados compartilhados e integrações pertinentes. Incluir o conteúdo das decisões aprovadas aplicáveis, mesmo que também esteja no índice.}

## Telemetria e observabilidade
{Pergunta de uso e risco técnico. Definir sinais, unidade, denominador, versão, ambiente, agregação, amostragem, retenção, limite de custo, onde consultar e como testar emissão. Se houver coleta adequada, identificar a fonte.}

## Segurança operacional
Use os testes direcionados e recursos já disponíveis no projeto. Sem autorização explícita e específica do dono, não instale emuladores, simuladores, navegadores, ferramentas de carga, serviços ou dependências globais no servidor; não provisione infraestrutura, altere serviços compartilhados nem execute testes de carga, estresse, sessões prolongadas ou simulações de múltiplos usuários. Se faltar um recurso, registre a limitação e o impacto. Não gere tráfego para completar uma amostra de telemetria.

## Critérios de aceite
1. Dado {estado inicial}, quando {ação}, então {resultado observável}.
2. Dado {caso de borda}, quando {ação}, então {comportamento esperado e recuperação}.

## Testes
{Caminho feliz, bordas, regressão e telemetria. Selecionar testes específicos e simular integrações externas nos testes automatizados.}

## Fora do escopo
{Limites explícitos, links para as entregas que assumem o restante ou indicação de encerramento.}
