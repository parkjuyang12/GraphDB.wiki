<img src="https://github.com/user-attachments/assets/3d1c14c8-4ff2-4b65-a6b7-a28642d9e417" alt="image" width="800" height="500"/>

1. [What Is GraphQL?](#what-is-graphql)
2. [Comparing GraphQL with REST API](#comparing-graphql-with-rest-api)
3. [GraphQL Structure](#graphql-structure)
4. [How to Use GraphQL](#how-to-use-graphql)


# • What Is GraphQL?

GraphQL은 모든 데이터가 그래프 형태로 연결되어 있다고 보며 , server api를 통해 정보를 주고받기 위해 사용하는 데이터 쿼리 언어이다.웹 클라이언트가 서버로부터 데이터를 효율적으로 요청하고 받아오기 위해 설계된 쿼리 언어이다. GraphQL은 SQL과 유사한 쿼리 언어지만, SQL은 데이터베이스에서 데이터를 효율적으로 가져오는 것을 목적으로 하는 반면, GraphQL은 클라이언트가 필요한 데이터를 서버에서 정확하게 요청할 수 있도록 설계되었다.   
**중요한 점은:
GraphQL은 데이터베이스가 아니라 데이터 쿼리 언어이다. GraphQL의 역할은 클라이언트가 서버에 데이터를 요청할 수 있는 방법을 제공하는 것이며, 데이터를 저장하거나 관리하는 기능은 없습니다. 데이터베이스와는 다른 개념이다.**

GraphQL의 역할
GraphQL은 클라이언트가 필요한 데이터를 명확하게 요청할 수 있도록 돕는 API 계층입니다. 클라이언트는 GraphQL 쿼리나 뮤테이션을 통해 필요한 데이터를 요청하고, 서버는 그 요청을 처리하여 클라이언트에 데이터를 반환합니다. 그러나, 그 데이터를 어디서 가져오는지(데이터베이스, 파일, API 등)는 GraphQL의 범위가 아닙니다.

# • Comparing GraphQL with REST API

- **SQL**: 데이터베이스 시스템에서 데이터를 효율적으로 조회하기 위한 쿼리 언어이다.
  ```sql
  SELECT plot_id, species_id, sex, weight, ROUND(weight / 1000.0, 2) FROM surveys;
  ```

- **GraphQL**: 클라이언트가 서버에 필요한 데이터를 요청할 때 사용하는 쿼리 언어이다.
  ```graphql
  {
    hero {
      name
      friends {
        name
      }
    }
  }
  ```

**주요 특징**

1. **플랫폼 독립성**: GraphQL 쿼리는 특정 데이터베이스나 플랫폼에 종속되지 않는다. HTTP POST 메서드, 웹소켓, TCP/UDP 등 다양한 네트워크 방식으로 송수신할 수 있다.

2. **데이터 요청의 정확성**: 클라이언트가 필요한 데이터만 정확하게 요청할 수 있도록 도와준다.

3. **진화 가능한 API**: GraphQL은 시간이 지남에 따라 API를 쉽게 진화시킬 수 있도록 설계되어 있다.

4. **HTTP 요청 및 응답**: HTTP를 통해 API 서버로 요청을 보내고 응답을 받는다.

5. **JSON 형식의 응답**: 응답을 받을 시, 데이터 결과를 JSON 형식으로 받는다.

6. **Resolver 함수**: 서버 개발자가 작성한 각 필드에 대응하는 resolver 함수로 각 필드의 데이터를 조회할 수 있다.

7. **Schema 유효성 검사**: GraphQL 라이브러리가 조회 대상 schema가 유효한지 검사한다.



###  GraphQL 과 REST API의 차이점

**REST API:**
- **다양한 Endpoint**: REST API는 URL, METHOD 등을 조합하여 다양한 Endpoint를 생성합니다. 각 Endpoint는 특정 데이터나 작업을 수행하도록 설계되어 있습니다.
- **SQL 쿼리**: 각 Endpoint는 특정 SQL 쿼리와 연결되어 있으며, 데이터 요청 시 다양한 SQL 쿼리를 사용합니다.

**GraphQL:**
- **단일 Endpoint**: GraphQL은 단 하나의 Endpoint만을 사용하여 모든 데이터 요청을 처리합니다. 클라이언트는 단일 Endpoint를 통해 다양한 데이터 요청을 수행할 수 있습니다.
- **쿼리 조합**: GraphQL API에서는 데이터의 종류와 형태를 쿼리 조합을 통해 결정합니다. 클라이언트는 필요한 데이터만을 명확히 요청할 수 있으며, 데이터 요청은 GraphQL 쿼리의 형태로 정의됩니다.
- **쿼리와 스키마**: REST API와 달리, GraphQL API는 GraphQL 스키마의 타입에 따라 데이터베이스 SQL 쿼리가 달라집니다. 이는 GraphQL이 보다 유연하고 세밀한 데이터 요청을 가능하게 합니다.


![image](https://github.com/user-attachments/assets/5b655d60-52a7-48f4-b3ab-82e11654688b)



![image](https://github.com/user-attachments/assets/d6532c3f-30c3-49d7-8358-903f20fbf768)





# • GraphQL Structure

### 1. 쿼리 (Query)
**정의**: 데이터를 요청하는 기능이다. 클라이언트가 서버에서 어떤 데이터를 가져오고 싶은지를 정의한다.

**용도**: 데이터를 읽어오는 데 사용된다. 예를 들어, 사용자 정보나 상품 목록을 가져올 때 쿼리를 사용한다.

**예시**:
```graphql
{
  book(id: "1") {
    title
    author
  }
}
```
이 쿼리는 `id`가 "1"인 책의 `title`과 `author`를 요청한다.

**응답 예시**:
```json
{
  "data": {
    "book": {
      "title": "The Great Gatsby",
      "author": "F. Scott Fitzgerald"
    }
  }
}
```
응답은 요청한 데이터, 즉 책의 제목과 저자를 포함한다.

### 2. 뮤테이션 (Mutation)
**정의**: 데이터를 수정하는 기능이다. 클라이언트가 서버에 데이터를 생성, 업데이트, 삭제하는 작업을 요청한다.

**용도**: 데이터의 상태를 변경하는 데 사용된다. 예를 들어, 새 사용자 등록이나 기존 사용자 정보 업데이트 시 뮤테이션을 사용한다.

**예시**:
```graphql
mutation {
  addBook(input: { title: "1984", author: "George Orwell" }) {
    title
    author
  }
}
```
이 뮤테이션은 새로운 책을 추가하고, 추가된 책의 `title`과 `author`를 반환한다.

**응답 예시**:
```json
{
  "data": {
    "addBook": {
      "title": "1984",
      "author": "George Orwell"
    }
  }
}
```
응답은 새로 추가된 책의 제목과 저자를 포함한다.

### 3. 스키마 (Schema)
**정의**: 데이터의 구조와 관계를 정의하는 것이다. GraphQL API에서 사용할 수 있는 타입과 필드를 정의한다.

**용도**: GraphQL 서버가 지원하는 데이터의 구조를 명확히 하고, 쿼리와 뮤테이션이 어떤 데이터를 처리할 수 있는지 설명한다.

**예시**:
```graphql
type Book {
  title: String!
  author: String!
}

type Query {
  book(id: ID!): Book
}

type Mutation {
  addBook(input: BookInput!): Book
}

input BookInput {
  title: String!
  author: String!
}
```
여기서 `Book` 타입은 책의 `title`과 `author`를 정의한다. `Query` 타입은 `book` 쿼리를 정의하고, `Mutation` 타입은 `addBook` 뮤테이션을 정의한다. `BookInput`은 책 추가 시 필요한 입력 데이터를 정의한다.

### 4. 리졸버 (Resolver)
**정의**: 쿼리와 뮤테이션의 각 필드를 처리하는 함수이다. 실제 데이터를 가져오는 작업을 수행한다.

**용도**: 요청된 데이터를 실제로 처리하고 반환한다. 데이터베이스에서 정보를 조회하거나 외부 API와 통신할 때 사용된다.

**예시**:
```javascript
const resolvers = {
  Query: {
    book: async (parent, { id }, context, info) => {
      // 데이터베이스에서 책을 조회
      const book = await database.findBookById(id);
      return book;
    },
  },
  Mutation: {
    addBook: async (parent, { input }, context, info) => {
      // 데이터베이스에 책을 추가
      const newBook = await database.addBook(input);
      return newBook;
    },
  },
};
```
여기서 `book` 리졸버는 `id`에 해당하는 책을 데이터베이스에서 조회하고, `addBook` 리졸버는 새로운 책을 데이터베이스에 추가한다.

### 5. 인트로스펙션 (Introspection)
**정의**: 서버에서 정의된 스키마 정보를 클라이언트에 제공하는 기능이다.

**용도**: 클라이언트가 서버의 스키마를 실시간으로 조회하고 쿼리를 작성하는 데 도움을 준다.

**예시**:
```graphql
{
  __schema {
    types {
      name
    }
  }
}
```
이 쿼리는 서버에서 정의된 모든 타입의 이름을 반환한다. 클라이언트는 이 정보를 사용하여 서버의 스키마를 이해하고 쿼리를 작성할 수 있다.







