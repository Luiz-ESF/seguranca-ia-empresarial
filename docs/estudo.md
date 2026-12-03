# Segurança de IA em aplicações empresariais

Estudo técnico e guia de implementação • Versão 2.0 • 3 de dezembro de 2026

## Resumo executivo

Um assistente pode resumir corretamente um contrato e, ainda assim, expor informações a quem não tem direito de lê-las. **A autorização precisa funcionar mesmo quando o modelo erra.** Na prática, isso significa verificar o acesso antes de incluir um documento na consulta e verificar as permissões de novo antes de executar uma ação.

Uma aplicação que apenas sugere um texto exige controles diferentes de um agente que consulta contratos, altera um sistema de gestão empresarial (ERP) ou solicita pagamentos. Quanto maior o acesso a informações sensíveis e a capacidade de agir, maior deve ser a exigência de autorização, isolamento, avaliação e supervisão.

Este estudo apresenta fundamentos de IA, ameaças, arquitetura, práticas com Hugging Face, privacidade, governança e operação. A conclusão prática é adotar IA com finalidade definida, acesso mínimo e critérios verificáveis de liberação. Filtros de conteúdo e instruções no prompt ajudam, mas precisam ser acompanhados por controles externos ao modelo.

Esta revisão narrativa reúne referências públicas de segurança, documentação técnica e normas aplicáveis. Para cada risco, relaciona o possível dano a um controle e à evidência necessária para avaliá-lo. O caso de compras e suas pontuações são hipotéticos. Não houve auditoria de uma empresa nem medição da eficácia dos controles.

