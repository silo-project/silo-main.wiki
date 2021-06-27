SILO API는 시뮬레이터를 제어하는데 사용하는 응용프로그램 프로그래밍 인터페이스입니다.

다음과 같은 목적으로 사용됩니다.

* 시뮬레이터 제어
* 라이브러리 관리
* 기타 특수한 기능

# 타입 정의(Type Define)
## 기본 타입(Basic Types)

기본 타입의 크기들
```
#define SILO_WORD long long
#define SILO_ADDR long long

typedef unsigned SILO_WORD DEFT_WORD;
typedef unsigned SILO_ADDR DEFT_ADDR;

typedef DEFT_WORD SIGNALSIZE;
typedef unsigned int NODEID;
typedef unsigned int PORTID;

#define BASICMEM 4096
```

## 신호 처리(Signal)
신호 타입(Signal Type)
```
typedef struct silo_signal_class {
    void * base; // 데이터의 시작지점에 대한 포인터
    size_t size; // 데이터의 절대크기
    unsigned int type; // 데이터의 자료형식 (사용하지 않음)
} Signal;
```

디지털 신호 타입(DigitalSig_t)
```
typedef struct {
        VALUE value;
        STATE state;
} DigitalSig_t;
```

요약 \:
1. Signal은 어떤 데이터든 담을 수 있는 타입.
2. DigitalSig_t는 리비전 이전의 SIGNAL과 대응되는 타입.


## 회로(Circuit)
***'src/include/circuit/circuit.h'***  

**게이트 함수 타입**
```
typedef int CircuitGate_t(Circuit *);
```

**회로 데이터 구조체**
```
struct silo_NodeData {
        void * base;
        size_t size;
};
```

**회로 데이터와 속성 타입 정의**
```
typedef struct silo_NodeData * CircuitData_t;
typedef const struct silo_NodeData * CircuitAttr_t;
```

**회로 구조체 정의**
```
typedef struct silo_CircuitStruct {
    int  nodeid;
    CircuitGate_t *gate;

    CircuitData_t *data;
    int dataSize;
    CircuitAttr_t *attr;
    int attrSize;

    CircuitPort_t *port;
    int portSize;
    CircuitWire_t *wire; // Port Output
    int wireSize;

    int WaitTNum;
    int sendcount;
    struct silo_node_lock *lock;
} Circuit;
```

전달 주소 구조체 타입 정의
```
typedef struct silo_CircuitAddress {
    Circuit * target;
    PORTID    portid;
} SendTarget;
```

전달 상태
```
enum PropagateState {
        PROPSTAT_NULL = 0, PROPSTAT_SEND, PROPSTAT_WAIT
};
```
PROPSTAT_NULL은 신호가 전달되지 않았음을 나타내고 PROPSTAT_SEND는 전달되었으나 회로를 점유하는 스레드가 없음을 나타낸다. PROPSTAT_WAIT은 회로를 점유하는 스레드가 있을때만 사용된다.  


## 회로 입출력(Circuit I/O)
***'src/include/circuit/circuit_io.h'***  
요약\: Port는 회로에 들어가는 입력, Wire는 다른 회로에 전달되는 출력.

입력 포트의 정의
```
typedef Signal CircuitPort_t;
```

출력 포트의 정의
```
typedef struct silo_CircuitPO_Physical {
    SendTarget *list;
    enum PropagateState *stat;
    int size;
} CircuitWire_t;
```

# 함수 원형(Prototype)
## 회로(Circuit)

### 관리 함수
**int CircuitInit();**  
**Circuit \* CircuitCreate(void);**  
**int CircuitDelete(Circuit \*);**  

### 멀티스레드 동기화
**void CircuitThreadSetLock(Circuit \*, struct silo_node_lock \*);**  
**void CircuitThreadLock(Circuit \*);**  
**void CircuitThreadUnlock(Circuit \*);**  
**int CircuitThreadWait(Circuit \*);**  

**int CircuitSyncGetCount(Circuit \*);**  
**int CircuitSyncSetCount(Circuit \*);**  

### 회로
int CircuitPropagate(CircuitWire_t *, Signal);  
**int CircuitExecute(Circuit \*);**  


## 시뮬레이터(Simulator)
**int SimuInit(void);**  
**int Simulate(SIMU \*);**

## 신호(Signal)
**void SendSignal (SendTarget, Signal);**  