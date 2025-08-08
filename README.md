# Event-Driven Serverless Nano-Services Architecture

[![AWS](https://img.shields.io/badge/AWS-Cloud-orange.svg)](https://aws.amazon.com/)
[![Serverless](https://img.shields.io/badge/Pattern-Serverless-blue.svg)](https://serverless.com/)
[![Event Driven](https://img.shields.io/badge/Architecture-Event%20Driven-green.svg)](https://martinfowler.com/articles/201701-event-driven.html)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> **Event-Driven Serverless Nano-Services Architecture** is a practical and theoretical guide for building highly decoupled, scalable, and resilient microservices using AWS and event-driven architecture.

## 📋 About the Project

This project presents examples, case studies, and best practices for implementing event-driven serverless nano-services on AWS, focusing on automation, integration, and scalability. The content includes:

- Introduction to serverless architecture and nano-services
- Event-driven design principles
- Integration examples with AWS Lambda, SQS, SNS, DynamoDB, API Gateway, Step Functions
- Automation, monitoring, and security strategies
- Infrastructure as Code (IaC) with Terraform
- Automated testing and validation

> **Note:** This material is intended exclusively for study and reference purposes. It is not recommended for direct use in production environments without proper adaptation and validation.

## 🏗️ Project Architecture

The project follows the principles of decoupling and event-driven architecture:

```
┌─────────────────────────────────────────────┐
│           API Gateway / Event Source        │
└─────────────────────────────────────────────┘
								│
┌─────────────────────────────────────────────┐
│                Lambda Functions             │
└─────────────────────────────────────────────┘
								│
┌─────────────────────────────────────────────┐
│         SQS / SNS / Step Functions          │
└─────────────────────────────────────────────┘
								│
┌─────────────────────────────────────────────┐
│               DynamoDB / S3                 │
└─────────────────────────────────────────────┘
```

## 📁 Directory Structure

```
projetos-ng-migration/
├── python/           # Scripts e exemplos em Python
├── node/             # Scripts e exemplos em Node.js
├── shell/            # Scripts shell para automação
├── infra/            # Infraestrutura como código (Terraform)
└── docs/             # Documentação e diagramas
```

## 🛠️ Technologies and Services

- **AWS Lambda**
- **Amazon SQS / SNS**
- **Amazon DynamoDB / S3**
- **API Gateway**
- **Step Functions**
- **Terraform**
- **Docker**

## 🚀 Installation and Setup

### Prerequisites

- Conta AWS
- Python 3.10+
- Node.js 18+
- Docker
- Terraform

### 1. Clone the repository

```zsh
git clone https://github.com/seu-usuario/aws_for_devs.git
cd aws_for_devs
```

### 2. Install dependencies

Python:
```zsh
pip install -r projetos-ng-migration/python/requirements.txt
```

Node.js:
```zsh
cd projetos-ng-migration/node
npm install
```

### 3. Configure infrastructure

```zsh
cd infra
terraform init
terraform apply
```

### 4. Run the examples

Python:
```zsh
python projetos-ng-migration/python/manual_03_migrate_areas_to_grupos.py
```

Node.js:
```zsh
node projetos-ng-migration/node/projetos-ng-migracao-docs-fisicos.js
```

## 📚 Example Endpoints/Events

### Lambda via API Gateway
```http
POST /v1/process-event
```
**Body:**
```json
{
	"eventType": "documentCreated",
	"payload": { ... }
}
```

### Evento SQS
```json
{
	"Records": [ { "body": "..." } ]
}
```

### DynamoDB Item
```json
{
	"PK": "USER#123",
	"SK": "METADATA#2025-08-07",
	"name": "João Silva"
}
```

## 🧪 Tests

### Run Python tests
```zsh
pytest projetos-ng-migration/python/
```

### Run Node.js tests
```zsh
npm test --prefix projetos-ng-migration/node
```

## 📋 Standards and Conventions

- **Serverless**: Funções pequenas, focadas e desacopladas
- **Event Driven**: Comunicação por eventos
- **Infraestrutura como Código**: Terraform para provisionamento
- **Testes Automatizados**: Cobertura mínima recomendada

### Commit Structure
```
feat: adiciona integração com SQS
fix: corrige processamento de eventos
docs: atualiza documentação
test: adiciona testes para Lambda
refactor: refatora script de migração
```

## 🤝 How to Contribute

1. Fork the project
2. Create a branch for your feature
```zsh
git checkout -b feature/new-feature
```
3. Develop your feature following the standards
4. Run the tests
5. Commit and push
6. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👥 Contact

- **Author**: Diego Rondão
- **LinkedIn**: [Diego Rondão](https://www.linkedin.com/in/diego-rondao/)
- **GitHub**: [@diegorondao](https://github.com/diegorondao)

## 🙏 Acknowledgements

-- AWS Community Builders
-- Serverless Community
-- Python and Node.js Community
---

**Event-Driven Serverless Nano-Services Architecture** - Practical guide and reference for modern AWS architecture 🚀

