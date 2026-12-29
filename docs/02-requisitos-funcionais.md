# Requisitos funcionais — ProtegeJá

**Versão:** 0.1  
**Status:** especificação inicial para revisão de produto  
**Projeto:** fictício — portfólio de QA Manual  
**Referências:** [Regras de negócio](01-regras-de-negocio.md) | [Catálogo de mensagens](04-catalogo-de-mensagens.md)

## 1. Objetivo

Descrever os comportamentos esperados da jornada de simulação, criação, consulta, alteração e contratação de propostas de seguro para pessoa física, incluindo recuperação de falhas e preservação do histórico. Este documento descreve requisitos, não implementação ou evidência de testes.

## 2. Escopo e atores

- **Cliente:** pessoa física que informa dados, seleciona cobertura, consulta, altera e contrata propostas.
- **Sistema ProtegeJá:** valida dados, calcula valores, registra propostas e comunica o estado das solicitações.
- **Atendimento:** poderá analisar ocorrências e exceções conforme política ainda não regulamentada.

Modalidades futuras, mecanismos de autenticação, políticas de cancelamento e integrações específicas permanecem sujeitos à definição de produto.

## 3. Cadastro e validações

| ID | Requisito funcional | Referências |
|---|---|---|
| RF-001 | Permitir informar nome completo. | RN-001; MSG-VAL-001/002 |
| RF-002 | Permitir informar CPF e validar os critérios aplicáveis. | RN-002; MSG-VAL-003/004 |
| RF-003 | Permitir informar data de nascimento no formato definido e validar data não futura. | RN-003; MSG-VAL-005/006 |
| RF-004 | Validar elegibilidade etária de 18 a 79 anos inclusive conforme regra aplicável. | RN-004; MSG-VAL-007/008 |
| RF-005 | Restringir o fluxo de contratação a pessoa física. | RN-005 |
| RF-006 | Permitir informar e-mail e apresentar mensagens de validação. | RN-008; MSG-VAL-010/011 |
| RF-007 | Permitir informar telefone e apresentar mensagens de validação. | RN-008; MSG-VAL-012/013 |
| RF-008 | Apresentar mensagens de validação relacionadas aos campos com erro. | MSG-VAL |
| RF-009 | Preservar os dados válidos quando houver erro corrigível, conforme comportamento definido no catálogo. | MSG-VAL |
| RF-010 | Revalidar dados necessários ao avançar ou alterar proposta, conforme critérios a definir. | RN-017 |

## 4. Cobertura e precificação

| ID | Requisito funcional | Referências |
|---|---|---|
| RF-011 | Disponibilizar as coberturas Básica, Intermediária e Completa por modalidade. | RN-006 |
| RF-012 | Exigir seleção de cobertura para prosseguir. | RN-006; MSG-VAL-009 |
| RF-013 | Calcular o preço conforme cobertura e modalidade. | RN-007 |
| RF-014 | Exibir o preço calculado sem permitir edição direta pelo cliente. | RN-007 |
| RF-015 | Atualizar o valor quando uma nova cobertura for selecionada. | RN-018; MSG-ALT-001 |
| RF-016 | Exibir cobertura e valor para revisão antes da contratação. | MSG-PRO-003 |
| RF-017 | Permitir ao cliente confirmar ou desistir da operação antes de sua efetivação. | MSG-PRO-003/006 |
| RF-018 | Preservar os dados válidos ao retornar às etapas anteriores, conforme regras de revalidação. | RN-017 |
| RF-019 | Apresentar ao cliente a informação de modalidade quando aplicável. | RN-006/016 |
| RF-020 | Não efetivar contratação sem confirmação do cliente. | MSG-PRO-003/004 |

## 5. Criação e consulta de propostas

| ID | Requisito funcional | Referências |
|---|---|---|
| RF-021 | Criar proposta com identificador único após conclusão bem-sucedida da solicitação. | RN-009; MSG-PRO-001 |
| RF-022 | Exibir número da proposta criada na tela de confirmação. | RN-009; MSG-PRO-001 |
| RF-023 | Exibir a validade da proposta, incluindo data e horário conforme regra aplicável. | RN-021/022; MSG-PRO-002 |
| RF-024 | Permitir consultar proposta e seus dados relevantes. | RN-009/024 |
| RF-025 | Exibir status efetivo da proposta consultada. | RN-010; MSG-ALT-011 |
| RF-026 | Preservar histórico de versões da proposta. | RN-009/011 |
| RF-027 | Permitir consultar versões substituídas sem edição ou contratação. | RN-011; MSG-ALT-010 |
| RF-028 | Identificar a proposta substituta ao acessar uma versão anterior, quando disponível. | RN-011; MSG-ALT-010 |
| RF-029 | Apresentar mensagem compatível com o estado da proposta acessada. | RN-010; catálogo de mensagens |
| RF-030 | Impedir que uma versão substituída seja tratada como vigente. | RN-011/026 |

