# 애니메이션 개선
## 문제점
1. 본마다 Scale, Rotation, Translation 에 해당하는 키프레임 트랙, `std::vector<Keyframe>` 을 가지고 있습니다.  
본 개수 * 3 만큼의 `std::vector<Keyframe>` 가 생성되는 구조입니다. 데이터 파편화가 상당합니다.  
또한 비어있는 `std::vector<Keyframe>` 이 많습니다. 대부분 rotation 만 가지고 있기 때문입니다.  

```c++
struct BoneAnimation
{
  std::vector<Keyframe> scale;
  std::vector<Keyframe> rotation;
  std::vector<Keyframe> translation;
};

std::vector<BoneAnimation> _boneAnimations;
```

2. 컨트롤 포인트를 찾기 위해 키프레임 트랙마다 이진탐색을 수행합니다.  
 c++ algorithm 해더파일의 `std::upper_bound()` 함수를 사용합니다.  
 컨트롤 포인트를 저장해둘 수는 있으나, 트랙의 개수 * 컨트롤 포인트 개수(2 ~ 4개) 만큼 해당 정보가 필요합니다.  
 여기서 1. 번 문제점과 연계되어 아주 많은 컨트롤 포인트가 요구됩니다.  

3. 상체 애니메이션이 하체에 해당하는 (불필요한) 본의 정보를 가지고 있습니다. (비어있는 상태의 `std::vector<Keyframe>`)  

4. Keyframe 의 크기가 80bit 로 어중간합니다. Keyframe 은 애니메이션에서 굉장히 중요한 구조체이기 때문에 더욱 최적화가 필요합니다.  
```c++
class CompressedFrame
{
	uint16_t _keyTime	= 0;
	uint16_t _jointIndex	= 0;		
	uint16_t _v[3]		= {};
};
```
5. 쿼터니언 압축(Quantization) 방식의 개선이 필요합니다.  
 기존 방식  
 ![image](https://github.com/yudaegam/AnimProj/assets/61501369/8cc5793f-0a5b-4592-93d9-d5e1c3c1d1cc)  
 쿼터니언의 하나의 원소를 저장하는데 15비트를 사용합니다. 

## 개선 방향  
1. 본과 애니메이션 타입마다 트랙을 가지는 것이 아니라 하나의 stream 이 모든 본에 대한 애니메이션 정보를 가지도록 구현합니다.  
2. 


## 애니메이션 플레이 로직
1. 액티브배열에서 $t_{i+1}$ < t 인지 확인합니다. 아니라면 

## 결과
1. 애니메이션 임포트 후, 상체 애니메이션과 하체 애니메이션을 구분하여 생성  

 

https://github.com/yudaegam/AnimProj/assets/61501369/e9d2426b-c504-477b-a0ef-cc0d25117fa2


