# Create 함수 설명
## createTodo()
### 함수 선언
* int createTodo(Todolist *t)      
### 소스 코드

<pre>
  - 사용자(PIN, Name), 할 일, 시간(분), 우선순위 값을 입력하는 함수이다.
  - main 함수에서 count 값을 조절하기 위해 1을 반환한다.
</pre>
![image](https://user-images.githubusercontent.com/82189638/117561678-dc90d780-b0d3-11eb-986f-9b72ed38231f.png)

# Read 함수 설명
## Allreadtodo(), readTodo()
### 함수 선언
* void readTodo(Todolist t)     
### 소스 코드

<pre>
  - createTodo()로 추가한 값 하나를 출력하는 함수이다.     
</pre>   
* void Allreadtodo(Todolist *t)         
<pre>
  - createTodo()로 추가한 구조체 배열 값 전부를 출력하는 함수이다. 
</pre>     
![image](https://user-images.githubusercontent.com/82189638/117561699-11049380-b0d4-11eb-984e-5c82243f11d7.png)

# Update 함수 설명
## UpdateTodo()
### 함수 선언
* int UpdateTodo(Todolist *t)
### 소스 코드
<pre>
  - 구조체 배열에서 원하는 인덱스 값에 따라 사용자(PIN, Name), 할 일, 시간(분), 우선순위 값을 수정하는 함수이다.  
</pre> 
![image](https://user-images.githubusercontent.com/82189638/117561744-82444680-b0d4-11eb-897f-af3ced573ceb.png)

# Delete 함수 설명
## deleteTodo()
### 함수 선언
* int deleteTodo(Todolist *t)  
### 소스 코드  
<pre>
  - 구조체 배열에서 원하는 인덱스 값에 따라 사용자(PIN, Name), 할 일, 시간(분), 우선순위 값을 삭제하는 함수이다.
</pre>
![image](https://user-images.githubusercontent.com/82189638/117561768-ab64d700-b0d4-11eb-88c1-9a66e41692f0.png)