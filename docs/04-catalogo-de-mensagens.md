# ProtegeJá — Catálogo de mensagens

**Versão:** 0.2 — retorno à cobertura anterior definido  
**Status:** rascunho funcional; textos e regras sujeitos à aprovação do PO  
**Escopo:** mensagens apresentadas na jornada de cotação, proposta, alteração de cobertura, recuperação de solicitação e expiração.  
**Observação:** ProtegeJá é um sistema fictício. Este catálogo não representa uma aplicação executada nem resultados de testes.

## 1. Objetivo

Padronizar os textos apresentados ao cliente, garantir consistência entre estados da proposta e permitir rastreabilidade entre requisitos, regras de negócio, mensagens e casos de teste.

## 2. Convenções

| Identificador | Categoria |
|---|---|
| MSG-VAL | Validação de dados |
| MSG-PRO | Proposta e contratação |
| MSG-ALT | Alteração de cobertura |
| MSG-REC | Recuperação de solicitação |
| MSG-EXP | Expiração e suporte |

Os textos são propostas de interface. Quando houver mais de um estado possível, a aplicação deverá verificar o estado efetivo antes de exibir a mensagem correspondente. Informações entre chaves representam valores dinâmicos.

## 3. Validação de dados

| ID | Cenário | Mensagem proposta | Tipo |
|---|---|---|---|
| MSG-VAL-001 | Nome obrigatório | Informe seu nome completo. | Erro de campo |
| MSG-VAL-002 | Nome fora do tamanho permitido | O nome completo deve ter entre 5 e 100 caracteres. | Erro de campo |
| MSG-VAL-003 | CPF não informado | Informe seu CPF. | Erro de campo |
| MSG-VAL-004 | CPF inválido | Informe um CPF válido. | Erro de campo |
| MSG-VAL-005 | Data de nascimento não informada | Informe sua data de nascimento. | Erro de campo |
| MSG-VAL-006 | Data inválida ou futura | Informe uma data de nascimento válida, que não seja futura. | Erro de campo |
| MSG-VAL-007 | Idade inferior a 18 anos | A contratação está disponível para pessoas de 18 a 79 anos. | Erro de elegibilidade |
| MSG-VAL-008 | Idade superior a 79 anos | A contratação está disponível para pessoas de 18 a 79 anos. | Erro de elegibilidade |
| MSG-VAL-009 | Cobertura não selecionada | Selecione uma cobertura para continuar. | Erro de campo |
| MSG-VAL-010 | E-mail obrigatório | Informe seu e-mail. | Erro de campo |
| MSG-VAL-011 | E-mail inválido | Informe um e-mail válido. | Erro de campo |
| MSG-VAL-012 | Telefone obrigatório | Informe seu telefone. | Erro de campo |
| MSG-VAL-013 | Telefone inválido | Informe um telefone válido com DDD. | Erro de campo |

**Regras de apresentação propostas:** exibir a mensagem próxima ao campo correspondente; não apagar os dados válidos; destacar o campo com erro; permitir correção e nova tentativa. A validação deve ser reproduzida no servidor para as regras aplicáveis.

**Pendências:** formato exato do telefone, política para nomes com espaços e caracteres especiais, formato de entrada da data, idade no momento da alteração/contratação e critérios de validação de e-mail.

## 4. Proposta e contratação

| ID | Cenário | Mensagem proposta | Tipo |
|---|---|---|---|
| MSG-PRO-001 | Proposta criada | Sua proposta foi criada com sucesso. Número: {numero_proposta}. | Sucesso |
| MSG-PRO-002 | Exibição da validade | Esta proposta é válida até {data_validade}, às {hora_validade}. | Informativa |
| MSG-PRO-003 | Confirmação antes da contratação | Você confirma a contratação da cobertura {cobertura} pelo valor de {valor}? | Confirmação |
| MSG-PRO-004 | Contratação concluída | Contratação realizada com sucesso. | Sucesso |
| MSG-PRO-005 | Falha ao concluir contratação | Não foi possível concluir sua contratação. Tente novamente. | Erro |
| MSG-PRO-006 | Cancelamento da operação antes da confirmação | Nenhuma alteração foi realizada. | Informativa |
| MSG-PRO-007 | Falha de comunicação na criação da proposta | Não foi possível concluir sua solicitação. Tente novamente. | Erro |

**Pendências:** texto legal da confirmação, canais de comunicação, condições de cancelamento e tratamento de contratação com resultado desconhecido.

## 5. Alteração de cobertura

