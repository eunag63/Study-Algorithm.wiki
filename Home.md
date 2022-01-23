# ✨ algorithm


# ⚙ data structure
## 스택
1. 초기화
`stack = []`
2. Push
`stack.append()`
3. pop
`stack.pop()`

## 큐
1. pop
`queue.pop(0)`

## 덱
* 앞, 뒤 모두 넣을 수 있으며 뺄 수 있는 자료구조 = 양방향
* python에선 이미 `collections`라는 모듈에 `depue`라는 클래스로 구현 되어져 있음
1. insert
`d.insert(5,10)`
2. popleft(), appendleft - 앞에 삽입

## Array / List
* Array
  * 여러 데이터를 하나의 이름으로 그룹핑해서 관리 하기 위한 자료구조
* List
  * 순서가 있는 데이터의 모임인 자료구조
* 배열 뿐만 아니라 리스트에도 스택을 사용할 수 있다 ❗

# 📚 grammar
## 시간초과 시
* input()의 경우 시간이 오래 걸리기 때문에 제한 시간이 있다면 시간초과 오류를 만나게 된다.
* 이럴 경우 stdin를 사용하면 쉽게 해결 할 수 있다.

## reversed()
* list와 tuple로 reversed() 사용할 경우 반대로 정렬된다.
* 문자열로 만들려면 join을 통해 요소들을 연결해주면 된다.

## 행렬

## map 함수
* e두개의 변수를 받을 때 map 함수를 이용할 수 있음
* `n, k = map(int, input().split())`

## 배열
* `n = [i for i in range(1, n+1)]`

## 각 원소 별 등장 횟수 카운트
1. 딕셔너리
2. Counter 클래스 사용