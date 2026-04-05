# 섹션 E - 이진 트리 문제 (한글 번역)

원문: `Binary Trees Questions.pdf`  
비고: PDF 추출 과정에서 도식/일부 줄바꿈이 깨진 부분이 있어, 문제의 공식 요구사항과 예시 중심으로 번역했습니다.

---

## 공지

- 각 문제의 프로그램 템플릿은 APAS 시스템에서 제공됩니다.
- 함수를 구현할 때 반드시 제공된 템플릿을 사용해야 합니다.
- 섹션 E에서는 아래 문제 중 지정된 1개를 풉니다.

---

## 1) `identical`

두 이진 트리 `tree1`, `tree2`가 **구조적으로 동일한지** 재귀적으로 판별하는 함수 `identical()`를 작성하시오.

- 동일하면 `1`, 아니면 `0` 반환
- 구조적 동일 조건:
  - 둘 다 비어 있거나
  - 둘 다 비어 있지 않고, 같은 위치의 노드 값이 같으며 좌/우 서브트리 구조도 동일

함수 원형:

```c
int identical(BTNode *tree1, BTNode *tree2);
```

---

## 2) `maxHeight`

이진 트리 루트 포인터를 받아, 루트에서 가장 먼 리프까지의 **최대 링크 수(높이)**를 반환하는 함수 `maxHeight()`를 작성하시오.

- 노드의 높이 = 해당 노드에서 가장 깊은 리프까지의 링크 수
- 힌트: 빈 트리의 높이는 `-1`

함수 원형:

```c
int maxHeight(BTNode *root);
```

예시:

- 트리 `(1, 2, 3, 4, 5, 6, 7)`의 최대 높이 = `2`

---

## 3) `countOneChildNodes`

루트 포인터를 받아, **자식이 정확히 1개인 노드 수**를 반환하는 함수 `countOneChildNodes()`를 작성하시오.

함수 원형:

```c
int countOneChildNodes(BTNode *root);
```

예시:

- 특정 예시 트리에서 자식이 1개인 노드 수 = `2`

---

## 4) `sumOfOddNodes`

정수 이진 트리에서 **홀수 값 노드들의 합**을 재귀적으로 계산해 반환하는 함수 `sumOfOddNodes()`를 작성하시오.

함수 원형:

```c
int sumOfOddNodes(BTNode *root);
```

예시:

- 트리 `(11, 40, 35, 50, 80, 60, 85)`의 홀수 합 = `131`

---

## 5) `mirrorTree`

기존 이진 트리를 **좌우 대칭(미러)** 구조로 바꾸는 재귀 함수 `mirrorTree()`를 작성하시오.

- 중간/임시 트리를 새로 만들지 말 것
- 주어진 트리 자체를 직접 수정(in-place)

함수 원형:

```c
void mirrorTree(BTNode *node);
```

예시:

- tree1 `(5, 6, 4, 3, 2, 1)` -> mirror tree2 `(1, 2, 3, 4, 6, 5)`

---

## 6) `printSmallerValues`

루트 포인터와 정수 `m`을 받아, 트리에 저장된 값 중 **`m`보다 작은 값들**을 출력하는 함수 `printSmallerValues()`를 작성하시오.

함수 원형:

```c
void printSmallerValues(BTNode *node, int m);
```

예시:

- 트리 `(25, 30, 65, 50, 10, 60, 75)`에서 `m = 55`
- 출력 값: `50 30 25 10`

---

## 7) `smallestValue`

주어진 트리에서 **가장 작은 값**을 반환하는 함수 `smallestValue()`를 작성하시오.

함수 원형:

```c
int smallestValue(BTNode *node);
```

예시:

- 트리 `(25, 30, 65, 50, 10, 60, 75)`의 최소값 = `10`

---

## 8) `hasGreatGrandchild`

적어도 한 명의 **증손자(great-grandchild)**를 가진 모든 노드의 값을 출력하는 재귀 함수 `hasGreatGrandchild()`를 작성하시오.

함수 원형:

```c
int hasGreatGrandchild(BTNode *node);
```

예시:

- 트리 `(25, 30, 20, 65, 50, 10, 60, 75, 15)`에서 조건을 만족하는 노드 출력: `50`

---

## 구현 시 공통 주의사항

- 함수 시그니처(원형)를 변경하지 마세요.
- 재귀 문제는 기저 조건(`node == NULL`)을 먼저 처리해야 안전합니다.
- 포인터 조작 문제(`mirrorTree`)는 좌/우 자식 교환 순서와 NULL 체크를 주의하세요.
