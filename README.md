# Segurança de IA em aplicações empresariais

Um assistente pode citar a cláusula correta e ainda assim expor o contrato de outro cliente. Se também puder registrar pedidos, uma interpretação errada pode virar uma compra. **A avaliação precisa acompanhar o dado desde a consulta até o efeito da ação no sistema de negócio.**

Este estudo em português propõe critérios para decidir quando liberar uma aplicação, limitar sua autonomia ou suspender seu uso. Abrange modelos preditivos, IA generativa, busca em documentos (RAG), agentes e integrações com sistemas empresariais.

**[Ler o estudo completo](docs/estudo.md) · [Abrir o resumo executivo em PDF](docs/resumo-executivo.pdf)**

## Como usar o guia

| Se você precisa… | Comece por |
|---|---|
| Entender o que a pesquisa e um incidente documentado ensinam | [Três evidências e seus limites](docs/evidencias.md) |
| Avaliar um projeto ou fornecedor | [Ficha de avaliação da aplicação](templates/avaliacao-de-aplicacao.md) |
| Priorizar danos possíveis e atribuir responsabilidades | [Registro de riscos](templates/registro-de-riscos.md) |
| Verificar permissões, qualidade e recuperação | [Plano de testes](docs/plano-de-testes.md) |
| Decidir se a versão pode entrar em produção | [Checklist de liberação](docs/checklist.md) |
| Consultar guias técnicos e legislação | [Referências comentadas](docs/referencias.md) |

## O que muda quando a IA ganha acesso

1. **Ao ler documentos**, o serviço de busca deve aplicar as permissões de quem consulta antes de entregar trechos ao modelo.
2. **Ao propor uma ação**, o sistema de destino deve verificar identidade, parâmetros e regras de negócio. Em operações críticas, a aprovação deve corresponder à ação executada.
3. **Ao mudar de versão**, a equipe deve reavaliar o conjunto em produção, incluindo fontes, modelo, ferramentas e regras de acesso.

O caso de uma distribuidora ilustra essas decisões. O capítulo sobre o Hugging Face acompanha a escolha e a aprovação de modelos e dados de terceiros. O estudo também aborda a LGPD, o custo por tarefa, a resposta a incidentes e um plano de adoção em 90 dias.

## Método e limites

Revisão narrativa de fontes primárias, com recomendações de implementação. Os exemplos de negócio e as pontuações são hipotéticos. O plano descreve verificações propostas, sem relatar auditoria ou testes em uma empresa. Para usar os modelos de documento, preencha cópias em ambiente interno com acesso restrito.

Edição 1.0 · Dezembro de 2026 · [Luiz Eduardo S. Farias](https://github.com/Luiz-ESF)
