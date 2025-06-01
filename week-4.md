5/26일 과제
두 직선에 교점 찾기


#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <stdlib.h>


double* AllocDouble() 
{
    return (double*)malloc(sizeof(double));
}


void FreeDouble(double* p) 
{
    free(p);
}


void PrintPoint(double* x, double* y) 
{
    printf("교점 위치입니다: (%.2f, %.2f)\n", *x, *y);
}


int Scanf_code(double* a, double* b) 
{
    return scanf("%lf %lf", a, b);
}

int main() 
{
    int a = 1;

    while (a) 
    {
        double* a1 = AllocDouble();
        double* b1 = AllocDouble();
        double* a2 = AllocDouble();
        double* b2 = AllocDouble();
        double* x = AllocDouble();
        double* y = AllocDouble();

        printf("[두 직선하여 주세요] y = a1*x + b1 과 y = a2*x + b2\n");

        printf("a1 b1 입력해 주세요 : ");
        if (Scanf_code(a1, b1) != 2) {
            FreeDouble(a1); 
            FreeDouble(b1); 
            FreeDouble(a2); 
            FreeDouble(b2); 
            FreeDouble(x); 
            FreeDouble(y);
        }

        printf("a2 b2 입력하여 주세요 : ");
        if (Scanf_code(a2, b2) != 2) 
        {
            FreeDouble(a1); 
            FreeDouble(b1);
            FreeDouble(a2); 
            FreeDouble(b2); 
            FreeDouble(x); 
            FreeDouble(y);
        }

        if (*a1 == *a2) {
            if (*b1 == *b2) {
                printf("두 직선은 일치합니다. 모든 점에서 만납니다");
            }
            else {
                printf("두 직선은 평행합니다. 교점이 없습니다.");
            }
        }
        else {
            *x = (*b2 - *b1) / (*a1 - *a2);
            *y = (*a1) * (*x) + (*b1);
            PrintPoint(x, y);
        }

        
        FreeDouble(a1);
        FreeDouble(b1);
        FreeDouble(a2);
        FreeDouble(b2);
        FreeDouble(x); 
        FreeDouble(y);

        a = 0;
    }

    printf("프로그램을 종료합니다.");
}
