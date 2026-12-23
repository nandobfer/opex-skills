# Dimensionamento de entregas

## Teste de demonstração

Escreva uma cena curta: quem começa, qual estado já existe, o que a pessoa faz, o que observa e como reconhece uma falha. Essa cena precisa funcionar com a entrega atual e seus pré-requisitos. Verifique ainda como testar uma borda importante, preservar o que já funcionava e medir o efeito após a publicação.

Para uma funcionalidade grande, tente primeiro duas ou três entregas. Em produtos com vários fluxos, aumente a quantidade até cada revisão humana ter um objetivo claro. Não determine tamanho por linhas de código, número de arquivos ou prazo arbitrário.

| Sinal | Ajuste |
|---|---|
| A demonstração é “a tabela existe” ou “a rota retorna 200” | Junte à primeira experiência que usa esses dados. |
| O usuário só consegue completar a ação depois de outra tarefa futura | Antecipe o mínimo dessa tarefa ou una as duas. |
| Três fluxos com atores, riscos e resultados independentes | Separe por experiência e explicite as dependências necessárias. |
| Um fluxo básico funciona, mas há muitas variações | Entregue o caminho completo primeiro e agrupe variações coerentes depois. |
| O risco é uma tecnologia que ainda precisa ser provada | Inclua uma prova pequena e reversível na primeira entrega útil; explicite limites e o que falta decidir. |
| Trabalho interno dá resultado direto ao operador | Aceite se houver benefício verificável agora, por exemplo recuperar uma importação interrompida sem duplicar dados. |

## Corte de escopo

Separe o caminho essencial dos complementos. Ao adiar algo, indique qual entrega o assumirá e como o fluxo anterior ficará utilizável. Não conte botões inertes, dados simulados na interface ou telas vazias como resultado entregue. Prefira uma referência real de UX e explicite o comportamento a reproduzir.

Para revisar um plano, marque cada item como manter, juntar, separar ou reordenar. Mostre o motivo e a nova demonstração. Preserve a rastreabilidade dos itens já aprovados; não renumere tarefas existentes ao acrescentar uma melhoria.
