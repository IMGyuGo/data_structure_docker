# 섹션 C - 스택과 큐 문제 (한글 번역)

원문: `Stack and Queues Questions.pdf`  
비고: PDF 추출 과정에서 일부 깨진 메모 텍스트가 섞여 있어, 문제의 공식 요구사항과 예시를 중심으로 정리/번역했습니다.

---

## 공지

- 각 문제의 프로그램 템플릿은 APAS 시스템에서 제공됩니다.
- 함수를 구현할 때 반드시 제공된 템플릿을 사용해야 합니다.
- 섹션 C에서는 아래 문제 중 지정된 1개를 풉니다.

---

## 1) `createQueueFromLinkedList`

연결 리스트에 저장된 모든 정수를 순서대로 enqueue하여, 연결 리스트 기반 큐를 생성하는 함수 `createQueueFromLinkedList()`를 작성하시오.

- 연결 리스트 첫 노드부터 순서대로 큐에 삽입
- 큐가 비어 있지 않다면 시작 시 큐를 먼저 비울 것

함수 원형:

```c
void createQueueFromLinkedList(LinkedList *ll, Queue *q);
```

예시:

- 현재 연결 리스트: `1 2 3 4 5`
- 결과 큐: `1 2 3 4 5`

---

## 2) `createStackFromLinkedList`

연결 리스트에 저장된 모든 정수를 순서대로 push하여, 연결 리스트 기반 스택을 생성하는 함수 `createStackFromLinkedList()`를 작성하시오.

- 연결 리스트 첫 노드부터 순서대로 push
- 스택이 비어 있지 않다면 시작 시 스택을 먼저 비울 것

함수 원형:

```c
void createStackFromLinkedList(LinkedList *ll, Stack *stack);
```

예시:

- 현재 연결 리스트: `1 3 5 6 7`
- 결과 스택(Top이 앞): `7 6 5 3 1`

---

## 3) `isStackPairwiseConsecutive`

스택의 수들이 2개씩 묶였을 때 각각 **연속된 수(pairwise consecutive)**인지 검사하는 함수 `isStackPairwiseConsecutive()`를 작성하시오.

- 스택에서 추가/삭제 시 `push()`와 `pop()`만 사용
- 모든 쌍이 연속 수이면 참, 하나라도 아니면 거짓

함수 원형:

```c
int isStackPairwiseConsecutive(Stack *s);
```

예시:

- 스택: `16 15 11 10 5 4` -> pairwise consecutive
- 스택: `16 15 11 10 5 1` -> not pairwise consecutive
- 스택: `16 15 11 10 5`(홀수 개) -> not pairwise consecutive

---

## 4) `reverseQueue`

스택을 이용해 큐를 뒤집는 함수 `reverseQueue()`를 작성하시오.

- 스택 조작은 `push()/pop()`만 사용
- 큐 조작은 `enqueue()/dequeue()`만 사용
- 스택이 비어 있지 않다면 시작 시 먼저 비울 것

함수 원형:

```c
void reverseQueue(Queue *q);
```

예시:

- 큐: `(1, 2, 3, 4, 5)` -> `(5, 4, 3, 2, 1)`

---

## 5) `recursiveReverseQueue`

큐에 저장된 항목 순서를 **재귀적으로** 뒤집는 함수 `recursiveReverseQueue()`를 작성하시오.

함수 원형:

```c
void recursiveReverseQueue(Queue *q);
```

예시:

- 큐: `(1, 2, 3, 4, 5)` -> `(5, 4, 3, 2, 1)`

---

## 6) `removeUntilStack`

스택에서 선택한 값이 처음 나타날 때까지 위에서부터 pop하는 함수 `removeUntilStack()`를 작성하시오.

함수 원형:

```c
void removeUntilStack(Stack *s, int value);
```

예시 1(Top이 왼쪽):

- 스택: `(1, 2, 3, 4, 5, 6, 7)`
- `value = 4` 호출 후: `(4, 5, 6, 7)`

예시 2(Top이 왼쪽):

- 스택: `(10, 20, 15, 25, 5)`
- `value = 15` 호출 후: `(15, 25, 5)`

---

## 7) `balanced`

문자열이 `()[]{}` 문자들로 이루어졌을 때, 괄호식이 균형(balanced)인지 판별하는 함수 `balanced()`를 작성하시오.

함수 원형:

```c
int balanced(char *expression);
```

균형인 예:

- `()`
- `([])`
- `{[]()[]}`

균형이 아닌 예:

- `{{)]`
- `[({{)])`

입출력 예시에서는 문자열을 입력받아 `balanced!` 또는 `not balanced!`를 출력합니다.

---

## 구현 시 공통 주의사항

- 템플릿의 함수 시그니처(원형)를 변경하지 마세요.
- 스택/큐 문제에서는 요구된 연산 API(`push/pop`, `enqueue/dequeue`)만 사용 조건을 지키세요.
- 연결 리스트 기반 자료구조는 `head`, `tail`, `size` 갱신 누락이 가장 흔한 실수입니다.
