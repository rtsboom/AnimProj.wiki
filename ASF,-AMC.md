ASF 는 스켈레톤, AMC 는 모션 데이터를 제공합니다.  
ASF 에서 제공하는 데이터는 전역좌표계를 기준으로 합니다.  
AMC 에서 제공하는 데이터는 로컬좌표계를 기준으로 합니다.  

ASF 의 본데이터 섹션에서 제공하는 Rotation(Axis) 정보는 Pre-Rotation 입니다.  
다시 말하면 부모 본의 Rotation 라고 할 수 있습니다.  

따라서 올바른 S, R, T 행렬을 구하고 본의 로컬 스페이스에서의 트렌스폼 행렬을 구하기 위하여 일련의 작업이 필요합니다.  
1. 해당 본의 로컬 좌표계에서의 Translation 을 계산합니다.  
![t_pose](https://github.com/yudaegam/AnimProj/assets/61501369/1266d608-9d8f-4694-9927-c02a0b5fb7d3)
![overlapped_hand_joint](https://github.com/yudaegam/AnimProj/assets/61501369/014b3461-5904-4fdf-b532-e20d8582a81e)

![animation](https://github.com/yudaegam/AnimProj/assets/61501369/24cb0154-1e25-4302-8cff-412c3cef3d75)
