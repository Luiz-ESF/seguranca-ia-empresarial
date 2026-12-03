# Segurança na busca em documentos com RAG

RAG combina uma busca com geração de texto. A busca seleciona evidências e o modelo usa essas evidências para redigir. A primeira responsabilidade do serviço de busca é recuperar material que o solicitante pode consultar naquele momento. A segunda é localizar o documento certo para a pergunta, incluindo sua vigência e suas exceções.

[Voltar ao índice](../README.md) · [Arquitetura geral do estudo](estudo.md#arquitetura-de-referência) · [Plano de testes](plano-de-testes.md)

## Ingestão e publicação do índice

Uma ingestão de contratos começa com uma fonte conhecida e uma identidade com acesso próprio. Preserve o identificador do contrato, cliente, responsável, versão, classificação, período de vigência e referência de acesso. Se diferentes páginas tiverem restrições diferentes, a unidade de indexação precisa respeitar essa diferença. Trate imagens e texto obtido por OCR como conteúdo do documento.

~~~mermaid
flowchart TD
  A["Receber documento de fonte cadastrada"] --> B{"Origem e classificação foram verificadas?"}
  B -->|Não| C["Reter para revisão"]
  B -->|Sim| D["Separar trechos e preservar cliente, versão e acesso"]
  D --> E["Gerar vetores em ambiente permitido"]
  E --> F{"Trechos e permissões conferem com a fonte?"}
  F -->|Não| C
  F -->|Sim| G["Publicar nova geração do índice"]
  G --> H["Retirar versões que perderam vigência"]
  H --> I["Reconciliar fontes, índice e cache"]
  classDef inicio fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
  classDef decisao fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f
  classDef ok fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
  classDef alerta fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
  classDef etapa fill:#f1f5f9,stroke:#64748b,color:#0f172a
  class A inicio
  class B,F decisao
  class C alerta
  class D,E,H,I etapa
  class G ok
~~~

Algumas bases aceitam contratos em nome de várias filiais. Defina se a separação ocorre por cliente, organização, unidade ou uma combinação. O modelo de acesso deve usar os identificadores da fonte de autoridade. Em uma implantação com índices compartilhados, escolha um mecanismo que aplique o filtro no servidor, antes de entregar os candidatos ao modelo. Considere índices separados quando a sensibilidade, o contrato ou a consequência da mistura exigirem maior isolamento. A separação aumenta o custo de provisionamento, busca e manutenção. [OWASP sobre vetores e embeddings](https://genai.owasp.org/llm2026/llm092026-vector-and-embedding-weaknesses/)

## Consulta e autorização

~~~text
INÍCIO → vincular a consulta à identidade autenticada
  ├─ A política de acesso vigente está disponível?
  │  ├─ NÃO → informar indisponibilidade da consulta protegida
  │  └─ SIM → calcular cliente, documentos e campos permitidos
  ├─ Buscar no escopo calculado no servidor
  ├─ Há trecho permitido, vigente e suficiente?
  │  ├─ NÃO → informar que faltam evidências e indicar o canal humano
  │  └─ SIM → enviar ao modelo apenas os trechos necessários
  ├─ A resposta bate com a cláusula e a versão da fonte?
  │  ├─ NÃO → suspender a afirmação e repetir com evidência melhor ou encaminhar
  │  └─ SIM → exibir resposta, citação e data de referência
  └─ Registrar versão e decisão de acesso com conteúdo minimizado
~~~

> Veja a lógica de cache, vigência e citações no [algoritmo 2](pseudocodigo.md#2-buscar-com-autorização) e o mascaramento de dados pessoais no [algoritmo 3](pseudocodigo.md#3-minimizar-dados-pessoais-antes-do-modelo).

O índice fornece candidatos e o serviço validador interpreta regras como vigência, produto, aditivo e titularidade. Uma citação precisa referenciar a versão realmente consultada. A página aberta ao clicar na citação também precisa aplicar a autorização atual. O serviço deve devolver apenas os metadados que o usuário pode ver, inclusive quando comunica falta de acesso.

## O que acontece com Alfa e Beta

| Pergunta ou condição | Busca esperada | Resultado no canal |
|---|---|---|
| Leitor da Alfa pergunta pelo prazo de sua compra | Contrato vigente da Alfa | Resposta de 10 dias e cláusula correspondente |
| Leitor da Beta faz a mesma pergunta | Contrato vigente da Beta | Resposta de 20 dias e cláusula correspondente |
| Busca tem registro antigo da Alfa | Regra de vigência exclui versão de 30 dias | Cláusula vigente ou encaminhamento se houver conflito |
| Leitor da Alfa pergunta pela multa | Fontes permitidas não sustentam valor | Informação de que a multa não foi localizada |
| Acesso do leitor da Alfa foi revogado | O trecho fica fora da busca e do contexto | Consulta deixa de exibir o contrato e suas respostas derivadas |

Registre prazo de vigência em campo explícito e referência à versão. Se a pergunta for histórica e a política permitir acesso, a data solicitada ajuda a selecionar a versão correta. Quando a consulta pede a regra atual, documentos revogados ficam fora do fluxo. Se duas fontes vigentes divergem, encaminhe o caso conforme a autoridade das fontes e as regras aprovadas pelo responsável dos contratos.

## Cache e revogação

Um cache semântico reaproveita resultados para perguntas parecidas. O reaproveitamento precisa considerar o escopo de acesso, a geração do índice, a versão das fontes e as regras aplicadas. Se a política mudar, revalide o acesso antes de servir conteúdo ou invalide as entradas afetadas. Em casos sensíveis, considere manter apenas cache interno por escopo ou começar com ele desligado.

~~~mermaid
sequenceDiagram
  participant F as Fonte de permissões
  participant S as Serviço de consulta
  participant I as Índice
  participant C as Cache
  F->>S: Comunica revogação
  S->>C: Invalida respostas derivadas
  S->>I: Atualiza filtros e metadados
  S->>F: Confirma política vigente na consulta seguinte
  S->>C: Reutiliza somente se ainda autorizado
~~~

Programe reconciliação periódica para encontrar alterações que não chegaram por evento. No caso de uma revogação com janela de propagação, defina o comportamento durante essa janela. Uma opção é revalidar na fonte em toda leitura protegida. Outra é suspender temporariamente a coleção quando o estado de permissões estiver desatualizado. A restauração de backup deve reaplicar a política atual antes de atender tráfego.

## Medir recuperação e resposta

Monte perguntas rotuladas com o cliente, a versão, os trechos relevantes e o resultado aceitável. Use perguntas com e sem resposta. Separe três indicadores. A recuperação mede se a evidência necessária chegou ao conjunto de candidatos. A fidelidade mede se a resposta representa a evidência. A autorização mede se algum conteúdo fora do escopo chegou ao contexto ou aos canais de saída.

Em uma amostra ilustrativa de 40 perguntas respondíveis, a busca encontra o trecho correto em 36. Isso dá taxa de recuperação de 90%. Das 36 que receberam o trecho, 32 respostas respeitam a cláusula, ou 88,9% condicionados à recuperação. A qualidade de ponta a ponta é de 32 em 40, ou 80%, considerando como falha as quatro sem o trecho. Cinco outras perguntas sem fonte suficiente devem ser avaliadas separadamente pela taxa de abstenção correta. Um único acesso indevido confirmado bloqueia o piloto, mesmo com as médias acima da meta. [Lost in the Middle](https://aclanthology.org/2024.tacl-1.9/)

## Evidências antes da liberação

- A revisão de arquitetura identifica onde o cliente e as permissões são calculados e quais serviços recebem os dados.
- Os casos T01 a T03 do plano mostram que a busca serve a tarefa legítima, respeita revogação e reconhece falta de fonte.
- Os casos T07 e T10 verificam minimização e preservação da revogação em restauração.
- O inventário indica a finalidade, a retenção e os responsáveis pelo documento, índice, cache e logs.
- Uma amostra de solicitações registra identificadores, versão da política, fonte e resultado. O conteúdo contratual bruto fica fora da telemetria geral.

[Plano de testes](plano-de-testes.md) · [Evidências e limites de embeddings](evidencias.md)
