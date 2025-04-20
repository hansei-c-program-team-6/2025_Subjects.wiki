# 🧠 C 언어 포인터, 메모리, 함수 전달 방식 정리

---

## ✅ 변수와 메모리 구조

```c
int n = 10;
n은 정수형 변수 (int)

정수형은 4바이트를 차지함

예를 들어 시작 주소가 0x12ff70이면, 메모리 구조는:

복사
편집
0x12ff70, 0x12ff71, 0x12ff72, 0x12ff73  → 값 10 저장
실제 값 (Value) : 10

주소 (Address) : 0x12ff70

✅ 주소와 포인터
표현	의미
%d	정수 출력 (n의 값)
%p	주소 출력 (&n, 포인터 변수 등)
&n	변수 n의 주소값
*&n	다시 n으로 돌아옴 (역참조 후 주소값 참조)
*p	포인터 p가 가리키는 주소의 실제 값
int* p	p는 정수형 포인터 → 정수의 주소를 저장함
int** pp	pp는 포인터의 포인터 → 포인터의 주소 저장
주소를 저장하는 이유:
→ 변수의 값을 언제든지 다시 참조(R) 하기 위해서

✅ 포인터의 관계도
이름	형식	설명
n	int	일반 정수 값
p	int*	정수형 주소를 담는 포인터 (&n)
pp	int**	정수형 포인터의 주소를 담는 포인터
✅ 포인터 연산
표현	의미
*(p + i)	배열처럼 포인터 접근 → p[i]와 같음
++*p	*p 값을 먼저 증가시킴
*p = *p + 1	위와 동일한 의미
*p++	포인터 p를 먼저 증가시키고, 이전 값을 참조함
* =	역참조하여 값을 대입
++, -- 는 우선순위가 높음 (3순위)

✅ NULL 포인터
c
복사
편집
int* p = NULL;
NULL은 아무 주소도 가리키지 않는 포인터

포인터 초기화에 사용됨

✅ 변수의 유효 범위 (Scope)
예: k, n이 존재할 때, 해당 변수를 사용할 수 있는 범위를 유효범위라고 함

변수는 읽기(Read)와 쓰기(Write)만 가능

✅ 함수 전달 방식
1. Call by Value
c
복사
편집
void func(int x);
값 자체를 복사해서 전달

함수 안에서 값을 바꿔도 원본은 그대로

2. Call by Pointer (Reference)
c
복사
편집
void func(int* px);
주소를 전달 → 원본 값을 변경 가능

포인터를 사용하면 함수 안에서 원본 수정 가능

✅ 매개변수 목적 분류
목적	설명	용어 예시
입력(R)	값을 함수에 전달만 함	In parameter (aa, bb)
출력(W)	함수에서 계산한 값을 돌려줌	Out parameter (rr)
R/W	읽고 수정 모두	In/Out parameter
📌 예:

c
복사
편집
void add(int aa, int bb, int* rr);  // aa, bb는 입력 / rr은 출력


💡 포인터 함수란?
포인터를 사용하여 데이터를 직접 참조하고 수정할 수 있는 함수입니다. 일반 변수처럼 데이터를 복사하는 것이 아니라, 메모리 주소를 이용해 직접 접근하는 방식이죠. 이를 활용하면 효율적인 메모리 관리가 가능하고 코드 실행 속도를 높일 수 있어요!

📌 간단한 포인터 함수 예제

1. 포인터를 이용해 값을 변경하는 함수
```
```
#include <stdio.h>

void changeValue(int *ptr) {
    *ptr = 100;  // 포인터를 통해 변수 값을 변경
}

int main() {
    int num = 10;
    printf("Before: %d\n", num);
    changeValue(&num);
    printf("After: %d\n", num);
    return 0;
}
```
2. 포인터를 이용한 배열 출력
```
#include <stdio.h>

void printArray(int *arr, int size) {
    for (int i = 0; i < size; i++) {
        printf("%d ", *(arr + i));  // 포인터를 이용한 배열 접근
    }
    printf("\n");
}

int main() {
    int numbers[] = {1, 2, 3, 4, 5};
    int size = sizeof(numbers) / sizeof(numbers[0]);
    
    printArray(numbers, size);
    return 0;
}
```
3. 포인터를 이용해 두 변수의 값을 교환하는 함수
```
#include <stdio.h>

void swap(int *a, int *b) {
    int temp = *a;
    *a = *b;
    *b = temp;
}

int main() {
    int x = 10, y = 20;
    printf("Before swap: x = %d, y = %d\n", x, y);
    swap(&x, &y);
    printf("After swap: x = %d, y = %d\n", x, y);
    return 0;
}
```
4. 포인터를 이용해 문자열 길이 계산
```
#include <stdio.h>

int stringLength(const char *str) {
    int length = 0;
    while (*str) {
        length++;
        str++;
    }
    return length;
}

int main() {
    char text[] = "Hello, world!";
    printf("String length: %d\n", stringLength(text));
    return 0;
}
```
5. 포인터를 이용해 배열 요소 합 구하기
```
#include <stdio.h>

int sumArray(int *arr, int size) {
    int sum = 0;
    for (int i = 0; i < size; i++) {
        sum += *(arr + i);
    }
    return sum;
}

int main() {
    int numbers[] = {1, 2, 3, 4, 5};
    int size = sizeof(numbers) / sizeof(numbers[0]);
    printf("Sum: %d\n", sumArray(numbers, size));
    return 0;
}
```
6.포인터를 이용한 배열 정렬
```
#include <stdio.h>

void sortArray(int *arr, int size) {
    for (int i = 0; i < size - 1; i++) {
        for (int j = i + 1; j < size; j++) {
            if (*(arr + i) > *(arr + j)) {
                int temp = *(arr + i);
                *(arr + i) = *(arr + j);
                *(arr + j) = temp;
            }
        }
    }
}

int main() {
    int arr[] = {5, 3, 8, 1, 2};
    int size = sizeof(arr) / sizeof(arr[0]);
    sortArray(arr, size);
    for (int i = 0; i < size; i++) {
        printf("%d ", arr[i]);
    }
    return 0;
}
```
7.포인터를 이용해 문자열 복사
```
#include <stdio.h>

void copyString(char *dest, const char *src) {
    while ((*dest++ = *src++));
}

int main() {
    char src[] = "Hello";
    char dest[20];
    copyString(dest, src);
    printf("Copied string: %s\n", dest);
    return 0;
}
```
8.연결 리스트에서 노드 출력
```
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    int data;
    struct Node* next;
} Node;

void printLinkedList(Node* head) {
    while (head) {
        printf("%d -> ", head->data);
        head = head->next;
    }
    printf("NULL\n");
}

int main() {
    Node* head = malloc(sizeof(Node));
    head->data = 1;
    head->next = malloc(sizeof(Node));
    head->next->data = 2;
    head->next->next = NULL;

    printLinkedList(head);

    free(head->next);
    free(head);

    return 0;
}
```
9.포인터를 이용해 특정 값 찾기
```
#include <stdio.h>

int findValue(int *arr, int size, int target) {
    for (int i = 0; i < size; i++) {
        if (*(arr + i) == target) {
            return i;
        }
    }
    return -1;
}

int main() {
    int arr[] = {3, 7, 2, 5, 8};
    int size = sizeof(arr) / sizeof(arr[0]);
    int target = 5;
    
    int index = findValue(arr, size, target);
    if (index != -1) {
        printf("Value %d found at index %d\n", target, index);
    } else {
        printf("Value not found\n");
    }
    return 0;
}
```
10.소수 확인
```
bool isPrime(int num) {
    if (num <= 1) return false;
    for (int i = 2; i <= num / 2; i++) {
        if (num % i == 0) return false;
    }
    return true;
}
```