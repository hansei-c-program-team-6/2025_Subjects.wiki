# 컴파일러와 인터프리터

<html>
<body>
<!--StartFragment--><html><head></head><body><p>**컴파일러(Compiler)**와 **인터프리터(Interpreter)**는 모두 프로그래밍 언어를 컴퓨터가 실행할 수 있는 기계어로 변환하는 도구이지만, 그 방식과 동작 원리에 차이가 있어요. 두 가지의 주요 차이를 아래와 같이 설명할 수 있습니다:</p>
<h3>1. <strong>동작 방식</strong></h3>
<ul>
<li>
<p><strong>컴파일러(Compiler)</strong>:<br>
컴파일러는 전체 프로그램을 한 번에 <strong>소스 코드</strong>에서 <strong>기계어</strong>로 변환합니다. 이 과정은 프로그램 실행 전에 <strong>미리 한 번에 완료</strong>되며, 실행 파일이 생성됩니다.<br>
<strong>예시</strong>: C, C++, Java (바이트코드로 컴파일된 후 JVM에서 실행)</p>
</li>
<li>
<p><strong>인터프리터(Interpreter)</strong>:<br>
인터프리터는 프로그램을 <strong>한 줄씩</strong> 읽어가며 <strong>즉시 실행</strong>합니다. 소스 코드가 실행될 때마다 그때그때 변환되기 때문에 실행 전 별도의 파일을 생성하지 않습니다.<br>
<strong>예시</strong>: Python, JavaScript, Ruby</p>
</li>
</ul>
<h3>2. <strong>실행 속도</strong></h3>
<ul>
<li>
<p><strong>컴파일러</strong>:<br>
컴파일러는 소스 코드를 한번에 모두 기계어로 변환하기 때문에 <strong>한 번 컴파일된 후에는 빠르게 실행</strong>됩니다. 즉, 컴파일 과정은 시간이 걸리지만, 실행 자체는 빠릅니다.</p>
</li>
<li>
<p><strong>인터프리터</strong>:<br>
인터프리터는 소스 코드를 한 줄씩 읽고 실행하기 때문에 <strong>실행 속도가 비교적 느리</strong>며, 실행하는 동안 계속적으로 변환을 진행해야 합니다.</p>
</li>
</ul>
<h3>3. <strong>에러 처리</strong></h3>
<ul>
<li>
<p><strong>컴파일러</strong>:<br>
컴파일러는 프로그램의 <strong>전체 소스 코드</strong>를 분석하여 <strong>모든 오류를 한번에</strong> 찾아냅니다. 따라서 <strong>컴파일이 완료되기 전까지는 실행을 시작할 수 없</strong>습니다.</p>
</li>
<li>
<p><strong>인터프리터</strong>:<br>
인터프리터는 프로그램을 한 줄씩 읽고 실행하므로 <strong>첫 번째 오류가 발생하면 그때 멈추고</strong> 오류를 출력합니다. 즉, <strong>하나의 오류를 처리한 후 다시 실행</strong>해야 합니다.</p>
</li>
</ul>
<h3>4. <strong>결과물</strong></h3>
<ul>
<li>
<p><strong>컴파일러</strong>:<br>
컴파일러는 **실행 파일(executable)**을 생성합니다. 이 실행 파일은 컴퓨터가 직접 실행할 수 있는 기계어로 작성되어 있기 때문에, 프로그램이 실행될 때는 소스 코드나 컴파일러가 필요하지 않습니다.</p>
</li>
<li>
<p><strong>인터프리터</strong>:<br>
인터프리터는 <strong>소스 코드를 직접 실행</strong>하므로 실행 파일을 생성하지 않으며, 프로그램을 실행할 때마다 인터프리터가 필요합니다.</p>
</li>
</ul>
<h3>5. <strong>디버깅 및 개발</strong></h3>
<ul>
<li>
<p><strong>컴파일러</strong>:<br>
컴파일러는 전체 코드를 한 번에 컴파일하기 때문에, 코드가 커질수록 <strong>디버깅</strong>이 복잡해질 수 있습니다. 모든 오류를 한 번에 찾아서 고쳐야 하기 때문에 개발 초기에 많은 시간이 걸릴 수 있습니다.</p>
</li>
<li>
<p><strong>인터프리터</strong>:<br>
인터프리터는 코드를 한 줄씩 실행하면서 오류를 찾아낼 수 있기 때문에, <strong>개발 및 디버깅이 빠르고 유연</strong>합니다. 에러가 발생한 위치에서 즉시 멈추고 수정할 수 있습니다.</p>
</li>
</ul>
<hr>
<h3>요약</h3>

