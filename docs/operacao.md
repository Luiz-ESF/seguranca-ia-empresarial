# Operação e resposta a incidentes de IA

O monitoramento precisa distinguir sinais do modelo, da recuperação, das permissões e das ferramentas. Se o assistente diz que bloqueou uma compra, o registro do executor e o ERP mostram se ela foi efetivada. A equipe deve conseguir ligar esses registros à mesma solicitação sem armazenar o conteúdo completo dos contratos na telemetria geral.

[Voltar ao índice](../README.md) · [Agentes e autorização](agentes.md) · [Arquitetura de consulta](arquitetura-rag.md)

## Painel de operação

| Indicador | Como acompanhar | Resposta sugerida |
|---|---|---|
| Decisões de acesso por versão | Contagens por resultado, escopo e política | Revisar alteração e conter a rota se houver exposição confirmada |
| Citações sem suporte | Amostra revisada por quem conhece o domínio | Verificar corpus, ranking e qualidade da resposta separadamente |
| Pedidos com estado incerto | Contagem e idade desde o último retorno | Conciliar com o ERP antes de liberar novas tentativas |
| Uso de modelo e infraestrutura | Custo por tarefa, latência p95 e proporção de erros | Aplicar limites e escolher a contingência já avaliada |
| Tempo para revogar acesso | Tempo entre revogação e bloqueio efetivo | Revisar filas, índice e cache se a meta não for cumprida |
| Mudança de distribuição | Comparação com referência e erro por tipo | Analisar fonte, processo e qualidade dos rótulos |
| Recuperação | Tempo e cobertura do exercício de restauração | Reaplicar acessos atuais e comprovar resultado antes de liberar |

Defina metas com o responsável pelo processo. No exercício de compras, considera-se crítica a exposição confirmada entre clientes e qualquer compra sem autorização. Uma queda de disponibilidade pode receber tratamento diferente se a consulta puder ser encaminhada a uma base convencional. Contagem por hora, amostras semanais e comparação com o mesmo período anterior respondem a perguntas diferentes. Registre o denominador e a cobertura.

## Fluxograma de resposta

~~~mermaid
flowchart TD
  A["Alerta, relato ou desvio confirmado"] --> B["Registrar o horário e delimitar a função afetada"]
  B --> C{"Há risco de novas exposições ou ações?"}
  C -->|Sim| D["Suspender rota, executor ou credencial afetada"]
  C -->|Não| E["Preservar evidências e analisar alcance"]
  D --> E
  E --> F{"Há dados pessoais afetados?"}
  F -->|Sim| G["Acionar privacidade para avaliar obrigações e prazos"]
  F -->|Não identificado| H["Corrigir a causa e testar contenção"]
  G --> H
  H --> I{"Controle, permissões e estado foram validados?"}
  I -->|Não| H
  I -->|Sim| J["Retomar em etapas e acompanhar recorrência"]
~~~

## Pseudofluxograma para exposição entre clientes

~~~text
RELATO → leitor de Alfa viu conteúdo do contrato de Beta
  → suspender respostas da coleção afetada e preservar evidência mínima
  → registrar IDs, horários, versões e quem pode examinar o conteúdo
  → identificar se a origem foi busca, cache, memória, log ou link
  → avaliar outros acessos no mesmo intervalo e as obrigações do caso
  → corrigir o controle e repetir T01, T02, T07 e T10
  → restaurar tráfego em etapas após validação e revisão de privacidade
~~~

Se o conteúdo passou por um fornecedor, consulte o protocolo contratual e preserve os registros relevantes com acesso restrito. A regra geral de comunicação à ANPD e aos titulares para incidente que possa acarretar risco ou dano relevante é de três dias úteis a partir do conhecimento pelo controlador de que dados pessoais foram afetados, observadas as condições e os prazos diferenciados pertinentes. [Regulamento de comunicação da ANPD](https://bibliotecadigital.mj.gov.br/bitstream/1/12879/2/RES_ANPD_2024_15.html) · [Canal de comunicação da ANPD](https://www.gov.br/anpd/pt-br/canais_atendimento/agente-de-tratamento/comunicado-de-incidente-de-seguranca-cis)

## Exercício de recuperação

1. Em um ambiente fictício, registre um rascunho em fila e simule perda da confirmação do sistema de compras.
2. Acione a suspensão do executor. Confira quais operações ficaram pendentes e quais já foram aceitas no destino.
3. Restaure uma versão anterior do serviço de consulta. Verifique que as permissões atualizadas continuam valendo e que o cache antigo não devolve conteúdo revogado.
4. Reconcilie os pedidos com o simulador. Reinicie o fluxo em um grupo limitado e registre o tempo até a recuperação.
5. Anote quem acionou cada controle, quais dependências dificultaram a resposta e quais evidências faltaram.

Para uma falha de fornecedor, teste as rotas de contingência com a mesma classificação de dados. Se o provedor alternativo não puder receber contratos confidenciais, use o atendimento manual ou a busca convencional dentro do ambiente permitido. Revise o exercício quando mudar a ferramenta que executa pedidos ou a forma de autorização.

[Diretrizes do NCSC](https://www.ncsc.gov.uk/collection/guidelines-secure-ai-system-development) · [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) · [Plano de testes](plano-de-testes.md)
