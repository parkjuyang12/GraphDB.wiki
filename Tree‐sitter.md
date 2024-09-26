
![image](https://github.com/user-attachments/assets/c4f03794-1d1f-41a5-a2f6-80d571f55239)



## 목차
1. [효율적인 파싱](#1-효율적인-파싱)

2. [다양한 언어 지원](#2-다양한-언어-지원)

3. [ANTLR4 VS Tree-sitter 문법 구조](#3-antlrvstree-sitter-문법-구조)

---

## 1. 효율적인 파싱

Tree-sitter는 효율적인 파싱을 지원하며, 이는 주로 두 가지 주요 기능에 기반하고 있다.

### 1.1. Incremental Parsing

Incremental Parsing은 코드가 변경될 때 전체 코드를 다시 파싱할 필요 없이 변경된 부분만을 업데이트하는 기술이다. 이로 인해 성능이 크게 향상되며, 특히 대형 코드베이스에서 매우 유용하다. 예를 들어, JavaScript 코드를 다음과 같이 작성했다고 가정할 수 있다.

```javascript
let x = 10;
let y = 20;
console.log(x + y);
```

이 코드를 파싱하면 구문 트리가 생성되며, 이 과정에서 코드의 각 구성 요소가 트리 구조로 표현된다. 이후 `y`의 값을 30으로 변경하면, Tree-sitter는 전체 코드를 다시 파싱하는 대신 변경된 부분만 업데이트하여 새로운 구문 트리를 생성한다. 이렇게 함으로써 속도가 빨라지고, 실시간으로 반영되는 코드 분석이 가능해진다.

### 1.2. 구문 트리

구문 트리는 코드의 구조를 나무처럼 표현하는 데이터 구조로, 각 노드는 코드의 특정 구성 요소를 나타낸다. 이를 통해 개발자는 코드의 구조적 분석을 쉽게 수행할 수 있다. 예를 들어, 위의 원래 코드로부터 파싱된 구문 트리는 다음과 같은 형태로 나타날 수 있다.

```
(program
  (variable_declaration
    (let)
    (identifier) 
    (number))
  (variable_declaration
    (let)
    (identifier)
    (number))
  (expression_statement
    (call_expression
      (identifier)
      (binary_expression
        (identifier)
        (identifier))))
)
```

이 구문 트리를 활용하면 특정 변수의 선언이나 함수 호출을 쉽게 찾을 수 있으며, 이를 통해 코드 분석 및 편집 도구에서 보다 효과적인 기능을 구현할 수 있다.

---

## 2. 다양한 언어 지원

Tree-sitter는 다양한 프로그래밍 언어를 지원하며, 새로운 언어의 문법을 쉽게 추가할 수 있는 구조를 갖추고 있다. 이를 통해 개발자들은 여러 언어를 위한 코드 분석 도구를 신속하게 개발할 수 있다.

### 2.1. 언어 지원 방식

Tree-sitter는 각 언어의 문법을 `.grammar.js` 파일로 정의한다. 이 파일에는 언어의 토큰과 구문 규칙이 포함되며, Tree-sitter는 이러한 문법 파일을 기반으로 파서를 생성한다. 예를 들어, C 언어의 문법 정의는 다음과 같다:

```javascript
module.exports = grammar({
  name: 'c',

  rules: {
    program: $ => repeat($.statement),
    statement: $ => choice($.expression_statement, $.declaration),
    expression_statement: $ => seq($.expression, ';'),
    declaration: $ => seq($.type, $.identifier, ';'),
    expression: $ => $.identifier,
    identifier: $ => /[a-zA-Z_][a-zA-Z0-9_]*/,
    type: $ => choice('int', 'float', 'void'),
  }
});
```

이 코드에서 `program`은 여러 `statement`를 포함하는 구조를 나타내며, 각각의 `statement`는 표현문이나 변수 선언으로 구성된다. Tree-sitter는 이러한 문법을 간결하게 표현할 수 있도록 설계되어 있다.

### 2.2. ANTLR4와의 비교

ANTLR4(Another Tool for Language Recognition) 역시 여러 프로그래밍 언어를 지원하는 구문 분석기 생성기다. 그러나 Tree-sitter와 ANTLR4 간에는 몇 가지 중요한 차이점이 있다.

- **문법 정의 방식**: 
  - **Tree-sitter**는 간결하고 직관적인 문법 정의 언어를 사용하여 새로운 언어의 문법을 쉽게 추가할 수 있다. 예를 들어, C 언어의 문법 정의에서는 `rules`를 사용하여 각 규칙을 직관적으로 나열할 수 있다. 이러한 방식은 언어의 구조를 이해하는 데 도움이 된다.
  
  - **ANTLR4**는 `.g4` 파일 형식을 사용하여 문법을 정의하며, 메타 문법 언어를 채택하고 있다. 다음은 ANTLR4로 작성한 C 언어 문법의 예시다:

    ```antlr
    grammar C;

    program: statement+ ;
    statement: expression_statement | declaration ;
    expression_statement: expression ';' ;
    declaration: type ID ';' ;
    expression: ID ;
    ID: [a-zA-Z_] [a-zA-Z_0-9]* ;
    WS: [ \t\r\n]+ -> skip ;
    ```

    ANTLR4에서는 규칙이 보다 복잡하게 느껴질 수 있으며, 각 규칙을 정의할 때 추가적인 문법 요소를 고려해야 한다. 특히 `WS`와 같은 공백 무시 규칙을 따로 정의해야 하는 점이 번거로울 수 있다.

- **Incremental Parsing 지원**: 
  - **Tree-sitter**는 코드가 변경될 때 전체 코드를 다시 파싱할 필요 없이 변경된 부분만 업데이트할 수 있는 기능을 제공한다. 이로 인해 코드 편집기에서 실시간으로 피드백을 제공할 수 있다.
  
  - 반면, **ANTLR4**는 전체 코드를 다시 파싱해야 하므로, 대형 프로젝트에서 성능이 저하될 수 있다. 대량의 코드가 수정되면 다시 전체를 파싱하는 과정이 필요하다.

- **구문 트리 표현**: 
  - **Tree-sitter**는 구문 트리를 트리 구조로 표현하며, 각 노드가 코드의 구성 요소를 명확하게 나타낸다. 예를 들어, 다음은 JavaScript 코드로부터 생성된 구문 트리의 모습이다:

    ```
    (program
      (variable_declaration
        (let)
        (identifier)
        (number))
      (expression_statement
        (call_expression
          (identifier)
          (binary_expression
            (identifier)
            (identifier))))
    )
    ```

    이 구조는 코드의 계층적 관계를 잘 나타내 주며, 각 요소 간의 관계를 시각적으로 쉽게 파악할 수 있도록 돕는다.

  - **ANTLR4**에서도 구문 트리를 생성하지만, 출력 형식이 상대적으로 복잡하고 Java 객체로 표현되므로 추가적인 코드가 필요하다. 각 노드를 탐색할 때도 더 많은 프로그래밍이 필요할 수 있다.

---

## 3. ANTLR4 VS Tree-sitter 문법 구조

### 3.1. 문법 정의 구조

**Tree-sitter**는 모든 규칙이 하나의 문법 파일 내에 포함되어 있어, 규칙을 중첩해서 사용할 수 있다. 각 규칙은 다른 규칙을 참조할 수 있으므로, 코드의 간결함과 가독성이 높아지는 특징이 있다.

**ANTLR4**는 렉서와 파서를 별도로 정의해야 하며, 각 규칙은 독립적으로 명확히 작성된다. 이 구조는 복잡한 문법을 처리할 때 강력한 유연성을 제공한다.

### 3.2. 규칙 참조 방식

| 특성                   | Tree-sitter                                   | ANTLR4                                   |
|----------------------|---------------------------------------------|-----------------------------------------|
| **규칙 참조**         | 규칙이 다른 규칙을 자유롭게 참조할 수 있다.     | 각 규칙이 독립적으로 정의되며, 렉서에서 정의된 토큰을 파서에서 사용해야 한다. |

### 3.3. 가독성

| 특성                   | Tree-sitter                                   | ANTLR4                                   |
|----------------------|---------------------------------------------|-----------------------------------------|
| **가독성**            | 모든 규칙이 하나의 문법

 파일 내에 포함되어 있어 전체 구조를 한눈에 파악하기 쉽다. | 렉서와 파서가 분리되어 있어 각각의 역할이 명확하지만, 두 파일을 관리해야 하므로 가독성이 떨어질 수 있다. |

### 3.4. 공백 처리

| 특성                   | Tree-sitter                                   | ANTLR4                                   |
|----------------------|---------------------------------------------|-----------------------------------------|
| **공백 처리**         | 공백 처리가 자동으로 이루어지므로 별도의 공백 규칙을 정의할 필요가 없다. | 공백을 처리하기 위해 별도의 규칙을 정의해야 하며, 이로 인해 코드가 다소 복잡해질 수 있다. |

### 3.5. 코드 예시

#### Tree-sitter

```javascript
module.exports = grammar({
  name: 'language_name',

  rules: {
    program: $ => repeat($.statement),
    statement: $ => choice($.expression_statement, $.declaration),
    expression_statement: $ => seq($.expression, ';'),
    declaration: $ => seq($.type, $.identifier, '=', $.expression, ';'),
    expression: $ => choice($.identifier, $.number),
    identifier: $ => /[a-zA-Z_][a-zA-Z0-9_]*/,
    number: $ => /\d+/,
    type: $ => choice('int', 'float', 'void'),
  }
});
```

#### ANTLR4

```antlr
// Lexer rules
ID: [a-zA-Z_][a-zA-Z0-9_]* ;
NUMBER: [0-9]+ ;
WS: [ \t\r\n]+ -> skip ;

// Parser rules
program: statement+ ;
statement: expression_statement | declaration ;
expression_statement: expression ';' ;
declaration: type ID '=' expression ';' ;
expression: ID | NUMBER ;
type: 'int' | 'float' | 'void' ;
```

---
## 저작권 및 라이센스

**작성자**: DataStreams 소속 박주양
**무단복사 금지**: 이 문서는 DataStreams 소속 유급으로 작성하였으며, 무단 복제 및 배포를 금지합니다. 