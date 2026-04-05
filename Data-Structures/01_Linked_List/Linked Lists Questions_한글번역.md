# 섹션 A - 연결 리스트 문제 (한글 번역)

원문: `Linked Lists Questions.pdf`  
비고: PDF 추출 과정에서 일부 줄(메모/깨진 문자)은 의미가 불명확하여 제외하고, 문제 요구사항과 예시 입출력 중심으로 번역했습니다.

---

## 공지

- 각 문제의 프로그램 템플릿은 APAS 시스템에 제공됩니다.
- 반드시 해당 템플릿을 사용하여 함수를 구현해야 합니다.
- 섹션 A에서는 아래 연결 리스트 문제 중 지정된 문제를 풉니다.

---

## 1) `insertSortedLL`

정수 하나를 입력받아, **오름차순 정렬 상태**를 유지하도록 연결 리스트에 삽입하는 C 함수 `insertSortedLL()`를 작성하시오.

- 현재 리스트에 같은 정수가 이미 있으면 삽입하지 않아야 함
- 새 항목이 삽입된 인덱스를 반환해야 함
- 함수가 성공적으로 완료되지 못하면 `-1` 반환
- 입력 리스트는 빈 리스트이거나 이미 정렬된 리스트라고 가정

함수 원형:

```c
int insertSortedLL(LinkedList *ll, int item);
```

예시 1:

- 현재 리스트: `2, 3, 5, 7, 9`
- `insertSortedLL(..., 8)` 호출 후: `2, 3, 5, 7, 8, 9`
- 반환 인덱스: `4`

예시 2(중복):

- 현재 리스트: `5, 7, 9, 11, 15`
- `insertSortedLL(..., 7)` 호출 후: `5, 7, 9, 11, 15` (변화 없음)
- 반환값: `-1`

---

## 2) `alternateMergeLL`

두 번째 리스트의 노드를 첫 번째 리스트의 **교차 위치(번갈아 위치)**에 삽입하는 함수 `alternateMergeLL()`를 작성하시오.

- 첫 번째 리스트에 교차 위치가 있는 동안에만 두 번째 리스트 노드를 삽입

함수 원형:

```c
void alternateMergeLL(LinkedList *ll1, LinkedList *ll2);
```

예시 1:

- LinkedList1: `1, 2, 3`
- LinkedList2: `4, 5, 6, 7`
- 결과:
  - LinkedList1: `1, 4, 2, 5, 3, 6`
  - LinkedList2: `7`

예시 2:

- LinkedList1: `1, 5, 7, 3, 9, 11`
- LinkedList2: `6, 10, 2, 4`
- 결과:
  - LinkedList1: `1, 6, 5, 10, 7, 2, 3, 4, 9, 11`
  - LinkedList2: `empty`

---

## 3) `moveOddItemsToBackLL`

리스트의 **홀수 값들을 뒤쪽으로 이동**시키는 함수 `moveOddItemsToBackLL()`를 작성하시오.

함수 원형:

```c
void moveOddItemsToBackLL(LinkedList *ll);
```

예시:

- `2, 3, 4, 7, 15, 18` -> `2, 4, 18, 3, 7, 15`
- `2, 7, 18, 3, 4, 15` -> `2, 18, 4, 7, 3, 15`
- `1, 3, 5` -> `1, 3, 5`
- `2, 4, 6` -> `2, 4, 6`

---

## 4) `moveEvenItemsToBackLL`

리스트의 **짝수 값들을 뒤쪽으로 이동**시키는 함수 `moveEvenItemsToBackLL()`를 작성하시오.

함수 원형:

```c
void moveEvenItemsToBackLL(LinkedList *ll);
```

예시:

- `2, 3, 4, 7, 15, 18` -> `3, 7, 15, 2, 4, 18`
- `2, 7, 18, 3, 4, 15` -> `7, 3, 15, 2, 18, 4`
- `1, 3, 5` -> `1, 3, 5`
- `2, 4, 6` -> `2, 4, 6`

---

## 5) `frontBackSplitLL`

단일 연결 리스트를 앞/뒤 두 개의 서브리스트로 분할하는 함수 `frontBackSplitLL()`를 작성하시오.

- 원소 수가 홀수이면, 남는 1개는 앞(front) 리스트에 포함
- 함수는 `frontList`와 `backList`를 출력

함수 원형:

```c
void frontBackSplitLL(LinkedList *ll, LinkedList *resultFrontList, LinkedList *resultBackList);
```

예시:

- 입력: `2, 3, 5, 6, 7`
- 결과:
  - frontList: `2, 3, 5`
  - backList: `6, 7`

---

## 6) `moveMaxToFront`

정수 연결 리스트를 **최대 한 번 순회**하여, 가장 큰 값을 가진 노드를 리스트 맨 앞으로 이동시키는 함수 `moveMaxToFront()`를 작성하시오.

함수 원형:

```c
int moveMaxToFront(ListNode **ptrHead);
```

예시:

- 입력: `(30, 20, 40, 70, 50)`
- 결과: `(70, 30, 20, 40, 50)`

---

## 7) `recursiveReverse`

연결 리스트의 `next` 포인터와 `head` 포인터를 변경하여, 리스트를 **재귀적으로 역순**으로 바꾸는 함수 `recursiveReverse()`를 작성하시오.

함수 원형:

```c
void recursiveReverse(ListNode **ptrHead);
```

예시:

- 입력: `(1, 2, 3, 4, 5)`
- 결과: `(5, 4, 3, 2, 1)`

---

## 참고

- 원문 PDF에는 예시 입출력 세션(메뉴 선택/입력/출력)이 각 문제에 포함되어 있습니다.
- 구현 시에는 각 템플릿의 함수 시그니처를 변경하지 말고, 리스트 포인터 갱신(`head`, `next`)과 `size` 유지에 유의하세요.
