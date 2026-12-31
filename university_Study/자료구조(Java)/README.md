# 자료구조

컴퓨팅 사고와 알고리즘 기초부터 분할정복·그리디·재귀, 탐색과 성능 분석, 스택·트리·힙, 정렬, 해싱까지의 주차별 강의 정리 (C 실습 중심 수업 내용을 Java로 옮긴 판)

> C 원본은 [자료구조(C)](<../자료구조(C)/README.md>)
>
> 본문의 `.c` 파일명은 수업 원본 파일명. 실행 가능한 프로그램은 `Main.java`로 저장해 실행, 클래스가 없는 조각 코드는 클래스 안에 넣어 사용

## 전체 정리

- [자료구조 Week01~14 통합 정리](Week01~14.md): 14주 내용을 학습 순서대로 합친 문서

## 주차별 정리

| 주차 | 핵심 주제 |
|---|---|
| [Week01](Week01_Computational_Thinking.md) | 컴퓨팅 사고: 문제 분해·패턴 인식·추상화·알고리즘 설계 |
| [Week02](Week02_Algorithm_Basics_Java_Method.md) | 알고리즘 조건·표현, 설계 방법론, 배열, Java 메서드 |
| [Week03 개념](Week03_Greedy_Backtracking_Concept.md) | 분할정복, 그리디, 최소 비용 신장 트리(Kruskal), 백트래킹 |
| [Week03 실습](Week03_Greedy_Backtracking_Lab.md) | 성적 함수, Kruskal, 거스름돈, 미로 찾기, 배수 찾기 (Java·Python) |
| [Week04](Week04_Recursion.md) | 재귀: 팩토리얼, 수열, 피보나치, 유클리드, 하노이 탑 |
| [Week05](Week05_Stepwise_Selection_Sort.md) | 단계적 개선, 선택 정렬, k번째 수 찾기 |
| [Week06](Week06_Binary_Search_Complexity.md) | 순차·이진 탐색, 시간 복잡도, 빅오 표기법 |
| [Week07](Week07_2D_Array_Magic_Square.md) | 이차원 배열, 홀수 차수 마방진 |
| Week08 | 중간고사 |
| [Week09](Week09_STD_Stack_DFS.md) | 상태 전이도 계산기, 스택, 후위표기식, 회문, DFS |
| [Week10](Week10_Binary_Tree_BST.md) | 이진 트리 순회, 이진 탐색 트리(BST) |
| [Week11](Week11_Heap_Priority_Queue.md) | 힙, 우선순위 큐 |
| [Week12](Week12_Bubble_Insertion_Quick_Sort.md) | 버블·삽입·퀵 정렬, 성능 비교 |
| [Week13](Week13_Merge_Heap_Sort.md) | 합병·힙 정렬, 정렬 비교, `Arrays.sort` |
| [Week14](Week14_Search_Hashing_Complexity.md) | 탐색 3방식, 해싱(버킷·슬롯·충돌·오버플로), 빅오 성능 분석, 기말 문제 풀이 |

## 자료구조 심화

수업에서 다루지 않았거나 짧게 지나간 핵심 자료구조·알고리즘 8개, 번호 순서가 추천 학습 순서 (Java 예제 + 컬렉션 대응, Week05부터 코딩테스트 문제 포함)

| 순서 | 주제 | 핵심 내용 | 이어지는 수업 주차 |
|---|---|---|---|
| [Week01](DataStructure_Advanced/Week01_Linked_List.md) | 연결 리스트 | 노드·링크, 삽입·삭제·해제, 배열과 비교 | Week02·05·10 |
| [Week02](DataStructure_Advanced/Week02_Queue.md) | 큐 | FIFO, 원형 큐, 덱 | Week09·10·11 |
| [Week03](DataStructure_Advanced/Week03_Hash_Table.md) | 해시 테이블 | 해시 함수, 체이닝, 선형 조사, 적재율 | Week06·10 |
| [Week04](DataStructure_Advanced/Week04_Graph_BFS.md) | 그래프 표현과 BFS | 인접 행렬·리스트, BFS, 최단 경로 | Week03·09 |
| [Week05](DataStructure_Advanced/Week05_Dynamic_Programming.md) | 동적 계획법 | 메모이제이션·타뷸레이션, 배낭, LIS, 동전 | Week03·04 |
| [Week06](DataStructure_Advanced/Week06_Dijkstra_Union_Find.md) | 다익스트라·유니온 파인드 | 최단 경로, 우선순위 큐, 연결 요소, Kruskal 구현 | Week03·11 |
| [Week07](DataStructure_Advanced/Week07_Topological_Sort_Two_Pointers.md) | 위상 정렬·투 포인터 | 진입 차수, 구간 합, 슬라이딩 윈도우 | Week06·09 |
| [Week08](DataStructure_Advanced/Week08_Counting_Radix_Sort.md) | 계수·기수 정렬 | 비교 없는 정렬, 안정 정렬, 최빈값 | Week12·13·14 |
