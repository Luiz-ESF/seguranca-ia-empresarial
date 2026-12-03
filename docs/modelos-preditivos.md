# Avaliação e segurança de modelos preditivos

Um classificador de chamados atribui uma pontuação de urgência a cada entrada. O limiar transforma a pontuação em encaminhamento. Um limiar mais permissivo tende a enviar mais chamados para a fila urgente. A equipe precisa estimar quantos urgentes ficariam na fila comum e quanto trabalho a fila urgente consegue absorver.

[Voltar ao índice](../README.md) · [Ameaças além dos modelos generativos](estudo.md#ameaças-além-dos-modelos-generativos)

## Aprovar uma mudança de política

~~~mermaid
flowchart TD
  A["Definir o efeito da decisão e a regra em uso"] --> B["Separar dados por tempo e validar rótulos"]
  B --> C["Comparar candidato e regra atual"]
  C --> D{"Erros graves e carga estão dentro das metas?"}
  D -->|Não| E["Ajustar limiar, dados ou processo"]
  E --> C
  D -->|Sim| F["Avaliar grupos e casos de baixa confiança"]
  F --> G{"Há evidência suficiente por grupo relevante?"}
  G -->|Não| H["Manter revisão humana e coletar evidências"]
  G -->|Sim| I["Testar em modo sombra e liberar por etapas"]
  I --> J["Monitorar erros e confirmar capacidade de retorno"]
  classDef inicio fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
  classDef decisao fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f
  classDef ok fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
  classDef alerta fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
  classDef etapa fill:#f1f5f9,stroke:#64748b,color:#0f172a
  class A inicio
  class D,G decisao
  class E,H alerta
  class B,C,F,J etapa
  class I ok
~~~

Defina o rótulo com a operação. No exemplo, urgência corresponde a uma condição avaliada por responsáveis pelo atendimento. O rótulo pode refletir atrasos e regras anteriores. Revise amostras em que os avaliadores discordam. Separe períodos de treino e de validação e evite que registros do mesmo evento apareçam dos dois lados.

## Duas opções de limiar

Considere 200 chamados fictícios, 40 urgentes e 160 comuns. A mesma amostra é usada para a regra atual e as duas opções do modelo. O exemplo trata urgência como classe positiva.

| Regra | Urgentes priorizados | Urgentes na fila comum | Comuns priorizados | Comuns na fila comum |
|---|---:|---:|---:|---:|
| Política atual | 29 | 11 | 16 | 144 |
| Modelo no limiar A | 32 | 8 | 8 | 152 |
| Modelo no limiar B | 36 | 4 | 20 | 140 |

No limiar A, o modelo identifica 32 dos 40 urgentes, uma sensibilidade de 80%. Dos 40 priorizados, 32 são urgentes, o que dá precisão de 80%. O percentual de urgentes enviados à fila comum é de 20%. No limiar B, o modelo identifica 36 dos 40 urgentes, ou 90%, mas 56 chamados são priorizados e a precisão cai para 64,3%.

Se a operação definir como condições do exercício perder no máximo 10% dos urgentes e priorizar até 60 casos nessa amostra, B é a única opção que atende às duas. Ainda ficam quatro urgentes sem prioridade. Examine as consequências desses quatro erros e avalie se algum tipo de urgência demanda uma regra determinística ou revisão humana. Os limites desse exemplo servem para demonstrar a decisão e precisam ser definidos com dados e capacidade reais.

## Pseudofluxograma de triagem

~~~text
RECEBER chamado → verificar campos necessários
  ├─ campo ausente ou distribuição fora do escopo → revisão humana
  ├─ regra operacional de emergência aplicável → fila urgente
  └─ usar pontuação do modelo
      ├─ pontuação dentro da faixa de revisão → triagem manual
      ├─ pontuação acima do limiar → fila urgente
      └─ restante → fila comum
REGISTRAR versão, regra acionada e decisão
QUANDO chegar o desfecho → medir erros por período e grupo pertinente
~~~

Uma pontuação de 0,8 só pode ser interpretada como chance de 80% quando sua calibração é adequada para os dados e a população avaliados. Defina a faixa de revisão considerando a capacidade da equipe. Um modelo com bom desempenho médio pode falhar com as categorias novas de solicitação ou com atendimentos em outro idioma. Reporte contagens e denominadores por grupo, registre incerteza e avalie a possibilidade jurídica de usar características pessoais nessas análises. [Características de confiança do NIST](https://airc.nist.gov/airmf-resources/airmf/3-sec-characteristics/)

## Distinguir o motivo de uma queda de qualidade

| Sinal | Hipótese | Como verificar |
|---|---|---|
| Mudança no volume de chamados por canal | Alteração de distribuição em relação ao treino | Comparar períodos e mudanças de processo |
| Urgências passaram a seguir uma regra nova | Mudança entre as entradas e o desfecho esperado | Rever rótulos, limiar e critérios de atendimento |
| Muitos registros chegam sem campos | Erro de integração ou preenchimento | Verificar integridade e versão do pipeline |
| Comportamento muda após atualização | Mudança de dados, parâmetros ou bibliotecas | Comparar manifestos e dados de referência |
| Distribuição muda de forma inexplicada | Erro, abuso ou manipulação | Conferir linhagem e acesso e analisar o contexto antes de atribuir a causa |

Mantenha controle de acesso à criação de rótulos e revisão das atualizações. Limite o que a API expõe sobre as pontuações se esses detalhes não forem necessários. Para avaliar robustez, compare condições legítimas como texto abreviado, campos em falta e períodos atípicos. Reserve avaliação adversarial para processos defensivos autorizados e documentados. [Taxonomia de aprendizado adversarial do NIST](https://doi.org/10.6028/NIST.AI.100-2e2025)

[Plano de avaliação](plano-de-testes.md) · [Monitoramento e incidentes](operacao.md)
