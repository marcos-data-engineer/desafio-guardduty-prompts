# Desafio Criativo DIO: Do Alerta à Resposta — Prompt Estruturado para Investigação no Amazon GuardDuty

## Objetivo da Investigação
Este projeto demonstra uma abordagem estruturada de engenharia de prompts para investigar um achado de segurança do **Amazon GuardDuty** (**Policy:IAMUser/RootCredentialUsage**) em uma conta AWS de produção. O prompt orienta um assistente de IA a separar fatos confirmados de hipóteses, mapear fontes exatas de logs da AWS, distinguir ações de contenção reversíveis de irreversíveis e evitar a fabricação de dados do ambiente.

## Resumo do Cenário e Controles
- **Tipo do Achado:** `Policy:IAMUser/RootCredentialUsage` (Severidade: `8.0 — Alta`)
- **Recurso Afetado:** Credencial do usuário root de uma conta AWS de produção que hospeda um pipeline de dados e buckets S3 de clientes
- **Público-Alvo:** Engenheiro de Plataforma responsável pela conta AWS (domínio em IaC e pipelines de dados, sem rotina diária de resposta a incidentes)
- **Controles Confirmados:** MFA habilitado no usuário root, AWS CloudTrail multi-região gravando em bucket S3 central de segurança, AWS Config monitorando mudanças de IAM e acesso rotineiro via AWS IAM Identity Center (SSO) pela VPN corporativa
- **Objetivo da Decisão:** Determinar se deve acionar contenção imediata da conta ou validar primeiro um possível uso legítimo de emergência (break-glass) não comunicado

## Estrutura do Repositório
```text
desafio-guardduty-prompts/
├── README.md                        # Este arquivo
└── desafio_guardduty_prompts.md     # Prompt completo documentado (Passos 1–3 + Prompt Final)
```

## Como Usar
1. Abra [desafio_guardduty_prompts.md](./desafio_guardduty_prompts.md) para visualizar o prompt completo.
2. Copie o bloco de código em **Prompt Final Consolidado**.
3. Cole no seu assistente de IA de preferência e substitua os campos do achado e do ambiente pelos dados reais do seu alerta no Amazon GuardDuty.
4. Valide cada hipótese nos serviços AWS indicados (CloudTrail Event History, IAM Credential Report, AWS Config) antes de executar ações de contenção.