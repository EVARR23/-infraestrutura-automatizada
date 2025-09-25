
---

## 📍 O que é o AWS CloudFormation?

O **AWS CloudFormation** é um serviço da **Amazon Web Services (AWS)** que permite **automatizar a criação, configuração e gerenciamento de recursos na nuvem**, através de **templates** escritos em **YAML ou JSON**.

Esses templates definem a infraestrutura desejada como código, possibilitando controle de versão, padronização e automação de ambientes inteiros na AWS.

---

## 🔑 Benefícios do CloudFormation

- **Automação:** elimina a necessidade de configurar manualmente cada recurso.
- **Consistência e padronização:** permite reutilizar templates para gerar cópias idênticas de infraestrutura.
- **Redução de custos:** evita retrabalho e facilita a reutilização de configurações.
- **Segurança:** garante configurações adequadas e auditáveis.

---

## 📂 Estrutura e Funcionamento

- **Template:** Arquivo `.yaml` ou `.json` que descreve toda a infraestrutura.
- **Stack:** Conjunto de recursos criados a partir de um template.
  
### ⚙️ Fluxo prático de uso no Console da AWS

1. Acesse o serviço **CloudFormation**.
2. Clique em **"Create Stack"**.
3. Use o **Designer (IaC generator)** para criar ou editar um template.
4. Projete sua infraestrutura (ex: LAMP Stack).
5. Exporte o template gerado (YAML/JSON).
6. Faça upload do arquivo no CloudFormation.
7. Configure parâmetros (tipo de instância EC2, VPC, etc.).
8. Finalize e crie a Stack.

---

## 🛠️ CloudFormation x Terraform

| Ferramenta           | Características                                                                 |
|----------------------|----------------------------------------------------------------------------------|
| **AWS CloudFormation** | Serviço nativo da AWS, ideal para quem usa exclusivamente recursos da AWS.       |
| **Terraform**          | Ferramenta da HashiCorp, suporta múltiplos provedores (multi-cloud), mais flexível. |

---

## 💡 Insights e Anotações

- CloudFormation permite versionar e auditar a infraestrutura.
- Templates em **YAML** são mais legíveis que JSON.
- O uso de **Stacks** facilita a organização e manutenção dos recursos.
- CloudFormation é altamente integrado à AWS, mas menos indicado para ambientes multi-cloud (onde o Terraform se destaca).
- Modelos reutilizáveis reduzem custos e evitam falhas humanas.

---

## 📚 Fontes e Recursos

- [Documentação oficial do AWS CloudFormation](https://docs.aws.amazon.com/cloudformation)
- [Getting Started com CloudFormation](https://aws.amazon.com/cloudformation/getting-started/)
- [Canal AWS Brasil no YouTube](https://www.youtube.com/@awsbrasil)

---

## ✏️ Notas Pessoais

O **AWS CloudFormation** é essencial para profissionais que buscam **automação, escalabilidade e segurança** em ambientes AWS. Sua integração nativa com os serviços da Amazon facilita a gestão completa da infraestrutura em nuvem com boas práticas e agilidade.

---

## 📌 Sobre

Este repositório faz parte do desafio de projeto "Implementando Infraestrutura Automatizada com AWS CloudFormation", promovido pela **Digital Innovation One (DIO)** em parceria com o **Santander**, no bootcamp **Code Girls 2025**.