## 6. Alteração de cobertura

| ID | Requisito funcional | Referências |
|---|---|---|
| RF-031 | Permitir selecionar cobertura diferente da atual em proposta elegível. | RN-013/015/024 |
| RF-032 | Exibir cobertura atual, cobertura selecionada e novo valor antes da confirmação. | RN-018; MSG-ALT-001/002 |
| RF-033 | Solicitar confirmação explícita antes de efetivar alteração. | RN-014; MSG-ALT-002 |
| RF-034 | Gerar novo identificador após alteração efetivada. | RN-011/019 |
| RF-035 | Atualizar a proposta anterior para status Alterada após efetivação. | RN-011 |
| RF-036 | Manter uma versão vigente por cadeia, quando elegível. | RN-026/030 |
| RF-037 | Preservar a validade original nas versões decorrentes da alteração. | RN-012/021 |
| RF-038 | Contabilizar somente alterações efetivadas, até o limite de duas. | RN-013/014 |
| RF-039 | Exibir saldo de alterações ou informação de limite atingido conforme estado. | RN-013/015; MSG-ALT-004/005/006 |
| RF-040 | Bloquear novas alterações após duas efetivações, sem bloquear contratação regular enquanto elegível. | RN-015 |
| RF-041 | Permitir retorno a cobertura anteriormente utilizada quando houver saldo, proposta vigente e cobertura diferente da atual. | RN-052 |
| RF-042 | Tratar propostas de modalidades distintas como independentes. | RN-016 |

## 7. Contratação e expiração

| ID | Requisito funcional | Referências |
|---|---|---|
| RF-043 | Permitir contratação da proposta vigente quando os critérios aplicáveis forem atendidos. | RN-004/015/024 |
| RF-044 | Exibir confirmação após contratação efetivamente concluída. | MSG-PRO-004 |
| RF-045 | Impedir contratação regular após expiração, ressalvadas exceções autorizadas ainda não regulamentadas. | RN-024; MSG-EXP-002 |
| RF-046 | Impedir novas alterações após expiração, observada a regra de recebimento elegível no prazo. | RN-022/023/024; MSG-EXP-004 |
| RF-047 | Manter proposta expirada disponível para consulta em modo somente leitura. | RN-024; MSG-EXP-001 |
| RF-048 | Exibir informação de expiração sem apresentar a proposta como contratável pelo fluxo regular. | RN-024; MSG-EXP-001/002 |
| RF-049 | Permitir análise de ocorrência pelo atendimento conforme política futura, sem prometer exceção automática. | RN-033; MSG-EXP-005 |
| RF-050 | Aplicar o limite temporal inclusivo e considerar o horário confiável de recebimento pela API para operações elegíveis. | RN-022/023 |

## 8. Concorrência, recuperação e comunicação

| ID | Requisito funcional | Referências |
|---|---|---|
| RF-051 | Exibir carregamento e desabilitar confirmação enquanto a solicitação estiver sendo processada. | RN-027; MSG-ALT-003 |
| RF-052 | Impedir múltiplas efetivações conflitantes decorrentes de solicitações concorrentes ou duplicadas. | RN-026/030 |
| RF-053 | Identificar solicitações para recuperação de resultado desconhecido. | RN-025/028 |
| RF-054 | Consultar resultado persistido antes de repetir operação com resultado desconhecido. | RN-025; MSG-REC-001/002 |
| RF-055 | Retornar resultado conhecido sem gerar nova proposta ou consumir alteração adicional. | RN-025/026; MSG-REC-003 |
| RF-056 | Informar estado pendente quando não for possível confirmar o resultado. | RN-025; MSG-REC-001/002/005 |
| RF-057 | Permitir nova tentativa quando houver falha confirmada sem efetivação, conforme validade e elegibilidade; em concorrência aplicar RN-053 e exigir nova ação explícita quando cabível. | RN-014/033; MSG-REC-004 |
| RF-058 | Registrar informações de auditoria de recebimento, processamento, efeito, validade e comunicação quando disponíveis. | RN-028 |
| RF-059 | Apresentar confirmação de alteração independentemente da entrega do e-mail. | RN-019/032; MSG-REC-006 |
| RF-060 | Interromper futuros lembretes de versão substituída e preservar histórico de envios. | RN-020 |
| RF-061 | Permitir recuperação de operações elegíveis durante indisponibilidade ou deploy, conforme compatibilidade e regras de recebimento. | RN-023/029/033 |
| RF-062 | Preservar consistência entre nova versão, status anterior, histórico e contador, impedindo conclusão parcial. | RN-030/031 |
| RF-063 | Garantir que falha de e-mail não invalide alteração efetivada. | RN-032 |
| RF-064 | Exibir comunicação compatível com estado real e não prometer resultado ainda não confirmado. | RN-025/032; MSG-REC |

