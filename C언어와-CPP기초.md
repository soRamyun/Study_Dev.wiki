# C언어 C++ 기초

## 0. 목차

1. [자료구조와 이해](#1-자료구조와-이해)

   1.1 [비트표현](#11-비트표현)

   1.2 [자료형](#12-자료형)

   1.3 [sizeof](#13-sizeof)

   1.4 [Type Casting](#14-Type-Casting)

   1.5 [bit 연산](#15-bit-연산)

   1.6 [Parameter와 Argument](#16-Parameter와-Argument)

   1.7 [헝가리안 표기법](#17-헝가리안-표기법)

## 1. 자료구조와 이해

#### 1.1 비트표현 

- Bit -1bit 
- Nibble - 4bit 
- Byte - 8bit

#### 1.2 자료형
<img src="https://t1.daumcdn.net/cfile/tistory/2636724C5783428411" title="Data Type" alt="Data Type"></img>
[출처](https://lovelyoverflow.tistory.com/15)<br/>

- 임베디드시스템에서는 실수형에서 double을 많이 사용.

- int, float는 32bit, 64bit, 시스템마다 다른  크기를 가질 수 있다. 

#### 1.3 sizeof

자료형의 크기를 반환해 준다.

```
int ia;

printf("char = %d\n", sizeof(char));
printf("int = %d\n", sizeof(int));
printf("float = %d\n", sizeof(float));
printf("double = %d\n", sizeof(double));

printf("ia = %d", sizeof(ia));
```

#### 1.4 Type Casting

자료형이 다른 변수에 값을 대입할때 (자료형)을 사용하여 형을 변환한다.

```
int ia;
float fb = 1;

ia = (int)fb;
```

다만 가이드라인에서는 float, int타입 casting을 지양한다. 

#### 1.5 bit 연산

```
usigned int uia= 4;

printf(" 4 << 2 bit shift  = %d\n", uia << 2);
printf("4 >> 1 bit shift = %d\n", uia >> 1 );
```

```
16
2
```

- uia << n으 uia *  2^n을 의미한다. 즉 한 bit가 왼쪽으로 shift될 때마다 2가 곱해진다.
- uia >> n은 uia * 1/2^n을 의미한다. 즉 한 bit가 오른쪽으로 shift될때마다 1/2가 곱해진다.
- 이때 부호비트가 1인경우 >>했을 때, bit가 1로 채워지고, 그 외에는 0으로 채워진다.
- 가이드라인에서는 signed 자료형의 bit shift 사용을 지양한다. 
- 가이드라인에서는 정수형만 bit연산을 사용을 지향한다. 실수형은 실수와 가수부분으로 나누어져있기 때문에 shit가 발생하면 값을 알수없게 된다,  

#### 1.6 Parmeter와 Argument

```
int sum(int a, int b)
{
	return a+b;
}

int main(void)
{
	int ia = 3;
	int ib = 4;
	
	sum(ia, ib);
}
```

- Parameter - 함수의 인자로 전달되는 변수의 값, sum 함수의 a,b가 parameter
- Argument - 함수의 인자로 전달되는 변수, mian에서 sum(ia, ib)에 사용된 ia,ib가 argument이다.

#### 1.7 헝가리안 표기법

변수앞에 자료형을 뜻하는 값을 붙여서 표기

```
int ia, na, i8a, i16a;
float fb;
double dc;
```

