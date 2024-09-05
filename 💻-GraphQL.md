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



### • GraphQL 과 REST API의 차이점

**REST API:**
- **다양한 Endpoint**: REST API는 URL, METHOD 등을 조합하여 다양한 Endpoint를 생성합니다. 각 Endpoint는 특정 데이터나 작업을 수행하도록 설계되어 있습니다.
- **SQL 쿼리**: 각 Endpoint는 특정 SQL 쿼리와 연결되어 있으며, 데이터 요청 시 다양한 SQL 쿼리를 사용합니다.

**GraphQL:**
- **단일 Endpoint**: GraphQL은 단 하나의 Endpoint만을 사용하여 모든 데이터 요청을 처리합니다. 클라이언트는 단일 Endpoint를 통해 다양한 데이터 요청을 수행할 수 있습니다.
- **쿼리 조합**: GraphQL API에서는 데이터의 종류와 형태를 쿼리 조합을 통해 결정합니다. 클라이언트는 필요한 데이터만을 명확히 요청할 수 있으며, 데이터 요청은 GraphQL 쿼리의 형태로 정의됩니다.
- **쿼리와 스키마**: REST API와 달리, GraphQL API는 GraphQL 스키마의 타입에 따라 데이터베이스 SQL 쿼리가 달라집니다. 이는 GraphQL이 보다 유연하고 세밀한 데이터 요청을 가능하게 합니다.


![image](https://github.com/user-attachments/assets/5b655d60-52a7-48f4-b3ab-82e11654688b)



![image](https://github.com/user-attachments/assets/d6532c3f-30c3-49d7-8358-903f20fbf768)

물론입니다. GraphQL의 리졸버와 인트로스펙션을 예시 코드와 함께 자세히 설명해드리겠습니다.

---

### GraphQL의 구조

#### 쿼리와 뮤테이션
쿼리와 뮤테이션은 GraphQL에서 데이터를 요청하거나 수정하는 두 가지 주요 기능이다. 쿼리는 데이터를 읽는 데 사용되며, 뮤테이션은 데이터를 변경하는 데 사용된다. 두 기능 모두 요청과 응답의 구조가 직관적이다.

**쿼리 예시:**
```graphql
{
  human(id: "1000") {
    name
    height
  }
}
```
**응답 예시:**
```json
{
  "data": {
    "human": {
      "name": "Luke Skywalker",
      "height": "1.72m"
    }
  }
}
```
이 예시에서 쿼리는 `human` 타입의 `name`과 `height` 필드를 요청하고, 응답은 요청한 필드의 값을 포함한다.

#### 스키마와 타입
GraphQL 스키마는 데이터의 구조를 정의한다. 이는 데이터베이스의 스키마와 유사하지만, C/C++의 헤더 파일 작성과 비슷하다.

**스키마 예시:**
```graphql
type Character {
  name: String!
  appearsIn: [Episode!]!
}
```
여기서 `Character`는 오브젝트 타입이며, `name`과 `appearsIn`은 필드이다. `String`은 문자열 타입을, `Episode`는 다른 타입을 의미하며, 느낌표(`!`)는 필수 값을 의미하고, 대괄호(`[ ]`)는 배열을 의미한다.

#### 리졸버
리졸버는 GraphQL 쿼리의 각 필드를 처리하는 함수이다. 데이터베이스 쿼리와 같은 실제 데이터를 가져오는 작업을 구현한다.

**리졸버 예시:**
```javascript
const resolvers = {
  Query: {
    paymentsByUser: async (parent, { userId }, context, info) => {
      const limit = await Limit.findOne({ where: { UserId: userId } });
      const payments = await Payment.findAll({ where: { LimitId: limit.id } });
      return payments;
    },
  },
  Payment: {
    limit: async (payment, args, context, info) => {
      return await Limit.findOne({ where: { id: payment.LimitId } });
    },
  },
};
```
이 예시에서 `paymentsByUser` 리졸버는 `userId`를 인자로 받아, 해당 사용자와 관련된 결제 정보를 반환한다. `limit` 리졸버는 `Payment` 타입의 `limit` 필드를 처리하여 관련된 제한 정보를 반환한다.

리졸버는 다음 네 가지 인자를 받는다:
1. `parent`: 부모 리졸버가 반환한 객체.
2. `args`: 쿼리에서 입력으로 제공된 인자.
3. `context`: 모든 리졸버에 전달되는 공통 데이터.
4. `info`: 쿼리의 필드 정보와 스키마 정보를 포함.

#### 인트로스펙션
GraphQL의 인트로스펙션 기능은 서버에서 정의된 스키마의 실시간 정보를 클라이언트에 제공한다. 이를 통해 클라이언트는 별도의 API 명세서 없이 서버의 스키마를 실시간으로 확인하고 쿼리를 작성할 수 있다.

**인트로스펙션 쿼리 예시:**
```graphql
{
  __schema {
    types {
      name
    }
  }
}
```
이 쿼리는 서버에서 정의된 모든 타입의 이름을 반환한다. `__schema`와 `types` 필드는 GraphQL의 인트로스펙션 시스템에서 제공하는 특별한 필드이다.

**인트로스펙션 IDE 예시:**
많은 GraphQL 서버 라이브러리(예: Apollo Server)에는 인트로스펙션을 위한 웹 IDE가 포함되어 있다. 이 도구를 사용하면, 서버의 스키마를 시각적으로 탐색하고 쿼리를 작성할 수 있다. 아래는 Apollo Server의 GraphQL Playground 예시 화면이다.

![Apollo Server GraphQL Playground](https://www.apollographql.com/docs/apollo-server/mocking/)

이 화면에서는 클라이언트가 실시간으로 쿼리를 작성하고, 서버의 스키마를 탐색할 수 있다.

#### GraphQL 라이브러리
GraphQL은 다양한 라이브러리를 통해 구현된다. 주요 라이브러리로는 Relay와 Apollo가 있다.

- **Relay**: Facebook이 개발한 GraphQL 클라이언트 라이브러리이다. 다만, 사용하기 다소 복잡할 수 있다.
- **Apollo**: 사용하기 쉬운 GraphQL 클라이언트 및 서버 라이브러리로, 개발자들 사이에서 널리 사용된다.




