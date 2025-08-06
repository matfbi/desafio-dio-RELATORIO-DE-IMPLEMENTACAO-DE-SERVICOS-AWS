# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 06/08/2025  
**Empresa:** FarmaDigital  
**Responsável:** Mateus Figueiredo Braz

---

## Introdução

Este relatório apresenta o processo de implementação de três serviços da AWS na empresa **FarmaDigital**, com foco na **redução imediata de custos operacionais**. A proposta é utilizar serviços escaláveis, gerenciados e com cobrança sob demanda, reduzindo gastos com infraestrutura física e suporte técnico.

---

## Descrição do Projeto

O projeto foi dividido em 3 etapas, cada uma responsável pela adoção de um serviço específico:

### Etapa 1:

- **Nome da ferramenta:** Amazon EC2 (Instâncias Spot)  
- **Foco da ferramenta:** Redução de custos com servidores  
- **Descrição de caso de uso:**  
  Utilização de instâncias EC2 Spot para rodar cargas de trabalho temporárias como relatórios, análises de estoque e backups noturnos. Isso reduziu o custo computacional em até 70% comparado com instâncias On-Demand.

### Etapa 2:

- **Nome da ferramenta:** Amazon S3  
- **Foco da ferramenta:** Armazenamento escalável e barato  
- **Descrição de caso de uso:**  
  Substituição de servidores locais por buckets no S3 para armazenar receitas digitalizadas, histórico de vendas e dados de produtos. Com uso de políticas de ciclo de vida, dados antigos são movidos para classes mais baratas como S3 Glacier, reduzindo ainda mais os custos.

### Etapa 3:

- **Nome da ferramenta:** AWS Lambda  
- **Foco da ferramenta:** Execução de código sem servidor (serverless)  
- **Descrição de caso de uso:**  
  Automatização do envio de e-mails de promoções e lembretes de medicação. O código é executado sob demanda, sem necessidade de manter servidores ativos, o que elimina custos com infraestrutura ociosa.

---

## Conclusão

A implementação dos serviços da AWS na **FarmaDigital** proporcionou uma **redução de custos significativa**, além de aumentar a **eficiência e escalabilidade** das operações. Com uso de soluções serverless, sob demanda e de armazenamento inteligente, a empresa passou a pagar somente pelo que realmente consome. Recomenda-se continuar explorando a AWS para otimizar ainda mais outros setores da farmácia, como atendimento online e integração com sistemas de entrega.

---

## Anexos

- [x] Diagrama da arquitetura no Lucidchart  
- [x] Planilha comparativa de custos (antes/depois)  
- [x] Script Lambda exemplo (.zip)  
- [x] Política de ciclo de vida S3 (.json)

---

**Assinatura do Responsável pelo Projeto:**

Mateus Figueiredo Braz
