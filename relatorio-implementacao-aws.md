[relatorio-implementacao-aws.md](https://github.com/user-attachments/files/25886320/relatorio-implementacao-aws.md)
# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 10/03/2026  
**Empresa:** Abstergo Industries  
**Responsável:** Emerson Bezerra

---

## Introdução

Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Emerson Bezerra. O objetivo do projeto foi elencar 3 serviços AWS com a finalidade de realizar diminuição de custos imediatos, otimizando a infraestrutura tecnológica da organização e aumentando sua eficiência operacional.

---

## Descrição do Projeto

O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

---

### Etapa 1: Amazon EC2 (Elastic Compute Cloud)

- **Nome da ferramenta:** Amazon EC2 (Elastic Compute Cloud)
- **Foco da ferramenta:** Redução de custos com infraestrutura de servidores físicos
- **Descrição de caso de uso:** Migração dos servidores on-premise da Abstergo Industries para instâncias EC2 com Auto Scaling. A empresa mantinha servidores físicos subutilizados (média de 30% de uso), pagando pelo custo total 24/7. Com EC2 + instâncias Spot e Reserved Instances para cargas previsíveis, a projeção é de redução de até 60% nos custos de infraestrutura computacional nos primeiros 6 meses.

---

### Etapa 2: Amazon S3 (Simple Storage Service)

- **Nome da ferramenta:** Amazon S3 (Simple Storage Service)
- **Foco da ferramenta:** Otimização de armazenamento de dados e arquivos estáticos
- **Descrição de caso de uso:** Substituição do storage local e NAS (Network Attached Storage) da empresa pelo Amazon S3, com políticas de ciclo de vida automáticas. Arquivos acessados raramente são movidos automaticamente para S3 Glacier, reduzindo custos de armazenamento em até 80%. Os ativos digitais da área de marketing (imagens, vídeos, documentos) passam a ser servidos diretamente do S3 com CDN, eliminando servidores de arquivos dedicados.

---

### Etapa 3: AWS Lambda

- **Nome da ferramenta:** AWS Lambda
- **Foco da ferramenta:** Eliminação de servidores dedicados para processamentos pontuais
- **Descrição de caso de uso:** Conversão de processos batch e scripts agendados (relatórios noturnos, notificações, integrações com APIs externas) para funções serverless com AWS Lambda. A empresa mantinha 3 servidores dedicados exclusivamente para essas tarefas, com uso médio inferior a 5% do tempo. Com Lambda, o pagamento passa a ser por execução (pay-per-use), eliminando os custos fixos desses servidores e reduzindo essa rubrica em aproximadamente 95%.

---

## Conclusão

A implementação de ferramentas na empresa **Abstergo Industries** tem como esperado os seguintes benefícios:

- Redução significativa (estimada em 55–65%) nos custos totais de infraestrutura de TI nos primeiros 12 meses
- Maior escalabilidade e disponibilidade dos sistemas, com eliminação de pontos únicos de falha
- Aumento da produtividade das equipes de TI, que deixarão de gerenciar hardware físico
- Capacidade de crescimento sob demanda sem novos investimentos em hardware

Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa, como Amazon RDS para bancos de dados gerenciados e Amazon CloudWatch para monitoramento centralizado.

---

## Anexos

- Planilha de comparativo de custos: on-premise vs AWS (`custo_comparativo.xlsx`)
- Diagrama de arquitetura AWS proposta (`arquitetura_aws.pdf`)
- Relatório de análise de uso dos servidores atuais (`analise_servidores.pdf`)
- Manual de boas práticas AWS adotadas (`manual_aws_abstergo.pdf`)

---

*Assinatura do Responsável pelo Projeto:*

**Emerson Bezerra**  
Arquiteto de Soluções Cloud — Abstergo Industries  
Data: 10/03/2026
