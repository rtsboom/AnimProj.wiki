상용 엔진을 공부할 때 Two Bone IK 를 유용하게 썼던 기억이 있어서, 구현해보고자 하였습니다.  
또한 Two Bone IK 는 정확한 답이 도출(analytic)되기 때문에 유용할 것같다고 생각했습니다.  
CCDIK (Cyclic Coordinate Descent), FABRIK(Forward-and-Backward Reaching) 는 numerical 혹은 iterative 라고 합니다.  

### 문제점
- Two Bone IK 는 조인트 3개와 타겟 위치, 총 4개의 점이 필요합니다.  
- 그러나 흔히 구할 수 있는 솔루션은 2차원 평면을 가정했을 때의 솔루션입니다.  
https://www.ryanjuckett.com/analytic-two-bone-ik-in-2d/  
![image](https://github.com/yudaegam/AnimProj/assets/61501369/b8235fa0-84b1-46da-ba06-8c90deed6985)

- 이러한 솔루션은 타겟 위치가 조인트 3개와 같은 평면에 있다고 가정하거나  
 회전 축(노말 벡터)을 고정해놓고 특정 평면에 점 4개를 투영시켜놓고 계산하는 방식으로 동작합니다.  
- 따라서 기계적인 움직임을 표현하는데는 쓸 수 있으나 인체의 움직임을 표현하는데 적합하진 않습니다.  
- 그런데 분명 상용 엔진에서 사람 캐릭터에 Two Bone IK 를 적용하였는데 이건 뭘까? 다른 방법이 있을 것이다.  

### 해결 방법
https://theorangeduck.com/page/simple-two-joint#
![image](https://github.com/yudaegam/AnimProj/assets/61501369/19a6c56f-a500-451b-9d5e-e3392b702df9)




## IK 적용을 위한 최적화
IK 적용 시, 전역 좌표공간에서의 회전값이 필요합니다. 

IK 계산 과정과 결과의 시각화, 추후 개발의 용이함을 위하여,  
UI 도입 및 본 추가, 본 선택 및 조작 기능이 필요합니다.  
