# 🗄️ Laboratório AWS — Amazon DynamoDB

![Badge AWS](https://img.shields.io/badge/AWS-DynamoDB-orange) ![Badge NoSQL](https://img.shields.io/badge/Database-NoSQL-blue) ![Badge Managed](https://img.shields.io/badge/Service-Fully_Managed-critical) ![Badge Status](https://img.shields.io/badge/Status-Concluído-brightgreen)

Este repositório documenta um laboratório prático ao Amazon DynamoDB, serviço de banco de dados NoSQL totalmente gerenciado da AWS para aplicações que necessitam de latência consistente em milissegundos.

---

## 🎯 Objetivos do Laboratório

Após a execução do laboratório, o aluno será capaz de:

- Criar uma tabela no **Amazon DynamoDB**
- Inserir e modificar dados em uma tabela DynamoDB
- Realizar consultas usando operações **Query** e **Scan**
- Excluir uma tabela DynamoDB
- Compreender os conceitos fundamentais de bancos NoSQL

---

## 📋 Cenário do Laboratório

Criação de uma biblioteca musical utilizando DynamoDB:

| Componente | Descrição |
|------------|-----------|
| **Tabela** | `Music` - Armazena informações sobre músicas |
| **Chave Primária** | Partition Key: `Artist` + Sort Key: `Song` |
| **Itens** | Dados de músicas com atributos flexíveis |
| **Operações** | CRUD completo com Query e Scan |

---

## 🛠️ Execução do Laboratório

### 1) Criação da Tabela Music
![Criação da Tabela](images/foto1.jpeg)

**Configuração da tabela:**
```bash
Table Name: Music
Partition Key: Artist (String)
Sort Key: Song (String)
Capacity Mode: On-demand
```

**Status da criação:**
![Tabela Criada](images/foto2.jpeg)
- Tabela criada com status **Active**
- Chaves primárias configuradas corretamente
- Modo de capacidade on-demand

---

### 2) Inserção de Dados
![Inserção de Item](images/foto3.jpeg)

**Primeiro item inserido:**
```json
{
  "Artist": "Pink Floyd",
  "Song": "Money",
  "Album": "The Dark Side of the Moon",
  "Year": 1973
}
```

**Itens adicionais:**
- **John Lennon** - "Imagine" (1971) - Gênero: "Soft rock"
- **Psy** - "Gangnam Style" (2011) - Duração: 219 segundos

**Característica NoSQL:** Atributos diferentes por item sem schema pré-definido

---

### 3) Modificação de Itens
![Edição de Item](images/foto5.jpeg)

**Correção no item Psy:**
- **Year** alterado de `2011` para `2012`
- Atributos flexíveis permitem modificações dinâmicas
- Interface intuitiva para edição nested (até 32 níveis)

---

### 4) Consultas na Tabela

#### 🔍 Operação Query (Eficiente)
![Consulta Query](images/foto6.jpeg)

**Busca por chave primária:**
```bash
Partition Key: Artist = "Psy"
Sort Key: Song = "Gangnam Style"
```

**Resultado:**
- 1 item retornado
- Eficiência: 100%
- Items scanned: 1

#### 🔎 Operação Scan (Completa)
![Consulta Scan](images/foto7.jpeg)

**Filtro por atributo:**
```bash
Attribute: Year
Condition: Equal to
Value: 1973
```

**Resultado:**
- 1 item retornado ("Money" - Pink Floyd)
- Eficiência: 50% (2 items scanned)
- Consumo RCU: 2

---

### 5) Exclusão da Tabela
![Exclusão da Tabela](images/foto8.jpeg)

**Processo de deleção:**
- Confirmação requer digitação "delete"
- Todos os dados são removidos permanentemente
- Status de deleção em progresso

---

## 🏗️ Arquitetura do DynamoDB

### Estrutura de Dados
| Componente | Descrição | Exemplo |
|------------|-----------|---------|
| **Table** | Coleção de dados | `Music` |
| **Item** | Entidade única | Uma música |
| **Attribute** | Campo de dados | `Artist`, `Song`, `Year` |
| **Partition Key** | Chave de partição | `Artist` |
| **Sort Key** | Chave de ordenação | `Song` |

### Características NoSQL
- ✅ **Schema-less**: Sem schema rígido
- ✅ **Flexível**: Atributos dinâmicos por item
- ✅ **Performance**: Latência de milissegundos
- ✅ **Gerenciado**: AWS cuida da infraestrutura

---

## ⚡ Comparação: Query vs Scan

| Aspecto | Query | Scan |
|---------|-------|------|
| **Performance** | ⭐⭐⭐⭐⭐ | ⭐⭐ |
| **Eficiência** | Indexado completo | Varredura total |
| **Custo** | Baixo (RCU otimizado) | Alto (todos os items) |
| **Uso Ideal** | Buscas por chave | Filtros complexos |

---

## 🎓 Conclusões do Laboratório

### ✅ Competências Desenvolvidas
- **Gestão de Tabelas**: Criação e configuração de tabelas DynamoDB
- **Operações CRUD**: Inserção, leitura, atualização e deleção de items
- **Consultas Otimizadas**: Uso de Query para buscas eficientes
- **Filtros Avançados**: Operações Scan com condições complexas
- **Gestão do Ciclo de Vida**: Criação e exclusão de recursos

### 🔧 Lições Aprendidas
- **DynamoDB é schema-less**: Diferentes items podem ter diferentes atributos
- **Query é mais eficiente** que Scan para buscas por chave primária
- **On-demand capacity** elimina necessidade de provisionamento
- **Flexibilidade** é a maior vantagem de bancos NoSQL

### 🚀 Aplicações Práticas
- Aplicações mobile e web com dados variáveis
- Sistemas de catálogo com atributos dinâmicos
- Plataformas de e-commerce com produtos diversos
- Sistemas de recomendação com dados não estruturados

---

**Laboratório concluído com sucesso**  
*AWS Training and Certification*  
*"Hands-on experience with fully managed NoSQL database service"*

---

## 📚 Recursos Adicionais

- [Documentação DynamoDB](https://docs.aws.amazon.com/dynamodb/)
- [Best Practices Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/best-practices.html)
- [DynamoDB Pricing](https://aws.amazon.com/dynamodb/pricing/)

*© 2025 Amazon Web Services, Inc. and its affiliates. All rights reserved.*

---

**Nome do Repositório:** `aws-dynamodb-introduction-lab`  
**Descrição:** `Laboratório AWS - Amazon DynamoDB com operações CRUD, Query, Scan e gestão de tabelas NoSQL. Hands-on com criação de biblioteca musical.`