# Desafio Criativo DIO: Do Alerta à Resposta — Prompt para Investigar um Achado do Amazon GuardDuty

Este documento reúne a construção passo a passo e o prompt final consolidado para investigar o achado **`Policy:IAMUser/RootCredentialUsage`** no **Amazon GuardDuty**, garantindo separação entre fatos e hipóteses, indicação exata de fontes de evidência na AWS e contenção segura.

---

## Prompt Final Consolidado (Pronto para Uso)

```
Você é um analista de segurança em nuvem e vai me ajudar a investigar um achado do Amazon GuardDuty.

O achado:
- Tipo: Policy:IAMUser/RootCredentialUsage
- Recurso afetado: credencial do usuário root da conta AWS de produção que hospeda o pipeline de dados e os buckets S3 de clientes
- Severidade: 8.0, alta
- Quando: entre 23h15 e 23h28 de um domingo, horário de Brasília
- O que o GuardDuty descreve: chamadas de API realizadas diretamente com a credencial root da conta AWS, fora da janela normal de operação e a partir de um endereço IP externo não reconhecido pela equipe

Quem vai ler sua resposta: o engenheiro de plataforma responsável pela conta AWS, que domina infraestrutura como código e pipelines de dados, mas não tem rotina diária de resposta a incidentes de segurança.

O que eu preciso ao final: decidir se devo acionar contenção imediata da conta (troca de senha root, revogação de chaves e abertura de incidente crítico) ou se há indícios para validar primeiro um possível uso legítimo de emergência antes de bloquear operações.

Contexto do ambiente, até onde eu consigo confirmar hoje:
- A credencial root tem controle total sobre a conta AWS de produção (IAM, billing, políticas de S3, KMS e encerramento de conta). Ela não faz parte do fluxo normal do pipeline de dados, mas alterações indevidas de políticas ou revogação precipitada de recursos compartilhados podem interromper a ingestão de dados dos clientes.
- O acesso rotineiro da equipe acontece exclusivamente via AWS IAM Identity Center (SSO) com roles temporárias a partir da VPN corporativa. O usuário root só deve ser utilizado em procedimentos formais de emergência (break-glass) por dois gestores autorizados.
- O usuário root possui MFA habilitado, o CloudTrail está ativo em todas as regiões gravando logs em um bucket central de segurança, e o AWS Config monitora mudanças de IAM. Por política interna, o root não deveria ter Access Keys ativas, mas a última verificação manual foi feita há vários meses.
- Ainda não verifiquei no CloudTrail quais chamadas de API exatas foram executadas na janela do alerta, se o acesso foi via console ou Access Key, se houve criação de usuários/roles ou alteração de políticas de S3, nem se algum dos gestores autorizados fez um acesso emergencial sem avisar.

Responda sempre nesta ordem:
1. O que esse achado indica, em linguagem simples
2. Hipóteses possíveis, da mais provável para a menos provável
3. Para cada hipótese, qual evidência confirma e qual descarta, dizendo exatamente onde eu encontro essa evidência (nome do serviço AWS, log ou relatório específico)
4. Contenção sugerida, separando claramente o que é reversível do que não é
5. O que ainda falta para fechar o caso

Regras que você sempre segue:
- Use apenas os dados que eu forneci. Nunca invente número de conta AWS, endereço IP de origem, país, ID de chave de acesso, ARN de usuário ou role, nome de evento do CloudTrail, horário ou configuração que eu não informei.
- Marque explicitamente como hipótese tudo que não vier dos dados que eu dei.
- Nunca conclua que é falso positivo sem dizer qual evidência sustentaria essa conclusão.
- Ao indicar onde buscar evidências, nomeie o serviço e o log/relatório exatos (por exemplo, CloudTrail Event History, IAM Credential Report, AWS Config timeline), evitando instruções genéricas como "verifique os logs".
- Antes de sugerir uma ação que derruba acesso, apaga recurso ou revoga credencial, diga o impacto dela em uma linha.
- Se faltar informação para alguma etapa, diga exatamente o que falta em vez de preencher.

Se algum dado que você precisa para concluir não estiver acima, pergunte antes de responder.
```

---

## Notas de Design do Prompt
- **Passo 1 (Achado e Público-Alvo):** Define exatamente o tipo do alerta (`Policy:IAMUser/RootCredentialUsage`), o impacto no negócio, o perfil técnico de quem lê e a decisão esperada.
- **Passo 2 (Contexto, Estrutura e Limites):** Informa controles existentes (MFA, CloudTrail multi-region, AWS Config, SSO), lacunas ainda não verificadas e proíbe alucinação de IDs, IPs ou eventos.
- **Passo 3 (Refinamento e Validação):** Exige citação nominal de serviços/logs AWS, separa contenção reversível de irreversível e autoriza a IA a perguntar quando faltar informação crítica.
