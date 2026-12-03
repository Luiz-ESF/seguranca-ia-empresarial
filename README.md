# Segurança de IA em aplicações empresariais

**Guia técnico em português · Edição 2.0 · Dezembro de 2026**

Um assistente de compras consulta contratos de duas empresas. A Alfa tem prazo de 10 dias. A Beta tem prazo de 20 dias. Se uma pessoa da Alfa receber o contrato da Beta, houve uma falha de autorização mesmo que o modelo tenha interpretado a cláusula corretamente. Se o assistente puder registrar compras, uma segunda decisão entra em cena. O sistema precisa verificar se a operação que vai executar corresponde à que foi autorizada.

O guia acompanha esse caso fictício da consulta à operação em produção. Inclui IA preditiva, modelos generativos, busca em documentos, agentes, cadeia de fornecimento, privacidade e resposta a incidentes.

**[Estudo completo](docs/estudo.md) · [Guia visual em PDF](docs/guia-visual.pdf) · [Checklist para colocar em produção](docs/checklist.md)**

## Índice de leitura

| Capítulo | O que você encontra |
|---|---|
| [Fundamentos, riscos e governança](docs/estudo.md) | Conceitos, tipos de implantação, OWASP LLM 2026, LGPD, custo e plano de 90 dias |
| [Leitura de contratos com RAG](docs/arquitetura-rag.md) | Ingestão, separação entre clientes, revogação, citações, cache e recuperação |
| [Agentes e autorização de ações](docs/agentes.md) | Ferramentas, MCP, rascunho, aprovação, execução, duplicação e conciliação |
| [Homologação no Hugging Face](docs/hugging-face.md) | Peso, código, licença, tokens, manifesto de exemplo e decisão de promoção |
| [Modelos preditivos](docs/modelos-preditivos.md) | Escolha de limiar, comparação com regra atual, qualidade por grupo e mudança de distribuição |
| [Privacidade e governança na prática](docs/governanca.md) | Inventário, fluxo de dados, contrato com fornecedor e decisão de liberação |
| [Monitoramento e resposta](docs/operacao.md) | Indicadores, alertas, contenção, reversão e exercício de mesa |
| [Evidências e referências](docs/evidencias.md) | Resultados de duas pesquisas, um incidente no Hugging Face e limites das inferências |
| [Catálogo de fontes](docs/referencias.md) | NIST, OWASP, MITRE, Hugging Face, NCSC, ISO e autoridades |

## Fluxograma do pedido

O fluxo abaixo começa depois da autenticação. A suspensão da escrita, quando necessária, permite manter a consulta se estiver isolada e continuar segura.

~~~mermaid
flowchart TD
  A["Solicitação autenticada"] --> B{"O que a pessoa pediu?"}
  B -->|Consultar| C["Buscar documentos no escopo permitido"]
  C --> D{"Há fonte vigente que sustente a resposta?"}
  D -->|Sim| E["Responder com trecho e referência"]
  D -->|Não| F["Informar que não há evidência suficiente"]
  B -->|Registrar pedido| G["Montar rascunho com fornecedor e valor"]
  G --> H{"Aprovação válida para esta versão?"}
  H -->|Não| I["Manter pendente"]
  H -->|Sim| J["Revalidar política e executar com identificador único"]
  J --> K{"Resultado confirmado no sistema de compras?"}
  K -->|Sim| L["Mostrar recibo"]
  K -->|Não| M["Consultar estado antes de tentar novamente"]
~~~

## Pseudofluxograma de liberação

Neste projeto, pseudofluxograma é a versão em texto das decisões e dos destinos de cada caminho. Ele ajuda a transformar o desenho em critérios de teste.

~~~text
INÍCIO → registrar caso, responsável e consequência de falha
  ├─ O caso é apenas de consulta?
  │  ├─ SIM → testar escopo, revogação, vigência e abstenção
  │  └─ NÃO → testar também aprovação, revalidação e duplicação
  ├─ Alguma barreira obrigatória falhou?
  │  ├─ SIM → corrigir, repetir o caso e revisar os fluxos relacionados
  │  └─ NÃO → comparar qualidade, latência e custo com as metas
  ├─ Operação consegue suspender e restaurar o serviço?
  │  ├─ NÃO → ensaiar recuperação em ambiente de teste
  │  └─ SIM → liberar piloto para o público definido
  └─ Depois do piloto → revisar as evidências e decidir se amplia
~~~

## Como aplicar os controles

| Se a aplicação… | Controle a verificar | Evidência para a revisão |
|---|---|---|
| Lê documentos de vários clientes | Busca, cache e links respeitam o escopo vigente | Leitores de Alfa e Beta recebem fontes distintas. Uma revogação vale na próxima consulta |
| Responde a partir de contratos | A cláusula está vigente e sustenta a resposta | Trecho, versão do documento e verificação das exceções |
| Usa dados na memória ou no índice | Derivados têm acesso e prazo de retenção definidos | Registro de invalidação com escopo e horário |
| Escreve em um ERP | A ação é autorizada no serviço e vinculada aos campos revisados | Versão aprovada, decisão do executor e recibo do ERP |
| Envia dados a um provedor | O destino e os campos estão permitidos para o caso de uso | Registro de fluxo, contrato, configuração e amostra de telemetria |
| Usa um modelo externo | A versão servida corresponde à homologada | Manifesto de origem, configuração e avaliação |
| Atende uma tarefa preditiva | Os erros graves têm metas próprias | Comparação com a política atual por tipo de erro |
| Pode ficar indisponível | O serviço tem contingência aprovada e limite de gasto | Exercício de interrupção, tempo de recuperação e resultado no processo |

## Do piloto à produção

1. Escolha uma tarefa com resultado que alguém possa conferir, como buscar a cláusula vigente de um contrato.
2. Registre os dados, os responsáveis, os sistemas conectados e a consequência de uma falha.
3. Defina por escrito as situações em que a versão deve ser barrada e as metas de qualidade, tempo e custo.
4. Execute os cenários com dados fictícios autorizados e confirme o estado dos sistemas de destino.
5. Libere para um grupo definido, acompanhe as métricas e reavalie mudanças de modelo, dados, permissões e ferramentas.

[Plano de testes](docs/plano-de-testes.md) · [Ficha de avaliação](templates/avaliacao-de-aplicacao.md) · [Registro de riscos](templates/registro-de-riscos.md) · [Resumo executivo em seis páginas](docs/resumo-executivo.pdf)

## Método e limites

O conteúdo combina revisão narrativa de fontes primárias e recomendações de arquitetura. Os cenários, valores e resultados esperados são fictícios. O desempenho e a conformidade de uma aplicação concreta dependem de avaliação própria.

[Luiz Eduardo S. Farias](https://github.com/Luiz-ESF)
