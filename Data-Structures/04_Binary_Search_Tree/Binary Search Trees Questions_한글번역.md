# 섹션 F - 이진 탐색 트리 문제 (한글 번역)

원문: `Binary Search Trees Questions.pdf`  
비고: PDF의 도식(그림) 배치가 일부 깨져 텍스트가 섞여 있어, 문제 요구사항과 함수 원형/예시 순회 결과를 중심으로 번역했습니다.

---

## 공지

- 각 문제의 프로그램 템플릿은 APAS 시스템에서 제공됩니다.
- 함수를 구현할 때 반드시 제공된 템플릿을 사용해야 합니다.
- 섹션 F에서는 아래 문제 중 지정된 1개를 풉니다.

---

## 1) `levelOrderIterative`

큐를 사용하여 이진 트리를 **레벨 순서(level-order)**로 순회 출력하는 반복 함수 `levelOrderIterative()`를 작성하시오.

- 루트 레벨부터 시작하여 레벨별로 출력
- 큐에 정수를 추가/제거할 때는 `enqueue()` / `dequeue()`만 사용
- 큐가 비어 있지 않다면 시작 전에 큐를 비울 것

함수 원형:

```c
void levelOrderIterative(BSTNode *root);
```

예시 결과:

- `20, 15, 50, 10, 18, 25, 80`

---

## 2) `inOrderIterative`

스택을 사용하여 이진 탐색 트리의 **중위 순회(in-order)**를 출력하는 반복 함수 `inOrderIterative()`를 작성하시오.

- 스택 조작은 `push()` / `pop()`만 사용
- 스택이 비어 있지 않다면 시작 전에 스택을 비울 것

함수 원형:

```c
void inOrderIterative(BSTNode *root);
```

예시 결과:

- `10, 15, 18, 20, 50`

---

## 3) `preOrderIterative`

스택을 사용하여 이진 탐색 트리의 **전위 순회(pre-order)**를 출력하는 반복 함수 `preOrderIterative()`를 작성하시오.

- 스택 조작은 `push()` / `pop()`만 사용
- 스택이 비어 있지 않다면 시작 전에 스택을 비울 것

함수 원형:

```c
void preOrderIterative(BSTNode *root);
```

예시 결과:

- `20, 15, 10, 18, 50, 25, 80`

---

## 4) `postOrderIterativeS1`

스택(1개)을 사용하여 이진 탐색 트리의 **후위 순회(post-order)**를 출력하는 반복 함수 `postOrderIterativeS1()`를 작성하시오.

- 스택 조작은 `push()` / `pop()`만 사용
- 스택이 비어 있지 않다면 시작 전에 스택을 비울 것

함수 원형:

```c
void postOrderIterativeS1(BSTNode *node);
```

예시 결과:

- `10, 18, 15, 25, 80, 50, 20`

---

## 5) `postOrderIterativeS2`

스택 2개를 사용하여 이진 탐색 트리의 **후위 순회(post-order)**를 출력하는 반복 함수 `postOrderIterativeS2()`를 작성하시오.

- 스택 조작은 `push()` / `pop()`만 사용
- 두 스택이 비어 있지 않다면 시작 전에 비울 것

함수 원형:

```c
void postOrderIterativeS2(BSTNode *root);
```

예시 결과:

- `10, 18, 15, 25, 80, 50, 20`

---

## 구현 시 공통 주의사항

- 함수 시그니처(원형)는 변경하지 마세요.
- 반복 순회 문제는 자료구조 초기화(스택/큐 비우기) 조건을 반드시 지키세요.
- 출력 순서가 정답 판정에 직접 영향이 있으므로, 좌/우 자식 처리 순서를 엄격히 맞추세요.
