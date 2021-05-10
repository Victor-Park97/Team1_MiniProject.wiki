# Team1 Mini Project

## 저희 프로젝트는

> 학생의 정보를 기록할 수 있는 명부를 만들어보고자 했습니다

## 개발 분담

> 16 박재현 - 헤더파일 작성, 학생 추가, 명부 확인, 항목선택, 수정, 제거, 메뉴선택, main 구현

> 16 정인우 - 학생 검색, 명부 저장, 불러오기, 명부 오름차순 정렬, 명부 내림차순 정렬

## 개발 일정

> 10주차 - 헤더파일 만들기

> 11주차 - CRUD를 포함한 모든 함수 구현

## 함수 기능

> int selectMenu(); - 메뉴 선택

> int writeStudent(Student *s); - 학생 추가

> void readStudent(Student s); -  명부 읽기

> void listStudent(Student *s, int count); - 전체 등록된 명부 출력

> int selectStudentNo(Student *s, int count); - 선택된 학생 가져오기

> int updateStudent(Student *s); - 명부 수정

> void searchName(Student *s, int count); - 학생 이름 검색

> int deleteStudent(Student *s); - 명부에 있는 학생 삭제

> void saveData(Student *s, int count); - 명부를 File에 저장

> int loadData(Student *s); - 파일에서 명부 불러오기

> void descendingSort(Student *s, int count); - 명부 내림차순 정렬 

> void ascendingSort(Student *s, int count); - 명부 오름차순 정렬

## 완성된 함수

- CRUD와 관련된 함수 먼저 만들었습니다

> int selectMenu(); - 메뉴 선택

> int writeStudent(Student *s); - 학생 추가

> void readStudent(Student s); -  명부 읽기

> void listStudent(Student *s, int count); - 전체 등록된 명부 출력

> int selectStudentNo(Student *s, int count); - 선택된 학생 가져오기

> int updateStudent(Student *s); - 명부 수정

> int deleteStudent(Student *s); - 명부에 있는 학생 삭제

## 결과 이미지

![crud_screenshot1](https://github.com/21600285-JaehyunPark/Team1_MiniProject/blob/main/screenshots/CRUD_screencshot1.png?raw=true)

![crud_screenshot2](https://github.com/21600285-JaehyunPark/Team1_MiniProject/blob/main/screenshots/CRUD_screenshot2.png?raw=true)
 