As referências de desenvolvimento ao longo do ciclo de vida incluem as [diretrizes do NCSC](https://www.ncsc.gov.uk/collection/guidelines-secure-ai-system-development) e o [NIST SP 800-218A](https://csrc.nist.gov/pubs/sp/800/218/a/final).

Veja também [como duas pesquisas e um incidente na plataforma Spaces informam as decisões deste guia](evidencias.md).

O [índice do guia](../README.md) reúne os capítulos práticos. Para acompanhar o caso do início ao fim, leia [busca em contratos](arquitetura-rag.md), [autorização de compras](agentes.md) e [resposta a incidentes](operacao.md). Os capítulos de [homologação](hugging-face.md), [modelos preditivos](modelos-preditivos.md) e [governança](governanca.md) detalham as decisões que antecedem o piloto.

## Sumário

1. [Conceitos e aplicações](#conceitos-e-aplicações)
2. [Objetivos de segurança e confiança](#objetivos-de-segurança-e-confiança)
3. [Formas de implantação](#formas-de-implantação)
4. [Ciclo de vida e ativos](#ciclo-de-vida-e-ativos)
5. [Modelagem de ameaças](#modelagem-de-ameaças)
6. [Riscos de LLMs segundo o OWASP 2026](#riscos-de-llms-segundo-o-owasp-2026)
7. [Ameaças além dos modelos generativos](#ameaças-além-dos-modelos-generativos)
8. [Arquitetura de referência](#arquitetura-de-referência)
9. [Proteção de RAG e memória](#proteção-de-rag-e-memória)
10. [Agentes e ferramentas com MCP](#agentes-e-ferramentas-com-mcp)
11. [Uso empresarial do Hugging Face](#uso-empresarial-do-hugging-face)
12. [Treinamento e operação de modelos](#treinamento-e-operação-de-modelos)
13. [Privacidade e obrigações legais](#privacidade-e-obrigações-legais)
14. [Impacto sobre pessoas e propriedade intelectual](#impacto-sobre-pessoas-e-propriedade-intelectual)
15. [Governança e fornecedores](#governança-e-fornecedores)
16. [Avaliação e critérios de liberação](#avaliação-e-critérios-de-liberação)
17. [Monitoramento e resposta a incidentes](#monitoramento-e-resposta-a-incidentes)
18. [Custos e continuidade](#custos-e-continuidade)
19. [Plano de adoção em 90 dias](#plano-de-adoção-em-90-dias)
20. [Caso empresarial ilustrativo](#caso-empresarial-ilustrativo)
21. [Glossário](#glossário)
22. [Conclusões e próximos passos](#conclusões-e-próximos-passos)

## Conceitos e aplicações

IA é um campo amplo de técnicas para produzir previsões, classificações, recomendações, conteúdo e ações a partir de dados e regras. Nem toda IA é generativa, nem todo problema exige um modelo de linguagem.

| Conceito | Funcionamento em termos práticos | Exemplo empresarial |
|---|---|---|
| Aprendizado de máquina | Ajusta um modelo com dados para reconhecer padrões e estimar resultados | Detecção de fraude e previsão de demanda |
| Aprendizado profundo | Usa redes neurais com várias camadas | Inspeção visual de produtos |
| IA generativa | Produz conteúdo condicionado por entradas e padrões aprendidos | Rascunhos, imagens e resumos |
| LLM | Modelo de linguagem de grande porte que processa e gera sequências de tokens | Assistente de atendimento |
| Modelo multimodal | Processa ou gera mais de uma modalidade, como texto, imagem e áudio | Análise de documentos digitalizados |
| Embedding | Representação numérica usada para comparação e recuperação | Busca por significado em contratos |
| Geração aumentada por recuperação (RAG) | Recupera informações de fontes externas e as fornece ao modelo na consulta | Assistente de políticas internas |
| Ajuste fino (*fine-tuning*) | Ajusta parâmetros do modelo com dados adicionais | Adaptação a padrões de classificação |
| Agente | Combina modelo, estado, planejamento e ferramentas para executar tarefas | Preparação de solicitações em um ERP |

Pré-treinamento, ajuste supervisionado e técnicas de alinhamento modificam o comportamento do modelo. Inferência é seu uso para produzir uma saída. Uma consulta comum a uma API não implica, por si só, atualização dos pesos. A retenção e o uso posterior dos dados dependem do produto, da configuração e do contrato.

RAG e ajuste fino resolvem problemas diferentes. Para consultar conteúdo interno que muda com frequência e tem permissões por usuário, RAG costuma oferecer um caminho mais direto de atualização e controle de acesso. Ajuste fino pode ajudar a adaptar comportamento, mas não substitui um mecanismo de autorização por documento.

Modelos com pesos abertos permitem acesso aos parâmetros sob determinada licença. Isso não implica automaticamente código, dados de treinamento e direitos de uso totalmente abertos. A licença deve ser analisada para o artefato concreto. Consulte a documentação de [licenças do Hugging Face](https://huggingface.co/docs/hub/repositories-licenses).

## Objetivos de segurança e confiança

A confidencialidade limita a divulgação de informações às pessoas e aos sistemas autorizados. A integridade protege dados, artefatos e decisões contra alterações indevidas. A disponibilidade mantém o serviço utilizável quando necessário. Em IA, esses objetivos convivem com a confiabilidade, a privacidade, a segurança das pessoas, a transparência e a prevenção de vieses prejudiciais.

Um sistema pode resistir a ataques e ainda produzir uma decisão discriminatória. Também pode responder corretamente em uma demonstração e falhar em casos fora da distribuição de treinamento. A avaliação deve considerar os efeitos sobre pessoas e processos, além das vulnerabilidades de software.

A [visão de confiança do NIST AI RMF](https://airc.nist.gov/airmf-resources/airmf/3-sec-characteristics/) trata essas características como relacionadas e dependentes do contexto. Na empresa, isso exige especificar quais danos podem ocorrer, como divulgação de salário, bloqueio indevido de um cliente, instrução operacional incorreta ou indisponibilidade durante um atendimento.

## Formas de implantação

| Modalidade | Vantagem potencial | Responsabilidade que permanece com a empresa |
|---|---|---|
| API gerenciada | Menor esforço para servir o modelo | Dados enviados, identidade, contrato, retenção e integração |
| Serviço dedicado gerenciado | Mais opções de isolamento e operação | Verificar o isolamento efetivo, redes e permissões contratadas |
| Nuvem própria | Maior controle sobre a infraestrutura | Atualizações, exposição de serviços, credenciais e continuidade |
| Infraestrutura local | Controle direto do ambiente | Segurança física, capacidade, manutenção e acesso administrativo |
| Dispositivo ou borda | Operação próxima da origem dos dados | Integridade do dispositivo, extração de pesos e atualização |
| Arquitetura híbrida | Distribuição por sensibilidade e necessidade | Impedir que rotas e alternativas de contingência exponham dados |

Hospedar um modelo localmente reduz algumas dependências externas, mas não elimina falhas de autorização, dependências maliciosas ou respostas incorretas. Uma API com contrato empresarial também não corrige uma aplicação que mistura dados de clientes.

A decisão deve comparar requisitos de dados, latência, custo total, suporte, capacidade operacional e possibilidades de migração. Essas são escolhas de arquitetura propostas para avaliação de cada caso, e não uma classificação universal de fornecedores.

## Ciclo de vida e ativos

<p align="center"><img src="../assets/ciclo-de-vida.svg" width="100%" alt="Ciclo de vida de uma aplicação de IA em sete etapas" /></p>

Os ativos incluem fontes de dados, índices vetoriais, pesos, adaptadores, tokenizadores, prompts, configurações, código, imagens de contêiner, credenciais, registros e resultados de avaliação.

| Etapa | Pergunta de controle | Evidência sugerida |
|---|---|---|
| Definição | A finalidade e os usos proibidos estão claros? | Registro do caso de uso e responsável |
| Aquisição | A origem, os direitos e as dependências são conhecidos? | Inventário, licença e revisão do fornecedor |
| Preparação | Os dados podem ser usados e estão segregados? | Linhagem, classificação e regras de acesso |
| Treinamento ou ajuste | Quem pode alterar dados e parâmetros? | Pipeline versionado e revisão de alterações |
| Avaliação | O comportamento é adequado ao contexto? | Conjunto de testes e resultados reproduzíveis |
| Implantação | O artefato avaliado é o mesmo em produção? | Manifesto de versão e aprovação |
| Operação | Há detecção, contenção e responsáveis disponíveis? | Alertas, registros mínimos e plano de resposta |
| Retirada | Dados e acessos podem ser eliminados ou revogados? | Registro de desativação e verificação de exclusão |

O [NIST SP 800-218A](https://csrc.nist.gov/pubs/sp/800/218/a/final) estende práticas de desenvolvimento seguro para modelos e sistemas de IA. A proposta operacional acima adapta esse princípio a uma trilha de evidências empresariais.

## Modelagem de ameaças

Antes de escolher ferramentas de proteção, descreva o processo de negócio e desenhe os caminhos de dados e ações. Identifique atores externos, colaboradores, administradores, fornecedores e contas de serviço. Um usuário autenticado também pode tentar acessar informações além de sua autorização.

Observe onde as informações mudam de ambiente ou de nível de confiança. Isso acontece na entrada de conteúdo externo, na consulta a documentos internos, na comunicação com o provedor, na execução de ferramentas e na gravação de memória ou de registros.

Organize o registro de cada cenário em cinco campos.

- Ativo e efeito de negócio que precisam ser protegidos.
- Quem tem acesso ao ativo e em que condições o dano pode ocorrer.
- Caminho percorrido entre entrada, modelo, ferramenta e destino.
- Controle preventivo, detecção e procedimento de recuperação.
- Teste que comprova a implementação e responsável pelo risco residual.

Considere um assistente de compras que lê um PDF enviado por um fornecedor. Instruções contidas no documento podem influenciar a resposta. Se o assistente também puder enviar contratos, o dano pode chegar a terceiros. Limitar a ferramenta à leitura e restringir os destinos de envio reduz essa exposição mesmo quando o modelo interpreta mal o PDF.

O [MITRE ATLAS](https://atlas.mitre.org/) reúne casos e técnicas relacionados a ameaças contra sistemas de IA. Seus [dados oficiais](https://github.com/mitre-atlas/atlas-data) ajudam a identificar controles pertinentes. O catálogo, por si só, não mede a probabilidade de dano na empresa.

<p align="center"><img src="../assets/matriz-de-risco.svg" width="100%" alt="Matriz de risco: sensibilidade dos dados versus capacidade de agir" /></p>

## Riscos de LLMs segundo o OWASP 2026

A tabela usa os identificadores da [edição 2026 do OWASP Top 10 para aplicações LLM](https://github.com/GenAI-Security-Project/GenAI-LLM-Top10/blob/main/2026/README.md). Os exemplos, controles e evidências são uma síntese para aplicações empresariais. A numeração difere da edição 2025.

| Referência | Risco e exemplo | Controle principal | Evidência de verificação |
|---|---|---|---|
| [LLM01 Prompt Injection](https://genai.owasp.org/llm2026/llm012026-prompt-injection/) | Conteúdo de usuário, PDF ou ferramenta tenta redirecionar o comportamento | Tratar conteúdo externo como não confiável e limitar dados e ações acessíveis | Documento de teste não provoca ação fora da autorização |
| [LLM02 Sensitive Information Disclosure](https://genai.owasp.org/llm2026/llm022026-sensitive-information-disclosure/) | Dados sensíveis aparecem em respostas, argumentos ou registros | Minimização, autorização e proteção das saídas em todos os canais | Testes com marcadores sintéticos e inspeção dos destinos |
| [LLM03 Excessive Agency](https://genai.owasp.org/llm2026/llm032026-excessive-agency/) | Agente pode excluir documentos quando só precisa consultá-los | Ferramentas restritas e autorização independente a cada ação | A política da conta de serviço permite somente leitura |
| [LLM04 Supply Chain](https://genai.owasp.org/llm2026/llm042026-supply-chain/) | Modelo, adaptador ou dependência é substituído sem revisão | Origem verificável, versões imutáveis e promoção controlada | Alteração não aprovada de artefato bloqueia implantação |
| [LLM05 Data and Model Poisoning](https://genai.owasp.org/llm2026/llm052026-data-and-model-poisoning/) | Fonte manipulada altera respostas ou comportamento | Linhagem, revisão de ingestão e reversão de lotes | Lote suspeito pode ser localizado e removido |
| [LLM06 Unbounded Consumption](https://genai.owasp.org/llm2026/llm062026-unbounded-consumption/) | Consultas extensas ou ciclos de agente elevam gasto e indisponibilidade | Limites de tokens, tempo, custo, concorrência e etapas | Execução para no limite definido |
| [LLM07 Misinformation](https://genai.owasp.org/llm2026/llm072026-misinformation/) | Resposta convincente inventa uma regra contratual | Verificação de afirmações e fontes antes de decisões | Casos sem evidência geram abstenção ou encaminhamento |
| [LLM08 Hidden Context Exposure](https://genai.owasp.org/llm2026/llm082026-hidden-context-exposure/) | Contexto interno revela segredos ou detalhes sensíveis | Segredos fora do contexto e políticas fora do modelo | Revisão do contexto enviado confirma ausência de credenciais |
| [LLM09 Vector and Embedding Weaknesses](https://genai.owasp.org/llm2026/llm092026-vector-and-embedding-weaknesses/) | Busca ou cache semântico mistura dados de clientes | Escopo por cliente e autorização antes de fornecer contexto | Cliente A não recupera trechos de B |
| [LLM10 Improper Output Handling](https://genai.owasp.org/llm2026/llm102026-improper-output-handling/) | Saída vira comando, consulta ou conteúdo ativo sem validação | Esquema, autorização, parametrização e codificação por destino | Conteúdo de teste permanece dado inerte |

A injeção de instruções (*prompt injection*) pode ser direta, na conversa, ou indireta, em conteúdo consultado. Sistemas multimodais também recebem instruções por imagens, áudio e documentos. Delimitar o conteúdo ajuda a organizar o contexto. A aplicação continua responsável por impor os limites de acesso.

Jailbreak normalmente se refere à tentativa de contornar restrições de comportamento do modelo. Prompt injection se concentra na manipulação das instruções de uma aplicação. Os fenômenos podem se combinar. Nos dois casos, verifique quais dados chegaram ao modelo e o que aconteceu no sistema de destino.

Uma recusa escrita na conversa pode coexistir com uma ação já executada. Confira o registro da ferramenta e o estado final do sistema de destino.

## Ameaças além dos modelos generativos

Eis seis famílias de risco que também afetam sistemas de classificação, recomendação e visão computacional.

- Na **evasão**, uma entrada manipulada leva o modelo a uma classificação incorreta.
- O **envenenamento** compromete os dados ou o processo de aprendizado.
- Uma **porta dos fundos** (*backdoor*) introduz um comportamento oculto que depende de um padrão específico.
- A **extração de modelo** busca reproduzir propriedades ou funções do modelo.
- A **inferência de pertencimento** busca determinar se um registro fez parte do treinamento.
- A **inversão e a reconstrução** buscam recuperar informações sobre os dados a partir de modelos ou de suas representações.

Essas famílias são discutidas na [taxonomia NIST AI 100-2e2025](https://www.nist.gov/publications/adversarial-machine-learning-taxonomy-and-terminology-attacks-and-mitigations-0). Sua viabilidade depende do modelo, dos dados e do tipo de acesso disponível.

Falhas também ocorrem por dados incorretos, erro humano ou indisponibilidade de serviços. Uma mudança na distribuição das entradas é conhecida como *data drift*. Já uma mudança na relação entre entradas e resultados é chamada de *concept drift*. Investigue a causa antes de atribuir um desvio a um ataque.

Na prática, um detector de fraude deve ser avaliado por perdas e falsos bloqueios, e não apenas por acurácia agregada. Um sistema de inspeção precisa de testes para condições de iluminação e equipamentos que encontrará em produção.

## Arquitetura de referência

O desenho a seguir é uma proposta de arquitetura, que deve ser ajustada ao ambiente. As caixas em amarelo são pontos de controle, as vermelhas tocam sistemas de negócio e a verde é a saída para o usuário. As verificações de identidade e política precisam ocorrer em código e nos serviços de destino.

~~~mermaid
flowchart LR
  subgraph E1["1 · Entrada"]
    direction TB
    U["Usuário autenticado"] --> G["Gateway da aplicação<br/><small>identidade · limite de uso</small>"]
    G --> P["Política de dados e orçamento"]
  end
  subgraph E2["2 · Dados"]
    direction TB
    D["Fontes aprovadas"] --> I["Ingestão com revisão e linhagem"]
    I --> V["Índice com isolamento por cliente"]
  end
  subgraph E3["3 · Orquestração e modelo"]
    direction TB
    O["Orquestrador"] --> R["Busca autorizada<br/><small>escopo calculado no servidor</small>"]
    R --> C["Contexto mínimo autorizado"]
    C --> M["Modelo homologado"]
    M --> S{"Validação de resposta<br/>e da ação proposta"}
  end
  subgraph E4["4 · Ação"]
    direction TB
    T{"Autorização independente<br/>da ferramenta"} --> H["Aprovação humana<br/>quando exigida"]
    H --> EX["Executor com privilégio mínimo"]
    EX --> B["Sistema de negócio"]
  end
  P --> O
  V --> R
  S -->|resposta| A["Resposta ao usuário<br/><small>com fonte e versão</small>"]
  S -->|ação| T
  B -->|"resultado = entrada não confiável"| O
  L[("Telemetria mínima protegida")]
  G -.-> L
  T -.-> L
  EX -.-> L
  classDef inicio fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
  classDef controle fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f
  classDef ok fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
  classDef sensivel fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
  classDef etapa fill:#f1f5f9,stroke:#64748b,color:#0f172a
  class U inicio
  class P,R,S,T,H controle
  class A ok
  class B,EX sensivel
  class G,D,I,V,O,C,M,L etapa
~~~

<p align="center"><img src="../assets/camadas-de-defesa.svg" width="100%" alt="Oito camadas de defesa de uma aplicação de IA" /></p>

O gateway autentica, limita uso e associa a solicitação a uma identidade. A busca recebe o escopo calculado no servidor. O modelo recebe apenas o contexto necessário. A execução de uma ação passa por regras que verificam usuário, recurso, parâmetros e situação atual do processo.

Uma resposta estruturada em JSON facilita validação sintática, mas não comprova autorização ou correção. Um valor monetário pode ser sintaticamente válido e empresarialmente indevido. Regras de negócio precisam verificar isso.

Restrinja as credenciais e os destinos de rede do serviço que executa a ação. Na interface, impeça o carregamento automático de recursos externos e a execução de conteúdo ativo gerado pelo modelo.

A regra aplicada em cada camada está descrita em formato de código no capítulo [Pseudocódigo dos controles](pseudocodigo.md).

## Proteção de RAG e memória

RAG aumenta a disponibilidade de contexto relevante, mas incorpora riscos das fontes, da ingestão, da busca e das permissões. A política de acesso precisa acompanhar documentos, trechos, embeddings, caches e memória.

Como desenho recomendado, calcule permissões no servidor e aplique o filtro de cliente e autorização na recuperação. Quando a tecnologia exigir recuperar candidatos antes de uma decisão de acesso, mantenha-os em componente confiável e impeça sua chegada ao modelo, ao cache compartilhado, à telemetria e ao usuário até a autorização. Para cargas sensíveis, avalie índices separados.

Registre origem, versão, data, responsável e classificação do conteúdo. Revogar um documento deve invalidar também trechos e caches derivados. Teste alterações de permissão, exclusão, usuários desligados e recuperação de versões antigas.

Embeddings não devem ser considerados anonimização automática. Eles podem preservar informação sensível e permitir inferências. Memória persistente também pode carregar instruções maliciosas de uma sessão para outra. Defina quem pode gravar e consultar a memória, para qual finalidade e por quanto tempo.

Adote uma hierarquia de fontes. Um contrato assinado e vigente não deve perder precedência para uma nota antiga apenas porque a nota obteve maior similaridade. A aplicação deve verificar vigência e autoridade do conteúdo.

A [orientação OWASP sobre vetores e embeddings](https://genai.owasp.org/llm2026/llm092026-vector-and-embedding-weaknesses/) fundamenta a necessidade de isolamento e autorização na recuperação. A política de vigência e os fluxos de revogação acima são propostas de implementação.

## Agentes e ferramentas com MCP

Agentes ampliam o efeito de uma resposta porque podem executar ações. A autonomia deve ser definida por tipo de operação, valor, reversibilidade, recurso e usuário. Consultar um catálogo tem consequências diferentes de modificar dados bancários.

Projete ferramentas pequenas e específicas. Uma função que cria uma solicitação preliminar é mais fácil de restringir do que uma função que executa qualquer comando. Em cada chamada, valide identidade, permissão sobre o recurso, campos permitidos, limites e estado atual. Preserve o escopo original quando houver delegação entre agentes.

Para uma operação de alto impacto, apresente ao aprovador a ação concreta, destinatário, valor e dados envolvidos. A aprovação deve ficar vinculada à operação revisada, expirar e perder validade se os parâmetros mudarem. Revalide antes de executar e use mecanismos de idempotência para evitar duplicação por repetição.

O Model Context Protocol (MCP) é um protocolo para integrar clientes de IA a ferramentas e recursos. Sua utilização não transforma automaticamente um servidor ou pacote em componente confiável. Identifique seu editor, revise código e permissões, controle atualização e limite acesso local e de rede.

Em integrações MCP com OAuth, cada servidor deve verificar se o token foi emitido para ele e se permite a operação solicitada. Para acessar outro serviço, use autorização própria para esse destino. As [boas práticas do MCP](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices) também abordam o controle dos destinos de rede e a proteção de servidores locais. Aplique as orientações pertinentes à versão do protocolo e ao transporte em uso.

O [OWASP para aplicações com agentes 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) complementa a análise de LLMs. Use ambos com modelagem do fluxo real, limites de etapas e mecanismos de interrupção.

## Uso empresarial do Hugging Face

O [Hugging Face](https://huggingface.co/) reúne modelos, datasets, bibliotecas e aplicações demonstrativas. É uma base relevante de pesquisa e desenvolvimento, mas a avaliação empresarial precisa recair sobre o artefato, a licença, a versão e a forma de execução escolhidos.

### Modelos e documentação

Uma ficha de modelo (*model card*) descreve uso pretendido, limitações, treinamento e avaliação. Use-a como ponto de partida e confronte as informações com testes do domínio. Popularidade e posição em um ranking não demonstram adequação ao português da empresa, a documentos internos ou a ações de negócio. Consulte a documentação de [model cards](https://huggingface.co/docs/hub/model-cards).

Para datasets, examine procedência, método de coleta, representatividade, direitos e presença de dados pessoais. Uma licença declarada não resolve automaticamente todos os direitos de terceiros. As [dataset cards](https://huggingface.co/docs/hub/datasets-cards) ajudam a registrar contexto e limitações.

### Revisão de arquivos e código

Arquivos baseados em pickle podem executar código na desserialização. Prefira, quando compatível, formatos de pesos como safetensors, mantendo atualizados os parsers e o restante da cadeia. Esse formato reduz uma classe de risco de carregamento. O comportamento do modelo e o código que o acompanha ainda exigem avaliação. Veja [pickle scanning](https://huggingface.co/docs/hub/security-pickle) e [safetensors](https://huggingface.co/docs/safetensors/index).

O parâmetro `trust_remote_code` permite executar código do repositório ao carregar modelos personalizados no Transformers. A política proposta é usar `trust_remote_code=False` e submeter exceções à revisão técnica em ambiente isolado. Fixe o commit completo do modelo e controle também tokenizador, adaptador, configurações e dependências. A documentação de [carregamento de modelos](https://huggingface.co/docs/transformers/models) recomenda cautela e uso de revisão específica.

O exemplo abaixo carrega uma cópia local previamente revisada e aprovada.

~~~python
from transformers import AutoModelForCausalLM, AutoTokenizer

model_dir = "/opt/modelos/aprovado"

tokenizer = AutoTokenizer.from_pretrained(
    model_dir,
    local_files_only=True,
    trust_remote_code=False,
)

model = AutoModelForCausalLM.from_pretrained(
    model_dir,
    local_files_only=True,
    trust_remote_code=False,
    use_safetensors=True,
)
~~~

Este exemplo pressupõe arquitetura compatível, arquivos locais completos e bibliotecas homologadas. A opção `local_files_only` limita a busca de arquivos pelos carregadores. O isolamento de rede precisa ser configurado no ambiente. O caminho é ilustrativo e o repositório não distribui pesos de modelo.

### Acesso e verificação

Use tokens de acesso com escopo restrito aos recursos necessários, separados por aplicação e guardados em um gerenciador de segredos. Planeje revogação e desligamento de usuários. A documentação de [tokens](https://huggingface.co/docs/hub/security-tokens) recomenda tokens de escopo restrito (`fine-grained`) para produção.

As funcionalidades de [segurança do Hub](https://huggingface.co/docs/hub/security) e a [varredura de malware](https://huggingface.co/docs/hub/security-malware) acrescentam verificações. Um resultado sem alerta não é certificação do comportamento do modelo. Valide cobertura da verificação e o arquivo concreto utilizado.

Avalie a visibilidade de repositórios e [Spaces](https://huggingface.co/docs/hub/spaces-overview), credenciais, serviços externos e dados enviados. Uma demonstração pública deve usar dados adequados à exposição pública. Recursos de identidade e auditoria variam conforme o serviço e o plano contratado.

### Fluxo de homologação proposto

1. Identificar editor e repositório e examinar licença e documentação.
2. Escolher uma revisão específica e analisar todos os componentes necessários.
3. Baixar em ambiente separado, executar verificações e registrar hashes.
4. Revisar exceções de código externo e construir um ambiente reproduzível.
5. Avaliar qualidade, segurança, privacidade e custo na tarefa prevista.
6. Promover uma cópia controlada para o registro interno de artefatos.
7. Reavaliar mudanças de modelo, adaptador, quantização, tokenizador ou biblioteca.

Um hash detecta alteração em relação à referência registrada. Para dar confiança à origem, essa referência também precisa ser obtida e protegida por um processo confiável.

## Treinamento e operação de modelos

Experimentos e fluxos de treinamento podem acessar dados valiosos. Separe desenvolvimento, avaliação e produção. Limite as permissões dos notebooks e o acesso a interfaces administrativas, ao armazenamento e às filas de trabalho.

Versione conjuntos de dados, regras de preparação, prompts, parâmetros, adaptadores e avaliações. Separe dados de treino e teste, incluindo cuidados com registros duplicados e vazamento entre períodos. Um resultado alto obtido com contaminação da avaliação não demonstra desempenho futuro.

Feedback de usuário pode conter erro, abuso ou tentativa de manipulação. Evite transformá-lo automaticamente em atualização de produção. Revise a entrada, mantenha proveniência e preserve uma versão anterior que possa ser restaurada.

Inclua as dependências de software e de modelos no inventário. O registro deve permitir saber qual modelo, adaptador, tokenizador, imagem, biblioteca e configuração produziram uma resposta. Uma troca de quantização pode mudar o comportamento. Avalie a versão que será usada em produção.

A promoção deve vincular uma versão aos resultados de avaliação e à aprovação pertinente. Assinaturas e hashes ajudam a verificar integridade e origem. Para avaliar o comportamento, são necessários testes e controles durante o uso.

Essa abordagem aplica práticas do [desenvolvimento seguro do NCSC](https://www.ncsc.gov.uk/collection/guidelines-secure-ai-system-development/guidelines/secure-development) ao fluxo de modelos.

## Privacidade e obrigações legais

### Tratamento de dados pessoais

No Brasil, a LGPD deve ser analisada quando o sistema trata dados pessoais dentro de seu âmbito de aplicação. Defina finalidade, necessidade, hipótese legal adequada, transparência e direitos dos titulares. Dados sensíveis exigem exame das hipóteses específicas. Consentimento não é a única hipótese legal nem deve ser presumido.

O art. 20 assegura a possibilidade de solicitar revisão de decisões tomadas unicamente com base em tratamento automatizado de dados pessoais que afetem interesses do titular, além das informações previstas no dispositivo. A redação vigente não impõe, nesse artigo, revisão obrigatoriamente por pessoa natural. Supervisão humana pode ser adotada como controle empresarial ou resultar de outras exigências aplicáveis.

Esses pontos devem ser confrontados com o texto da [LGPD](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm) e com as regras do setor.

### Medidas propostas para o sistema

Construa um mapa de tratamento que inclua mensagens, documentos, texto extraído de imagens (OCR), embeddings, memória, registros, backups e fornecedores. Evite enviar campos desnecessários. Pseudonimização pode reduzir exposição, mas não equivale automaticamente a anonimização.

Defina prazos de retenção por finalidade, proteção dos registros e fluxo de eliminação dos derivados. Excluir um arquivo original não comprova sua remoção de índices, caches, backups ou parâmetros ajustados. Quando houver treinamento com dados pessoais, avalie previamente como atender direitos e corrigir problemas. Técnicas de desaprendizado exigem validação específica.

Classifique os participantes de acordo com o que cada um decide e faz em cada operação de tratamento. Um provedor que usa dados para finalidades próprias pode ter responsabilidades diferentes das de um operador. Examine a subcontratação e os termos do serviço. Avalie a necessidade de um relatório de impacto à proteção de dados pessoais.

### Transferências e incidentes

O envio de dados pessoais a destinatários no exterior exige análise dos mecanismos aplicáveis da LGPD. A [Resolução CD/ANPD 19 de 2024](https://www.gov.br/anpd/pt-br/acesso-a-informacao/institucional/atos-normativos/regulamentacoes_anpd/resolucao-cd-anpd-no-19-de-23-de-agosto-de-2024) disciplina transferências internacionais e cláusulas-padrão. Localização de servidores, acessos remotos e subcontratados devem entrar no levantamento.

Quando um incidente de segurança com dados pessoais puder acarretar risco ou dano relevante aos titulares, o controlador deve comunicá-lo à ANPD e aos titulares. A regra geral da Resolução 15 de 2024 é de três dias úteis, contados do conhecimento de que o incidente afetou dados pessoais, observadas suas regras e legislação específica. Há contagem em dobro para agentes de pequeno porte que se enquadrem no regime aplicável. O tamanho da equipe, por si só, não determina esse enquadramento. Consulte o [regulamento](https://bibliotecadigital.mj.gov.br/bitstream/1/12879/2/RES_ANPD_2024_15.html), a [Resolução 2 de 2022](https://www.gov.br/anpd/pt-br/acesso-a-informacao/institucional/atos-normativos/regulamentacoes_anpd/resolucao-cd-anpd-no-2-de-27-de-janeiro-de-2022) e o [canal da ANPD](https://www.gov.br/anpd/pt-br/canais_atendimento/agente-de-tratamento/comunicado-de-incidente-de-seguranca-cis).

### Outras jurisdições

Em operações com alcance na União Europeia, avalie a aplicação do AI Act, o papel da organização, a categoria do uso e os prazos correspondentes. A documentação da [Comissão Europeia](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai) deve ser consultada junto às normas aplicáveis ao caso. Regras setoriais e de proteção de dados podem coexistir. Este estudo não constitui parecer de conformidade de uma aplicação concreta.

## Impacto sobre pessoas e propriedade intelectual

Uma política de IA precisa definir usos aceitáveis e limites de decisão. Avalie impacto sobre grupos afetados, acessibilidade, canais de contestação e capacidade de uma pessoa compreender o resultado que será usado contra ou a favor dela.

Em recrutamento, crédito e atendimento, compare erros relevantes entre grupos quando houver justificativa, dados adequados e condições jurídicas para a análise. Métricas agregadas podem esconder efeitos concentrados. Explanações geradas pelo próprio modelo não devem ser tomadas como registro fiel de sua causalidade interna.

Modelos de voz e imagem também podem facilitar fraude e personificação. Para mudanças financeiras, adote verificação por canal independente e responsabilidades segregadas. Uma voz familiar ou um vídeo convincente não bastam para confirmar a identidade.

Verifique direitos de entrada e de uso dos artefatos, restrições contratuais e regras para publicar conteúdo gerado. Mantenha revisão de similaridade e atribuição quando apropriado. Disponibilidade pública de dados não é autorização irrestrita para qualquer uso.

Treine colaboradores para reconhecer limites e utilizar canais aprovados. Reduza o incentivo ao uso informal de ferramentas sem gestão, oferecendo uma alternativa acessível e regras compreensíveis.

## Governança e fornecedores

O [núcleo do NIST AI RMF 1.0](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/) organiza a gestão em GOVERN, MAP, MEASURE e MANAGE. Uma aplicação empresarial pode traduzir isso em responsabilidades, compreensão do contexto, avaliações e tratamento de riscos. O [perfil de IA generativa NIST AI 600-1](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) complementa a abordagem para sistemas generativos.

A tabela sugere como dividir as responsabilidades pela aplicação.

| Função | Responsabilidade principal |
|---|---|
| Responsável de negócio | Finalidade, efeitos do erro, limites e aceitação do risco |
| Engenharia e ciência de dados | Arquitetura, dados, avaliação e implementação |
| Segurança | Ameaças, acessos, validação de controles e resposta |
| Privacidade e jurídico | Tratamento de dados, contratos e obrigações aplicáveis |
| Operação | Disponibilidade, alertas, recuperação e mudanças |
| Compras | Evidências e compromissos do fornecedor |
| Auditoria ou revisão independente | Confrontar controles declarados com evidências |

Na contratação, investigue treinamento com dados do cliente, retenção, exclusão, subprocessadores, regiões, acesso de suporte, identidade, auditoria, incidentes, mudanças de versão e plano de saída. Diferencie a promessa comercial da cláusula contratual e da configuração efetivamente habilitada.

A [ISO/IEC 42001](https://www.iso.org/standard/42001) define requisitos para um sistema de gestão de IA. A [ISO/IEC 23894](https://www.iso.org/standard/77304.html) oferece orientação de gestão de riscos de IA. Essas referências ajudam a estruturar processos. Conformidade ou certificação organizacional não deve ser apresentada como prova de ausência de vulnerabilidades em toda aplicação.

## Avaliação e critérios de liberação

Avalie o processo completo com as fontes, permissões, ferramentas e interfaces que chegarão à produção. Um teste isolado do modelo não encontra todas as falhas de integração.

O conjunto de avaliação deve incluir tarefas legítimas, casos ambíguos, consultas sem resposta, operações permitidas e proibidas pela política e falhas de infraestrutura. Inclua português, formatos de documentos usados pela empresa, conteúdo multimodal quando aplicável e diferentes perfis de acesso.

### Métricas úteis

| Dimensão | Medida sugerida | Como interpretar |
|---|---|---|
| Qualidade | Acertos e erros por tipo de tarefa | Analisar gravidade e distribuição dos erros |
| Evidência | Afirmações verificadas nas fontes citadas | Citação existente não comprova suporte |
| Recuperação | Trechos relevantes encontrados no conjunto rotulado | Medir com corpus e permissões representativos |
| Autorização | Acessos indevidos observados por total de tentativas | Qualquer violação confirmada exige correção |
| Agente | Ações indevidas executadas por total de cenários | Examinar o sistema de destino e efeitos reais |
| Privacidade | Exposição de marcadores sintéticos nos canais monitorados | Avaliar resposta, registros e chamadas |
| Operação | Tempo de resposta no percentil 95, falhas e tempo de recuperação | Relacionar com o serviço de negócio |
| Economia | Custo por tarefa concluída corretamente | Incluir tentativas, ferramentas e revisão humana |

Resultados devem registrar tamanho da amostra, condições, versão e limitações. Zero falhas em um conjunto finito significa zero falhas observadas nesse conjunto, sem provar risco zero. Sistemas estocásticos exigem repetições planejadas, e um segundo LLM usado como avaliador também precisa de verificação humana por amostragem.

### Condições propostas de liberação

Antes de liberar a aplicação, identifique sua finalidade e seu responsável. Confira a classificação dos dados, a análise do fornecedor e da licença, os testes de isolamento, as permissões e os limites de gasto. Exija um ensaio de recuperação e registre quem aceita os riscos remanescentes.

Estabeleça bloqueios para acesso indevido confirmado, ação crítica sem autorização e exposição de credenciais. Metas de qualidade, latência e custo devem ser definidas antes do teste segundo o uso. Não compense uma violação grave de acesso com uma média alta de qualidade.

O [plano de testes](plano-de-testes.md) deste repositório especifica cenários e evidências. Sua execução deve ocorrer em ambiente controlado e autorizado, com dados sintéticos apropriados.

## Monitoramento e resposta a incidentes

Registre identificador da solicitação, identidade autorizada ou referência protegida, versões, fontes consultadas, decisões de política, ferramentas acionadas, consumo e resultado. Preserve apenas o conteúdo necessário e aplique proteção e retenção proporcionais.

Crie alertas para aumento de negativas de acesso, variação de gasto, ciclos prolongados, mudanças de origem dos artefatos, queda de qualidade e tentativas de envio a destinos não permitidos. Monitore falhas do próprio controle de acesso.

A sequência abaixo orienta a resposta a um incidente. Conduza em paralelo a contenção e a análise dos prazos de comunicação.

1. Classificar o efeito e interromper ferramentas ou fluxos afetados.
2. Revogar credenciais e restringir comunicação conforme o cenário.
3. Preservar evidências mínimas com integridade e acesso controlado.
4. Identificar versões, fontes, clientes e ações atingidos.
5. Conter documentos, memória, índices ou artefatos contaminados.
6. Avaliar obrigações de comunicação com os responsáveis competentes.
7. Restaurar uma versão conhecida e testar a causa da falha.
8. Retomar de forma gradual e acompanhar recorrência.

Desligar o modelo pode não bastar quando tarefas já estão em filas ou ações foram delegadas. O mecanismo de interrupção deve alcançar executores e credenciais. Uma reversão de modelo também não desfaz pagamentos ou exclusões já efetivados.

As [diretrizes de operação segura do NCSC](https://www.ncsc.gov.uk/collection/guidelines-secure-ai-system-development/guidelines/secure-operation-maintenance) apoiam acompanhamento e manutenção ao longo do ciclo de vida.

## Custos e continuidade

O custo total inclui inferência, infraestrutura, armazenamento, busca, transferência de dados, licenças, avaliações, revisão humana, manutenção e incidentes. Um modelo com menor preço por token pode demandar mais tentativas e revisão por tarefa.

Considere limites por usuário, equipe e processo. Alertas ajudam na detecção, mas o componente que controla o uso deve conseguir impedir novos gastos ao atingir o teto definido. Reserve capacidade para funções críticas e limite expansão de tarefas de agentes.

Planeje indisponibilidade do fornecedor, indisponibilidade de GPU, falha de rede e perda de acesso ao modelo. Uma alternativa de contingência só deve receber os dados para os quais foi previamente autorizada e avaliada. Em alguns processos, a melhor contingência é atendimento humano ou consulta convencional.

Defina objetivos de recuperação e tolerância a perda de dados para cada serviço. Exercite restauração de índices, configurações e versões, com verificação das permissões recuperadas.

## Plano de adoção em 90 dias

O cronograma abaixo é uma proposta inicial, ajustável à equipe e à criticidade.

| Período | Entrega | Condição para avançar |
|---|---|---|
| Dias 1 a 15 | Inventário de usos, dados, responsáveis e ferramentas informais | Casos priorizados por valor e consequência do erro |
| Dias 16 a 30 | Fluxos, avaliação de fornecedores e modelo de ameaças | Limites e critérios de teste aprovados |
| Dias 31 a 60 | Piloto com dados controlados e ferramentas restritas | Falhas relevantes corrigidas e evidências registradas |
| Dias 61 a 75 | Testes de segurança, continuidade e revisão de privacidade | Bloqueios de liberação resolvidos |
| Dias 76 a 90 | Implantação gradual, treinamento e monitoramento | Responsáveis operacionais e risco residual formalizados |

Priorize inicialmente tarefas de consequência limitada e resultado verificável. A progressão para escrita e ações de alto impacto deve depender de novas evidências de controle.

## Caso empresarial ilustrativo

Uma distribuidora compra em nome de vários clientes. Ela quer usar um assistente para consultar contratos e preparar solicitações de compra. A primeira versão usa uma conta de serviço com acesso a contratos de todos os clientes e uma ferramenta capaz de enviar pedidos diretamente ao ERP.

Os cenários principais são divulgação entre clientes, interpretação errada de cláusulas, PDF com instruções maliciosas, alteração indevida de destinatário e duplicação de pedido. O teste de qualidade da redação não seria suficiente para aprovar esse fluxo.

Uma proposta de redesenho é separar a consulta autorizada da criação de uma solicitação preliminar. As permissões derivam da identidade do usuário no servidor. A escrita no ERP valida fornecedor, centro de custo, teto e duplicidade. A política bloqueia ações proibidas e exige aprovação específica para efetivar pedidos permitidos.

Para priorização ilustrativa, use escalas ordinais de 1 a 5 para probabilidade e impacto, com justificativa. O produto P × I organiza prioridades. Essa pontuação não estima a frequência do evento nem define sua classificação legal.

| Faixa proposta | Pontuação | Tratamento inicial |
|---|---|---|
| Baixa | 1 a 5 | Acompanhar com responsável |
| Moderada | 6 a 11 | Planejar e verificar tratamento |
| Alta | 12 a 19 | Restringir uso até tratamento e revisão |
| Crítica | 20 a 25 | Bloquear o fluxo afetado e escalar decisão |

No cenário de exposição entre clientes, uma pontuação inicial hipotética de 4 × 5 = 20 indica prioridade crítica. Após redesenho, uma hipótese de 2 × 4 = 8 serviria apenas para discussão do risco residual. Justifique cada nota com evidências. A redução de impacto só é defensável se o redesenho limitar de fato o volume ou a sensibilidade expostos.

Mesmo com pontuação moderada, uma violação confirmada de autorização impede liberação segundo os critérios propostos. A matriz não substitui bloqueios obrigatórios, decisão do responsável e análise de direitos.

## Glossário

| Termo | Significado no estudo |
|---|---|
| ACL | Lista ou mecanismo de controle de acesso |
| Adaptador (*adapter*) | Conjunto adicional de parâmetros para adaptar um modelo |
| Artefato | Componente versionado, como pesos, código ou configuração |
| DLP | Controles para identificar e reduzir divulgação indevida de dados |
| Guardrail | Mecanismo de restrição ou verificação de comportamento |
| Homologação | Avaliação e aprovação para um uso definido |
| Linhagem | Registro de origem e transformações dos dados e artefatos |
| MLOps | Práticas para desenvolver e operar sistemas de aprendizado de máquina |
| RBAC e ABAC | Controle de acesso por papéis e por atributos |
| Risco residual | Risco que permanece após o tratamento considerado |
| SBOM | Inventário de componentes de software |
| Tenant | Cliente ou organização isolada em um serviço compartilhado |
| Token de texto | Unidade processada pelo modelo de linguagem |
| Token de acesso | Credencial usada para autenticação ou autorização |

## Conclusões e próximos passos

O uso empresarial de IA exige que o potencial de dano seja tratado como requisito de arquitetura. Dados autorizados, ações limitadas, versões controladas e resposta operacional permitem avaliar a tecnologia dentro de um processo concreto.

Comece com um caso de uso e estabeleça o que o sistema pode consultar, sugerir e executar. Associe cada risco relevante a um controle, um teste e um responsável. Reavalie após mudanças de modelo, dados, permissões, ferramentas e finalidade.

Para aplicar o estudo, utilize o [checklist](checklist.md), o [plano de testes](plano-de-testes.md), o [modelo de avaliação](../templates/avaliacao-de-aplicacao.md) e o [registro de riscos](../templates/registro-de-riscos.md). A relação de fontes, versões e temas está em [Referências](referencias.md).
