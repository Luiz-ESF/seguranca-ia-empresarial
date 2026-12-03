<p align="center">
  <img src="assets/capa.svg" width="100%" alt="Segurança de IA em aplicações empresariais — guia técnico em português, edição 2.0" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/OWASP-LLM%20Top%2010%202026-E11D48?style=for-the-badge" alt="OWASP LLM Top 10 2026" />
  <img src="https://img.shields.io/badge/NIST-AI%20RMF%20%C2%B7%20SP%20800--218A-1D4ED8?style=for-the-badge" alt="NIST AI RMF e SP 800-218A" />
  <img src="https://img.shields.io/badge/MITRE-ATLAS-0F766E?style=for-the-badge" alt="MITRE ATLAS" />
  <img src="https://img.shields.io/badge/LGPD-Privacidade-16A34A?style=for-the-badge" alt="LGPD" />
  <img src="https://img.shields.io/badge/Hugging%20Face-Homologa%C3%A7%C3%A3o-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face" />
  <img src="https://img.shields.io/badge/idioma-portugu%C3%AAs-0A66C2?style=for-the-badge" alt="Em português" />
</p>

<p align="center">
  <a href="docs/estudo.md"><b>📘 Estudo completo</b></a> &nbsp;·&nbsp;
  <a href="docs/pseudocodigo.md"><b>🧩 Pseudocódigo</b></a> &nbsp;·&nbsp;
  <a href="docs/guia-visual.pdf"><b>🖼️ Guia visual (PDF)</b></a> &nbsp;·&nbsp;
  <a href="docs/resumo-executivo.pdf"><b>📄 Resumo executivo</b></a> &nbsp;·&nbsp;
  <a href="docs/checklist.md"><b>✅ Checklist de produção</b></a>
</p>

---

## O caso que guia o estudo

Um assistente de compras consulta contratos de duas empresas. A **Alfa** tem prazo de 10 dias. A **Beta** tem prazo de 20 dias. Se uma pessoa da Alfa receber o contrato da Beta, houve uma falha de autorização mesmo que o modelo tenha interpretado a cláusula corretamente. Se o assistente puder registrar compras, uma segunda decisão entra em cena. O sistema precisa verificar se a operação que vai executar corresponde à que foi autorizada.

O guia acompanha esse caso fictício da consulta à operação em produção. Inclui IA preditiva, modelos generativos, busca em documentos, agentes, cadeia de fornecimento, privacidade e resposta a incidentes.

## Em 30 segundos

| | Ideia central | Na prática |
|:---:|---|---|
| 🔐 | **A autorização precisa funcionar mesmo quando o modelo erra** | O acesso é verificado antes de um documento entrar no contexto e de novo antes de qualquer ação |
| 🧠 | **O modelo propõe, o código decide** | Prompts e filtros ajudam, mas as barreiras ficam em serviços fora do modelo |
| 📏 | **O risco depende da tarefa** | Sugerir um texto exige menos controles do que consultar contratos ou registrar compras |
| 🧪 | **Liberar exige evidência** | Barreiras obrigatórias são testadas antes de comparar médias de qualidade, tempo e custo |

<p align="center">
  <img src="assets/matriz-de-risco.svg" width="100%" alt="Matriz de risco: sensibilidade dos dados versus capacidade de agir" />
</p>

## Defesa em camadas

<p align="center">
  <img src="assets/camadas-de-defesa.svg" width="100%" alt="Oito camadas de defesa, da identidade ao sistema de negócio, com os riscos OWASP de cada uma" />
</p>

Cada camada tem uma regra escrita em formato de código no capítulo [Pseudocódigo dos controles](docs/pseudocodigo.md), com o risco OWASP que trata e o teste que a verifica.

## Índice de leitura

| | Capítulo | O que você encontra |
|:---:|---|---|
| 📘 | [Fundamentos, riscos e governança](docs/estudo.md) | Conceitos, tipos de implantação, OWASP LLM 2026, LGPD, custo e plano de 90 dias |
| 🧩 | [Pseudocódigo dos controles](docs/pseudocodigo.md) | Oito algoritmos: atendimento, busca autorizada, mascaramento, validação, execução, contingência, homologação e incidente |
| 📚 | [Leitura de contratos com RAG](docs/arquitetura-rag.md) | Ingestão, separação entre clientes, revogação, citações, cache e recuperação |
| 🤖 | [Agentes e autorização de ações](docs/agentes.md) | Ferramentas, MCP, rascunho, aprovação, execução, duplicação e conciliação |
| 🤗 | [Homologação no Hugging Face](docs/hugging-face.md) | Peso, código, licença, tokens, manifesto de exemplo e decisão de promoção |
| 📈 | [Modelos preditivos](docs/modelos-preditivos.md) | Escolha de limiar, comparação com regra atual, qualidade por grupo e mudança de distribuição |
| 🛡️ | [Privacidade e governança na prática](docs/governanca.md) | Inventário, fluxo de dados, contrato com fornecedor e decisão de liberação |
| 🚨 | [Monitoramento e resposta](docs/operacao.md) | Indicadores, alertas, contenção, reversão e exercício de mesa |
| 🔬 | [Evidências e referências](docs/evidencias.md) | Resultados de duas pesquisas, um incidente no Hugging Face e limites das inferências |
| 🔗 | [Catálogo de fontes](docs/referencias.md) | NIST, OWASP, MITRE, Hugging Face, NCSC, ISO e autoridades |

## Fluxograma do pedido

