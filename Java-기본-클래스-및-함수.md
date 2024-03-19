# 기본 클래스

## Character

### 선언 방법

작은 따옴표로 감싸주어야 한다.

```
char c = 'a';
```

### Integer 타입으로 바꾸는 방법 (아스키 코드)

char 타입의 변수를 선언하면, 해당 문자는 아스키코드의 규칙에 맞게 숫자로 치환이 되어 컴퓨터에 저장된다.

```
char c = 'A';
int c1 = 'A';

System.out.println((int)c);  // 65
System.out.prinln(c - 0);  // 65
System.out.println(c1);  // 65
```

- 아스키 코드에서 **'0'은 48로, 'A'는 65로, 'a'는 97**로 치환된다.

> 주의할 점은 `0`을 빼는 것과 `'0'`을 빼는 것은 다르다는 것이다. `0`을 빼는 것은 문자를 아스키코드로 변경한 값에서 0을 뺀다는 것이고, `'0'`을 뺀다는 것은`0`도 아스키코드로 변경 후 뺀다는 것을 의미한다. 
> ```
> System.out.println('3' - '0');   // 3  (51 - 48)
> System.out.println('3' - 0);     // 51 
> System.out.println('A' - '0');   // 17 (65 - 51)
> System.out.println('A' - 0);     // 65
> ```

### String 타입으로 바꾸는 방법

```
char ch = 'A';

// (1) Character 클래스 toString() 메서드
String str = Character.toString(ch);  

// (2) String 클래스 valueOf() 메서드
String str = String.valueOf(ch);

// (3) + 연산자 사용
String str = ch + "";
```

### 참고

- https://kang-james.tistory.com/entry/JAVA-파헤치기-문자-타입-char-와-문자열-String-의-진실
- https://haerang94.tistory.com/214

<br>

## String

### char 타입으로 바꾸는 방법

```
String s = "A";

// (1) charAt() 메서드 사용
char c = s.charAt(0);
```

### 함수

- `length()`: 문자열 길이 체크.
- `charAt()`: 우선순위 큐에 원소 추가. 큐가 꽉 찬 경우 false 반환.
- `replace()`: 문자열 치환.
- `substring()`: 문자열 자르기

<br>

## Math
### 함수
- `pow()`: 제곱수 반환.
- `sqrt()`: 루트값 반환
- `abs()`: 절댓값 반환.
- `max()/min()`: 최대/최소값 반환.

<br>
<br>

# 자료 구조

## Array

### 선언 방법

```
String[] s1 = new String[3];
String[] s2 = {"A", "B", "C"};
```

### 배열 순회

```
int[] arr = new int[5];

for (int i : arr) { ... } 
for (int i = 0; i < arr.length; i++) { ... }
```

> 배열에서는 `length`, 문자열에서는 `length()`, 리스트에서는 `size()`를 사용한다.

### 배열 정렬

```
int[] arr = {1, 27, 3, 25};

// (1) 오름차순 정렬
Arrays.sort(arr);

// (2) 내림차순 정렬
Arrays.sort(arr, Collections.reverseOrder());

// (3) 내림차순 정렬 (람다 사용)
Arrays.sort(arr, (a, b) -> b - a);
```

### 배열 -> 리스트
```
List<String> list = new ArrayList<>();
list.add("A");
list.add("B");

String[] arr = list.toArray(new String[0]);
```

<br>

## List
### 함수
- `add()`: 삽입
- `get()`: 조회
- `size()`: 크기
- `contains()`: 지정된 요소 포함 여부를 반환. 
- `indexOf()`: 지정된 요소가 처음 나타나는 인덱스를 반환, 찾지 못하면 -1 반환.

### 리스트 정렬
```
List<String> list = new ArrayList<>();
list.add("A");
list.add("B");

// (1) 오름차순 정렬
Collections.sort(list);

// (2) 내림차순 정렬
Collections.sort(list, Collections.reverseOrder());

// (3) 사용자 정의 (람다 사용)
Collections.sort(list, (o1, o2) -> o1.charAt(0) - o2.charAt(0));
```

### 리스트 -> 배열
```
String[] arr = {"A", "B", "C"};

List<String> list = Arrays.asList(arr);
```

### 참고
- https://hianna.tistory.com/569

<br>

## Map
### 함수

- `put()`: 키와 값을 저장한다.
- `get()`: 지정된 키의 값을 반환한다.
- `containsKey()`: 지정된 키가 포함되어 있는지 확인한다.
- `containsValue()`: 지정된 값이 포함되어 있는지 확인한다.
- `remove()`: 지정된 값을 가진 키를 제거한다.
- `size()`: 저장된 요소의 개수를 반환한다.
- `keySet()`: 모든 키가 저장된 set을 반환한다.

