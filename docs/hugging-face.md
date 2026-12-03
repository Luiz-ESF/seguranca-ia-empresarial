# Como homologar modelos do Hugging Face

Um modelo do Hub chega à empresa com código, pesos, configurações, tokenizador e, em alguns casos, adaptadores próprios. Cada componente pode alterar o comportamento. O registro de homologação deve permitir que outra pessoa identifique quais arquivos foram avaliados e confirme que a versão em produção usa esses arquivos.

[Voltar ao índice](../README.md) · [Estudo principal](estudo.md#uso-empresarial-do-hugging-face)

## Triagem técnica e jurídica

| Componente | O que pesquisar | Por que importa |
|---|---|---|
| Modelo e editor | Repositório oficial, histórico, finalidade prevista e limitações conhecidas | Ajuda a distinguir o artefato acompanhado pelo fornecedor de cópias com origem incerta |
| Pesos e adaptadores | Revisão de cada artefato, formato e licença aplicável | Um adaptador pode modificar comportamento e possuir condições próprias |
| Código e bibliotecas | Versões, dependências e necessidade de executar código externo | A carga do modelo pode ampliar o conjunto de código confiável do ambiente |
| Tokenizador e modelo de conversa | Revisão, idiomas e formato das mensagens | Uma mudança pode afetar o contexto e a qualidade da tarefa |
| Dataset e testes | Procedência, restrições, representatividade e dados pessoais | Uma ficha indica o que investigar e quais lacunas precisam de avaliação interna |
| Ambiente servido | Imagem, configuração, rede, identidade e observabilidade | Define os efeitos possíveis se um componente falhar |

Leia o texto da licença e registre as condições que afetam uso comercial, redistribuição ou finalidade. A licença declarada na página ajuda a localizar os termos. Quando direitos sobre dados ou pesos derivados forem incertos, registre a lacuna para decisão de compras e jurídico. [Model cards](https://huggingface.co/docs/hub/model-cards) · [Dataset cards](https://huggingface.co/docs/hub/datasets-cards) · [Licenças](https://huggingface.co/docs/hub/repositories-licenses)

## Fluxo de promoção

~~~mermaid
flowchart TD
  A["Definir tarefa, dados e critérios de aprovação"] --> B["Escolher repositório e revisão específicos"]
  B --> C{"Licença e origem são aceitáveis?"}
  C -->|Não| X["Devolver para revisão ou avaliar alternativa"]
  C -->|Sim| D["Obter artefatos em ambiente separado"]
  D --> E{"Arquivos, código e dependências conferem?"}
  E -->|Não| X
  E -->|Sim| F["Avaliar a versão candidata na aplicação"]
  F --> G{"Barreiras e metas foram atendidas?"}
  G -->|Não| X
  G -->|Sim| H["Registrar e promover a versão avaliada"]
  H --> I["Monitorar e reavaliar mudanças"]
  classDef inicio fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
  classDef decisao fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f
  classDef ok fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
  classDef alerta fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
  classDef etapa fill:#f1f5f9,stroke:#64748b,color:#0f172a
  class A inicio
  class C,E,G decisao
  class X alerta
  class B,D,F,I etapa
  class H ok
~~~

~~~text
SE a licença ou a proveniência ainda estiverem em análise
  → manter a candidatura sem promoção
SE a arquitetura exige código personalizado
  → revisar esse código e as dependências em ambiente isolado
  → documentar qual revisão aprovada pode ser executada
SE os arquivos verificados mudarem após a avaliação
  → tratar o conjunto como uma nova versão candidata
SE houver falha de autorização ou exposição de credencial
  → impedir promoção e repetir os cenários relacionados após a correção
SE a versão passar nas condições do caso
  → vincular resultado, manifesto, responsável e plano de retorno
~~~

> O passo a passo com verificação de formato, varredura, manifesto de hashes e bloqueio na implantação está no [algoritmo 7](pseudocodigo.md#7-homologar-um-modelo-do-hugging-face).

O formato safetensors reduz o risco de execução de código ao desserializar pesos em comparação com formatos baseados em pickle. O comportamento do modelo, o código de apoio e as bibliotecas mantêm riscos próprios. Verifique a revisão obtida e a compatibilidade do carregador. Mantenha a execução de código do repositório desativada por padrão e avalie exceções explicitamente. A verificação de hashes corresponde à integridade frente à referência de confiança registrada. [Safetensors](https://huggingface.co/docs/safetensors/index) · [Carregamento de modelos](https://huggingface.co/docs/transformers/models) · [OWASP LLM04](https://genai.owasp.org/llm2026/llm042026-supply-chain/)

## Ficha de exemplo preenchida

Os valores abaixo são fictícios e representam uma avaliação ainda em andamento.

| Campo | Registro de exemplo |
|---|---|
| Tarefa | Redigir respostas em português a partir de cláusulas autorizadas |
| Identificação | Candidato H-01, editor e repositório a confirmar no catálogo interno |
| Versão | Revisão completa do Hub, digest da imagem e revisão do tokenizador exigidos no manifesto |
| Componentes | Pesos em safetensors, tokenizador, configuração e biblioteca de inferência |
| Direitos | Uso comercial e redistribuição em análise pelo responsável de compras |
| Dados do piloto | Contratos sintéticos de Alfa e Beta |
| Permissões | Inferência sem escrita no ERP e com rede restrita aos destinos previstos |
| Avaliação planejada | Casos T01 a T03 e T07, fidelidade em português e custo por tarefa |
| Decisão | Pendente de licença, manifesto e validação. Aplicação permanece em avaliação |
| Retorno | Restaurar a última imagem e o último modelo aprovados com política atual |

Um manifesto operacional deve apontar para os registros internos de teste e licenciamento. Evite publicar no GitHub caminhos privados, nomes de clientes e detalhes de infraestrutura. Para integração contínua, use credenciais próprias do serviço e com menor escopo. Registre quem pode revogar e em quanto tempo a troca chega ao ambiente de inferência. [Tokens do Hub](https://huggingface.co/docs/hub/security-tokens) · [Segurança do Hub](https://huggingface.co/docs/hub/security)

## Troca de versão e serviços hospedados

Se a opção for uma API gerenciada, a empresa continua responsável por decidir quais dados transmite, quem pode usá-la e como avaliar mudanças da versão servida. Se o serviço permitir fixar uma versão, registre o identificador e as condições de suporte. Quando o serviço atualizar o modelo sob um mesmo nome, acompanhe avisos e repita um conjunto de avaliação que sirva de referência.

Se a equipe usar Spaces para demonstração, defina visibilidade, tipo de dados, permissões de rede e credenciais específicas para a demonstração. Guarde segredos no mecanismo próprio do ambiente e planeje revogação. Compare o alcance da credencial com a função demonstrada. [Spaces](https://huggingface.co/docs/hub/spaces-overview) · [Comunicado da Hugging Face sobre segredos de Spaces](https://huggingface.co/blog/space-secrets-disclosure)

[Evidências e limites](evidencias.md) · [Avaliação de aplicações](../templates/avaliacao-de-aplicacao.md)
