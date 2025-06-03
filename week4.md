#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>

struct Point
{
    double x;
    double y;
};

struct Line {
    double a;
    double b;
};

void PrintPoint(Point p) {
    printf("교점 위치입니다: (%.2f, %.2f)\n", p.x, p.y);
}

int InputLine(Line* line) {
    return scanf("%lf %lf", &(line->a), &(line->b));
}

int main() {
    Line line1, line2;
    Point intersection;

    printf("[두 직선을 입력해주세요] y = a1*x + b1 과 y = a2*x + b2\n");

    printf("a1 b1 입력: ");
    if (InputLine(&line1) != 2) {
        printf("입력 오류\n");
        return 1;
    }

    printf("a2 b2 입력: ");
    if (InputLine(&line2) != 2) {
        printf("입력 오류\n");
        return 1;
    }

    if (line1.a == line2.a) {
        if (line1.b == line2.b) {
            printf("두 직선은 일치합니다. 모든 점에서 만납니다.\n");
        }
        else {
            printf("두 직선은 평행합니다. 교점이 없습니다.\n");
        }
    }
    else {
        intersection.x = (line2.b - line1.b) / (line1.a - line2.a);
        intersection.y = line1.a * intersection.x + line1.b;
        PrintPoint(intersection);
    }

    printf("프로그램을 종료합니다.\n");
    return 0;
}
정식으로는 수정본 2입니다. 2를 확인해 주십시오