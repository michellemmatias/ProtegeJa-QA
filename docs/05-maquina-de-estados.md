# Máquina de estados — ProtegeJá

**Versão:** 0.1  
**Status:** modelo preliminar para revisão de produto  
**Projeto:** fictício — portfólio de QA Manual  
**Referências:** [Regras de negócio](01-regras-de-negocio.md) | [Requisitos funcionais](02-requisitos-funcionais.md) | [Catálogo de mensagens](04-catalogo-de-mensagens.md)

## 1. Objetivo e escopo

Modelar o ciclo de vida de uma proposta individual, distinguindo o status da proposta do processamento de uma solicitação. A cadeia agrupa a proposta original e suas versões substitutas. Este modelo descreve expectativas de negócio, não implementação ou testes executados.

## 2. Estados

| Estado | Significado | Operações regulares esperadas |
|---|---|---|
| RASCUNHO | Dados em preenchimento, antes da criação efetiva. | Preencher, corrigir e prosseguir. Persistência e abandono pendentes. |
| VIGENTE | Proposta criada e elegível dentro da validade e demais regras. | Consultar, contratar e alterar se houver saldo. |
| ALTERADA | Versão substituída por nova proposta após alteração efetivada. | Consultar histórico em modo somente leitura. |
| CONTRATADA | Contratação concluída com sucesso. | Consultar; pós-contratação fora do escopo inicial. |
| EXPIRADA | Validade encerrada sem contratação regular ou outra transição efetivada. | Consultar em modo somente leitura; exceções não regulamentadas. |
| CANCELADA | Estado previsto nas regras, mas transições, ator e motivo ainda não definidos. | Não presumir operações até decisão de produto. |

## 3. Diagrama de estados de uma versão

```mermaid
stateDiagram-v2
    [*] --> RASCUNHO
    RASCUNHO --> VIGENTE: criação confirmada
    VIGENTE --> ALTERADA: alteração efetivada / nova versão criada
    VIGENTE --> CONTRATADA: contratação efetivada
    VIGENTE --> EXPIRADA: prazo encerrado / sem operação elegível pendente
    note right of ALTERADA
      Nova proposta criada separadamente
      como VIGENTE, com mesmo vencimento.
    end note
    note right of CANCELADA
      Transições pendentes de decisão.
    end note
```

O diagrama representa uma versão, não uma seta de ALTERADA para VIGENTE na mesma versão. RASCUNHO é conceitual; persistência ainda não foi definida. CANCELADA é previsto, sem transições aprovadas neste modelo.

## 4. Transições e critérios

| ID | Origem | Evento/condição | Destino | Referências |
|---|---|---|---|---|
| TR-001 | RASCUNHO | Criação concluída com dados elegíveis | VIGENTE | RN-010; RF-021 |
| TR-002 | VIGENTE | Alteração elegível efetivada | ALTERADA na anterior; nova versão VIGENTE | RN-011/012/052; RF-034/035 |
| TR-003 | VIGENTE | Contratação efetivada com critérios atendidos | CONTRATADA | RN-015/024; RF-043/044 |
| TR-004 | VIGENTE | Prazo encerrado, sem operação elegível pendente | EXPIRADA | RN-021/022/023/024; RF-045/046/047 |
| TR-005 | CANCELADA | Transições de entrada e saída não definidas | Pendente | RN-010 |

Seleção de cobertura, abertura de tela, confirmação ainda não processada, falha de e-mail ou consulta não mudam por si só o status. Resultado desconhecido deve ser recuperado antes de afirmar que houve ou não transição.

## 5. Alteração: duas entidades e histórico

| Versão | Cobertura | Estado após primeira alteração | Alterações na cadeia |
|---|---|---|---|
| PJ-000001 | Básica | ALTERADA | 1/2 |
| PJ-000002 | Intermediária | VIGENTE | 1/2 |

Na segunda alteração efetivada, PJ-000002 passa a ALTERADA e PJ-000003 é criada VIGENTE, com a mesma validade original. O contador passa a 2/2. Versões anteriores não são reativadas, editadas ou contratadas. Retornar à cobertura anterior significa criar outra versão, não restaurar a primeira.

Apenas uma versão pode estar VIGENTE por cadeia, quando houver versão elegível. Após contratação ou expiração pode haver zero versões vigentes. Modalidades distintas têm cadeias independentes.

## 6. Operações e estados

