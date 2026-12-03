# Governança e privacidade da IA na prática

Uma área de compras quer conectar o assistente a contratos, mensagens e ERP. A decisão de governança começa pela finalidade. Para responder ao prazo de entrega, o sistema pode precisar ler a cláusula vigente. Para registrar um pedido, precisa de fornecedor, itens, valor, moeda e centro de custo. O inventário deve mostrar quem autorizou cada uso e quais caminhos o dado percorre.

[Voltar ao índice](../README.md) · [Privacidade e legislação no estudo](estudo.md#privacidade-e-obrigações-legais)

## Registrar o ciclo dos dados

| Componente | Exemplo de dado | Controle a documentar |
|---|---|---|
| Autenticação | Identificador do solicitante e organização | Origem confiável da identidade e atualização de permissões |
| Coleta | Contratos e aditivos | Finalidade, classificação, origem e data de validade |
| Busca | Trechos de contrato e embeddings | Escopo, criptografia, invalidação e compartilhamento |
| Inferência | Pergunta e trechos estritamente necessários | Destino, região, retenção e condições de uso do fornecedor |
| Ferramentas | Identificadores e campos para preparar pedido | Autorização para o recurso, aprovação e tratamento de exceções |
| Operação | Eventos de acesso, alertas e recibos | Conteúdo mínimo, prazo de guarda e acesso de suporte |
| Desativação | Índices, cópias de segurança e tokens | Responsável, mecanismo e evidência de revogação ou descarte |

Inclua no inventário a infraestrutura de observabilidade e as ferramentas usadas por equipes de suporte. Um prompt com dados pessoais pode ser copiado para uma plataforma de monitoramento, mesmo quando o serviço de inferência não retém a entrada. Acompanhe configurações e contratos por destino. Se a política de guarda exigir manter evidências específicas, proteja-as com prazo e acesso compatíveis com a finalidade.

## Fluxo para avaliar um fornecedor

~~~mermaid
flowchart TD
  A["Definir dados e ações da aplicação"] --> B["Mapear fornecedores, regiões e destinos"]
  B --> C{"Finalidade, direitos e termos foram avaliados?"}
  C -->|Não| D["Limitar o piloto a dados fictícios"]
  C -->|Sim| E["Conferir contrato e configuração efetiva"]
  E --> F{"A configuração atende aos controles exigidos?"}
  F -->|Não| G["Ajustar a implantação ou a escolha do fornecedor"]
  F -->|Sim| H["Registrar evidências e validar o piloto"]
  H --> I["Reavaliar mudanças e testar plano de saída"]
  classDef inicio fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
  classDef decisao fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f
  classDef ok fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
  classDef alerta fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
  classDef etapa fill:#f1f5f9,stroke:#64748b,color:#0f172a
  class A inicio
  class C,F decisao
  class D,G alerta
  class B,E,I etapa
  class H ok
~~~

Conferir contrato e configuração evita confundir uma capacidade disponível com uma proteção habilitada. Se o contrato permite definir retenção, verifique o valor configurado e as exceções. Se o provedor declara que dados de uma rota não são usados para treinamento, compare com as rotas de teste, suporte e contingência. Registre os subprocessadores, o canal e o prazo contratual para avisos de incidente e quais registros podem apoiar uma investigação.

## Direito de revisão e impacto

Em um sistema de classificação que afeta interesses de pessoas, descreva em linguagem clara a decisão, os dados usados, o canal para revisão e o modo de registrar o pedido. O art. 20 da LGPD prevê direito de solicitar revisão de decisões tomadas unicamente com base em tratamento automatizado de dados pessoais que afetem interesses do titular. A organização pode escolher revisão humana como controle, conforme o caso e a legislação aplicável. [Lei 13.709 de 2018](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm)

Quando houver envio ao exterior, mapeie o destinatário, o tipo de acesso e os subcontratados. A análise do mecanismo de transferência depende dos papéis, operações e condições concretas. Considere o relatório de impacto segundo o risco e as obrigações aplicáveis. [Resolução ANPD 19 de 2024](https://www.gov.br/anpd/pt-br/acesso-a-informacao/institucional/atos-normativos/regulamentacoes_anpd/resolucao-cd-anpd-no-19-de-23-de-agosto-de-2024)

## Pseudofluxograma de mudança

~~~text
SOLICITAÇÃO → qual versão, finalidade ou permissão mudou?
  ├─ novo dado ou destino → revisar necessidade, acesso e termos
  ├─ nova ação → revisar autoridade e consequência de falha
  ├─ troca de modelo → fixar versão e repetir avaliação de referência
  └─ mudança de política → testar acessos e revogação
DECISÃO → se houver controle obrigatório pendente, manter uso restrito
REGISTRO → guardar a versão aprovada, a evidência e a data da próxima revisão
~~~

Para traduzir o NIST AI RMF em atividades, registre a política e os responsáveis (GOVERN), detalhe o uso e os efeitos (MAP), reúna medidas e testes (MEASURE) e priorize tratamento e revisão (MANAGE). O responsável pelo negócio responde pela decisão sobre o risco. Segurança, engenharia, operação e privacidade conferem evidências nas áreas pelas quais respondem. [Núcleo do NIST AI RMF](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/) · [Perfil de IA generativa](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence)

[Ficha de avaliação](../templates/avaliacao-de-aplicacao.md) · [Registro de riscos](../templates/registro-de-riscos.md)
