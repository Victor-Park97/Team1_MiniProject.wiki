## 저희 프로젝트는
학생의 정보를 기록할 수 있는 명부를 만들어보고자 했습니다

## 개발 분담
16 박재현 - 헤더파일 작성, 학생 추가, 명부 확인, 항목선택, 수정, 제거, 메뉴선택, main 구현

16 정인우 - 학생 검색, 명부 저장, 불러오기, 명부 오름차순 정렬, 명부 내림차순 정렬

##  개발 일정
10주차 - 헤더파일 만들기

11주차 - CRUD를 포함한 모든 함수 구현

## 함수 기능

int selectMenu(); - 메뉴 선택

int writeStudent(Student *s); - 학생 추가

void readStudent(Student s); - 명부 읽기

void listStudent(Student *s, int count); - 전체 등록된 명부 출력

int selectStudentNo(Student *s, int count); - 선택된 학생 가져오기

int updateStudent(Student *s); - 명부 수정

void searchName(Student *s, int count); - 학생 이름 검색

int deleteStudent(Student *s); - 명부에 있는 학생 삭제

void saveData(Student *s, int count); - 명부를 File에 저장

int loadData(Student *s); - 파일에서 명부 불러오기

void descendingSort(Student *s, int count); - 명부 내림차순 정렬

void ascendingSort(Student *s, int count); - 명부 오름차순 정렬

## 완성된 함수

int selectMenu(); - 메뉴 선택

int writeStudent(Student *s); - 학생 추가

void readStudent(Student s); - 명부 읽기

void listStudent(Student *s, int count); - 전체 등록된 명부 출력

int selectStudentNo(Student *s, int count); - 선택된 학생 가져오기

int updateStudent(Student *s); - 명부 수정

int deleteStudent(Student *s); - 명부에 있는 학생 삭제

void searchName(Student *s, int count); - 학생 이름 검색

void saveData(Student *s, int count); - 명부를 File에 저장

int loadData(Student *s); - 파일에서 명부 불러오기

void descendingSort(Student *s, int count); - 명부 내림차순 정렬

void ascendingSort(Student *s, int count); - 명부 오름차순 정렬

## 스크린샷
### 수정
![](https://github.com/21600285-JaehyunPark/Team1_MiniProject/blob/main/screenshots/%EC%88%98%EC%A0%95.png?raw=true)
### 실행, 정렬
![](https://github.com/21600285-JaehyunPark/Team1_MiniProject/blob/main/screenshots/%EC%8B%A4%ED%96%89,%20%EC%A0%95%EB%A0%AC.png?raw=true)
### 추가확인, 정렬
![](https://github.com/21600285-JaehyunPark/Team1_MiniProject/blob/main/screenshots/%EC%B6%94%EA%B0%80%20%ED%99%95%EC%9D%B8,%20%EC%A0%95%EB%A0%AC.png?raw=true)
### 추가, 삭제
![](https://github.com/21600285-JaehyunPark/Team1_MiniProject/blob/main/screenshots/%EC%B6%94%EA%B0%80,%20%EC%82%AD%EC%A0%9C.png?raw=true)