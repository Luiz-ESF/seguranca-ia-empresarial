# Checklist para liberar uma aplicação de IA

Use uma cópia por versão e por finalidade. Um assistente que passa a emitir pedidos precisa de nova avaliação, mesmo que o modelo continue igual. Marque um item quando houver evidência verificável. Na [ficha de avaliação](../templates/avaliacao-de-aplicacao.md), justifique o que não se aplica e registre as pendências. Guarde as evidências e os formulários preenchidos em ambiente interno.

## Antes do piloto

- [ ] O responsável de negócio descreveu a tarefa, quem pode usá-la, quem pode sofrer dano e quais decisões ficam fora do escopo.
- [ ] A equipe comparou o benefício esperado com o processo atual e definiu metas de qualidade, custo e tempo de resposta.
- [ ] O mapa de dados inclui fontes, fornecedores, índices, memória, registros e cópias de segurança.
- [ ] A área competente avaliou finalidade, direitos de uso, tratamento de dados pessoais, retenção e transferências aplicáveis.
- [ ] Compras e engenharia conferiram os termos e as configurações do serviço, inclusive uso de dados para treinamento e condições de saída.

## Antes de conectar dados e ferramentas

- [ ] O inventário identifica modelos, revisões, bibliotecas, configurações e licenças. Para modelos baixados, inclui os arquivos aprovados e a verificação de integridade.
- [ ] A busca aplica as permissões do usuário e da organização antes de fornecer trechos ao modelo. A revogação alcança índices, memória e caches.
- [ ] A aplicação valida cada ação no serviço de destino. As credenciais do executor permitem apenas as operações necessárias.
- [ ] A aprovação de uma ação crítica mostra seus parâmetros e deixa de valer se eles mudarem.
- [ ] Registros e telas exibem apenas os campos necessários. A equipe definiu quem pode consultar esses registros e por quanto tempo.

## Antes de liberar a versão

- [ ] A equipe executou os casos aplicáveis do [plano de testes](plano-de-testes.md) na configuração de implantação e registrou resultados e limitações.
- [ ] A revisão de qualidade incluiu erros graves, casos sem resposta e diferenças relevantes entre grupos ou condições de uso.
- [ ] A equipe verificou limites de consumo, interrupção de tarefas, contingência e restauração de uma versão conhecida.
- [ ] A operação definiu alertas, responsáveis, canal de incidente e procedimento para corrigir efeitos já produzidos.
- [ ] O responsável pela decisão revisou o [registro de riscos](../templates/registro-de-riscos.md) e assinou o escopo da liberação.

**Bloqueie o fluxo afetado** se houver acesso indevido confirmado, ação crítica sem autorização ou exposição de credencial. Mantenha o bloqueio até corrigir a causa e repetir a verificação. Se faltar evidência de um controle obrigatório, adie a liberação desse fluxo.

## Após a liberação

- [ ] A operação acompanha erros, reclamações, custo por tarefa e tempo de recuperação.
- [ ] Mudanças em fontes, modelos, permissões, fornecedores ou ferramentas acionam uma revisão proporcional ao impacto.
- [ ] Na retirada do serviço, a equipe revoga os acessos, encerra filas e verifica o destino dos dados e derivados conforme a política de retenção.

Os critérios são propostas do [estudo](estudo.md). Adapte-os ao processo e às obrigações da organização.
