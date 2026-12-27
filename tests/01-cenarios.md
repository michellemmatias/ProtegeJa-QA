# Catálogo inicial de cenários
Todos: especificados, não executados. Resultado real: não disponível.

| ID | Cenário | Resultado esperado |
|---|---|---|
| CT-CAD-001 | Nome com 4 caracteres | Rejeitar |
| CT-CAD-002 | Nome com 5 caracteres válidos | Aceitar |
| CT-CAD-003 | Nome com 100 caracteres válidos | Aceitar |
| CT-CAD-004 | Nome com 101 caracteres | Rejeitar |
| CT-CAD-005 | CPF inválido | Rejeitar |
| CT-CAD-006 | Data futura | Rejeitar |
| CT-CAD-007 | Idade 17 | Rejeitar |
| CT-CAD-008 | Idade 18 | Aceitar |
| CT-CAD-009 | Idade 79 | Aceitar |
| CT-CAD-010 | Idade 80 | Rejeitar |
| CT-ALT-001 | Primeira alteração efetivada | Nova versão, contador 1/2 |
| CT-ALT-002 | Segunda alteração efetivada | Nova versão, contador 2/2 |
| CT-ALT-003 | Terceira tentativa | Bloquear alteração |
| CT-ALT-004 | Seleção sem confirmação | Não consumir alteração |
| CT-ALT-005 | Mesma cobertura | Não gerar nova versão |
| CT-ALT-006 | Falha antes da efetivação | Preservar versão e contador |
| CT-ALT-007 | Duplo clique ou retry | Não duplicar efeito |
| CT-ALT-008 | Alterações simultâneas conflitantes | Uma efetivação consistente |
| CT-ALT-009 | Nova modalidade | Cadeia independente |
| CT-ALT-010 | Alteração no último dia | Preservar vencimento original |
| CT-ALT-011 | Alteração após expiração | Bloquear |
| CT-ALT-012 | Resultado perdido após sucesso | Recuperar mesma operação |
| CT-VAL-001 | Recebimento 1 segundo antes do limite | Aceitar se elegível |
| CT-VAL-002 | Recebimento no limite | Aceitar se elegível |
| CT-VAL-003 | Recebimento 1 segundo após limite | Recusar nova solicitação |
| CT-VAL-004 | Recebimento válido, processamento posterior | Preservar elegibilidade |
| CT-VAL-005 | Consulta após expiração | Permitir leitura, bloquear alteração/contratação |
| CT-DEP-001 | Deploy após recebimento válido | Preservar elegibilidade |
| CT-DEP-002 | Reinício durante processamento | Recuperar operação registrada |
| CT-DEP-003 | Falha na atualização anterior | Não efetivar parcialmente |
| CT-DEP-004 | Batch concorrente com alteração elegível | Evitar conflito de estados |
| CT-DEP-005 | Reenvio após deploy | Não duplicar proposta |
| CT-DEP-006 | Falha no e-mail após sucesso | Manter alteração efetivada |
| CT-DEP-007 | Requisição não recebida durante indisponibilidade | Não presumir sucesso |
