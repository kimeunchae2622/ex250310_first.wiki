<html>
<body>
<!--StartFragment--><html><head></head><body><p>C 언어의 주요 문법을 정리해 줄게.</p>
<hr>
<h2><strong>1. 기본 문법</strong></h2>
<h3><strong>1.1 프로그램 구조</strong></h3>
<pre><code class="language-c">#include &lt;stdio.h&gt;

int main() {
    printf("Hello, World!\n");
    return 0;
}
</code></pre>
<ul>
<li><code inline="">#include &lt;stdio.h&gt;</code> : 표준 입출력 라이브러리 포함</li>
<li><code inline="">main()</code> : 프로그램의 시작점</li>
<li><code inline="">printf()</code> : 화면에 출력하는 함수</li>
<li><code inline="">return 0;</code> : 프로그램 정상 종료</li>
</ul>
<hr>
<h2><strong>2. 데이터 타입</strong></h2>
<h3><strong>2.1 기본 자료형</strong></h3>

자료형 | 크기 (byte) | 범위
-- | -- | --
char | 1 | -128 ~ 127 (signed), 0 ~ 255 (unsigned)
int | 4 | -2,147,483,648 ~ 2,147,483,647
float | 4 | 3.4E-38 ~ 3.4E+38
double | 8 | 1.7E-308 ~ 1.7E+308


<hr>
<h2><strong>5. 제어문</strong></h2>
<h3><strong>5.1 조건문</strong></h3>
<pre><code class="language-c">int a = 10;
if (a &gt; 0) {
    printf("양수입니다.\n");
} else if (a &lt; 0) {
    printf("음수입니다.\n");
} else {
    printf("0입니다.\n");
}
</code></pre>
<h3><strong>5.2 switch문</strong></h3>
<pre><code class="language-c">int num = 2;
switch (num) {
    case 1:
        printf("1입니다.\n");
        break;
    case 2:
        printf("2입니다.\n");
        break;
    default:
        printf("그 외의 숫자입니다.\n");
}
</code></pre>
<hr>
<h2><strong>6. 반복문</strong></h2>
<h3><strong>6.1 for문</strong></h3>
<pre><code class="language-c">for (int i = 0; i &lt; 5; i++) {
    printf("%d\n", i);
}
</code></pre>
<h3><strong>6.2 while문</strong></h3>
<pre><code class="language-c">int i = 0;
while (i &lt; 5) {
    printf("%d\n", i);
    i++;
}
</code></pre>
<h3><strong>6.3 do-while문</strong></h3>
<pre><code class="language-c">int i = 0;
do {
    printf("%d\n", i);
    i++;
} while (i &lt; 5);
</code></pre>
<hr>
<h2><strong>7. 함수</strong></h2>
<h3><strong>7.1 함수 선언과 호출</strong></h3>
<pre><code class="language-c">#include &lt;stdio.h&gt;

int add(int a, int b) {
    return a + b;
}

int main() {
    int result = add(3, 5);
    printf("결과: %d\n", result);
    return 0;
}
</code></pre>
<hr>
<h2><strong>8. 배열</strong></h2>
<pre><code class="language-c">int arr[5] = {1, 2, 3, 4, 5};
printf("%d\n", arr[0]);  // 1 출력
</code></pre>
<hr>
<h2><strong>9. 포인터</strong></h2>
<pre><code class="language-c">int a = 10;
int *p = &amp;a;
printf("%d\n", *p);  // 10 출력
</code></pre>
<hr>
<h2><strong>10. 구조체</strong></h2>
<pre><code class="language-c">struct Person {
    char name[20];
    int age;
};

struct Person p1 = {"홍길동", 25};
printf("%s, %d\n", p1.name, p1.age);
</code></pre>
<hr>
<p>이렇게 주요 문법을 정리해봤어! 필요하면 더 자세히 설명해줄게 😃</p></body></html><!--EndFragment-->
</body>
</html>