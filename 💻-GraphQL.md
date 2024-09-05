<img src="https://github.com/user-attachments/assets/3d1c14c8-4ff2-4b65-a6b7-a28642d9e417" alt="image" width="800" height="500"/>

1. [What Is GraphQL?](#what-is-graphql)
2. [Comparing GraphQL with REST API](#comparing-graphql-with-rest-api)
3. [GraphQL Structure](#graphql-structure)
4. [How to Use GraphQL](#how-to-use-graphql)


# • What Is GraphQL?

GraphQL은 모든 데이터가 그래프 형태로 연결되어 있다고 보며 , server api를 통해 정보를 주고받기 위해 사용하는 데이터 쿼리 언어이다.웹 클라이언트가 서버로부터 데이터를 효율적으로 요청하고 받아오기 위해 설계된 쿼리 언어이다. GraphQL은 SQL과 유사한 쿼리 언어지만, SQL은 데이터베이스에서 데이터를 효율적으로 가져오는 것을 목적으로 하는 반면, GraphQL은 클라이언트가 필요한 데이터를 서버에서 정확하게 요청할 수 있도록 설계되었다.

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


아래는 GraphQL과 REST API의 차이점을 강조하는 내용입니다:

---

### • GraphQL 과 REST API의 차이점

**REST API:**
- **다양한 Endpoint**: REST API는 URL, METHOD 등을 조합하여 다양한 Endpoint를 생성합니다. 각 Endpoint는 특정 데이터나 작업을 수행하도록 설계되어 있습니다.
- **SQL 쿼리**: 각 Endpoint는 특정 SQL 쿼리와 연결되어 있으며, 데이터 요청 시 다양한 SQL 쿼리를 사용합니다.

**GraphQL:**
- **단일 Endpoint**: GraphQL은 단 하나의 Endpoint만을 사용하여 모든 데이터 요청을 처리합니다. 클라이언트는 단일 Endpoint를 통해 다양한 데이터 요청을 수행할 수 있습니다.
- **쿼리 조합**: GraphQL API에서는 데이터의 종류와 형태를 쿼리 조합을 통해 결정합니다. 클라이언트는 필요한 데이터만을 명확히 요청할 수 있으며, 데이터 요청은 GraphQL 쿼리의 형태로 정의됩니다.
- **쿼리와 스키마**: REST API와 달리, GraphQL API는 GraphQL 스키마의 타입에 따라 데이터베이스 SQL 쿼리가 달라집니다. 이는 GraphQL이 보다 유연하고 세밀한 데이터 요청을 가능하게 합니다.

--- 

이 내용으로 문서를 업데이트하면 좋을 것 같습니다!

![image](https://github.com/user-attachments/assets/5b655d60-52a7-48f4-b3ab-82e11654688b)



![image](https://github.com/user-attachments/assets/d6532c3f-30c3-49d7-8358-903f20fbf768)