### 반복
```
Map<String, String> map = new HashMap<>();
map.put("Key1", "Value1");

// (1) Iterator 사용
Iterator<String> keys = map.keySet().iterator();
while (keys.hasNext()) { 
    String key = keys.next();
    ...
}

// (2) keySet() 사용
for (String key : map.keySet()) { ... }
```
<br>

## Set
### 선언 방법
```
Set<String> set = new HashSet<>();
```

### 함수
- `add()`: 데이터 추가
- `remove()`: 데이터 삭제

### 반복
```
Set<String> set = new HashSet<>();
set.add("A");
set.add("B");
set.add("C");

// (1) Iterator 사용
Iterator<String> it = set.iterator();
while (it.hasNext()) {
    String s = it.next();
    ...
}
```


<br>

## Stack
### 선언 방법
```
Stack<Integer> stack  = new Stack<>();
```

### 함수
- `push()`: 맨 마지막에 요소 추가.
- `pop()`: 맨 마지막 요소를 반환하고 제거.
- `peek()`: 맨 마지막 요소를 반환한다. (제거 X)
- `isEmpty()`: 비어 있는지 아닌지를 반환한다.

<br>

## Queue
### 선언 방법
```
Queue<Integer> queue = new LinkedList<>();
```

### 함수
- `add()`: 맨 뒤에 값 추가
- `poll()`: 맨 앞의 값 반환 및 삭제
- `peek()`: 맨 앞의 값 참조 (삭제 X)

<br>

## PriorityQueue

### 선언 방법

```
import java.util.PriorityQueue;
import java.util.Collections;

// 낮은 숫자가 우선
PriorityQueue<Integer> pqLowest = new PriorityQueue<>();

// 높은 숫자 우선
PriorityQueue<Integer> pqLowest = new PriorityQueue<>(Collections.reverseOrder());
```

### 함수

- `add()`: 우선순위 큐에 원소 추가. 큐가 꽉 찬 경우 에러 발생.
- `offer()`: 우선순위 큐에 원소 추가. 큐가 꽉 찬 경우 false 반환.
- `poll()`: 우선순위 큐에서 첫 번째 값을 반환하고 제거. 비어 있으면 null 반환.
- `remove()`: 우선순위 큐에서 첫 번째 값을 반환하고 제거. 비어 있으면 에러 발생.
- `isEmpty()`: 우선순위 큐에 원소가 존재하는지 체크.
- `clear()`: 우선순위 큐를 초기화.
- `size()`: 우선순위 큐에 포함된 원소의 개수를 반환.

### 사용자 정의 클래스 타입 사용

```java
class QueueNode implements Comparable<QueueNode> {

  private int index;
  private int distance;

  public QueueNode(int index, int distance) {
    this.index = index;
    this.distance = distance;
  }

  public int getIndex() {
    return this.index;
  }

  public int getDistance() {
    return this.distance;
  }

  // 거리(비용)가 짧은 것이 높은 우선순위를 가지도록 설정
  @Override
  public int compareTo(QueueNode other) {
    // return this.distance - other.distance로 축약할 수 있음.
    if (this.distance < other.distance) {
      return -1;
    } else if (this.distance > other.distance) {
      return 1;
    }
    return 0;
  }
}
```

### 참고

- https://velog.io/@gillog/Java-Priority-Queue%EC%9A%B0%EC%84%A0-%EC%88%9C%EC%9C%84-%ED%81%90

<br>

## Deque

큐의 양쪽으로 원소를 삽입하거나 삭제할 수 있는 자료 구조를 의미한다.

### 선언 방법

```
Deque<Integer> deque = new ArrayDeque<>();
Deque<String> deque = new LinkedList<>();
```

### 함수

- `addFirst()`: 덱의 앞에 원소를 삽입한다.
- `addLast()`: 덱의 마지막에 원소를 삽입한다.
- `poll()`/`pollFirst()`: 덱의 맨 앞에 있는 원소를 반환한다.
- `pollLast()`: 덱의 맨 뒤에 있는 원소를 반환한다.
- `peek()`/`peekFirst()`: 덱의 맨 앞에 있는 원소의 값을 반환한다(원소 제거 X).
- `peekLast()`: 덱의 맨 뒤에 있는 원소의 값을 반환한다(원소 제거 X).

> `peek()`, `peekFirst()`, `peekLast()`는 원소가 덱에 존재하지 않는 경우 NPE가 발생한다.

### 참고

- 10845번 문제
- https://soft.plusblog.co.kr/24

<br>