구분 | 컴파일러(Compiler) | 인터프리터(Interpreter)
-- | -- | --
동작 방식 | 전체 코드 한 번에 컴파일 후 실행 | 한 줄씩 실행하면서 변환
실행 속도 | 빠름 (컴파일 후 실행) | 느림 (실행 중 변환)
에러 처리 | 모든 오류를 한 번에 찾음 | 첫 번째 오류에서 멈추고 수정 후 실행
결과물 | 실행 파일 생성 | 실행 파일 없이 소스 코드로 직접 실행
디버깅 | 에러를 한 번에 고쳐야 하므로 복잡 | 한 줄씩 실행하여 즉시 수정 가능


<hr>
<p><strong>컴파일러</strong>는 프로그램을 최적화하여 실행 성능이 빠른 반면, <strong>인터프리터</strong>는 개발 과정에서 더 유연하고 디버깅이 쉬운 장점이 있습니다. 각자의 장단점이 있기 때문에, 어떤 도구를 사용할지 선택은 <strong>프로그램의 목적</strong>이나 <strong>개발 환경</strong>에 따라 달라집니다.</p></body></html><!--EndFragment-->
</body>
</html>

-----------------------------------------------------------------------------------------------------------------------------------

# 사용자 정의 함수
**1. 1부터 n까지 합 구하기**
```
const char* check_sign(int n) {
    if (n > 0)
        return "양수입니다.";
    else if (n < 0)
        return "음수입니다.";
    else
        return "0입니다.";
}
```
**2. 숫자가 양수인지 음수인지 0인지 판별***
```
const char* check_sign(int n) {
    if (n > 0)
        return "양수입니다.";
    else if (n < 0)
        return "음수입니다.";
    else
        return "0입니다.";
}
```
**3. 구구단**
```
void gugudan(int n) {
    for (int i = 1; i <= 9; i++) {
        printf("%d x %d = %d\n", n, i, n * i);
    }
}
```
**4. 숫자를 입력 받고 3의 배수인지, 5의 배수인지, 둘 다 포함되는지 판단**
```
const char* check_multiple(int n) {
    if (n % 3 == 0 && n % 5 == 0)
        return "3과 5의 공배수";
    else if (n % 3 == 0)
        return "3의 배수";
    else if (n % 5 == 0)
        return "5의 배수";
    else
        return "해당 없음";
```
**5. 리스트에서 음수만 골라 반환**
```
int get_negatives(int* input, int size, int* output) {
    int count = 0;
    for (int i = 0; i < size; i++) {
        if (input[i] < 0) {
            output[count++] = input[i];
        }
    }
    return count; // 음수 개수 반환
}
```
**6. 주어진 숫자 리스트의 평균 계산**
```
double calculate_average(int* numbers, int size) {
    if (size == 0) return 0.0;
    
    int sum = 0;
    for (int i = 0; i < size; i++) {
        sum += numbers[i];
    }
    return (double)sum / size;
}
```
**7. 짝수인지 홀수인지 판단**
```
const char* even_or_odd(int n) {
    return (n % 2 == 0) ? "짝수" : "홀수";
}
```
**8. 소수 판별 함수**
```
int is_prime(int n) {
    if (n < 2) return 0;
    for (int i = 2; i * i <= n; i++) {
        if (n % i == 0) return 0;
    }
    return 1;
}
```
**9. 문자열에서 가장 긴 단어를 찾는 함수**
```
#include <string.h>

void longest_word(const char* text, char* result) {
    char temp[1000];
    strcpy(temp, text);

    char* token = strtok(temp, " ");
    int max_len = 0;

    while (token != NULL) {
        int len = strlen(token);
        if (len > max_len) {
            max_len = len;
            strcpy(result, token);
        }
        token = strtok(NULL, " ");
    }
}
```
**10. 두 수의 최소 공배수를 구하는 함수**
```
int gcd(int a, int b) {
    while (b != 0) {
        int tmp = a % b;
        a = b;
        b = tmp;
    }
    return a;
}

int lcm(int a, int b) {
    return (a * b) / gcd(a, b);
}
```