O fluxo começa depois da autenticação e separa **consulta** de **ação** logo na entrada. A suspensão da escrita, quando necessária, permite manter a consulta se estiver isolada e continuar segura.

~~~mermaid
flowchart TD
  A(["Solicitação autenticada"]) --> B{"O que a pessoa pediu?"}

  subgraph CONSULTA["🔎 Consulta · somente leitura"]
    C["Buscar documentos no escopo permitido"] --> D{"Há fonte vigente que<br/>sustente a resposta?"}
    D -->|Sim| E["Responder com trecho e referência"]
    D -->|Não| F["Informar que não há evidência suficiente"]
  end

  subgraph ACAO["✍️ Ação · escrita no ERP"]
    G["Montar rascunho com fornecedor e valor"] --> H{"Aprovação válida<br/>para esta versão?"}
    H -->|Não| I["Manter pendente"]
    H -->|Sim| J["Revalidar política e executar<br/>com identificador único"]
    J --> K{"Resultado confirmado no<br/>sistema de compras?"}
    K -->|Sim| L["Mostrar recibo"]
    K -->|Não| M["Consultar estado antes<br/>de tentar novamente"]
    M -.->|conciliação| K
  end

  B -->|Consultar| C
  B -->|Registrar pedido| G

  classDef inicio fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
  classDef decisao fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f
  classDef ok fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
  classDef alerta fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
  classDef etapa fill:#f1f5f9,stroke:#64748b,color:#0f172a
  class A inicio
  class B,D,H,K decisao
  class E,L ok
  class F,I,M alerta
  class C,G,J etapa
~~~

<sub>🟦 início · 🟨 decisão · 🟩 resultado entregue · 🟥 bloqueio ou espera · ⬜ etapa</sub>

## Pseudofluxograma de liberação

Neste projeto, pseudofluxograma é a versão em texto das decisões e dos destinos de cada caminho. Ele ajuda a transformar o desenho em critérios de teste. A versão com a lógica de cada serviço está no [pseudocódigo](docs/pseudocodigo.md).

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

Um trecho do [algoritmo 5](docs/pseudocodigo.md#5-executar-uma-ação-com-aprovação-e-idempotência) mostra como essa decisão vira código no executor:

~~~text
EXIGIR aprovação.válida E aprovação.expira > agora SENÃO manter PENDENTE      // T04
EXIGIR aprovação.versão = pedido.versão SENÃO pedir nova aprovação           // T05: R$ 800 ≠ R$ 950
EXIGIR aprovação.aprovador ≠ pedido.solicitante SENÃO bloquear              // segregação de funções
op_id ← pedido.id_operação                                                    // mesma chave em toda tentativa · T06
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

<p align="center">
  <img src="assets/ciclo-de-vida.svg" width="100%" alt="Ciclo de vida de uma aplicação de IA em sete etapas, com a evidência de cada uma" />
</p>

1. Escolha uma tarefa com resultado que alguém possa conferir, como buscar a cláusula vigente de um contrato.
2. Registre os dados, os responsáveis, os sistemas conectados e a consequência de uma falha.
3. Defina por escrito as situações em que a versão deve ser barrada e as metas de qualidade, tempo e custo.
4. Execute os cenários com dados fictícios autorizados e confirme o estado dos sistemas de destino.
5. Libere para um grupo definido, acompanhe as métricas e reavalie mudanças de modelo, dados, permissões e ferramentas.

| Ferramenta | Para quê |
|---|---|
| [🧪 Plano de testes](docs/plano-de-testes.md) | 20 cenários (T01 a T20) com resultado esperado e evidência mínima |
| [📝 Ficha de avaliação](templates/avaliacao-de-aplicacao.md) | Modelo para registrar uso, dados, componentes e decisão |
| [⚠️ Registro de riscos](templates/registro-de-riscos.md) | Ficha por cenário com priorização e exemplo preenchido |
| [✅ Checklist](docs/checklist.md) | Condições antes do piloto, da conexão de dados e da liberação |
| [📄 Resumo executivo](docs/resumo-executivo.pdf) | Seis páginas para quem decide |

## Estrutura do repositório

~~~text
seguranca-ia-empresarial/
├── README.md                  visão geral e caminhos de leitura
├── assets/                    capa, camadas de defesa, matriz de risco e ciclo de vida (SVG)
├── docs/
│   ├── estudo.md              estudo completo (22 seções)
│   ├── pseudocodigo.md        oito algoritmos de controle
│   ├── arquitetura-rag.md     busca em documentos
│   ├── agentes.md             ações, aprovação e idempotência
│   ├── hugging-face.md        homologação de modelos
│   ├── modelos-preditivos.md  limiar, grupos e desvio
│   ├── governanca.md          privacidade e fornecedores
│   ├── operacao.md            monitoramento e incidentes
│   ├── plano-de-testes.md     T01 a T20
│   ├── checklist.md · evidencias.md · referencias.md
│   └── guia-visual.pdf · resumo-executivo.pdf
└── templates/                 ficha de avaliação e registro de riscos
~~~

## Método e limites

O conteúdo combina revisão narrativa de fontes primárias e recomendações de arquitetura. Os cenários, valores e resultados esperados são fictícios. O desempenho e a conformidade de uma aplicação concreta dependem de avaliação própria.

---

<p align="center">
  <b><a href="https://github.com/Luiz-ESF">Luiz Eduardo S. Farias</a></b><br/>
  <sub>Engenharia da Computação · PUC Goiás</sub><br/><br/>
  <a href="https://www.linkedin.com/in/luiz-eduardo-santana-farias-263052251/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://github.com/Luiz-ESF"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>
</p>
