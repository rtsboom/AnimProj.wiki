# 애니메이션 개선
## 문제점
### 본마다 Scale, Rotation, Translation 에 해당하는 키프레임 트랙, `std::vector<Keyframe>` 을 가지고 있습니다.  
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

### 컨트롤 포인트를 찾기 위해 키프레임 트랙마다 이진탐색을 수행합니다.  
 c++ algorithm 해더파일의 `std::upper_bound()` 함수를 사용합니다.  
 컨트롤 포인트를 저장해둘 수는 있으나, 트랙의 개수 * 컨트롤 포인트 개수(2 ~ 4개) 만큼 해당 정보가 필요합니다.  
 여기서 1. 번 문제점과 연계되어 아주 많은 컨트롤 포인트가 요구됩니다.  

### 상체 애니메이션이 하체에 해당하는 (불필요한) 본의 정보를 가지고 있습니다. (비어있는 상태의 `std::vector<Keyframe>`)  
반대로 하체도 마찬가지로 상체 애니메이션 정보를 가지게 됩니다.

### Keyframe 의 크기가 80bit 로 어중간합니다. Keyframe 은 애니메이션에서 굉장히 중요한 구조체이기 때문에 더욱 최적화가 필요합니다.  
```c++
class CompressedFrame
{
	uint16_t _trackIDs	= 0;		
	uint16_t _keyTime	= 0;
	uint16_t _v[3]		= {};
};
```
### 쿼터니언 압축(Quantization) 방식의 개선이 필요합니다.  
 기존 방식  
 ![image](https://github.com/yudaegam/AnimProj/assets/61501369/8cc5793f-0a5b-4592-93d9-d5e1c3c1d1cc)  
 쿼터니언의 하나의 원소를 저장하는데 15비트를 사용합니다.  
 나머지 3비트는 쿼터니언의 가장 큰 원소의 자리와 부호를 저장하기 위해 사용합니다.  

## 개선 방향  
### 본과 애니메이션 타입마다 트랙을 가지는 것이 아니라 하나의 트랙이 모든 애니메이션 키프레임을 가지도록 구현합니다.  
```c++
class CompactAnimation
{
  std::vector<CompactKeyframe>			_keyframes;
  std::vector<uint16_t>				_trackIDs;
  std::vector<AnimationTrackHeader>		_trackHeaders;
}
```
### 키프레임을 64비트 구조체로 만듭니다.  
 키프레임 구조체에서 트랙(본) ID 정보를 제거합니다.  
 트랙ID 정보는 다른 배열에 따로 저장합니다.  
 캐시 라인 정렬로 인한 성능향상을 기대할 수 있습니다.  
 키프레임을 그대로 컨트롤 포인트로 활용할 수 있습니다.  
 
```c++
while (_cursor < _animation.getKeyframes().size())
{
	uint16_t trackID = _animation.getTrackIDs()[_cursor];
	auto& controlPoints = _activeKeys[trackID];
	if (controlPoints[2].keytime < elipsedFrame)
	{
		controlPoints[0] = controlPoints[1];
		controlPoints[1] = controlPoints[2];
		controlPoints[2] = controlPoints[3];
		controlPoints[3] = _animation.getKeyframes()[_cursor];
		
		_cursor++;
	}
	else
		break;
}
```

### 쿼터니언 압축 개선  
 쿼터니언의 각 원소를 저장하는데 16비트, half 를 사용합니다.  
 이로써 백터(스케일, 트렌지션), 쿼터니언 모두 half 를 사용합니다.
 DirectXMath 라이브러리의 도움을 받아 half -> float, float -> half 변환에 SIMD 활용이 가능합니다.  

 쿼터니언의 가장 큰 원소의 자리와 부호를 위한 3비트를 key time 에 저장합니다.  
 애니메이션의 FPS 는 120 이고, 13비트로 0 ~ 8,191 까지의 수를 표현할 수 있으니 68초 가량의 애니메이션까지 저장할 수 있습니다.   

```c++
struct CompactKeyframe
{
	union
	{
		uint16_t				v[4]		= {};
		DirectX::PackedVector::XMHALF4		asHalf4;
		DirectX::PackedVector::XMUSHORT4	asUShort4;

		struct
		{
			uint16_t x;
			uint16_t y;
			uint16_t z;

			uint16_t	keytime	: 13;
			uint16_t	opt_1	: 2;
			uint16_t	opt_0	: 1;
		};
	};

	static CompactKeyframe createFromQuaternion(DirectX::XMVECTOR Q);
	static CompactKeyframe createFromVector(DirectX::XMVECTOR V);

	DirectX::XMVECTOR decompressAsQuaternion()	const;
	DirectX::XMVECTOR decompressAsVector()		const;
};
```  


## 결과
1. 애니메이션 임포트 후, 컴팩트한 상하체 애니메이션을 생성할 수 있습니다.  
2. 개선에 대한 성능 향상을 측정하고자 하였으나 실패하였습니다.  
  

https://github.com/yudaegam/AnimProj/assets/61501369/e9d2426b-c504-477b-a0ef-cc0d25117fa2


