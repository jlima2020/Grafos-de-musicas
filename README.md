
---

# 🎵 Music Recommendation with Graphs (Neo4j + Cypher)

## 📌 Visão Geral
Este projeto implementa um **algoritmo de recomendação de músicas** utilizando **grafos** no banco de dados **Neo4j**.  
A ideia é modelar relações entre usuários, músicas, artistas e gêneros, permitindo consultas eficientes em **Cypher** para gerar recomendações personalizadas.

---

## 🗂 Estrutura do Grafo
O grafo é composto por diferentes tipos de nós e relacionamentos:

- **Nós (Nodes):**
  - `User` → representa um usuário
  - `Song` → representa uma música
  - `Artist` → representa um artista
  - `Genre` → representa um gênero musical

- **Relacionamentos (Edges):**
  - `(User)-[:LISTENED_TO]->(Song)`
  - `(Song)-[:BY]->(Artist)`
  - `(Song)-[:HAS_GENRE]->(Genre)`
  - `(User)-[:LIKES]->(Genre)`

---

## ⚙️ Configuração
1. Instale o **Neo4j** (versão >= 5.0).
2. Crie um banco de dados e importe os dados de usuários, músicas, artistas e gêneros.
3. Use o **Neo4j Browser** ou **Neo4j Desktop** para executar as consultas Cypher.

---

## 🔍 Consultas Cypher Exemplos

### 1. Recomendar músicas baseadas em gêneros favoritos do usuário
```cypher
MATCH (u:User {id: "user1"})-[:LIKES]->(g:Genre)<-[:HAS_GENRE]-(s:Song)
RETURN s.title AS recomendacao
LIMIT 10;
```

### 2. Recomendar músicas de artistas que o usuário já ouviu
```cypher
MATCH (u:User {id: "user1"})-[:LISTENED_TO]->(s:Song)-[:BY]->(a:Artist)<-[:BY]-(rec:Song)
WHERE NOT (u)-[:LISTENED_TO]->(rec)
RETURN rec.title AS recomendacao
LIMIT 10;
```

### 3. Usuários semelhantes (baseado em músicas ou gêneros em comum)
```cypher
MATCH (u1:User {id: "user1"})-[:LISTENED_TO]->(s:Song)<-[:LISTENED_TO]-(u2:User)
WHERE u1 <> u2
RETURN u2.id AS usuario_semelhante, COUNT(s) AS interseccao
ORDER BY interseccao DESC
LIMIT 5;
```

---

## 🚀 Possíveis Extensões
- Implementar **PageRank** ou **algoritmos de centralidade** para identificar músicas/artistas mais influentes.
- Usar **similaridade de grafos** para recomendações mais sofisticadas.
- Integrar com uma API de streaming para dados reais.

---

## 📖 Referências
- [Neo4j Documentation](https://neo4j.com/docs/)
- [Cypher Query Language](https://neo4j.com/developer/cypher/)

---
