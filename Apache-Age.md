![image](https://github.com/user-attachments/assets/7cddf02d-dae9-4c6d-9b55-f3d406329dae)
# Apache AGE Wiki

## 목차

1. [Apache AGE란 무엇인가?](#apache-age란-무엇인가)
2. [전통적인 데이터베이스와의 비교](#전통적인-데이터베이스와의-비교)
3. [Apache AGE 아키텍처](#apache-age-아키텍처)
4. [Apache AGE 사용 방법](#apache-age-사용-방법)
5. [Apache AGE와 다른 그래프 데이터베이스 비교](#apache-age와-다른-그래프-데이터베이스-비교)
6. [PostgreSQL에서 Apache AGE를 사용한 그래프 저장 방식](#postgresql에서-apache=age를-사용한-그래프-저장-방식)


---

## 1. [Apache AGE란 무엇인가?](#apache-age란-무엇인가)

Apache AGE는 **PostgreSQL**의 확장(extension)으로 개발된 오픈소스 그래프 데이터베이스이다. AGE는 "A Graph Extension"의 약자로, 관계형 데이터베이스인 PostgreSQL에 그래프 데이터베이스의 기능을 추가하여 복합적인 데이터 관계를 효율적으로 처리할 수 있도록 설계되었다. 주요 특징은 다음과 같다:

- **PostgreSQL 통합**: 기존의 PostgreSQL 데이터베이스에 그래프 기능을 추가하므로, 관계형 데이터와 그래프 데이터를 함께 사용할 수 있다.
- **Cypher 쿼리 언어 지원**: Neo4j에서 사용하는 Cypher 쿼리 언어를 지원하여, 그래프 데이터를 쉽게 조회하고 조작할 수 있다.
- **Edge에 속성 추가 가능**: 노드(node)와 엣지(edge) 모두에 속성을 부여할 수 있어, 데이터 모델링의 유연성이 높다.
- **Apache 2.0 라이선스**: Apache AGE는 Apache 2.0 라이선스를 따르며, 이는 상용 및 비상용 프로젝트에서 자유롭게 사용 가능하다.

## 2. [전통적인 데이터베이스와의 비교](#전통적인-데이터베이스와의-비교)

### 1. 데이터 모델

- **Apache AGE**:
  - **데이터 구조**: 노드와 엣지로 구성된 그래프 데이터 모델을 사용한다. 노드는 개체(entity)를, 엣지는 개체 간의 관계(relationship)를 나타낸다.
  - **장점**: 복잡한 관계를 자연스럽게 표현하고 탐색할 수 있다.

- **전통적인 관계형 데이터베이스**:
  - **데이터 구조**: 테이블, 행, 열로 구성된 관계형 모델을 사용한다.
  - **관계 표현**: 외래 키(foreign key)를 통해 테이블 간의 관계를 정의하며, JOIN 연산을 통해 데이터를 연결한다.

### 2. 데이터 쿼리

- **Apache AGE**:
  - **쿼리 언어**: SQL과 Cypher를 모두 지원하여, 관계형 데이터와 그래프 데이터를 통합적으로 질의할 수 있다.
  - **장점**: 복잡한 그래프 패턴 매칭과 경로 탐색을 효율적으로 수행할 수 있다.

- **전통적인 관계형 데이터베이스**:
  - **쿼리 언어**: SQL을 사용하여 데이터를 조회하고 조작한다.
  - **단점**: 복잡한 관계를 처리할 때 JOIN이 많이 필요하여 성능 저하와 쿼리 복잡도가 증가할 수 있다.

### 3. 확장성 및 성능

- **Apache AGE**:
  - **확장성**: PostgreSQL의 확장 기능을 활용하므로, 기존 시스템에 쉽게 통합할 수 있다.
  - **성능**: 그래프 데이터 처리를 위해 최적화되어 있어, 대용량 데이터에서도 높은 성능을 발휘한다.

- **전통적인 관계형 데이터베이스**:
  - **확장성**: 수평 확장이 어려울 수 있으며, 대규모 데이터 처리 시 제약이 있다.
  - **성능**: 복잡한 JOIN 연산이 많을 경우 성능 저하가 발생한다.

## 3. [Apache AGE 아키텍처](#apache-age-아키텍처)

### 1. **구성 요소**

- **PostgreSQL Core**: 기본적인 관계형 데이터베이스 기능을 제공한다.
- **Apache AGE Extension**: 그래프 데이터베이스 기능을 추가하는 확장 모듈이다.

### 2. **동작 원리**

Apache AGE는 PostgreSQL 내부에 그래프 데이터베이스 레이어를 추가하여, SQL과 그래프 쿼리를 동시에 실행할 수 있다.

- **그래프 생성 및 관리**: PostgreSQL에서 제공하는 기능을 통해 그래프를 생성하고 관리한다.
- **Cypher 쿼리 실행**: 그래프 데이터에 대한 쿼리는 Cypher 언어를 사용하여 실행된다.
- **데이터 저장**: 노드와 엣지의 정보는 PostgreSQL의 테이블에 저장된다.

### 3. **Edge에 속성 추가**

Apache AGE는 엣지에 속성을 직접 추가할 수 있어, 관계 자체에 대한 상세 정보를 저장하고 관리할 수 있다. 이는 Dgraph에서 엣지에 속성을 넣을 수 없어 중간 노드를 생성해야 하는 복잡성을 해결한다.

## 4. [Apache AGE 사용 방법](#apache-age-사용-방법)

### 1. **설치**

Apache AGE를 사용하기 위해서는 PostgreSQL 11 이상 버전이 필요하다.

```bash
# PostgreSQL 설치 및 시작
sudo apt-get install postgresql-11
sudo service postgresql start

# Apache AGE 소스 코드 클론 및 설치
git clone https://github.com/apache/age.git
cd age
make install

# PostgreSQL에 AGE 확장 등록
psql -U postgres -c "CREATE EXTENSION age;"
```

### 2. **그래프 생성**

```sql
-- 그래프 생성
SELECT * FROM create_graph('my_graph');
```

### 3. **노드 및 엣지 추가**

```sql
-- 노드 추가
SELECT * FROM cypher('my_graph', $$
  CREATE (n:Person {name: 'Alice', age: 30})
$$) AS (n agtype);

-- 엣지 추가 (Edge에 속성 포함)
SELECT * FROM cypher('my_graph', $$
  MATCH (a:Person {name: 'Alice'}), (b:Person {name: 'Bob'})
  CREATE (a)-[e:KNOWS {since: '2020-01-01'}]->(b)
$$) AS (e agtype);
```

### 4. **데이터 조회**

```sql
-- 노드와 엣지 조회
SELECT * FROM cypher('my_graph', $$
  MATCH (a:Person)-[e:KNOWS]->(b)
  RETURN a.name, e.since, b.name
$$) AS (a_name agtype, e_since agtype, b_name agtype);
```

## 5. [Apache AGE와 다른 그래프 데이터베이스 비교](#apache-age와-다른-그래프-데이터베이스-비교)

### 1. Apache AGE vs Dgraph

- **Edge 속성 지원**:
  - **Apache AGE**: 엣지에 속성을 직접 추가할 수 있어 관계에 대한 상세 정보를 저장할 수 있다.
  - **Dgraph**: 엣지에 속성을 넣을 수 없어 중간 노드를 생성해야 하며, 이는 데이터 모델을 복잡하게 만든다.

- **라이선스**:
  - **Apache AGE**: Apache 2.0 라이선스로, 상용 프로젝트에서도 자유롭게 사용 가능하다.
  - **Dgraph**: Dgraph Labs Community License (DCL)을 사용하며, 상용 사용 시 라이선스 조건을 확인해야 한다.

- **데이터베이스 통합**:
  - **Apache AGE**: PostgreSQL 기반으로, 기존의 관계형 데이터베이스와 통합하여 사용 가능하다.
  - **Dgraph**: 독립적인 그래프 데이터베이스로, 별도의 시스템으로 운영된다.

### 2. Apache AGE vs Neo4j

- **쿼리 언어**:
  - **Apache AGE**: Cypher 쿼리 언어를 지원하며, SQL과 함께 사용할 수 있다.
  - **Neo4j**: Cypher 쿼리 언어를 사용하지만, SQL은 지원하지 않는다.

- **라이선스**:
  - **Apache AGE**: Apache 2.0 라이선스로 완전한 오픈소스이다.
  - **Neo4j**: 커뮤니티 에디션은 GPL v3 라이선스이며, 엔터프라이즈 기능 사용 시 상용 라이선스가 필요하다.

- **데이터베이스 통합**:
  - **Apache AGE**: 관계형 데이터와 그래프 데이터를 하나의 데이터베이스에서 관리할 수 있다.
  - **Neo4j**: 그래프 데이터 전용 데이터베이스로, 관계형 데이터베이스와 별도로 운영된다.

---



## 6. [PostgreSQL에서 Apache AGE를 사용한 그래프 저장 방식](#postgresql에서-apache=age를-사용한-그래프-저장-방식)


Apache AGE로 그래프를 생성하면 PostgreSQL 내에서 네임스페이스가 생성된다. 이는 MySQL의 데이터베이스와 유사한 개념이다. 각 그래프는 네임스페이스 안에서 관리되며, 그래프의 정점(Vertex)과 에지(Edge)를 저장하는 부모 테이블들이 자동으로 생성된다.

#### 1. 그래프 생성
```sql
SELECT create_graph('new_graph');
```
이 쿼리로 `new_graph`라는 네임스페이스가 만들어지며, 그래프가 관리될 공간이 생성된다.

#### 2. 네임스페이스 확인
```sql
SELECT * FROM ag_catalog.ag_graph;
```
이 쿼리로 현재 생성된 모든 그래프를 조회할 수 있다.

| name      | namespace |
|-----------|-----------|
| new_graph | new_graph |

#### 3. 부모 테이블 생성
그래프를 생성하면 자동으로 두 개의 부모 테이블이 만들어진다. 하나는 정점을 저장하는 테이블(`_ag_label_vertex`), 다른 하나는 에지를 저장하는 테이블(`_ag_label_edge`)이다.

```sql
SELECT * FROM ag_catalog.ag_label;
```
| name             | graph  | id  | kind | relation                  | seq_name                |
|------------------|--------|-----|------|---------------------------|-------------------------|
| _ag_label_vertex | 68484  | 1   | v    | new_graph._ag_label_vertex | _ag_label_vertex_id_seq |
| _ag_label_edge   | 68484  | 2   | e    | new_graph._ag_label_edge   | _ag_label_edge_id_seq   |

#### 4. 정점 레이블 생성
```sql
SELECT create_vlabel('new_graph', 'Person');
```
이 쿼리로 `Person`이라는 새로운 정점 레이블이 생성된다.

| name             | graph   | id  | kind | relation           | seq_name         |
|------------------|---------|-----|------|--------------------|------------------|
| Person           | 68484   |  3  | v    | new_graph."Person"  | Person_id_seq     |

#### 5. 정점 및 에지 생성
Cypher 쿼리를 사용해 두 개의 정점과 하나의 에지를 생성할 수 있다.
```sql
SELECT * FROM cypher('new_graph', $$
CREATE (:Person {name: 'Daedalus'})-[:FATHER_OF]->(:Person {name: 'Icarus'})
$$) AS (a agtype);
```

생성된 정점과 에지 정보는 위에서 설명한 부모 테이블에 저장된다.

#### 6. 저장 구조 조회
```sql
SELECT * FROM ag_catalog.ag_label;
```
| name             | graph   | id  | kind | relation               | seq_name         |
|------------------|---------|-----|------|------------------------|------------------|
| _ag_label_vertex | 68484   | 1   | v    | new_graph._ag_label_vertex | _ag_label_vertex_id_seq |
| _ag_label_edge   | 68484   | 2   | e    | new_graph._ag_label_edge   | _ag_label_edge_id_seq   |
| Person           | 68484   | 3   | v    | new_graph."Person"      | Person_id_seq     |
| FATHER_OF        | 68484   | 4   | e    | new_graph."FATHER_OF"   | FATHER_OF_id_seq  |

이를 통해 그래프의 정점과 에지 레이블이 각각 어떻게 PostgreSQL에 저장되는지 확인할 수 있다.

## [7. Graph Visualization Tool for AGE](#graph-visualization-tool-for-age) 

**Apache AGE Viewer**는 Apache AGE를 위한 데이터 시각화 및 탐색 도구이다. 이 웹 기반 도구는 사용자가 복잡한 그래프 쿼리를 입력하고, 결과를 그래프와 테이블 형식으로 탐색할 수 있게 한다.

#### 주요 기능
- **데이터 시각화**: 다양한 그래프 알고리즘을 통해 데이터를 효과적으로 시각화하고 분석할 수 있다.
- **쿼리 입력**: 사용자는 복잡한 그래프 쿼리를 손쉽게 입력할 수 있으며, 그 결과를 직관적으로 탐색할 수 있다.
- **다양한 데이터베이스 지원**: 여러 관계형 데이터베이스를 지원하는 그래프 데이터 관리 플랫폼으로 발전 중이다.

#### 사용 예시
아래 GIF는 AGE Viewer의 사용 예시를 보여준다:
![AGE Visualization GIF](https://github.com/apache/age/blob/master/img/agce.gif)

#### 설치 및 사용
Apache AGE 설치 후, 이 도구를 활용하여 시각화 기능을 사용할 수 있다.
































## 저작권 및 라이센스

**작성자**: DataStreams 소속 박주양  
**무단복제 금지**: 이 문서는 DataStreams의 소속 유급으로 작성하였으며, 무단 복제 및 배포를 금지합니다.

---
