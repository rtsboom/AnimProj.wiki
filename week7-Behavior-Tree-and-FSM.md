## FSM
State 와 Transition 으로 구성됩니다.

### State
State 는 Action 을 포함합니다.  
Action 은 애니메이션 재생이나 사운드 재생 등 여러가지 작업들이 될 수 있습니다.  

### Transition
Transition 은 Condition 입니다.  
다른 상태로 전이 조건을 의미합니다.  
구현 방법은 여러가지입니다.  
```c++
State* State::transit(...)
{
    ...
    return new State(...);
}

void State::update(float deltaTime)
{
    ...
}

void FSM::update(float deltaTime)
{
    State* nextState = this->currState->transit(...);
    ...
    this->currState = nextState;
    this->currState->update(deltaTime);
}
```  
저는 위와 같이 구현하는 것을 선호합니다.  

### 한계
1. 캐릭터의 AI로 사용할 때 너무 많은 State 가 필요합니다.  
 시각화 했을 때 알아보기 힘들 정도로 복잡한 관계도가 형성됩니다.  

2. 중복되는 State 가 다수 생성됩니다.  

## Behavior Tree, 행동트리



