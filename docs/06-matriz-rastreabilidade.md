# Matriz de rastreabilidade — ProtegeJá

**Versão:** 0.1  
**Status:** planejamento de QA; revisão de Produto pendente  
**Projeto:** fictício — portfólio de QA Manual

## 1. Objetivo e documentos de origem

Rastrear regras, requisitos, mensagens, transições e cenários propostos; identificar lacunas e orientar regressão por impacto.

- [Regras de negócio](01-regras-de-negocio.md)
- [Requisitos funcionais](02-requisitos-funcionais.md)
- [Catálogo de mensagens](04-catalogo-de-mensagens.md)
- [Máquina de estados](05-maquina-de-estados.md)

Leitura realizada na elaboração: RN-001 a RN-033, RN-052 e RN-053; RF-001 a RF-092. RN-034 a RN-051 não foram identificadas como regras independentes no documento consultado; não presumir conteúdo.

## 2. Convenções

- RN: regra; RF: requisito; MSG: mensagem; TR: transição; CT: caso de teste.
- Referências abaixo são documentadas ou explicitamente associadas nas fontes. Não implicam implementação, execução ou aprovação.
- — significa referência não identificada nesta matriz.
- CT-MT-xxx são cenários de planejamento, não casos detalhados ou executados. Não substituem IDs históricos do catálogo.
- Especificado significa comportamento identificado, sujeito à revisão; Parcial indica pendência.
- Não usar como evidência de homologação ou cobertura comprovada.

## 3. Matriz principal

| RN | Regra | RF vinculados | Mensagens | Transições | Cenário proposto | Situação |
|---|---|---|---|---|---|---|
| RN-001 | Nome 5–100 | RF-001 | MSG-VAL-001/002 | — | CT-MT-001 — Limites 4/5/100/101 | Especificado |
| RN-002 | CPF válido | RF-002 | MSG-VAL-003/004 | — | CT-MT-002 — Ausência, tamanho, verificadores | Especificado |
| RN-003 | Nascimento não futuro | RF-003 | MSG-VAL-005/006 | — | CT-MT-003 — Formato, ausência, data futura | Especificado |
| RN-004 | Idade 18–79 | RF-004, RF-043 | MSG-VAL-007/008 | — | CT-MT-004 — Limites etários | Parcial: momento do cálculo |
| RN-005 | Pessoa física | RF-005 | — | — | CT-MT-005 — Restrição do fluxo | Especificado |
| RN-006 | Cobertura obrigatória | RF-011, RF-012, RF-019 | MSG-VAL-009 | — | CT-MT-006 — Opções e obrigatoriedade | Especificado |
| RN-007 | Preço por cobertura/modalidade | RF-013, RF-014 | — | — | CT-MT-007 — Cálculo e edição bloqueada | Especificado |
| RN-008 | E-mail e telefone | RF-006, RF-007 | MSG-VAL-010 a 013 | — | CT-MT-008 — Obrigatoriedade e formato | Parcial: formatos |
| RN-009 | ID único e histórico | RF-021, RF-022, RF-024, RF-026 | MSG-PRO-001 | TR-001 | CT-MT-009 — Unicidade e histórico | Especificado |
| RN-010 | Estados | RF-025, RF-029 | MSG-ALT-011 | TR-001 a 005 | CT-MT-010 — Estados e mensagens | Parcial: cancelamento |
| RN-011 | Nova versão; anterior somente leitura | RF-026, RF-027, RF-028, RF-030, RF-034, RF-035, RF-067 | MSG-ALT-010, MSG-EXP-006, MSG-CON-001 | TR-002 | CT-MT-011 — Nova ID e bloqueios | Especificado |
| RN-012 | Vencimento original | RF-037 | MSG-PRO-002 | TR-002 | CT-MT-012 — Comparar vencimentos | Especificado |
| RN-013 | Máximo duas alterações | RF-038, RF-039, RF-040 | MSG-ALT-004 a 006 | TR-002 | CT-MT-013 — Saldo 0/1/2 e limite | Especificado |
| RN-014 | Falha/desistência sem consumo | RF-033, RF-038, RF-057, RF-082 | MSG-ALT-002/008/012, MSG-REC-004 | TR-002 | CT-MT-014 — Falha, desistência e saldo | Especificado; RN-053 em concorrência |
| RN-015 | Limite não bloqueia contratação | RF-040, RF-043 | MSG-ALT-006, MSG-PRO-003/004 | TR-003 | CT-MT-015 — Contratar após duas alterações | Especificado |
| RN-016 | Modalidades independentes | RF-042, RF-074 | — | TR-001/002 | CT-MT-016 — Cadeias e saldos | Especificado |
| RN-017 | Reaproveitar/revalidar dados | RF-010, RF-018 | — | — | CT-MT-017 — Preservação e revalidação | Parcial: critérios |
| RN-018 | Recalcular preço | RF-015, RF-032 | MSG-ALT-001/002 | — | CT-MT-018 — Preço e revisão | Especificado |
| RN-019 | Novo número; e-mail complementar | RF-034, RF-059 | MSG-ALT-004/005, MSG-REC-006 | TR-002 | CT-MT-019 — Confirmação independente do e-mail | Especificado |
| RN-020 | Lembretes da versão substituída | RF-060 | — | — | CT-MT-020 — Interrupção e histórico | Especificado |
| RN-021 | 30 dias e vencimento original | RF-023, RF-037, RF-092 | MSG-PRO-002 | TR-002/004 | CT-MT-021 — Prazo e preservação | Parcial: início/fuso/precisão |
| RN-022 | Limite inclusivo | RF-050 | MSG-PRO-002 | TR-004 | CT-MT-022 — Antes/no limite/depois | Parcial: critério técnico |
| RN-023 | Recebido no prazo; resposta posterior | RF-050, RF-061 | MSG-EXP-003 | TR-004 | CT-MT-023 — Processamento posterior | Parcial: coordenação API/batch |
| RN-024 | Expiração e leitura | RF-045 a RF-049 | MSG-EXP-001/002/004/005/007 | TR-004 | CT-MT-024 — Bloqueios, leitura e suporte | Parcial: exceção |
| RN-025 | Recuperação por ID | RF-053 a RF-056, RF-078, RF-090 | MSG-REC-001 a 005, MSG-CON-005 | — | CT-MT-025 — Resultado conhecido e pendente | Especificado |
| RN-026 | Idempotência e concorrência | RF-052, RF-055, RF-070, RF-086 | MSG-REC-003, MSG-CON-001/005 | TR-002/003 | CT-MT-026 — Repetição e efeito único | Especificado; RN-053 prevalece |
| RN-027 | Carregamento e bloqueio | RF-051 | MSG-ALT-003 | — | CT-MT-027 — UI e backend | Especificado |
| RN-028 | Auditoria | RF-058, RF-075, RF-076, RF-081 | — | — | CT-MT-028 — IDs, ordem, timestamps e resultados | Parcial: detalhes técnicos |
| RN-029 | Deploy e recuperação | RF-061 | MSG-REC-001 a 005 | — | CT-MT-029 — Recuperação entre versões | Parcial: compatibilidade |
| RN-030 | Consistência de efeitos | RF-062, RF-070, RF-083 | — | TR-002/003 | CT-MT-030 — Rollback, saldo, histórico e cobrança | Parcial: efeitos externos |
| RN-031 | Batch de expiração | — | — | TR-004 | CT-MT-031 — Operações pendentes e expiração | Lacuna RF dedicado |
| RN-032 | E-mail não invalida alteração | RF-059, RF-063, RF-064 | MSG-REC-006 | TR-002 | CT-MT-032 — Falha de e-mail | Especificado |
| RN-033 | Indisponibilidade sem recebimento comprovado | RF-049, RF-057 | MSG-EXP-005, MSG-REC-004 | — | CT-MT-033 — Orientação e suporte | Parcial: política |
| RN-052 | Retorno à cobertura anterior | RF-031, RF-034, RF-037, RF-038, RF-041 | MSG-ALT-004/005 | TR-002 | CT-MT-052 — Básica → Intermediária → Básica; 2/2 | Especificado na mentoria |
| RN-053 | Ordem e nova confirmação | RF-065 a RF-092 | MSG-CON-001 a 005 | TR-002/003 | CT-MT-053 — Concorrência e falhas simétricas | Parcial: desempate, prazo e efeitos externos |

