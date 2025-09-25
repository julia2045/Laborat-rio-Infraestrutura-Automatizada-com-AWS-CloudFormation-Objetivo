# Laborat-rio-Infraestrutura-Automatizada-com-AWS-CloudFormation-Objetivo
Este laboratório tem como objetivo implementar uma infraestrutura automatizada utilizando o AWS CloudFormation.
Tópicos Relevantes
🔐 Segurança na AWS

A segurança é responsabilidade compartilhada entre a AWS e o cliente.

AWS é responsável pela segurança da nuvem (infraestrutura, data centers, hardware).

Cliente é responsável pela segurança dentro da nuvem (dados, permissões, configurações).

Boas práticas:

Princípio do menor privilégio.

Uso de MFA (autenticação multifator).

Monitoramento com CloudTrail e CloudWatch.

Criptografia em trânsito (TLS/SSL) e em repouso (KMS/SSE).

🛡️ AWS WAF (Web Application Firewall)

O AWS WAF protege aplicações contra ataques comuns, como:

SQL Injection

Cross-Site Scripting (XSS)

Bloqueio por IP ou geolocalização

Proteção contra DDoS em conjunto com o AWS Shield

O WAF pode ser integrado ao CloudFront, API Gateway ou Application Load Balancer, adicionando regras personalizadas e gerenciadas.

🔑 AWS IAM (Identity and Access Management)

O IAM é o serviço que gerencia usuários, grupos, funções e permissões na AWS.

Controle de acesso granular via políticas IAM (JSON).

Uso de roles para acesso temporário entre serviços.

Evitar uso do usuário root no dia a dia.

Integração com IAM Identity Center (antigo AWS SSO) para gerenciamento centralizado.

🔒 Criptografia na AWS

A AWS fornece diferentes camadas de criptografia em repouso e em trânsito:

KMS (Key Management Service): gerenciamento de chaves de criptografia.

SSE-S3 / SSE-KMS: criptografia automática em buckets S3.

RDS Encryption: bancos de dados criptografados.

TLS/SSL para comunicação segura entre cliente e servidor.

⚙️ AWS CloudFormation

O CloudFormation permite criar recursos de forma automatizada, versionada e repetível.

Infraestrutura como código (IaC).

Suporte a YAML/JSON templates.

Stacks para gerenciar coleções de recursos.

Change Sets para visualizar alterações antes de aplicá-las.

Integração com IAM para controlar permissões de execução.

Benefícios:

Padronização de ambientes (dev, staging, prod).

Redução de erros manuais.

Escalabilidade e fácil replicação de arquiteturas.
