# Laboratório: Infraestrutura Automatizada com AWS CloudFormation

## Objetivo

Implementar uma infraestrutura automatizada utilizando **AWS CloudFormation**, compreendendo como os recursos da AWS podem ser definidos e implantados por meio de código (IaC — Infrastructure as Code). O foco é aprender a criar, versionar e gerenciar stacks de forma segura e reprodutível.

---

## Passo a passo

### 🧱 1. Compreender o conceito de CloudFormation

* CloudFormation é o serviço da AWS que permite **criar e gerenciar infraestrutura como código (IaC)**.
* Você define todos os recursos (EC2, S3, Lambda, IAM, etc.) em um arquivo YAML ou JSON chamado *template*.
* O CloudFormation lê o template e cria (ou atualiza) os recursos automaticamente, mantendo o estado da infraestrutura em *stacks*.

---

### 🧩 2. Criar um template básico

Crie um arquivo chamado `template.yaml` com o conteúdo abaixo:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Exemplo de infraestrutura simples com CloudFormation

Resources:
  MeuBucketS3:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: meu-lab-cloudformation-${AWS::AccountId}

  MinhaLambda:
    Type: AWS::Lambda::Function
    Properties:
      FunctionName: lambda-lab-cloudformation
      Runtime: python3.11
      Handler: index.handler
      Role: arn:aws:iam::123456789012:role/service-role/lambda-basic-role
      Code:
        ZipFile: |
          import json
          def handler(event, context):
              print("Função executada com sucesso!")
              return {'statusCode': 200, 'body': json.dumps('OK')}
```

📌 *Dica:* sempre valide o template com o comando `aws cloudformation validate-template --template-body file://template.yaml` antes do deploy.

---

### ⚙️ 3. Criar a stack no console da AWS

1. Vá até **CloudFormation → Create stack → With new resources (standard)**.
2. Faça upload do arquivo `template.yaml`.
3. Clique em *Next*, defina um nome para a stack (ex.: `LabCloudFormationStack`).
4. Mantenha as configurações padrão e clique em *Create stack*.

⏳ Aguarde até o status da stack mudar para **CREATE_COMPLETE**.

---

### 🧪 4. Verificar os recursos criados

* Vá até o console do **S3** e verifique se o bucket foi criado.
* Vá até o console do **Lambda** e verifique se a função `lambda-lab-cloudformation` está listada.
* Teste a função clicando em *Test* dentro do painel da Lambda.

---

### 🔄 5. Atualizar a stack

Para alterar a infraestrutura:

1. Edite o arquivo `template.yaml` (por exemplo, adicione tags ou um novo recurso).
2. Faça upload da nova versão no CloudFormation.
3. Escolha *Update stack* e aplique as alterações.

O CloudFormation detectará as mudanças e fará o *update* incremental dos recursos.

---

### 🧹 6. Deletar a stack

Quando terminar os testes:

* Vá até o CloudFormation → selecione a stack → *Delete*.
* Isso removerá **todos os recursos criados automaticamente**, mantendo a conta limpa.

---

## 📝 Anotações e insights

**1. CloudFormation como base para automação**
Permite recriar ambientes completos (dev, staging, prod) a partir do mesmo template, garantindo consistência.

**2. Versionamento e boas práticas**

* Armazene os templates em um repositório Git.
* Use *change sets* antes de atualizar stacks, para visualizar as mudanças que serão aplicadas.
* Divida templates grandes em *nested stacks* para modularidade.

**3. Segurança**

* Evite incluir informações sensíveis diretamente no template (use o AWS Systems Manager Parameter Store ou Secrets Manager).
* Conceda apenas permissões mínimas às roles utilizadas nas funções Lambda ou outros serviços.

**4. Monitoramento e logs**

* Use o CloudFormation *Events* para acompanhar o progresso de criação ou falhas.
* Configure notificações (SNS) para alertas de falhas de deploy.

**5. Erros comuns**

* **Template validation error:** YAML mal formatado — valide sempre antes de subir.
* **ROLLBACK_COMPLETE:** erro ao criar algum recurso; revise permissões ou dependências.

---

## ✅ Conclusão

Esse laboratório demonstra como a automação com **CloudFormation** simplifica a criação e o gerenciamento de infraestrutura na AWS. Com a prática, é possível expandir o template para incluir VPCs, bancos de dados, funções Lambda, API Gateway e muito mais — tudo versionado e reproduzível.

> “Se está em código, pode ser automatizado.”