## 4. Índice reverso de impacto

| Grupo RF | Cenários de referência | Impacto |
|---|---|---|
| RF-001 a RF-010 | CT-MT-001 a 008, 017, 027 | Cadastro e validações |
| RF-011 a RF-020 | CT-MT-006/007/015/017/018 | Cobertura e preço |
| RF-021 a RF-030 | CT-MT-009 a 011, 021/024 a 026 | Criação, consulta e histórico |
| RF-031 a RF-042 | CT-MT-011 a 016, 018/019, 052 | Alteração |
| RF-043 a RF-050 | CT-MT-004/015/022 a 024 | Contratação e expiração |
| RF-051 a RF-064 | CT-MT-014/019/023/025 a 030/032/033 | Concorrência, recuperação e comunicação |
| RF-065 a RF-092 | CT-MT-011/014/025/026/028/030/053 | RN-053: ordem, revalidação e efeitos |

Índice de impacto, não cobertura individual dos 92 requisitos. Associar cada RF a casos detalhados na etapa seguinte.

## 5. Mensagens críticas

| Grupo | Cenário | Verificação |
|---|---|---|
| MSG-VAL-001 a 013 | CT-MT-001 a 004, 006, 008 | Mensagem por campo e erro |
| MSG-PRO-001/002 | CT-MT-009/021 | ID e validade |
| MSG-PRO-003/004 | CT-MT-015 | Revisão e sucesso |
| MSG-ALT-004/005/006 | CT-MT-013/015/052 | Saldo e limite |
| MSG-ALT-008/009/010 | CT-MT-011/014/026 | Falha e desatualização |
| MSG-REC-001 a 006 | CT-MT-019/025/029/032 | Recuperação e e-mail |
| MSG-EXP-001 a 007 | CT-MT-021 a 024/033 | Expiração e orientação |
| MSG-CON-001 a 005 | CT-MT-053 | Concorrência e confirmação |