| ID | Cenário | Mensagem proposta | Tipo |
|---|---|---|---|
| MSG-ALT-001 | Seleção de nova cobertura | Você selecionou a cobertura {nova_cobertura}. Novo valor: {novo_valor}. | Informativa |
| MSG-ALT-002 | Confirmação da alteração | Confirmar a alteração de cobertura? Uma alteração será contabilizada após a conclusão da solicitação. | Confirmação |
| MSG-ALT-003 | Processamento em andamento | Estamos processando sua alteração. Aguarde. | Carregamento |
| MSG-ALT-004 | Primeira alteração concluída | Cobertura alterada com sucesso. Número da nova proposta: {numero_proposta}. Ainda resta 1 alteração disponível. | Sucesso |
| MSG-ALT-005 | Segunda alteração concluída | Cobertura alterada com sucesso. Número da nova proposta: {numero_proposta}. Você atingiu o limite de alterações. | Sucesso |
| MSG-ALT-006 | Limite de alterações atingido | Você atingiu o limite de 2 alterações desta proposta. A cobertura atual continua disponível para contratação enquanto a proposta estiver vigente. | Informativa |
| MSG-ALT-007 | Cobertura já selecionada | Selecione uma cobertura diferente da atual para realizar uma alteração. | Validação |
| MSG-ALT-008 | Falha confirmada antes da efetivação | Não foi possível concluir a alteração. Nenhuma alteração foi contabilizada. Tente novamente. | Erro |
| MSG-ALT-009 | Proposta desatualizada | Esta proposta foi atualizada em outra solicitação. Consulte a proposta vigente para continuar. | Erro |
| MSG-ALT-010 | Proposta substituída | Esta proposta foi alterada e não pode mais ser editada ou contratada. Número da proposta que a substituiu: {numero_proposta_substituta}. | Informativa |
| MSG-ALT-011 | Proposta não vigente | Esta proposta não está disponível para alteração. Consulte seu status para mais informações. | Erro |
| MSG-ALT-012 | Alteração cancelada antes da confirmação | Alteração cancelada. Nenhuma alteração foi contabilizada. | Informativa |

### Regras associadas

- Limite proposto: duas alterações efetivadas por cadeia de proposta e modalidade.
- A seleção de uma cobertura não consome uma alteração.
- A confirmação inicia a solicitação; a contabilização depende da efetivação bem-sucedida.
- A proposta substituída permanece disponível para consulta histórica, sem edição ou contratação.
- A nova proposta mantém o prazo original de validade.
- Durante o processamento, o botão de confirmação deverá ficar desabilitado e apresentar indicador de carregamento.
- Uma nova modalidade, quando existir, deverá possuir proposta e controle de alterações próprios.
- O retorno a uma cobertura anteriormente utilizada é permitido enquanto houver saldo, estiver vigente e a cobertura for diferente da atual. Após efetivação, gera novo número e consome uma alteração (RN-052).
- A cobertura atual continua contratável após o limite de alterações, desde que a proposta esteja vigente e os demais critérios sejam atendidos.

**Pendências:** confirmação definitiva da política por modalidade; comportamento quando o cliente acessa simultaneamente canais diferentes.

## 6. Recuperação de solicitação e falhas de comunicação

| ID | Cenário | Mensagem proposta | Tipo |
|---|---|---|---|
| MSG-REC-001 | Resultado da alteração ainda desconhecido | Não conseguimos confirmar o resultado da sua solicitação. Vamos verificar antes de tentar novamente. | Aviso |
| MSG-REC-002 | Solicitação em processamento | Sua solicitação ainda está em processamento. Aguarde e consulte novamente em instantes. | Informativa |
| MSG-REC-003 | Solicitação localizada e concluída | Encontramos sua alteração concluída. Número da proposta: {numero_proposta}. | Sucesso |
| MSG-REC-004 | Falha definitiva identificada | A solicitação não foi concluída. Você pode tentar novamente enquanto a proposta estiver vigente. | Erro |
| MSG-REC-005 | Verificação temporariamente indisponível | Não foi possível verificar o resultado agora. Tente novamente em instantes. | Erro |
| MSG-REC-006 | Proposta concluída, comunicação pendente | Sua proposta foi atualizada. A confirmação por e-mail ainda está pendente. | Informativa |

### Comportamento esperado

