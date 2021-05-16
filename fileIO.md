# FIleIO 함수 설명
## Allreadtodo(), readTodo()
### 함수 선언
* int fileopen(int BOOL); int fileread(Todolist * list); void writefile(Todolist * list); FILE * subfile(char * filename)
### 소스 코드
![image](https://github.com/Jiwon96/2021OSSL_JJW/blob/main/screenshots/fileopen%20%EC%86%8C%EC%8A%A4%EC%BD%94%EB%93%9C.PNG?raw=true)
![image](https://github.com/Jiwon96/2021OSSL_JJW/blob/main/screenshots/fileread%EC%86%8C%EC%8A%A4%EC%BD%94%EB%93%9C.PNG?raw=true)
![image](https://github.com/Jiwon96/2021OSSL_JJW/blob/main/screenshots/filewrite%20%EC%86%8C%EC%8A%A4%EC%BD%94%EB%93%9C.PNG?raw=true)
![image](https://github.com/Jiwon96/2021OSSL_JJW/blob/main/screenshots/subfile%20%EC%86%8C%EC%8A%A4%EC%BD%94%EB%93%9C.PNG?raw=true)
<pre>
  - fileopen - file이 있는지 없는지 확인하는 함수 
  - subfile = 해당 filename 파일을 오픈하는 함수이다. 찾은 fp를 return 한다.   
  - fileread = 해당 파일을 저장공간에 읽어오는 함수
  - filewrite = 현재까지 작업한 데이터를 whole.txt에 넣는 함수
</pre>
### 결과
![image](https://github.com/21700794/Team4/blob/main/screenshots/%ED%8C%8C%EC%9D%BC%20%EB%B6%88%EB%9F%AC%EC%98%A4%EA%B8%B0.PNG?raw=true)
![image](https://github.com/21700794/Team4/blob/main/screenshots/%ED%8C%8C%EC%9D%BC%EC%A0%80%EC%9E%A51.PNG?raw=true)
![image](https://github.com/21700794/Team4/blob/main/screenshots/%ED%8C%8C%EC%9D%BC%EC%A0%80%EC%9E%A52.PNG?raw=true)