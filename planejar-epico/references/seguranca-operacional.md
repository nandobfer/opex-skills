# Segurança operacional

Inclua a regra abaixo por extenso nas descrições que cada mesa recebe. Um link para este arquivo, sozinho, é insuficiente.

> **Segurança operacional:** use os testes direcionados e recursos já disponíveis no projeto. Sem autorização explícita e específica do dono, não instale emuladores, simuladores, navegadores, ferramentas de carga, serviços ou dependências globais no servidor; não provisione infraestrutura, altere serviços compartilhados nem execute testes de carga, estresse, sessões prolongadas ou simulações de múltiplos usuários. Se faltar um recurso, registre a limitação e o impacto. Não gere tráfego para completar uma amostra de telemetria.

## Na análise de uso

- Use consultas autorizadas em leitura, agregadas e com janela delimitada. Comece pelos painéis e resumos existentes. Evite varrer coleções inteiras, exportar registros brutos ou consultar dados de outros clientes.
- Mantenha dados pessoais, chaves e detalhes internos fora de issues, relatórios públicos, logs e exemplos. Descreva evidências por indicadores e referências com acesso adequado.
- Para uma operação excepcional, informe ambiente, duração, recursos, risco, limites, forma de interrupção e limpeza. Aguarde autorização específica antes da execução. Aprovar o épico não autoriza essa operação.
- Se houver indício de incidente em curso, informe o responsável com as evidências disponíveis. Não reinicie serviços, faça deploy ou altere produção por iniciativa própria.
