# Agentes e autorização de ações empresariais

Um agente pode usar resultados anteriores para decidir a próxima etapa. Cada integração aumenta o que ele alcança. No caso de compras, o modelo pode interpretar o pedido e organizar os campos. A aplicação administra os estados do pedido e o sistema de compras verifica se pode registrá-lo.

[Voltar ao índice](../README.md) · [Arquitetura RAG](arquitetura-rag.md) · [Procedimento de operação](operacao.md)

## Classificar as ações

| Ação | Decisão no caso ilustrativo | Evidência |
|---|---|---|
| Buscar prazo de entrega | Usar acesso do leitor e fonte vigente | Registro da versão consultada |
| Criar rascunho | Permitir ao comprador no seu centro de custo | ID do rascunho e campos validados |
| Autorizar a compra | Aplicar política específica e segregação de funções | Identidade do aprovador e versão aprovada |
| Registrar a compra | Confirmar autorização atual e enviar operação idempotente | Recibo ou estado reconciliado |
| Alterar conta bancária | Encaminhar ao processo financeiro com verificação independente | Trilha de aprovação no processo financeiro |

Um conjunto pequeno de operações facilita a revisão. Exponha campos definidos, recursos permitidos e resultados previsíveis. Verifique o escopo no executor e no sistema de destino. Se houver delegação, preserve a identidade e as restrições do solicitante ao passar de uma ferramenta à outra. [OWASP LLM03](https://genai.owasp.org/llm2026/llm032026-excessive-agency/) · [OWASP para aplicações com agentes](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/)

## Estados da compra

~~~mermaid
flowchart TD
  A["Comprador prepara rascunho"] --> B{"Parâmetros e identidade são válidos?"}
  B -->|Não| C["Solicitar correção ou encaminhar"]
  B -->|Sim| D["Apresentar fornecedor, itens e valor"]
  D --> E{"Aprovador autorizou a versão atual?"}
  E -->|Não| F["Manter rascunho pendente"]
  E -->|Sim| G["Revalidar acesso, valor e vigência"]
  G --> H{"A ação ainda é permitida?"}
  H -->|Não| F
  H -->|Sim| I["Registrar com o identificador da operação"]
  I --> J{"O ERP confirmou o registro?"}
  J -->|Sim| K["Mostrar recibo e fechar fila"]
  J -->|Incerto| L["Conciliar com o ERP"]
  L --> M{"ERP confirma que nada foi registrado?"}
  M -->|Sim| G
  M -->|Ainda incerto| N["Encaminhar para conciliação manual"]
  L -->|Encontrou o pedido| K
  classDef inicio fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
  classDef decisao fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f
  classDef ok fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
  classDef alerta fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
  classDef etapa fill:#f1f5f9,stroke:#64748b,color:#0f172a
  class A inicio
  class B,E,H,J,M decisao
  class C,F,N alerta
  class D,G,I,L etapa
  class K ok
~~~

No exemplo, o comprador da Alfa prepara um pedido de R$ 800. O aprovador recebe empresa, fornecedor, itens, moeda, valor, centro de custo e versão. Se o valor subir para R$ 950 ou se o fornecedor mudar, a versão aprovada não pode autorizar a versão editada. O serviço de aprovação associa a decisão à versão revisada e informa o prazo de validade. O executor usa a política atual e registra a decisão mesmo se o modelo alegar que a aprovação já ocorreu.

## Pseudofluxograma do executor

~~~text
RECEBER referência de rascunho e da aprovação
  → autenticar identidade do serviço e recuperar pedido do registro oficial
  → verificar que empresa, função e estado permitem execução
  → conferir validade e versão da aprovação
  → se algum campo relevante mudou, manter pendente e pedir nova revisão
  → consultar o identificador único no registro de operações
     ├─ já concluído → devolver o recibo existente
     ├─ resultado incerto → consultar o ERP e conciliar
     └─ novo → registrar intenção e enviar com o mesmo identificador
  → gravar estado e vincular resultado ao identificador do pedido
~~~

> A versão detalhada, com conciliação e segregação de funções, está no [algoritmo 5 do pseudocódigo](pseudocodigo.md#5-executar-uma-ação-com-aprovação-e-idempotência).

Idempotência depende da capacidade do destino de recusar duplicatas ou da existência de outra forma confiável de controlar a repetição. Se a integração perder a resposta depois do envio e não conseguir consultar o pedido, conserve o estado como incerto e encaminhe para conciliação. Uma nova tentativa automática pode registrar outra compra. Em um ERP que oferece idempotência, mantenha a mesma chave nas tentativas da mesma operação e teste sua validade durante todo o período em que a fila pode repetir o envio.

## Integrações, memória e limites

| Fronteira | O que restringir | Decisão em caso de falha |
|---|---|---|
| Ferramenta conectada | Operação, campos, recursos e identidade | Interromper a chamada se falta política verificável |
| Servidor MCP | Editor, versão, transporte e permissões | Suspender o conector afetado até restaurar a configuração verificada |
| Rede | Destinos que o caso precisa acessar | Parar envio para destino fora da lista aprovada |
| Memória | Quem grava, quem lê e quando expira | Revogar entrada e revalidar as sessões dependentes |
| Encadeamento | Prazo, custo, número de etapas e chamadas | Encerrar execução e registrar a etapa alcançada |

MCP padroniza conexões com ferramentas e recursos. Ao integrar um serviço autorizado por OAuth, verifique que o token foi emitido para o serviço que o recebe, controle escopos e mantenha credenciais fora do contexto do modelo. Respostas de serviços e descrições de documentos continuam sujeitas a validação antes de influenciar uma ação. [Boas práticas de segurança do MCP](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices)

## Aprovação e avaliação

Dê ao aprovador tempo e informações para decidir. Uma tela que mostra só “autorizar compra?” não permite conferir valor, recebedor e versão. Em tarefas de alto impacto, reserve um caminho humano para revisão e registre a diferença entre recomendação e execução.

Teste um pedido válido até a confirmação do ERP e use os casos T04 a T06 para rascunho, alteração de valor e repetição. Use T08 para o teto de etapas e T12 para a suspensão com uma fila já ativa. Na verificação, compare o registro do agente com a contagem de pedidos do simulador. Avalie se as operações de leitura podem permanecer disponíveis quando o executor ou o aprovador estiver fora do ar.

[Plano de testes](plano-de-testes.md) · [Checklist](checklist.md)
