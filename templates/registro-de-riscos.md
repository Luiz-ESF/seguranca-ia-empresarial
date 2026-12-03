# Registro de riscos de uma aplicação de IA

Em uma cópia interna, crie uma ficha por cenário. Vincule o identificador à [avaliação da aplicação](avaliacao-de-aplicacao.md). Reavalie o risco após verificar o controle na versão em análise.

## Ficha por cenário

| Campo | Preenchimento |
|---|---|
| Identificador, aplicação, versão e data | |
| Responsável pelo risco | |
| Condição que permite a falha e evento resultante | |
| Informação ou processo afetado e consequência para pessoas e negócio | |
| Controles existentes e limitações conhecidas | |
| Probabilidade e impacto iniciais, com justificativa | |
| Prioridade inicial e incertezas | |
| Tratamento proposto, responsável e prazo | |
| Teste de aceitação e evidência interna | |
| Detecção, contenção e recuperação | |
| Risco residual e justificativa após verificação | |
| Decisão, autoridade responsável e próxima revisão | |

## Como priorizar

O [caso ilustrativo](../docs/estudo.md#caso-empresarial-ilustrativo) propõe multiplicar duas notas de 1 a 5. Antes de pontuar, defina um período de referência e descreva o significado de cada nota para o negócio. Considere a exposição e as condições da falha ao estimar probabilidade. Para o impacto, avalie alcance, gravidade e reversibilidade.

A escala é ordinal. O produto ajuda a ordenar a discussão, mas não estima frequência nem perda financeira. Se faltarem informações, registre a incerteza e deixe a nota pendente. Os [critérios de bloqueio](../docs/checklist.md) prevalecem sobre a pontuação.

## Exemplo fictício de registro

| Campo | Exemplo |
|---|---|
| Identificador e responsável | R01 · Assistente de contratos · Responsável pelo produto |
| Cenário | A busca usa uma conta compartilhada e inclui um trecho de Beta na consulta de Alfa. |
| Consequência | Divulgação de condições comerciais de um cliente a outro. |
| Prioridade inicial hipotética | 4 × 5 = 20, crítica. A consulta é frequente, o acesso é amplo e a divulgação pode ser irreversível. |
| Tratamento | A equipe de engenharia restringirá a busca por usuário e organização e invalidará respostas armazenadas após revogação. |
| Evidência esperada | Fontes efetivamente fornecidas ao modelo e decisões de acesso dos casos T01, T02 e T10 do [plano de testes](../docs/plano-de-testes.md). |
| Contenção | Suspender a consulta, identificar respostas afetadas e acionar o responsável pelo incidente. |
| Decisão | Manter o fluxo bloqueado até verificar o controle. O risco residual aguarda evidências. |

Reduzir a chance de divulgação não reduz, por si só, o dano caso ela ocorra. Só diminua a nota de impacto se houver evidência de que o alcance ou a gravidade também diminuiu.
