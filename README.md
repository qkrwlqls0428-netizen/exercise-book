# exercise-book

#include <stdio.h>

int main(void) {
	int a;
	a = 20;

	int b = 40;

	// 사칙연산, 숫자를 사용하지 않고
	// a,b(변수)의 값을 서로 바꾸는 코드를 작성하세요.
	// 수정가능지역 시작
	int c = a;
	a = b;
	b = c;
	// 수정가능지역 끝

	printf("== 문제시작 ==\n");
	printf("a : %d\n", a);

	printf("b : %d\n", b);

	return 0;
}
