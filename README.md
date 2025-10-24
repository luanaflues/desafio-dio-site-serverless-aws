# Desafio DIO: Site Serverless na AWS  
[![AWS](https://img.shields.io/badge/AWS-Serverless-orange)](https://aws.amazon.com/serverless/)

Este projeto é um desafio prático da [DIO (Digital Innovation One)](https://dio.me) para implementar um **site estático serverless** na AWS. O deploy utiliza:

- **S3** para hospedagem de arquivos estáticos.  
- **CloudFront** para distribuição global e HTTPS.  
- **Lambda (Python)** com endpoint via **API Gateway**.  
- **CloudFormation** para automação da infraestrutura, seguindo boas práticas da AWS, como **uso de Bucket Policy em vez de ACLs** e **políticas IAM com permissões mínimas**.  

---

## Arquitetura

- **S3 Bucket**: Armazena `index.html` e `error.html`. O acesso é público apenas via **Bucket Policy**.  
- **CloudFront**: CDN que entrega o site rapidamente e com HTTPS.  
- **Lambda**: Função simples que retorna:

```json
{"message": "Hello from Lambda!"}
```

- **API Gateway**: Expõe a Lambda via endpoint POST `/example`.  
- **CloudFormation**: Automatiza a criação de todos os recursos via template YAML.  

**Diagrama de fluxo**:  
```
Usuário → CloudFront → S3 (site estático)
Usuário → API Gateway (POST) → Lambda
```

---

## Pré-requisitos

- Conta AWS com permissões para **S3, CloudFront, Lambda, API Gateway e CloudFormation**.  
- Git instalado.  
- AWS CLI (opcional, para deploy via terminal).  

---

## Deploy

### 1. Clonar o repositório

```bash
git clone https://github.com/luanaflues/desafio-dio-site-serverless-aws.git
```

### 2. Deploy via Console AWS

1. Acesse o **CloudFormation** no console da AWS.  
2. Clique em **Criar pilha → Com novos recursos (padrão)**.  
3. Faça upload do arquivo do template YAML: `infra/template.yaml`.  
4. Configure os parâmetros:  
   - **BucketName**: Nome único do bucket (ex.: `luana-site-dio-2025`).  
   - **StackName**: Nome da stack (ex.: `luana-serverless-stack`).  
5. Crie a stack e aguarde a conclusão.  

### 3. Deploy via AWS CLI (opcional)

```bash
aws cloudformation create-stack \
  --stack-name luana-serverless-stack \
  --template-body file://infra/template.yaml \
  --parameters ParameterKey=BucketName,ParameterValue=luana-site-dio-2025
```

---

## Testando o site e a API

- **Site:** Acesse a URL do **CloudFront** gerada nos **Outputs** da stack.  
  - Exemplo: `https://d1234abcd.cloudfront.net`  

- **API Lambda:** Teste o endpoint POST `/example`:

```bash
curl -X POST https://<api-id>.execute-api.<region>.amazonaws.com/prod/example
```

- **Resposta esperada:**

```json
{"message": "Hello from Lambda!"}
```

---

## Outputs da Stack

| Chave           | Descrição                         |
|-----------------|----------------------------------|
| BucketName      | Nome do bucket S3                 |
| CloudFrontURL   | URL pública do site via CloudFront |
| ApiGatewayUrl   | Endpoint da API Lambda            |

---

## Aprendizados

Este desafio permitiu:

- Configurar um **site serverless** com S3 e CloudFront.  
- Utilizar **políticas IAM mínimas** para segurança.  
- Automatizar a infraestrutura com **CloudFormation**.  
- Diagnosticar e corrigir erros, como falhas no `PriceClass` do CloudFront.  
- Observar a integração completa do site e API em produção.

---

## Contribuições

Forks e pull requests são bem-vindos. Este projeto é para **aprendizado e compartilhamento** da comunidade DIO.  

---

## Licença

MIT License – veja [LICENSE](LICENSE).  

**Autor:** Luana Flues – Concluído em 24/10/2025.