1. Identificar a solicitação por um identificador único.
2. Consultar o resultado persistido antes de iniciar uma nova alteração.
3. Se concluída, retornar o mesmo número de proposta e o resultado original, sem gerar uma nova alteração.
4. Se ainda estiver em processamento, informar o cliente e evitar uma segunda efetivação.
5. Se a falha estiver confirmada e não houver alteração persistida, permitir nova tentativa conforme a validade.
6. A confirmação na tela não deverá depender da entrega do e-mail.
7. Não reenviar automaticamente um e-mail já entregue apenas porque o cliente repetiu a consulta.

**Observação técnica:** deduplicação, idempotência e mecanismos de comunicação são comportamentos esperados do projeto, não uma implementação já existente. O mecanismo técnico definitivo deverá ser documentado na arquitetura.

## 7. Expiração, histórico e suporte

| ID | Cenário | Mensagem proposta | Tipo |
|---|---|---|---|
| MSG-EXP-001 | Proposta expirada | O prazo desta proposta terminou. Ela permanece disponível para consulta. | Informativa |
| MSG-EXP-002 | Tentativa de contratação após a validade | O prazo para contratação desta proposta terminou. Não é possível concluir a contratação pelo fluxo regular. | Erro |
| MSG-EXP-003 | Alteração concluída dentro do prazo, resultado recuperado após o prazo | Sua alteração foi concluída em {data_processamento}, às {hora_processamento}, dentro do prazo da proposta. A validade original já terminou. | Informativa |
| MSG-EXP-004 | Tentativa de alteração após a validade | O prazo para alterar esta proposta terminou. Você ainda pode consultar seus dados. | Erro |
| MSG-EXP-005 | Cliente deseja análise de falha próxima à validade | Se você enfrentou uma falha durante a solicitação, nossa equipe poderá analisar o ocorrido. A análise não garante a contratação nas condições anteriores. | Informativa |
| MSG-EXP-006 | Proposta substituída acessada por link antigo | Esta proposta foi substituída. Ela permanece disponível para consulta, mas não pode ser contratada. | Informativa |
| MSG-EXP-007 | Proposta expirada após recuperação do resultado | Sua proposta foi localizada, mas o prazo original já terminou. Consulte os detalhes ou solicite análise do atendimento, se houve uma falha durante o processo. | Aviso |

### Regras associadas

- O prazo original não é automaticamente estendido em razão de alteração ou falha de comunicação.
- A proposta expirada permanece disponível para consulta em modo somente leitura.
- A contratação regular e novas alterações devem ser bloqueadas após a validade.
- Uma análise de atendimento não implica autorização automática de contratação ou extensão do prazo.
- Preservar, quando disponíveis, os horários de recebimento, processamento, efetivação, expiração e comunicação.
- Para a regra acordada, o prazo é inclusivo até o horário exato da proposta original e o recebimento pela API dentro do prazo é o critério relevante para a alteração. O tratamento detalhado da contratação e de exceções de processamento ainda precisa ser formalizado separadamente.

## 8. Comunicação por e-mail

| ID | Evento | Assunto sugerido | Objetivo |
|---|---|---|---|
| EMAIL-001 | Proposta criada | ProtegeJá — sua proposta {numero_proposta} | Informar número, cobertura, valor e validade. |
| EMAIL-002 | Alteração concluída | ProtegeJá — sua proposta foi atualizada | Informar novo número, cobertura, valor e validade original. |
| EMAIL-003 | Lembrete de validade | ProtegeJá — sua proposta está próxima do vencimento | Informar prazo e direcionar à proposta vigente. |
| EMAIL-004 | Contratação concluída | ProtegeJá — confirmação da contratação | Confirmar a contratação efetivamente concluída. |

**Regras propostas:**

- O conteúdo e os links devem respeitar o estado vigente da proposta.
- Lembretes futuros de uma proposta substituída devem ser interrompidos, sem apagar o histórico.
- Mensagens já entregues não podem ser consideradas removidas; ao acessar o link, o estado atual deve ser verificado.
- Uma falha de e-mail não deve invalidar uma proposta efetivamente criada.
- A frequência dos lembretes, a política de retentativa e o texto final de e-mail ainda dependem de aprovação.

## 9. Matriz inicial de rastreabilidade

Referências a regras e casos de teste são identificadores propostos para a documentação do projeto; não representam testes executados.

