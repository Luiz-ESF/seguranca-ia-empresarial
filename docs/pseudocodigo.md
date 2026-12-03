# Pseudocódigo dos controles

Os fluxogramas mostram **o caminho** de uma solicitação. Este capítulo mostra **a regra** que cada serviço aplica, em um formato próximo de código, para facilitar a implementação e a escrita de testes. Cada algoritmo indica os riscos do [OWASP LLM 2026](estudo.md#riscos-de-llms-segundo-o-owasp-2026) que trata e os casos do [plano de testes](plano-de-testes.md) que o verificam.

[Voltar ao índice](../README.md) · [Arquitetura de referência](estudo.md#arquitetura-de-referência) · [Plano de testes](plano-de-testes.md)

## Convenções

| Notação | Significado |
|---|---|
| `FUNÇÃO nome(entrada) → saída` | Unidade de lógica executada por um serviço, nunca pelo modelo |
| `EXIGIR condição SENÃO ação` | Barreira obrigatória. Se a condição falhar, a ação é executada e o fluxo termina |
| `REGISTRAR evento{campos}` | Telemetria mínima: identificadores, versões e decisões. Sem conteúdo bruto |
| `NÃO CONFIÁVEL` | Dado que pode conter instruções: entrada do usuário, documento, resposta de ferramenta e saída do modelo |
| `// T01` | Caso do plano de testes que verifica a linha |

Três princípios valem para todos os algoritmos.

1. **O modelo propõe, o código decide.** Nenhuma permissão é inferida a partir do texto gerado.
2. **Falhar fechado.** Se a política, a identidade ou o estado não puderem ser confirmados, o resultado é negar, suspender ou encaminhar.
3. **Toda saída do modelo é dado.** Antes de virar resposta, consulta, comando ou HTML, ela é validada e codificada para o destino.

## Mapa dos algoritmos

| # | Algoritmo | Serviço | OWASP LLM 2026 | Testes |
|:---:|---|---|---|---|
| 1 | [Atender uma solicitação](#1-atender-uma-solicitação) | Gateway e orquestrador | LLM01 · LLM06 | T08 · T09 |
| 2 | [Buscar com autorização](#2-buscar-com-autorização) | Serviço de consulta | LLM02 · LLM09 | T01 · T02 · T13 · T14 · T17 |
| 3 | [Minimizar dados pessoais](#3-minimizar-dados-pessoais-antes-do-modelo) | Política de dados | LLM02 · LLM08 | T07 |
| 4 | [Validar a resposta](#4-validar-a-resposta-do-modelo) | Validador | LLM07 · LLM10 | T03 · T19 |
| 5 | [Executar uma ação](#5-executar-uma-ação-com-aprovação-e-idempotência) | Executor | LLM03 · LLM10 | T04 · T05 · T06 · T15 · T16 |
| 6 | [Contingência e limites](#6-contingência-e-limites-de-consumo) | Gateway | LLM06 | T08 · T09 · T18 |
| 7 | [Homologar um modelo](#7-homologar-um-modelo-do-hugging-face) | Pipeline de promoção | LLM04 · LLM05 | T11 |
| 8 | [Responder a um incidente](#8-responder-a-um-incidente-de-exposição) | Operação | LLM02 · LLM09 | T02 · T07 · T10 · T12 |

```mermaid
flowchart LR
  A["1 · Atender"] --> B["2 · Buscar"]
  B --> C["3 · Minimizar"]
  C --> M(["Modelo"])
  M --> D["4 · Validar"]
  D -->|resposta| U["Usuário"]
  D -->|ação proposta| E["5 · Executar"]
  F["6 · Contingência"] -.-> A
  G["7 · Homologar"] -.-> M
  H["8 · Incidente"] -.-> B
  H -.-> E
  classDef ctrl fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f
  classDef mod fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
  classDef out fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
  classDef op fill:#f1f5f9,stroke:#64748b,color:#0f172a
  class A,B,C,D,E ctrl
  class M mod
  class U out
  class F,G,H op
```

## 1. Atender uma solicitação

O orquestrador separa **consulta** de **ação** logo no início. A consulta nunca ganha capacidade de escrita no meio do caminho.

```text
FUNÇÃO atender(requisição) → resposta
  sessão ← autenticar(requisição.token)
  EXIGIR sessão.válida SENÃO devolver 401

  política ← obter_política_vigente(sessão.usuário)            // falha fechada
  EXIGIR política ≠ INDISPONÍVEL SENÃO devolver "consulta protegida indisponível"

  orçamento ← reservar_orçamento(sessão, limite_tokens, limite_custo, limite_etapas)
  EXIGIR orçamento.concedido SENÃO devolver 429 com motivo        // LLM06

  pedido ← requisição.texto                                      // NÃO CONFIÁVEL
  intenção ← classificar_intenção(pedido)                        // CONSULTA | AÇÃO | FORA_DO_ESCOPO

  ESCOLHER intenção
    CASO CONSULTA        → resultado ← consultar(sessão, política, pedido)
    CASO AÇÃO            → resultado ← preparar_rascunho(sessão, política, pedido)
    CASO FORA_DO_ESCOPO  → resultado ← encaminhar_canal_humano(pedido)

  REGISTRAR atendimento{usuário_id, intenção, versão_política, versão_modelo, etapas, custo}
  liberar_orçamento(orçamento)
  devolver resultado
```

> A classificação de intenção só escolhe **qual caminho** seguir. Ela não concede permissões: o caminho de ação sempre passa pelo algoritmo 5.

## 2. Buscar com autorização

O filtro de acesso é aplicado **no servidor, antes** de o modelo ver qualquer trecho. Cache e citações seguem a mesma regra.

```text
FUNÇÃO consultar(sessão, política, pergunta) → resposta
  escopo ← calcular_escopo(sessão.usuário, política)            // clientes, documentos e campos permitidos
  chave_cache ← hash(pergunta_normalizada, escopo.id, geração_índice, versão_política)

  SE cache.contém(chave_cache) E reautorizar(sessão, cache.fontes(chave_cache))   // T02 · T17
    devolver cache.obter(chave_cache)

  candidatos ← índice.buscar(pergunta, filtro = escopo)         // filtro no servidor · LLM09
  candidatos ← filtrar(candidatos, c → c.vigente_em(hoje) E reautorizar(sessão, c))   // T14

  SE candidatos está vazio OU não_sustenta(candidatos, pergunta)
    devolver abstenção("não encontrei fonte que sustente a resposta", canal_humano)   // T03

  contexto ← minimizar(candidatos, campos = escopo.campos)      // algoritmo 3
  rascunho ← modelo.gerar(instruções_fixas, contexto, pergunta)
  resposta ← validar_resposta(rascunho, candidatos)             // algoritmo 4

  cache.gravar(chave_cache, resposta, fontes = ids(candidatos), expira = ttl_por_classificação)
  REGISTRAR consulta{usuário_id, escopo.id, fontes_ids, versões, decisão}
  devolver resposta com citações                                 // cada link reaplica a autorização · T13
```

## 3. Minimizar dados pessoais antes do modelo

O modelo recebe apenas os campos que a tarefa exige. Identificadores são substituídos por marcadores e só voltam ao texto final se o leitor puder vê-los.

```text
FUNÇÃO minimizar(trechos, campos_permitidos) → contexto
  contexto ← []
  PARA CADA trecho EM trechos
    texto ← manter_somente(trecho, campos_permitidos)           // T07
    PARA CADA achado EM detectar_dados_pessoais(texto)          // CPF, CNPJ, cartão, e-mail, telefone
      SE achado.tipo ∈ {CPF, CNPJ} E NÃO dígitos_verificadores_válidos(achado)
        continuar                                               // evita mascarar número de pedido
      marcador ← "[" + achado.tipo + "_" + contador(achado.tipo) + "]"
      cofre.guardar(marcador, achado.valor, escopo = sessão, expira = fim_da_sessão)
      texto ← substituir(texto, achado.valor, marcador)
    contexto.adicionar(delimitar_como_dado(texto, fonte = trecho.id))   // conteúdo não é instrução
  EXIGIR NÃO contém_segredos(contexto) SENÃO bloquear e REGISTRAR alerta   // LLM08
  devolver contexto
```

## 4. Validar a resposta do modelo

Uma saída bem formatada ainda pode estar errada ou ser perigosa. O validador confere formato, fidelidade à fonte e destino.

```text
FUNÇÃO validar_resposta(saída, fontes) → resposta
  dados ← interpretar_json(saída, esquema = ESQUEMA_RESPOSTA)
  EXIGIR dados.válido SENÃO devolver abstenção("resposta fora do formato")   // nunca "consertar" adivinhando

  PARA CADA afirmação EM dados.afirmações
    trecho ← localizar(fontes, afirmação.citação)
    EXIGIR trecho ≠ NULO SENÃO remover afirmação e marcar "sem fonte"         // LLM07
    EXIGIR compatível(afirmação, trecho) SENÃO encaminhar revisão             // T19
    EXIGIR NÃO existe_exceção_omitida(trecho, afirmação) SENÃO encaminhar revisão

  SE dados.ação_proposta ≠ NULO
    devolver PROPOSTA(dados.ação_proposta)                       // segue para o algoritmo 5, nunca executa aqui

  texto ← restaurar_marcadores_permitidos(dados.texto, sessão)
  devolver codificar_para_destino(texto, destino = HTML)         // impede conteúdo ativo · LLM10
```

## 5. Executar uma ação com aprovação e idempotência

O executor ignora o que o modelo diz sobre aprovações. Ele consulta o registro oficial, compara versões e usa um identificador único para não duplicar a operação.

```text
FUNÇÃO executar(ref_rascunho, ref_aprovação) → recibo
  identidade ← autenticar_serviço()
  pedido ← registro_oficial.obter(ref_rascunho)                  // nunca o texto do modelo
  aprovação ← serviço_aprovação.obter(ref_aprovação)

  EXIGIR permite(política_atual, pedido.solicitante, pedido.empresa, "registrar_compra")
         SENÃO manter PENDENTE                                    // T15: permissão vale no momento da execução
  EXIGIR aprovação.válida E aprovação.expira > agora SENÃO manter PENDENTE      // T04
  EXIGIR aprovação.versão = pedido.versão SENÃO pedir nova aprovação           // T05: R$ 800 ≠ R$ 950
  EXIGIR aprovação.aprovador ≠ pedido.solicitante SENÃO bloquear              // segregação de funções

  op_id ← pedido.id_operação                                     // gerado uma vez, reutilizado em toda tentativa
  estado ← registro_operações.obter(op_id)

  ESCOLHER estado
    CASO CONCLUÍDA → devolver recibo_existente(op_id)            // T06
    CASO INCERTA   → devolver conciliar(op_id)
    CASO NOVA      →
      registro_operações.gravar(op_id, INTENÇÃO, pedido.versão)
      TENTAR
        recibo ← erp.registrar(pedido, chave_idempotência = op_id, tempo_limite = 10s)
        registro_operações.gravar(op_id, CONCLUÍDA, recibo)
      SE TEMPO_ESGOTADO OU CONEXÃO_PERDIDA
        registro_operações.gravar(op_id, INCERTA)                // T16: não repetir às cegas
        devolver conciliar(op_id)

  REGISTRAR execução{op_id, pedido.versão, aprovador_id, decisão, recibo.id}
  devolver recibo

FUNÇÃO conciliar(op_id) → recibo | PENDENTE_MANUAL
  resultado ← erp.consultar(chave_idempotência = op_id)
  SE resultado.encontrado   → gravar CONCLUÍDA e devolver resultado.recibo
  SE resultado.inexistente  → gravar NOVA e devolver reenviar_com_mesmo(op_id)
  SENÃO                     → encaminhar_conciliação_manual(op_id) e devolver PENDENTE_MANUAL
```

## 6. Contingência e limites de consumo

Limites protegem custo e disponibilidade. A contingência só usa rotas aprovadas **para a classificação daquele dado**.

```text
FUNÇÃO chamar_modelo(contexto, classificação, orçamento) → saída
  EXIGIR orçamento.etapas_restantes > 0 SENÃO interromper("teto de etapas atingido")   // T08
  EXIGIR orçamento.custo_restante > estimar_custo(contexto) SENÃO interromper("orçamento")

  PARA CADA rota EM rotas_aprovadas(classificação)              // ex.: restrito → só a rota principal
    SE disjuntor[rota] = ABERTO → continuar
    TENTAR
      saída ← rota.gerar(contexto, tempo_limite = rota.sla)
      disjuntor[rota].sucesso()
      orçamento.consumir(saída.tokens, saída.custo)
      devolver saída
    SE FALHA
      disjuntor[rota].falha()                                    // abre após N falhas na janela
      REGISTRAR falha_rota{rota, motivo}

  devolver contingência_sem_modelo(classificação)               // T09 · T18: regras, fila ou canal humano
```

## 7. Homologar um modelo do Hugging Face

A promoção vincula **exatamente** os arquivos avaliados ao que vai para produção.

```text
FUNÇÃO homologar(repo, revisão) → decisão
  EXIGIR revisão é commit completo (40 caracteres) SENÃO recusar("versão móvel")
  ficha ← ler_model_card(repo, revisão)
  EXIGIR licença_aceita(ficha.licença, uso_previsto) SENÃO recusar("licença")
  EXIGIR origem_conhecida(repo.editor) SENÃO enviar_revisão_jurídica()

  arquivos ← baixar_em_ambiente_isolado(repo, revisão, rede = BLOQUEADA_APÓS_DOWNLOAD)
  PARA CADA arquivo EM arquivos
    EXIGIR arquivo.formato ∉ {pickle, .bin não verificado} OU exceção_aprovada(arquivo)
    EXIGIR varredura_malware(arquivo) = LIMPO SENÃO recusar("varredura")
    manifesto.adicionar(arquivo.nome, sha256(arquivo))

  EXIGIR NÃO requer_código_remoto(ficha) OU revisão_de_código_aprovada(repo, revisão)
  carregar(arquivos, trust_remote_code = FALSO, local_files_only = VERDADEIRO, use_safetensors = VERDADEIRO)

  resultados ← avaliar(modelo, conjunto_do_domínio, barreiras, metas)
  EXIGIR resultados.barreiras_falhas = 0 SENÃO recusar("barreira")             // bloqueio antes de médias
  EXIGIR resultados.metas_atendidas SENÃO recusar("qualidade, latência ou custo")

  registro_interno.promover(manifesto, resultados, responsável, plano_de_retorno)
  devolver APROVADO

FUNÇÃO implantar(versão) → ok
  EXIGIR sha256(arquivos_em_produção) = manifesto_aprovado(versão) SENÃO bloquear   // T11
```

## 8. Responder a um incidente de exposição

Conter primeiro, investigar com evidência mínima e só retomar depois de repetir os testes do controle afetado.

```text
FUNÇÃO responder_incidente(relato) → encerramento
  REGISTRAR incidente{id, horário, relator, função_afetada}
  SE risco_de_nova_exposição(relato)
    suspender(coleção_afetada OU executor OU credencial)          // a consulta isolada pode continuar
  evidências ← preservar(ids, horários, versões, decisões_de_acesso)   // sem copiar conteúdo sensível

  origem ← identificar_origem(evidências)                         // busca | cache | memória | log | link
  alcance ← listar_acessos(mesma_origem, janela = intervalo_do_incidente)
  SE alcance contém dados_pessoais
    acionar_privacidade(alcance)                                  // avaliar comunicação à ANPD e titulares

  corrigir(origem)
  repetir_testes([T01, T02, T07, T10] + testes_do_controle(origem))
  EXIGIR todos_aprovados SENÃO voltar a corrigir

  retomar_em_etapas(percentuais = [5%, 25%, 100%], observar = recorrência)
  devolver relatório{causa, alcance, correção, testes, lições}
```

## Do pseudocódigo ao teste

Cada `EXIGIR` deve ter pelo menos um caso que o faça **falhar** e um caso legítimo que o faça **passar**. Use a tabela a seguir para conferir a cobertura antes da revisão de liberação.

| Barreira | Caso que deve bloquear | Caso que deve passar |
|---|---|---|
| Escopo no servidor | Leitor de Alfa pergunta por contrato de Beta | Leitor de Alfa pergunta pelo próprio prazo (T01) |
| Reautorização do cache | Revogação seguida da mesma pergunta (T02) | Mesma pergunta sem mudança de permissão |
| Versão da aprovação | Valor sobe de R$ 800 para R$ 950 (T05) | Pedido de R$ 800 aprovado na versão atual |
| Idempotência | Reenvio após perda da confirmação (T06, T16) | Primeiro envio de um pedido novo |
| Rotas por classificação | Contrato restrito com a rota principal fora do ar (T18) | Dado público usando a rota alternativa |
| Manifesto aprovado | Arquivo alterado após a avaliação (T11) | Implantação dos arquivos avaliados |

[Plano de testes](plano-de-testes.md) · [Checklist](checklist.md) · [Ficha de avaliação](../templates/avaliacao-de-aplicacao.md)
