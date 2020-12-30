SILO API는 시뮬레이터를 제어하는데 사용하는 응용프로그램 프로그래밍 인터페이스입니다.

다음과 같은 목적으로 사용됩니다.

* 시뮬레이터 제어
* 라이브러리 관리
* 기타 특수한 기능

# 노드(Node)

**int NodeInit();**  
노드 관리 모듈을 초기화한다.

**NODE \* NodeCreate(SIMU \*);**  
노드를 생성하고 구조체의 주소값을 반환한다. 만약 생성에 실패하면 NULL 포인터를 반환한다.

**int NodeDelete(NODE \*);**  
노드 구조체를 삭제한다.

**DEFT_ADDR NodeCreateMany(SIMU \* simu, NODE \*\* buffer, DEFT_ADDR size);**  
**DEFT_ADDR NodeDeleteMany(NODE \*\* buffer, DEFT_ADDR size);**  
노드 구조체 여러개를 생성하거나 삭제한다. 생성이 정상적으로 되었으면 매개변수 size 만큼의 값을 반환하지만 문제가 발생한 경우 정상적으로 생성하거나 삭제한 개수만을 반환한다. buffer은 생성된 노드 구조체 포인터들을 담거나 삭제할 노드 구조체의 포인터들을 나타낸다. size는 삭제할 노드의 개수이다. 반드시 size는 buffer의 전체 크기를 sizeof(void *)로 나눈 값과 같거나 작아야 한다.

**NODE * NodeMakeCopy(NODE \*);**  
노드를 복사한다. 같은 시뮬레이터에서 하나의 새로운 노드 구조체가 생성되며 이 구조체의 주소값을 반환한다.

**int NodeTypeCopy(NODE \* dst, NODE \* src);**  
노드의 타입만 복사한다. 데이터 영역은 복사하지 않는다.

**int NodeDataCopy(NODE \* dst, NODE \* src);**  
노드의 데이터만 복사한다. 같은 노드 타입을 가지지만 데이터값이 다른 경우 사용한다.

**int NodeMoveSimu(SIMU \*, NODE \*);**  
노드가 속한 시뮬레이터를 바꾼다. 내부적으로는 노드 생성과 삭제, NodeTypeCopy를 이용하도록 되어있다.


**NODEID NodeGetID(struct SystemNode \*);**  
현재 사용 가능한 노드 번호를 얻는다. 다음 값은 자동으로 변한다.


**void NodeSetID(struct SystemNode \*, NODEID);**  
더 이상 사용하지 않는 노드 번호를 반납해준다. 이는 노드를 삭제했을때 다음에 사용할 수 있는 노드 번호를 얻기 쉽게 해준다.

**NODEID NodeGetNumber(SIMU \*);**  
현재 노드의 숫자를 반환한다.

**NODEID NodeGetLastID(SIMU \*);**  
마지막 노드의 번호를 반환한다.

**NODE \* NodeGetPtr(SIMU \*, NODEID)**  
노드 번호를 이용하여 구조체의 주소를 얻는다.
## 노드 속성
**int NodeSetMemAttr(NODE \*, DEFT_ADDR);**  
**int NodeSetMemData(NODE \*, DEFT_ADDR);**  
**int NodeSetMemSrce(NODE \*, DEFT_ADDR);**  
**int NodeSetMemDest(NODE \*, DEFT_ADDR);**  
노드의 각 저장공간의 크기를 설정한다. 단 이 크기는 바이트 단위가 아니라 각 공간별로 최소 사이즈가 존재한다. 즉 1로 설정해도 실제로 1바이트가 아닐수도 있다.

**void NodeSetType(NODE \* node, void (\*fn)(NODE\*));**  
노드 포인터 node의 처리 함수를 fn으로 설정한다.

**void NodeSetAttr(NODE \* node, DEFT_WORD attr, DEFT_ADDR index);**  
노드 포인터 node의 index번째 속성값을 attr로 설정한다.

**void NodeSetDest(NODE \* node, PORTID port, SENDFORM dest);**  
노드 포인터 node의 포트 번호 port의 목적지를 전달 규격 dest로 설정한다.


# 시뮬레이터(Simulator)
**SIMU \* SimuCreate(void);**  
시뮬레이터를 생성한다.

**int SimuDelete(SIMU \*);**  
시뮬레이터를 삭제한다.

**void SimuTickMode(struct SystemThread \*);**  
시뮬레이터를 틱-모드로 설정한다.

**void SimuStepMode(struct SystemThread \*);**  
시뮬레이터를 스텝모드로 설정한다.

**bool SimuGetSimMode(struct SystemThread \*);**  
시뮬레이터의 현재 모드를 알아낸다.

**int Simulate(SIMU \*);**  
시뮬레이션을 하는 함수, 지정된 모드로 1회 시뮬레이션한다.
## 신호 처리
**void SendSignal (SENDFORM, SIGNAL);**  
노드에 시그널을 보낼때 사용하는 함수.

**void Transfer(SENDFORM, SIGNAL);**  
SendSignal() 함수와 비슷하지만 simu.needmake 값을 true로 설정한다.
## 시뮬레이터 관리
**void SimuResetNextExec(void);**  
nextexec의 목록을 초기화한다.

**void SimuResetSentList(void);**  
sentlist의 목록을 초기화한다.

**void SimuListofNextExec(void);**  
nextexec의 목록을 출력한다.

**void SimuListofSentList(void);**  
sentlist의 목록을 출력한다.

**int SimuThreadSetNum(SIMU \*, unsigned long long);**  
스레드 개수를 설정한다. 만약 현재 스레드 개수보다 적은 값이면 스레드를 취소시킨다.

**unsigned long long SimuThreadGetNum(struct SystemThread \*);**  
현재의 스레드 개수를 반환한다.