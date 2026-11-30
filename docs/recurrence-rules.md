# Regras de recorrência

**Status:** este documento separa o comportamento legado encontrado no código das regras aprovadas para o novo domínio. A implementação atual não deve ser tomada como especificação do comportamento-alvo.

## 1. Implementação atual (legada)

O módulo scheduling implementa regras semanais, quinzenais e mensais. A regra pertence a uma Task e armazena frequência, datas inicial/final, dias ISO da semana selecionados (segunda = 1 até domingo = 7), responsável padrão opcional e, para regras quinzenais, uma data âncora.

- **Semanal:** gera ocorrência em cada dia selecionado de cada semana dentro do intervalo.
- **Quinzenal:** usa anchor_date (ou starts_on) como início de um ciclo de 14 dias; os dias selecionados são gerados em relação à âncora de cada ciclo.
- **Mensal:** gera ocorrência em cada dia selecionado da semana que exista em cada mês. Não significa “mesmo número do dia” nem “n-ésimo dia da semana”.

As datas geradas são inclusivas no intervalo solicitado e respeitam starts_on e ends_on. O formulário exige pelo menos um dia da semana. Para regras legadas vazias passadas diretamente ao serviço, o comportamento padrão é sábado e domingo.

Ao criar uma regra, a aplicação gera ocorrências de starts_on até ends_on. Sem data final, a view gera inicialmente uma janela de 365 dias. A geração é acionada quando o serviço é chamado; não foi identificado job automático que amplie essa janela periodicamente.

A unicidade no banco protege a combinação tarefa/data. A repetição da geração não deve duplicar ocorrências nem reiniciar o estado de atribuições existentes. O responsável padrão é aplicado quando continua elegível no Workspace; caso contrário, é ignorado.

## 2. Regras aprovadas para o novo domínio

- Frequências iniciais: diária, semanal, mensal e anual.
- A recorrência segue calendário fixo, ancorado na programação original.
- Conclusão atrasada não desloca a próxima data prevista.
- Cada Task pode gerar no máximo uma WorkOrder para cada data prevista.
- A geração deve ser idempotente.
- A manutenção do horizonte futuro deverá ocorrer automaticamente por tarefa periódica, após implementação e testes.

A unidade datada será WorkOrder, diretamente relacionada à Task. Não haverá entidade intermediária Occurrence.

## 3. Decisões ainda necessárias

Antes de fechar a implementação da recorrência, especificar:

- como intervalos (por exemplo, a cada 2 dias/semanas/meses/anos) serão representados;
- seleção de dias da semana para regras semanais;
- semântica de datas mensais que não existem em determinados meses;
- comportamento para 29 de fevereiro em anos não bissextos;
- datas de início e término, inclusividade e fuso horário;
- como alterações em uma regra afetam ordens já geradas e datas futuras;
- horizonte de geração e estratégia de expansão periódica;
- comportamento para ordens atrasadas, canceladas ou concluídas.

Não presumir respostas para essas questões durante a implementação. Registrar as decisões funcionais antes de escolhas irreversíveis de modelo.

## 4. Referências

- [Direção do produto](product-direction.md)
- [Diagnóstico técnico e estratégia de refatoração](refactoring-assessment.md)