## 9. Pendências de produto

1. Critério de contagem dos 30 dias, fuso horário e precisão técnica.
2. Momento de cálculo da idade e tratamento ao completar 80 anos.
3. Caracteres aceitos no nome, formato de telefone, e-mail e máscara de CPF.
4. Transições de estados, incluindo Expirada versus Cancelada.
5. Critérios de revalidação e duplicidade por CPF/modalidade.
6. Política de autenticação, acesso a histórico e privacidade.
7. Política de exceção comercial após expiração e autoridade de aprovação.
8. Frequência e conteúdo de lembretes, retentativas e canais de comunicação.
9. Comportamento durante indisponibilidade antes do recebimento e coordenação entre API e processamento de expiração.
10. Tratamento detalhado da contratação recebida dentro do prazo e concluída depois do vencimento.
11. Critérios de acessibilidade, mensagens definitivas e requisitos de desempenho.

## 10. Critérios gerais de aceite da documentação

- Cada requisito possui identificador único.
- Regras de negócio são referenciadas quando existentes.
- Mensagens são referenciadas quando aplicáveis.
- Decisões pendentes não são tratadas como aprovadas.
- Casos de teste deverão ser especificados separadamente.
- Nenhum requisito deste documento constitui evidência de execução ou implementação.

---
*Documento inicial de análise funcional. Referências cruzadas são preliminares e deverão ser revisadas em conjunto com a matriz de rastreabilidade.*


## 9. Concorrência e nova confirmação — RN-053

| ID | Requisito funcional | Rastreabilidade |
|---|---|---|
| RF-065 | Validar estado oficial da proposta antes da contratação. | RN-053; RN-010 |
| RF-066 | Validar estado oficial antes da alteração. | RN-053; RN-014 |
| RF-067 | Impedir contratação de proposta substituída ou incompatível. | RN-011; RN-053; MSG-ALT-010 |
| RF-068 | Impedir alteração de proposta contratada. | RN-053; MSG-CON-004 |
| RF-069 | Ordenar operações concorrentes conforme recebimento oficial. | RN-028/053 |
| RF-070 | Impedir efeitos conflitantes ou duplicados. | RN-026/030/053 |
| RF-071 | Informar desatualização e necessidade de revisão quando aplicável. | RN-053; MSG-CON-001/002 |
| RF-072 | Revalidar operações subsequentes após resolução anterior. | RN-053 |
| RF-073 | Preservar precedência por proposta/cadeia conflitante. | RN-053 |
| RF-074 | Permitir processamento independente de cadeias não conflitantes. | RN-016/053 |
| RF-075 | Identificar concorrência e vincular solicitações à proposta/cadeia. | RN-053 |
| RF-076 | Registrar ordem oficial de recebimento. | RN-028/053 |
| RF-077 | Controlar processamento sequencial das operações conflitantes. | RN-053 |
| RF-078 | Distinguir falha confirmada de resultado desconhecido. | RN-025/053 |
| RF-079 | Impedir contratação automática após falha da alteração concorrente. | RN-053; MSG-CON-002 |
| RF-080 | Exigir nova ação explícita após falha concorrente, em ambos os sentidos. | RN-053; MSG-CON-002/003 |
| RF-081 | Registrar tentativas e resultados para auditoria. | RN-028/053 |
| RF-082 | Preservar saldo quando não houver alteração efetivada. | RN-014/053 |
| RF-083 | Impedir cobrança decorrente de operação não efetivada. | RN-030/053 |
| RF-084 | Aplicar ordenação determinística em empate conforme critério técnico aprovado. | RN-053; pendência de critério |
| RF-085 | Bloquear alteração concorrente antiga após falha de contratação. | RN-053; MSG-CON-003 |
| RF-086 | Distinguir nova ação explícita de repetição técnica automática. | RN-025/026/053 |
| RF-087 | Consultar estado oficial na nova tentativa. | RN-053 |
| RF-088 | Verificar contratação efetivada antes de permitir alteração. | RN-053; MSG-CON-004 |
| RF-089 | Verificar apólice emitida antes de permitir alteração. | RN-053; MSG-CON-004 |
| RF-090 | Verificar operações pendentes antes de prosseguir. | RN-025/053; MSG-CON-005 |
| RF-091 | Não reaproveitar automaticamente solicitação concorrente antiga. | RN-053 |
| RF-092 | Revalidar validade, status, versão, saldo e demais critérios na nova tentativa. | RN-021 a RN-024/053 |

Casos de teste CT-CON e CT-ALT da mentoria são candidatos; numeração oficial e matriz serão consolidadas posteriormente.