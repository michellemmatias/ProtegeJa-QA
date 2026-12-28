# Regras de negócio — ProtegeJá
Status: decisões consolidadas na mentoria e propostas de controle técnico, sujeitas à validação de produto. Projeto fictício.

## Cadastro
- RN-001: Nome obrigatório, 5–100 caracteres; espaços e caracteres especiais pendentes.
- RN-002: CPF obrigatório, 11 dígitos e dígitos verificadores válidos.
- RN-003: Data de nascimento obrigatória, dd/mm/aaaa, não futura.
- RN-004: Idade de 18 a 79 anos inclusive; momento do cálculo pendente.
- RN-005: Produto para pessoa física.
- RN-006: Cobertura obrigatória: Básica, Intermediária ou Completa por modalidade.
- RN-007: Preço calculado conforme cobertura e modalidade, não editável.
- RN-008: E-mail e telefone no fluxo; validações pendentes.

## Propostas
- RN-009: Identificador único e histórico preservado.
- RN-010: Estados propostos: Rascunho, Vigente, Alterada, Contratada, Expirada, Cancelada; transições pendentes.
- RN-011: Alteração efetivada cria novo identificador; anterior fica Alterada, consultável e não editável/contratável.
- RN-012: Nova versão preserva vencimento original.
- RN-013: Máximo de duas alterações efetivadas por cadeia; escolha original não conta.
- RN-014: Seleção, desistência, mesma cobertura ou falha sem efetivação não consomem alteração.
- RN-015: Após duas alterações, bloquear mudança, não contratação enquanto elegível.
- RN-016: Modalidades diferentes geram propostas independentes.
- RN-017: Reaproveitar dados válidos e revalidar o necessário; critérios pendentes.
- RN-018: Recalcular preço. Exemplos fictícios: Básica R$ 89,90; Completa R$ 219,90.
- RN-019: Exibir novo número após sucesso; e-mail complementar.
- RN-020: Interromper futuros lembretes da versão substituída; preservar histórico de envios.

## Prazo e continuidade
- RN-021: Validade de 30 dias corridos, encerrando às 23:59:59 do último dia; alteração não prorroga. Dia inicial, fuso e precisão técnica pendentes.
- RN-022: Limite inclusivo; horário confiável de recebimento na API é referência proposta.
- RN-023: Recebimento comprovado no prazo preserva elegibilidade mesmo com processamento ou resposta posterior, observadas demais regras.
- RN-024: Após expiração, consulta read-only; bloquear novas alterações e contratações, salvo exceção autorizada ainda não regulamentada.
- RN-025: Recuperar resultado desconhecido pelo ID da operação sem duplicar efeitos.
- RN-026: Repetição retorna resultado conhecido; concorrência impede múltiplas efetivações conflitantes e mantém uma versão vigente por cadeia.
- RN-027: Carregamento e confirmação desabilitada durante processamento; proteção também no backend.
- RN-028: Registrar IDs e timestamps de recebimento, processamento, efeito, validade e comunicação.
- RN-029: Deploy não deve prejudicar operações elegíveis já recebidas; preservar recuperação entre versões compatíveis.
- RN-030: Nova versão, atualização da anterior, histórico e contador devem preservar consistência; impedir conclusão parcial.
- RN-031: Batch de expiração deve considerar operações elegíveis em andamento e evitar conflitos.
- RN-032: Falha de e-mail não invalida alteração efetivada.
- RN-033: Tentativa não comprovadamente recebida durante indisponibilidade não é automaticamente aceita; suporte poderá analisar.


## RN-052 — Retorno à cobertura anteriormente utilizada

O cliente poderá selecionar uma cobertura anteriormente utilizada, desde que a proposta esteja vigente, exista saldo de alterações, a cobertura selecionada seja diferente da atual e a alteração seja confirmada e efetivada com sucesso.

O retorno deverá:
- Gerar um novo número de proposta.
- Consumir uma alteração disponível.
- Atualizar o status da proposta anterior para `ALTERADA`.
- Preservar a validade original.
- Recalcular o valor conforme a cobertura selecionada.
- Manter o histórico das propostas anteriores.

A seleção de uma cobertura anteriormente utilizada não deverá ser bloqueada exclusivamente por já constar no histórico.

Status da decisão: definida na mentoria funcional do projeto, sujeita à validação de produto.

## Pendências
1. Dia inicial dos 30 dias, fuso e precisão.
2. Idade na simulação, contratação ou ambas; completar 80 anos.
3. Nome, e-mail, telefone e máscara de CPF.
4. Cancelamento automático versus estado Expirada.
5. Exceção comercial após expiração.
6. Duplicidade por CPF e modalidade.
7. Revalidação, lembretes e comunicações.
8. Indisponibilidade antes do recebimento.
9. Coordenação API/batch e compatibilidade de versões.
10. Acesso, autenticação e privacidade.