| Mensagem | Regra / requisito relacionado | Caso sugerido |
|---|---|---|
| MSG-VAL-002 | Nome entre 5 e 100 caracteres | CT-VAL-001 |
| MSG-VAL-004 | Validação de CPF | CT-VAL-002 |
| MSG-VAL-007 | Idade mínima 18 anos | CT-VAL-003 |
| MSG-VAL-008 | Idade máxima 79 anos | CT-VAL-004 |
| MSG-ALT-004 | RN-029 — limite de alterações | CT-ALT-022 |
| MSG-ALT-005 | RN-029 / RN-032 — segunda alteração efetivada | CT-ALT-023 |
| MSG-ALT-006 | RN-029 — bloqueio de nova alteração | CT-ALT-024 |
| MSG-ALT-004 | RN-052 — retorno à cobertura anterior com saldo | CT-ALT-025 (proposto) |
| MSG-ALT-003 | RN-038 — prevenção de clique duplicado | CT-ALT-037 |
| MSG-ALT-009 | RN-036 — concorrência | CT-ALT-038 |
| MSG-REC-003 | RN-039 a RN-045 — recuperação de resultado | CT-ALT-051 |
| MSG-REC-004 | RN-032 — falha sem contabilização | CT-ALT-052 |
| MSG-EXP-001 | RN-046 — consulta após expiração | CT-ALT-057 |
| MSG-EXP-002 | RN-047 — bloqueio de contratação | CT-ALT-058 |
| MSG-EXP-003 | RN-048 / RN-051 — validade e auditoria | CT-ALT-059 |

## 10. Critérios gerais de qualidade para testes

- [ ] O texto exibido corresponde ao identificador esperado.
- [ ] A mensagem é compatível com o estado efetivo da proposta.
- [ ] Valores dinâmicos correspondem aos dados persistidos.
- [ ] Não há exposição desnecessária de CPF ou dados sensíveis em mensagens.
- [ ] O cliente recebe orientação sobre a próxima ação possível.
- [ ] A mensagem não promete extensão, contratação ou sucesso ainda não confirmado.
- [ ] Erros não apagam dados válidos desnecessariamente.
- [ ] Mensagens permanecem legíveis em dispositivos móveis.
- [ ] Repetição de uma solicitação não gera comunicação de sucesso inconsistente.
- [ ] A confirmação por e-mail é consistente com o resultado apresentado na tela.

## 11. Decisões pendentes para revisão com o PO

1. Aprovação dos textos definitivos e da identidade verbal.
2. Política de cobertura anteriormente utilizada.
3. Formato de telefone, data e nomes.
4. Critério de idade no momento da contratação e da alteração.
5. Prazo e política de reenvio de e-mail.
6. Política de contratação excepcional e autoridade de aprovação.
7. Tratamento de proposta recebida dentro do prazo, mas efetivada após o prazo, nos fluxos ainda não formalizados.
8. Regras de acessibilidade e idiomas adicionais.
9. Valores monetários, fuso horário e formato final de exibição da validade.

---
*Documento de análise funcional — versão 0.2. Não substitui aprovação de negócio, implementação ou evidência de execução.*


## Mensagens de concorrência e nova confirmação — RN-053

IDs novos, sem reutilizar mensagens existentes. Não indicar falha definitiva quando o resultado ainda for desconhecido.

| ID | Situação | Mensagem proposta | Tipo | Rastreabilidade |
|---|---|---|---|---|
| MSG-CON-001 | Contratação em proposta desatualizada | Esta proposta foi atualizada. Consulte a proposta vigente e revise a cobertura e o valor antes de confirmar a contratação. | Aviso | RN-011/053; RF-067/071 |
| MSG-CON-002 | Alteração anterior falhou; contratação concorrente não efetivada | Não foi possível concluir sua solicitação de alteração. Para sua segurança, a contratação não foi realizada. Revise sua proposta vigente e confirme novamente caso deseje contratar. | Aviso | RN-053; RF-079/080 |
| MSG-CON-003 | Contratação anterior falhou; alteração concorrente não efetivada | Não foi possível concluir sua contratação. A alteração não foi realizada. Consulte sua proposta e solicite a alteração novamente, se desejar. | Aviso | RN-053; RF-080/085 |
| MSG-CON-004 | Alteração de proposta já contratada | Esta proposta já foi contratada e não pode mais ser alterada. Para solicitar outra cobertura, inicie uma nova solicitação. | Aviso | RN-053; RF-068/088/089 |
| MSG-CON-005 | Operação anterior pendente ou resultado desconhecido | Ainda estamos verificando sua solicitação anterior. Nenhuma nova operação foi concluída. Aguarde e consulte novamente antes de prosseguir. | Informativa | RN-025/053; RF-078/090 |

MSG-ALT-010 permanece aplicável para proposta substituída com número conhecido; MSG-CON-001 complementa a revisão de contratação. MSG-REC-001/002 continuam aplicáveis à recuperação. Casos de teste específicos serão vinculados na matriz.