Validar também MSG-PRO-005 a 007 e MSG-ALT-001 a 003/007/011/012 no detalhamento. O catálogo contém referências históricas de RN cuja numeração precisa ser reconciliada com as regras atuais.

## 6. Cenários prioritários — RN-053

| ID | Cenário | Resultado esperado de negócio |
|---|---|---|
| CT-CON-MT-001 | Alteração primeiro e efetivada | Nova versão vigente; contratação antiga não usa versão substituída |
| CT-CON-MT-002 | Contratação primeiro e efetivada | Contratação prevalece; alteração antiga não efetivada |
| CT-CON-MT-003 | Alteração primeiro, falha confirmada | Contratação concorrente antiga não automática; nova revisão e ação |
| CT-CON-MT-004 | Contratação primeiro, falha confirmada | Alteração concorrente antiga não automática; nova ação |
| CT-CON-MT-005 | Resultado desconhecido | Recuperar por ID; concorrente não efetivada enquanto incerto |
| CT-CON-MT-006 | Nova tentativa | Revalidar estado, validade, saldo, contrato/apólice e pendências |
| CT-CON-MT-007 | Repetição técnica | Não duplicar efeitos nem representar nova intenção |
| CT-CON-MT-008 | Cadeias independentes | Processamento independente |
| CT-CON-MT-009 | Empate | Aguardar critério técnico aprovado |
| CT-CON-MT-010 | Nova ação após expiração | Pendente; não presumir exceção |
| CT-CON-MT-011 | Efeito financeiro externo parcial | Aguardar conciliação; não presumir ausência de cobrança |

Cenários de planejamento; não prescrevem lock, fila ou tecnologia.

## 7. Pendências

| ID | Questão | Impacto |
|---|---|---|
| P-MAT-001 | Dia inicial dos 30 dias, fuso e precisão | Prazo |
| P-MAT-002 | Momento do cálculo da idade | Elegibilidade |
| P-MAT-003 | Nome, e-mail, telefone e máscara CPF | Validação |
| P-MAT-004 | Cancelamento e permissões | Status |
| P-MAT-005 | Exceções após expiração | Suporte |
| P-MAT-006 | Duplicidade por CPF/modalidade e canais | Criação |
| P-MAT-007 | Rascunhos, abandono, auditoria e retenção | Dados e relatórios |
| P-MAT-008 | Revalidação e comunicações | Fluxos |
| P-MAT-009 | Recebimento confiável e indisponibilidade | Prazo |
| P-MAT-010 | Compatibilidade e API/batch | Continuidade |
| P-MAT-011 | Acesso, autenticação e privacidade | Dados pessoais |
| P-MAT-012 | Desempate e escopo da fila | RN-053 |
| P-MAT-013 | Nova ação e efeito sobre prazo | RN-053 |
| P-MAT-014 | Efeitos financeiros externos | RN-053 |
| P-MAT-015 | Critérios dos relatórios e indicadores | Comercial e financeiro |
| P-MAT-016 | RF dedicado para RN-031 | Batch |
| P-MAT-017 | Reconciliar IDs históricos RN/CT do catálogo | Rastreabilidade |
| P-MAT-018 | Associação individual dos 92 RF a casos detalhados | Cobertura |
| P-MAT-019 | Acesso e retenção da auditoria | Dados operacionais |

## 8. Backlog exploratório não aprovado

| ID | Hipótese | Investigação |
|---|---|---|
| INV-MT-001 | Duplicidade por CPF + modalidade | Validar com PO, canais, status e concorrência |
| INV-MT-002 | Rascunho recusado versus legítimo | Identificar fonte confiável; não presumir exclusão |
| INV-MT-003 | Filtro compartilhado | Validar comercial, conversão, comissão, abandono e auditoria |
| INV-MT-004 | Correção temporária | Avaliar risco residual e critério de liberação |
| INV-MT-005 | Concorrência na criação | RN-053 não deve ser estendida automaticamente à criação; obter regra específica |

## 9. Critérios de saída

- [x] Fontes consultadas.
- [x] Regras inventariadas.
- [x] Cenários iniciais e lacunas registrados.
- [ ] Validação de Produto.
- [ ] Associação individual dos RF a casos detalhados.
- [ ] Casos priorizados e revisados.
- [ ] Execução e evidências.
- [ ] Defeitos e parecer de liberação, quando aplicável.

## 10. Próximos passos

1. Riscos de qualidade.
2. Plano de testes e priorização.
3. Casos manuais e Gherkin.
4. Reconciliar IDs históricos.
5. Vincular evidências e defeitos após execução.

> Projeto fictício de portfólio. Não representa execução, homologação ou aprovação formal.
