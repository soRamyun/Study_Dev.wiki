Markdown에 대하여

## 0. 목차

1. [MarkDown 이란](#1-Markdown이란)
2. [MarkDown 사용법](#2-Mardown-사용법)
3. [참고문서](#3-참고문서)

## 1. Markdown이란

텍스트 기반의 마크업언어로 특수기호와 문자를 이용한 매우 간단한 구조의 문법을 사용하여 웹에서 보다 빠르게 컨텐츠 작성을 가능하게 한다. 또한 HTML로 변환이 가능하다.

## 2. Markdown 사용법

### 2.1 글 머리 

- 1 ~ 6까지 사용가능
- #과 문자사이에 공백 필요
- 1 ~ 2는 밑줄 자동으로 생성 

```
# H1
## H2
### H3
#### H4
##### H5
###### H6
```

### 2.2 코드 블록

##### 2.2.1 블록 생성

- [```]을 사용

```

```

##### 2.2.2 문법강조

-  [```]  시작점에 사용하는 언어를 선언하여 문법강조가 가능하다.

````
```C
int main(void)
{
    printf("Hellow World!");
    return 0;
}
```
````

```c
int main(void)
{
    printf("Hellow World!");
    return 0;
}
```

##### 2.3 수평선

- 아래중 원하는 것 하나 사용

```
* * *

***

*****

- - -

---------------------------------------
```



#### 2.4 참조링크

##### 2.4.1 외부링크

```
사용문법: [Title](link)
적용예: [Google](https://google.com, "google link")
```

Link : [Google](https://google.com, "google link")

##### 2.4.2 자동연결

```
일반적인 URL 혹은 이메일주소인 경우 적절한 형식으로 링크를 형성한다.

* 외부링크: <http://example.com/>
```

Link :  <http://example.com/>

##### 2.4.3 내부 링크

- 같은 Markdown 파일에서 링크로 목차에 사용할 수 있다.
- 주의사항
  - **공백은 하이픈(`-`)**으로 바꿔야합니다.
  - 마침표(`.`)나 콤마(`,`) 등의 **기호는 생략**해야합니다.

````
사용문법: [Title](#link)
````

[목차로 이동](#0-목차)

#### 2.5 이미지

```
# 픽셀
<img src="/path/to/img.jpg" width="450px" height="300px" title="px(픽셀) 크기 설정" alt="RubberDuck"></img><br/>

# %
<img src="/path/to/img.jpg" width="40%" height="30%" title="px(픽셀) 크기 설정" alt="RubberDuck"></img>
```

### 3 참고문서

[[공통] 마크다운 markdown 작성법](https://gist.github.com/ihoneymon/652be052a0727ad59601)

[[깃허브]Markdown 사용법 링크 걸기]((https://velog.io/@dblee/%EA%B9%83%ED%97%88%EB%B8%8CMarkdown-%EC%82%AC%EC%9A%A9%EB%B2%95-%EB%A7%81%ED%81%AC-%EA%B1%B8%EA%B8%B0)

[MarkDown gitHub wiki](https://gist.github.com/ihoneymon/652be052a0727ad59601)
[MarkDown 링크 사용법](https://velog.io/@dblee/%EA%B9%83%ED%97%88%EB%B8%8CMarkdown-%EC%82%AC%EC%9A%A9%EB%B2%95-%EB%A7%81%ED%81%AC-%EA%B1%B8%EA%B8%B0)