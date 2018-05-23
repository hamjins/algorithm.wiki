	• 무방향 가중치 그래프
	• 가중치는 모드 양수이다
	• MST는 유일하지 않다




	
	
	
	• 무방향 가중치 그래프 G=(V,E) - 방향이 되면 연결의 개념이 달라지게 되므로
	• 각 에지 (u,v) <= E에 대해서 가중치 w(u,v) 
	• 문제: 다음과 같은 조건ㅇ르 만족하는 에지들의 부분집합 T<=E 를 찾아라. 
	 1. T에 속한 에지들에 의해 그래프의 모든 정점들이 서로 연결된다.
	 2. 가중치의 합이 최소가 된다. 
	

	
	** 왜 트리라고 부르나? **

	• 싸이클이 없는 연결된(connected) 무방향 그래프를 트리라고 부른다.
	• MST 문제의 답은 항상 트리가 됨. WHY? 
      - cycle 의 edge 하나를 버리더라도 여전히 graph의 모든 node들은 연결되어있음

	
	v Generic MST Algorithm ( Kruscal's / Prim ) 
	
	- 어떤 MST의 부분집합 A에 대해서 A U {(u,v)}도 역시 어떤 MST의 부분 집합이 될 경우
	Edge (u,v)는 A에 대해서 안전하다(safe)고 한다.
	- 모든 MST가 어떤 한 edge를 항상 포함하지는 않다. 유일하지 않기 때문
	- Generic MST Algorithm : 
	 1. 처음에는 A = 공집합 
	 2. 집합 A에 대해서 안전한 에지를 하나 찾은 후 이것을 A에 더한다.
	 3. 에지의 개수가 n-1개가 될 때까지 2번을 반복한다. (MST 의 edge는 n-1개 이기때문)
	
	
	
	
	
	
	
	v 안전한 에지 찾기
	- 그래프의 정점들은 두개의 집합 S와 V-S로 분할한 것을 컷(cut) - (S, V-S)라고 부른다















	- 에지 (u,v)에 대해서 u<=S 이고 v<=V-S일때 에디 (u,v)는 컷 (S,V-S)를 cross한다고 말한다.
	- 에지들의 부분집합 A에 속한 어떤 에지도 컷 (S,V-S)를 cross 하지 않을 때 컷 (S,V-S)는 A를 존중한다(respect)고 말한다. (위는 respect 되지 않는 경우 - cross하는 edge가 있으므로)

	- 

	▪ A가 어떤 MST의 부분집합이고(MST가 유일하지 않기 때문에 모호하게 얘기해야 함), (S,V-S)는 A를 존중하는 컷이라고 하자. 이 컷을 cross하는 edge들 중 가장 가중치가 작은(lightest) edge (u,v)는 A에 대해서 안전하다.

	v    WHY ? (모순증명법) - Proof by contradiction
    - lightest edge를 포함하는 MST가 존재하지 않는다고 가정.
      u 는 S에 속하고, v는 V-S에 속한다. MST는 그래프의 모든 node가 연결되어있어야 하므로, u와 v가 적어도 한번은 연결되는 edge가 존재한다. 어떤 (u,v) edge를 e`라 하자. 이 때, 
 w(e`) > w(e) 이다. - e가 cut을 cross하는 edge 중 가장 가중치가 적은 edge 이므로 - 따라서 w(e`) 대신 w(e)를 넣더라도 가중치가 커지지는 않는다. 따라서 MST보다 가중치가 크지는 않으면서 MST를 유지할 수 있게 되므로 모순이 생긴다. (*) 





	v Kruskal's Algorithm
	- 에지들을 가중치의 오름차순으로 정렬한다.
	- 에지들을 그 순서대로 하나씩 선택해간다. 단, 이미 선택된 에지들과 사이클(cycle을 형성하면 선택하지 않는다)
	- N-1개의 에지가 선택되면 종료한다.



	v 왜 MST가 찾아지는가?
	- Kruskal의 알고리즘의 임의의 한 단계를 생각해보자.
	- A를 현재까지 알고리즘이 선택한 edge의 집합이라고 하고, A를 포함하는 MST가 존재한다고 가정하자. 
	- 가정해도 되는 이유는 A는 공집합부터 시작하기 때문에 한 edge를 선택하면 그것은 MST의 일부이다. 따라서 한 임의의 단계가 MST라고 가정하고 그 다음을 풀어나가면 된다



	v 사이클 검사
	- 초기 상태: 선택된 에지 없음
	- 각각의 연결요소(vertex)를 하나의 집합으로 표현
	- 각 연결요소가 한 집합에 속해있다면 cycle, 아니라면 not cycle
	- 각 연결요소들이 다른 집합에 속해있다면 아직 연결되어있지 않다는 것. 따라서 연결해도 cycle이 생기지 않음. 하지만 같은 집합에 속해있다면 이미 연결되어 있는 것이므로 한번 더 연결하면 cycle이 생긴다는 것











	v 서로소인 집합들의 표현 - disjoint sets (find set(u)/union(u,v))
	- Union-Find problem
	- 각 집합을 하나의 트리로 표현
	- 예: 2개의 집합

	
	
	
	- 각각의 노드가 유일한 부모노드를 가지기 때문에, 하향식 구조의 tree보다 복잡하지 않다


	
	
	v Find_Set(v) 
	- 자신이 속한 트리의 루트를 찾음
	 FIND_SET(x)
	 1  if x != p[x]
	 2     then p[x] <- FIND_SET(p[x])
	 3  return p[x]
	
	// while( x != p(x) ) x=p(x); 
	// return x; or p(x);
	 -> O(h), h는 트리의 높이. h는 최악의 경우 O(n)
	
	v Union(u,v)
	- 한 트리의 루트를 다른 트리의 루트의 자식 노드로 만듦
	
	UNION(u,v)
	1  x <- FIND_SET(u);
	2  y <- FIND_SET(v);
	3  p[x] <- y;
	-> 루트 노드를 찾은 이후에는 O(1), 하지만 루트를 찾는데 O(h) 
	
	v Weighted Union - 트리의 높이를 줄이는 것이 목적
	- 두 집합을 union할 때 작은 트리의 루트를 큰 트리의 루트의 자식으로 만듦 (여기서 크기란 노드의 개수)
	- 각 트리의 크기(노드의 개수)를 카운트하고 있어야

     WEIGHTED_UNION(u,v)
     1  x <- FIND_SET(u);
     2  y <- FIND_SET(v);
     3  if size[x] > size[y] then
     4     p[y] <- x;
     5     size[x] <- size[x] + size[y];
     6  else
     7     p[x] <- y;
     8     size[y] <- size[y] + size[x]; 

	- 어떤 노드의 level이 n 이였다가 n+1이 되었다 -> 합쳐진 트리가 자기 자신의 집합보다 많은 노드의 개수를 가진 집합이다. 1 -> 2 -> 3 -> … -> h ( h번 )
	- 노드의 최대 개수는 2^h = n, 따라서 높이는 h = log_2 n 

	v Path Compression - Find(g)
	
	FIND_SET_PC(x)
	1  while x != p[x] do
	2  p[x] <- p[p[x]];
	3  x <- p[x];
	4  end.
	5  return p[x];


	v Weighted Union with Path Compression (WUPC)
	- M번의 union-find(O(h)) 연산의 총 시간복잡도는 O(N+M*log *N). 여기서 N은 원소의 개수
	- Log *N = (log log log …. Log N) = 1  - N에 log를 몇번 취하면 1이 되는지의 횟수
	- 거의 선형시간 알고리즘, 즉 한 번의 Find 혹은 Union이 거의 O(1)시간 
	
	
	v Kruskal's Algorithm
	- 시간복잡도
	- Initialize A : O(1)
	- First for loop : |V|  MAKE_SETS  O(n)
	- Sort E : O(|E| log_2 |E|)  O(m log m) - edge 정렬이라서 m 
	- Second for loop : O(|E|) FIND_SETS and UNIONS ? ~= O(1)
 => O(|E| * log_2 |E|) 


	v Prim's Algorithm
	- 임의의 노드를 출발노드로 선택
	- 출발 노드를 포함하는 트리를 점점 키워 감
	- 매 단계에서 이미 트리에 포함된 노드와 포함되지 않은 노드를 연결하는 에지들 중 가장 가중치가 작은 에지를 선택

	v 왜 MST가 찾아지는가?
	- Prim의 알고리즘의 임의의 한 단계를 생각해보자.
	- A를 현재까지 알고리즘이 선택한 에지의 집합이라고 하고, A를 포함하는 MST가 존재한다고 가정하자.



	
	v 가중치가 최소인 에지 찾기
	- Va : 이미 트리에 포함된 노드들
	- Va에 아직 속하지 않은 각 노드 v에 대해서 다음과 같은 값을 유지
	 * key(v): 이미 Va에 속한 노드와 자신을 연결하는 에지들 중 가중치가 최소인 에지 (u,v)의 가중치
	 * pi(v): 그 에지 (u,v)의 끝졈 u
	
	원래는 O(n^2)*(n-1) -> O(n^2) 를 O(n)으로 바꿀 수 있음
	
	
