# Referências do estudo de segurança de IA

O [estudo](estudo.md) usa fontes primárias consultadas em 3 de dezembro de 2026. A arquitetura, o plano de adoção, os critérios de liberação e as pontuações de risco são propostas para discussão. As fontes abaixo permitem conferir a origem dos conceitos e identificar o que precisa ser revisto quando uma norma ou ferramenta muda.

## Gestão de riscos e desenvolvimento seguro

- O [núcleo do NIST AI RMF 1.0](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/) organiza a gestão de riscos em quatro funções. O capítulo sobre [características de confiança](https://airc.nist.gov/airmf-resources/airmf/3-sec-characteristics/) distingue segurança, confiabilidade, transparência e outros objetivos.
- O [NIST AI 600-1, de 2024](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) complementa o AI RMF com riscos próprios da IA generativa.
- O [NIST SP 800-218A, de 2024](https://csrc.nist.gov/pubs/sp/800/218/a/final) estende práticas de desenvolvimento seguro a modelos generativos e de base.
- As [diretrizes do NCSC](https://www.ncsc.gov.uk/collection/guidelines-secure-ai-system-development) cobrem o ciclo de vida, incluindo [desenvolvimento](https://www.ncsc.gov.uk/collection/guidelines-secure-ai-system-development/guidelines/secure-development) e [operação e manutenção](https://www.ncsc.gov.uk/collection/guidelines-secure-ai-system-development/guidelines/secure-operation-maintenance).
- As páginas públicas da [ISO/IEC 42001, edição 2023](https://www.iso.org/standard/42001) e da [ISO/IEC 23894, edição 2023](https://www.iso.org/standard/77304.html) descrevem, respectivamente, requisitos de um sistema de gestão e orientações para a gestão de riscos de IA. O estudo utiliza esses resumos de escopo.

## Ameaças e controles

- O [NIST AI 100-2e2025](https://www.nist.gov/publications/adversarial-machine-learning-taxonomy-and-terminology-attacks-and-mitigations-0) define termos e categorias de ameaças ao aprendizado de máquina.
- O [MITRE ATLAS](https://atlas.mitre.org/) e sua [base de casos e técnicas](https://github.com/mitre-atlas/atlas-data) ajudam a contextualizar os riscos.
- A [edição publicada do OWASP Top 10 para aplicações LLM em 2026](https://github.com/GenAI-Security-Project/GenAI-LLM-Top10/blob/main/2026/README.md) define os identificadores usados na [tabela de riscos do estudo](estudo.md#riscos-de-llms-segundo-o-owasp-2026). Cada linha remete à descrição oficial da categoria. Os códigos mudaram em relação à [edição de 2025](https://genai.owasp.org/llm-top-10/).
- O [OWASP Top 10 para aplicações com agentes, edição 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) trata de sistemas que planejam e executam ações.
- As [boas práticas de segurança do Model Context Protocol](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices) orientam a integração com ferramentas. A versão consultada é de 28 de julho de 2026.

## Modelos e dados no Hugging Face

| Decisão da equipe | Documentação oficial |
|---|---|
| Avaliar finalidade, limitações, origem e direitos de uso | [Fichas de modelo](https://huggingface.co/docs/hub/model-cards), [fichas de dados](https://huggingface.co/docs/hub/datasets-cards) e [licenças](https://huggingface.co/docs/hub/repositories-licenses) |
| Escolher o formato e controlar o código de carregamento | [Pickle](https://huggingface.co/docs/hub/security-pickle), [Safetensors](https://huggingface.co/docs/safetensors/index) e [carregamento de modelos no Transformers](https://huggingface.co/docs/transformers/models) |
| Delimitar o acesso e conferir a cobertura das verificações | [Segurança do Hub](https://huggingface.co/docs/hub/security), [tokens de acesso](https://huggingface.co/docs/hub/security-tokens) e [varredura de malware](https://huggingface.co/docs/hub/security-malware) |
| Definir o que pode ser exposto em demonstrações | [Visão geral de Spaces](https://huggingface.co/docs/hub/spaces-overview) |

## Legislação e orientações regulatórias

- A [Lei Geral de Proteção de Dados Pessoais](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm) trata dos princípios e hipóteses legais nos arts. 6º, 7º e 11, dos direitos dos titulares nos arts. 18 e 20, das transferências internacionais nos arts. 33 a 36 e da segurança e comunicação de incidentes nos arts. 46 a 48.
- A [Resolução CD/ANPD nº 19/2024](https://www.gov.br/anpd/pt-br/acesso-a-informacao/institucional/atos-normativos/regulamentacoes_anpd/resolucao-cd-anpd-no-19-de-23-de-agosto-de-2024) regulamenta transferências internacionais de dados e aprova cláusulas-padrão contratuais.
- O regulamento aprovado pela [Resolução CD/ANPD nº 15/2024](https://bibliotecadigital.mj.gov.br/bitstream/1/12879/2/RES_ANPD_2024_15.html) estabelece os critérios de comunicação nos arts. 4º e 5º e os prazos nos arts. 6º e 9º. Consulte também a [Resolução CD/ANPD nº 2/2022](https://www.gov.br/anpd/pt-br/acesso-a-informacao/institucional/atos-normativos/regulamentacoes_anpd/resolucao-cd-anpd-no-2-de-27-de-janeiro-de-2022) sobre agentes de pequeno porte e o [canal de comunicação da ANPD](https://www.gov.br/anpd/pt-br/canais_atendimento/agente-de-tratamento/comunicado-de-incidente-de-seguranca-cis).
- A [Comissão Europeia](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai) apresenta o AI Act, o enquadramento por risco e o calendário de aplicação.

Ao revisar uma aplicação, confira a redação vigente das normas e registre a versão da documentação consultada. No caso de modelos e conjuntos de dados, guarde também a licença e a revisão específica dos arquivos avaliados.
