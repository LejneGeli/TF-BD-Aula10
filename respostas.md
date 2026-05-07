# Resolução do Exercício Prático MongoDB

---

# Parte 1: Modelagem de Dados

## 1. Incorporação (Embedding)

### Inserção do curso com módulos incorporados

```javascript
db.cursos.insertOne({
    nome: "Desenvolvimento Web Completo",
    categoria: "Programação",
    modulos: [
        {
            nome: "HTML e CSS",
            carga_horaria: 10
        },
        {
            nome: "JavaScript",
            carga_horaria: 15
        },
        {
            nome: "Node.js",
            carga_horaria: 20
        }
    ]
})
```

### Resposta teórica

Colocar os módulos dentro do documento do curso melhora o desempenho de leitura porque todas as informações necessárias ficam armazenadas em um único documento, evitando consultas adicionais em outras coleções.

---

## 2. Referência (Reference)

### Inserção do instrutor

```javascript
db.instrutores.insertOne({
    nome: "Carlos Silva",
    especialidade: "Backend"
})
```

### Inserção do curso referenciando o instrutor

```javascript
db.cursos.insertOne({
    nome: "API REST com Node.js",
    categoria: "Backend",
    instrutor_id: ObjectId("69fbda88e7df97c9119df8a4")
})
```

### Resposta teórica

Referenciar o instrutor é melhor quando os mesmos dados são utilizados em vários cursos, evitando duplicação de informações e facilitando futuras atualizações.

---

# Parte 2: Consultas e Filtros

## Inserção de clientes

```javascript
db.clientes.insertMany([
    {
        nome: "Ana",
        idade: 25,
        cidade: "São Paulo",
        email: "ana@gmail.com"
    },
    {
        nome: "Bruno",
        idade: 19,
        cidade: "Campinas"
    },
    {
        nome: "Carla",
        idade: 28,
        cidade: "São Paulo",
        email: "carla@gmail.com"
    }
])
```

---

## 1. Filtro de Existência

```javascript
db.clientes.find({
    email: { $exists: true }
})
```

---

## 2. Filtro de Comparação

```javascript
db.clientes.find({
    idade: { $gte: 21 }
})
```

---

## 3. Filtro Complexo

```javascript
db.clientes.find({
    cidade: "São Paulo",
    idade: { $lt: 30 }
})
```

---

# Parte 3: Aggregation Framework

## Inserção de vendas

```javascript
db.vendas.insertMany([
    {
        produto: "Webcam",
        categoria: "Periféricos",
        quantidade: 3,
        preco_unitario: 200,
        status: "concluída"
    },
    {
        produto: "Mouse",
        categoria: "Periféricos",
        quantidade: 5,
        preco_unitario: 100,
        status: "concluída"
    },
    {
        produto: "Notebook",
        categoria: "Informática",
        quantidade: 2,
        preco_unitario: 3500,
        status: "pendente"
    },
    {
        produto: "Monitor",
        categoria: "Informática",
        quantidade: 4,
        preco_unitario: 900,
        status: "concluída"
    }
])
```

---

## Pipeline de agregação

```javascript
db.vendas.aggregate([
    {
        $match: {
            status: "concluída"
        }
    },
    {
        $group: {
            _id: "$categoria",
            total_quantidade: {
                $sum: "$quantidade"
            }
        }
    }
])
```

### Explicação

- `$match` filtra apenas vendas concluídas.
- `$group` agrupa os documentos por categoria.
- `$sum` realiza a soma total da quantidade vendida.