| Operação | RASCUNHO | VIGENTE | ALTERADA | CONTRATADA | EXPIRADA | CANCELADA |
|---|---|---|---|---|---|---|
| Editar dados | Conforme etapa | Apenas fluxo de alteração autorizado | Não | Não neste escopo | Não | Pendente |
| Alterar cobertura | Não aplicável | Sim, com saldo e elegibilidade | Não | Não | Não regular | Pendente |
| Contratar | Não | Sim, se elegível | Não | Não novamente | Não regular | Pendente |
| Consultar | Conforme disponibilidade | Sim | Sim, leitura | Sim | Sim, leitura | Pendente |
| Ver histórico | Pendente | Sim, se houver | Sim | Conforme disponibilidade | Conforme disponibilidade | Pendente |

A tabela é expectativa preliminar. Acesso autorizado e privacidade ainda precisam ser definidos. Contratação por exceção após expiração depende de autorização e não integra o fluxo regular.

## 7. Prazo, concorrência e recuperação

- A validade original é preservada após alterações (RN-012/021).
- O limite informado é inclusivo; horário confiável de recebimento pela API é referência proposta (RN-022).
- Operação elegível comprovadamente recebida dentro do prazo preserva elegibilidade mesmo com processamento ou resposta posterior (RN-023). Isso não reativa versão substituída nem libera nova operação tardia.
- Após expiração, consulta somente leitura; novas operações regulares bloqueadas (RN-024).
- Em concorrência, somente uma operação conflitante produz efeito; as demais devem refletir estado efetivo, sem duplicar proposta ou contador (RN-026).
- Resultado desconhecido deve ser consultado antes de repetir (RF-053 a RF-056).
- Tentativa não comprovadamente recebida durante indisponibilidade não é automaticamente aceita; atendimento pode analisar (RN-033).
- Fuso, precisão, coordenação entre expiração e operação pendente e critério técnico de recebimento confiável precisam de homologação.

## 8. Pendências de produto

1. Transições de CANCELADA, motivo, ator e efeitos.
2. Persistência, abandono e consulta de RASCUNHO.
3. Operação recebida no prazo e processada depois: confirmação de contratação versus bloqueio de novas operações.
4. Falha definitiva, resultado desconhecido e concorrência próxima ao prazo.
5. Política de exceção após expiração e autoridade de aprovação.
6. Acesso autorizado, privacidade, retenção e pós-contratação.
7. Contagem dos 30 dias, fuso, precisão e desempate simultâneo.

## 9. Critérios de aceite documental

- Estados e transições têm identificadores e referências.
- Nenhuma versão substituída é reativada pelo retorno de cobertura.
- Uma cadeia não possui duas versões vigentes simultaneamente.
- Operações pendentes não são confundidas com status da proposta.
- Regras pendentes permanecem abertas.

---
*Modelo preliminar para análise e elaboração de testes. Não representa execução ou homologação.*


## 9. Controle de concorrência — RN-053

O controle de operações não cria um novo estado de proposta. A fila/ordem de recebimento e o resultado da operação são metadados distintos do estado RASCUNHO, VIGENTE, ALTERADA, CONTRATADA, EXPIRADA ou CANCELADA.

| Operação anterior | Resultado | Estado da proposta | Operação concorrente antiga | Nova ação explícita |
|---|---|---|---|---|
| Alteração | Efetivada | Anterior ALTERADA; nova VIGENTE | Revalidar e bloquear uso da antiga | Revisar nova proposta |
| Contratação | Efetivada | CONTRATADA | Bloquear alteração ou contratação incompatível | Nova solicitação independente, se cabível |
| Alteração | Falha confirmada sem efeitos | Permanece conforme estado oficial | Não efetivar automaticamente | Revisar e confirmar contratação ou solicitar alteração novamente |
| Contratação | Falha confirmada sem efeitos | Permanece conforme estado oficial | Não efetivar automaticamente | Solicitar alteração novamente ou confirmar contratação após revisão |
| Qualquer | Desconhecido/pendente | Não presumir | Aguardar recuperação/reconciliação | Somente após estado seguro e elegibilidade |

Na nova ação, consultar status, versão, contratação/apólice, pendências, validade e saldo. Nenhuma transição é autorizada apenas pelo estado exibido na interface. Repetição técnica usa o mesmo ID e não substitui nova ação explícita. RN-026 permanece como proteção contra efeitos duplicados; RN-053 define a precedência e tratamento da concorrente antiga.

Pendência: critério de desempate e comportamento de nova ação após expiração; RN-021 a RN-024 continuam vigentes.