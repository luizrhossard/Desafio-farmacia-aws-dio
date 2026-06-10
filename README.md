# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 10/06/2026
Empresa: Abstergo Industries
Responsável: Luiz Henrique

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Luiz Henrique. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos e tornar a infraestrutura da empresa mais eficiente, escalável e alinhada às boas práticas de cloud computing.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

### Etapa 1: Amazon EC2 (Elastic Compute Cloud)
- **Nome da ferramenta:** Amazon EC2
- **Foco da ferramenta:** Computação sob demanda na nuvem
- **Descrição de caso de uso:** Substituição dos servidores on-premises da empresa por instâncias EC2 sob demanda, permitindo redimensionamento de capacidade de processamento de acordo com a demanda real. Com o uso de instâncias reservadas (Reserved Instances) e do Auto Scaling, a Abstergo Industries consegue reduzir custos em até 70% em comparação a servidores físicos tradicionais, pagando apenas pelo tempo de uso efetivo dos recursos.

### Etapa 2: Amazon S3 (Simple Storage Service)
- **Nome da ferramenta:** Amazon S3
- **Foco da ferramenta:** Armazenamento de objetos escalável e de baixo custo
- **Descrição de caso de uso:** Centralização e migração de todo o armazenamento de arquivos da empresa (documentos, backups, logs e mídias) para o Amazon S3. O serviço oferece classes de armazenamento diferenciadas (S3 Standard, S3 Glacier, S3 Intelligent-Tiering), que permitem à empresa economizar ao mover dados pouco acessados para tiers mais baratos automaticamente, eliminando investimentos em storages físicos e custos de manutenção.

### Etapa 3: Amazon RDS (Relational Database Service)
- **Nome da ferramenta:** Amazon RDS
- **Foco da ferramenta:** Banco de dados relacional gerenciado
- **Descrição de caso de uso:** Migração dos bancos de dados relacionais locais (MySQL/PostgreSQL) para o Amazon RDS, eliminando a necessidade de administração manual de servidores de banco de dados. O RDS automatiza backups, patches de segurança, replicação e failover, reduzindo custos operacionais com equipe de DBA e infraestrutura dedicada, além de oferecer alta disponibilidade nativa com Multi-AZ.

## Conclusão
A implementação das ferramentas na empresa Abstergo Industries tem como esperado a **redução imediata de custos com infraestrutura, maior escalabilidade dos recursos, automatização de processos operacionais e aumento da segurança e disponibilidade dos dados**, o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa, como AWS Lambda para computação serverless e Amazon CloudWatch para monitoramento contínuo de custos.

## Anexos

- [Documentação oficial Amazon EC2](https://docs.aws.amazon.com/ec2/)
- [Documentação oficial Amazon S3](https://docs.aws.amazon.com/s3/)
- [Documentação oficial Amazon RDS](https://docs.aws.amazon.com/rds/)
- [Calculadora de preços AWS](https://calculator.aws/)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)

Assinatura do Responsável pelo Projeto:

Luiz Henrique
