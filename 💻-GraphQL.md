<img src="https://github.com/user-attachments/assets/3d1c14c8-4ff2-4b65-a6b7-a28642d9e417" alt="image" width="800" height="500"/>

1. [What Is GraphQL?](#what-is-graphql)
2. [Comparing GraphQL with REST API](#comparing-graphql-with-rest-api)
3. [GraphQL Structure](#graphql-structure)
4. [How to Use GraphQL](#how-to-use-graphql)


# What Is GraphQL?

GraphQL은 모든 데이터가 그래프 형태로 연결되어 있다고 보며 , server api를 통해 정보를 주고받기 위해 사용하는 데이터 쿼리 언어이다.웹 클라이언트가 서버로부터 데이터를 효율적으로 요청하고 받아오기 위해 설계된 쿼리 언어이다. GraphQL은 SQL과 유사한 쿼리 언어지만, SQL은 데이터베이스에서 데이터를 효율적으로 가져오는 것을 목적으로 하는 반면, GraphQL은 클라이언트가 필요한 데이터를 서버에서 정확하게 요청할 수 있도록 설계되었다.

# Comparing GraphQL with REST API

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

- **플랫폼 독립성**: GraphQL 쿼리는 특정 데이터베이스나 플랫폼에 종속되지 않는다. HTTP POST 메서드, 웹소켓, TCP/UDP 등 다양한 네트워크 방식으로 송수신할 수 있다.

- **데이터 요청의 정확성**: 클라이언트가 필요한 데이터만 정확하게 요청할 수 있도록 도와준다.

- **진화 가능한 API**: GraphQL은 시간이 지남에 따라 API를 쉽게 진화시킬 수 있도록 설계되어 있다.

- **강력한 개발자 도구**: 강력한 개발자 도구를 지원하여 효율적인 개발을 가능하게 한다.

GraphQL은 모든 데이터가 그래프 형태로 연결되어 있다고 보고, 서버 API를 통해 정보를 주고받기 위해 사용되는 데이터 쿼리 언어이다.

![image](https://github.com/user-attachments/assets/d6532c3f-30c3-49d7-8358-903f20fbf768)



