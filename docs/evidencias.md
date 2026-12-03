# O que duas pesquisas e um incidente ensinam sobre segurança de IA

As três fontes abaixo ajudam a decidir como avaliar uma aplicação que consulta contratos. Os resultados pertencem aos autores citados. As decisões sugeridas são interpretações para o caso empresarial do [estudo](estudo.md).

## Uma cláusula presente pode passar despercebida

Em [Lost in the Middle](https://aclanthology.org/2024.tacl-1.9/), Liu e colaboradores (2024) variaram a posição de informações relevantes em tarefas de consulta. Nos modelos avaliados, o desempenho frequentemente caiu quando a informação estava no meio de um contexto longo.

**Decisão sugerida.** Avalie separadamente se a busca encontrou a cláusula e se a resposta respeitou a exceção nela prevista. Compare contratos fictícios equivalentes com a exceção em posições diferentes. Assim é possível decidir se o problema exige mudar a busca, a apresentação dos trechos ou a revisão da resposta.

O resultado não determina a taxa de erro do modelo usado pela empresa. Ele mostra por que a capacidade anunciada de processar documentos longos, sozinha, é um critério fraco de aprovação.

## Um índice numérico também pode conter informação privada

Em [Text Embeddings Reveal (Almost) As Much As Text](https://aclanthology.org/2023.emnlp-main.765/), Morris e colaboradores (2023) demonstraram que representações numéricas de texto podem preservar informação suficiente para recuperar conteúdo, inclusive nomes nas condições estudadas.

**Decisão sugerida.** Aplique ao índice, às exportações e às cópias de segurança controles compatíveis com a sensibilidade dos contratos. Registre de qual versão do documento cada trecho deriva para que correções e revogações alcancem a busca.

O estudo não demonstra que todo vetor permite reconstrução integral. Tampouco é seguro presumir que converter um documento em vetor o anonimiza.

## A credencial de uma demonstração tem consequências operacionais

Em [comunicado de 31 de maio de 2024](https://huggingface.co/blog/space-secrets-disclosure), a Hugging Face informou ter detectado acesso não autorizado à plataforma Spaces e suspeitar de acesso a parte dos segredos armazenados. A empresa relatou a revogação de alguns tokens. O comunicado não confirma a exposição de todos os segredos.

**Decisão sugerida.** Separe as credenciais da demonstração e da produção. Documente quem pode revogar cada uma, quais serviços dependem dela e como restaurar o serviço. A [documentação de tokens do Hub](https://huggingface.co/docs/hub/security-tokens) explica como limitar o acesso a recursos específicos.

Esse incidente histórico ilustra o efeito das permissões de uma aplicação hospedada. Ele não permite estimar o risco atual de um modelo baixado do Hub.
