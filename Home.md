
![result2023-07-10 101535](https://github.com/yudaegam/AnimProj/assets/61501369/e162e1e9-908d-4775-ba2e-44443f19e2d2)

## 1. Win32, D3D11 랜더링 환경(프레임워크) 구축 
링크:https://github.com/microsoft/DirectX-Graphics-Samples/tree/master/Samples/Desktop/D3D12HelloWorld   
마이크로소프트의 DirectX Graphics Samples 중 D3D12HelloWorld 프로젝트 참고하여 랭더링 황경을 구축하였습니다.  

## 2. ASF, AMC 파일 기반 랜더링 및 애니메이션
### ASF
ASF 파일은 본(뼈)의 방향과 길이와 회전 정보를 제공합니다.  
주의할 점은, 방향과 회전 정보가 전역좌표계를 기준으로 합니다.  
또한 위치(Translation) 정보가 따로 없어서(root만 제공), 방향과 길이 정보를 활용하여 위치 정보를 계산해야 합니다.  

### "ASF 에서 제공하는 초기 회전정보와 방향 정보는 전역 좌표계를 기준으로 합니다." 에 대한 보충 설명
보편적인 애니메이션의 구현은 로컬 좌표계에서의 트랜스폼 행렬을 루트 노드(조인트)까지 누적하여 곱하는 형태로 구현합니다.  
트랜스폼 행렬(M) 은 스케일 행렬(S) * 회전행렬(R) * 이동행렬(T) 을 계산하여 구합니다.  
즉 어떤 노드의 전역 좌표계에서의 트랜스폼 행렬(M) 은  
해당 노드의 로컬 좌표계에서의 SRT 행렬과 부모 노드의 로컬 좌표계에서의 SRT 행렬을 곱하는 형태를 루트노드까지 누적하여 구합니다.  
$S * R * T * S_p * R_p * T_p * ... * S_{root} * R_{root} * T_{root}$  
위의 수식에서 모든 행렬은 각 노드의 로컬 좌표계 기준입니다.  

그런데 ASF 에서 제공하는 각 노드의 회전과 방향 정보는 전역좌표계를 기준으로 하기 때문에  
방향정보와 길이를 곱하여 생성한 이동 행렬은 전역 좌표계를 기준으로한 각 노드의 평행이동을 의미합니다.  
v = dir * length * unit_length  
T = TranslationFromVector(v)  

따라서 중간에 회전행렬을 곱하지 않고 이동행렬만 누적해야 스켈레톤을 올바르게 랜더링할 수 있습니다.  
$T * T_p * ... * T_{root}$  
위의 수식의 모든 행렬은 전역 좌표계 기준입니다.  

## AMC
AMC 는 각 본(뼈) 의 초기 상태에서 상대적인 변화에 대한 정보를 제공합니다.  
즉 기존의 회전 정보를 교체하는 개념이 아니라 기존의 회전 정보에 각 프레임의 회전 정보를 누적해야 합니다.  
또한 AMC 에서 제공하는 정보는 로컬 좌표계를 기준으로 합니다. 따라서 회전 정보를 누적할 시 다음과 같은 수식을 따릅니다.  
$R' = R^{-1} * R_m * R$
- $R'$ :  모션이 적용된 새로운 회전 행렬입니다. 전역 좌표계 기준입니다.  
- $R_m$ : 각 프레임에서의 추가적인 회전 행렬입니다. 로컬 좌표계 기준입니다.  

즉 위의 수식의 직관적인 해석은,  
전역좌표계의 어떤 백터 v 를  
$R^{-1}$ 을 곱하여 해당 노드의 로컬 좌표계로 변환하고  
추가적인 회전($R_m$)을 수행한 뒤  
다시 전역 좌표계로 되돌린다. 입니다.  

다시 말해 $R'$ 좌측에 오게 될 행렬이나 벡터는 전역좌표계를 기준으로 하고, 계산 결과 또한 전역좌표계를 기준으로 합니다.  
이를 부모노드로부터의 영향력과 이동행렬을 고려하여 다시 나타내면 아래와 같습니다.  
$M =  R^{-1}  *  R_m  *  R  *  T  *  R_p^{-1}  *  R_{mp}  *  R_p  *  T_p * ... *  R_{root}^{-1}  *  R_{mroot}  *  R_{root}  *  T_{root}$  
여기서 모든 노드에서의 $R_m$ 이 단위행렬 $I$ 이라고 가정하면 아래와 같은 식이 유도됩니다.

$M =  R^{-1}  *  I  *  R  *  T  *  R_p^{-1}  *  I  *  R_p  *  T_p  * ... *  R_{root}^{-1}  *  I  *  R_{root}  *  T_{root}$  
$M =  R^{-1}  * R  *  T  *  R_p^{-1}  *  R_p  *  T_p  * ... *  R_{root}^{-1}  *  R_{root}  *  T_{root}$  
$M =  T  *  T_p  * ... *  T_{root}$  

결국 $R_m = I$ 라면 앞서 말씀드린  
"중간에 회전행렬을 곱하지 않고 이동행렬만 누적해야 스켈레톤을 올바르게 랜더링할 수 있습니다."  
와 같은 결과를 보이고 있음을 알 수 있습니다.


### 주요 구현사항
```c++
struct Bone
{
	// quaternion;
	DirectX::XMFLOAT4	rotation	= { 0.0f, 0.0f, 0.0f, 1.0f };

	// direction * length * unit_length;
	DirectX::XMFLOAT4	direction	= {};
};

// class Skeleton
private:
	// contain bone data
	std::vector<Skeleton::Bone>	_boneList;

	// indices of parent bone
	std::vector<std::uint8_t>	_parentList;

	// sorted indices of bone along depth first search
	std::vector<std::uint8_t>	_DFSPath;

// class Animation
private:
	size_t _boneCount	= 0;
	size_t _frameCount	= 0;

	// represent two dimensional array from
	// 1. frame index
	// 2. bone index
	std::vector<DirectX::XMFLOAT4> _rotations;
	std::vector<DirectX::XMFLOAT4> _positions;

```


## 3. 양자화(Quantization)
링크 : https://technology.riotgames.com/news/compressing-skeletal-animation-data  
128bit FLOAT4 벡터를 48bit 로 압축합니다.  
32bit float 을 15bit 로 압축합니다.  
최종적으로 15bit 로 압축한 float 3개와 제외된 원소의 자리를 알려주는 2bit, 제외된 원소의 부호를 나타내기위한 1bit 로 총 48bit 가 구성됩니다.
1. FLOAT4 벡터를 정규화(Normalize) 합니다. (혹은 정규화 되어있다고 가정합니다.)
2. 정규화된 벡터의 가장 큰 원소를 제외합니다.  
3. 벡터의 가장 큰 원소을 제외한 나머지 원소들의 합은 $1\over\sqrt{2}$ 보다 작거나 같습니다.  
   따라서 어떤 원소의 범위는 $- {1\over\sqrt{2}} \leq E \leq {1\over\sqrt{2}}$ 입니다.  
4. float 형인 원소의 범위를 15비트 정수의 범위와 매핑합니다.  
   $- {1\over\sqrt{2}} \leq E \leq {1\over\sqrt{2}}  \Rightarrow  -(2^{14} -1) \leq E' \leq 2^{14} -1$ 
5. 이 때 0.000043 부동소수점 정확도를 보장합니다.  
   0.000043 이라는 수치는 아래의 수식에서 도출됩니다.  
${1\over(2^{14} * \sqrt{2})} = 4.3161007213974700872907548196597e^{-5}$

### 정규화된 벡터에서 가장 큰 원소를 제외한 나머지 원소들의 합이 $1\over\sqrt{2}$ 보다 작거나 같은 이유
$x^2 +y^2 + z^2 + w^2 = 1$ 에서  
예를 들어 x 가 가장 큰 원소라고 가정하고  
나머지 원소들의 제곱의 합을 $y^2 + z^2 + w^2 = Y^2$ 라고 둡니다.  
그리고 $x^2 + Y^2 = 1$ 에서 원의 방정식에 의해서 이러한 성질이 성립합니다.  

![image](https://github.com/yudaegam/AnimProj/assets/61501369/6d2fac6f-0023-46de-9d7c-e9e9e147318b)
 
### 양자화 구현 주요사항
- 48bit 크기의 자료구조를 따로 두지 않습니다.  
- 양자화된 값을 임시로 저장하거나 매개변수에 저장할 때 uint64_t 를 활용합니다.
- 양자화된 값을 48bit 크기에 딱 맞게 저장할 때는 uint16_t 3개짜리 배열을 사용합니다.


```c++
uint16_t _v[3] = {};

void setQuantized(uint64_t quantized)
{
	std::memcpy(_v, &reinterpret_cast<uint16_t*>(&quantized)[1], 6);
}
```

## 커브 피팅, 캣멀롬 스플라인(진행 중)
DirectXMath 라이브러리의 XMVectorCatmullRom 함수를 활용하여 캣멀롬 스플라인을 계산합니다.  
최종적으로 컨트롤 포인트의 배열을 (선별된 애니메이션 프레임) 반환하는 것이 목표입니다.  
컨트롤 포인트 사이 구간의 오차값을 계산하여 가장 큰 오차값을 가지는 구간에 컨트롤 포인트를 추가합니다.  
라이엇게임즈에서 제공한 정보에서는 해당 구간의 정중앙에 컨트롤 포인트를 추가한다고 설명합니다.  
저는 일단 가장 큰 오차값이 발생하는 그 프레임에 컨트롤 포인트를 추가하도록 구현하였습니다.  
추후 알고리즘을 개선하면서 수정할 예정입니다. 

### 문제점
1. 제외된 프레임을 보간하여 애니메이션을 재생할 수 있는 기능을 구현하여야 합니다. (진행 중)    
2. 적합한 임계값(threshold) 를 찾아야 합니다.  
   직접 임계값을 수정하면서 애니메이션이 어떻게 변화하는지 관찰할 수 있는 인터페이스가 필요합니다.  
3. 가장 큰 오차값이 발생하는 구간을 찾는 알고리즘을 단순 순회로 구현하고 있어 상당히 속도가 느립니다.  
   구간마다 오차값을 저장해놓고, 컨트롤 포인트가 추가되면서 영향을 받는 구간만 업데이트 하는 식의 접근을 시도할 생각입니다.

## CompressedFrame (CACHE-FRIENDLY DATA ORGANIZATION)
커브 피팅 이후 생성된 컨트롤 포인트의 배열에 기반하여  
CompressedFrame 데이터를 생성합니다.  
CompressedFrame 데이터는 라이엇 게임즈에서 제공하는 정보와 동일하게 설정하였습니다.  
CompressedFrame 을 활용하여 애니메이션을 재생하는 기능을 현재 구현 중에 있습니다.  

```c++
std::vector<CompressedFrame> frames;
frames.reserve(controlPoints.size());

for (size_t p : controlPoints)
{
	CompressedFrame frame = {};
	frame.setChannelType(ChannelType::Rotation);
	frame.setJointIndex(static_cast<uint16_t>(boneIndex));
	frame.setKeyTime(static_cast<uint16_t>(p));
	frame.setQuantized(Quantization::quantize(pAnimation->getRotation(p, boneIndex)));

	frames.push_back(frame);
}
```

```c++
enum class ChannelType : uint16_t
{
	Scale, Rotation, Translation, Direction
};

class CompressedFrame
{
public:
	CompressedFrame();
	~CompressedFrame() = default;

	void			setChannelType(ChannelType type);
	ChannelType		getChannelType()					const;

	void			setJointIndex(uint16_t jointIndex);
	uint16_t		getJointIndex()						const;

	void			setKeyTime(uint16_t keyTime);
	uint16_t		getKeyTime()						const;

	void			setQuantized(uint64_t quantized);
	uint64_t		getQuantized()						const;

private:
	uint16_t _keyTime	= 0;		// The time interval is 1/120 second. 
	uint16_t _jointIndex	= 0;		// Most significant two bits of this 8bit index contains channel type info.

	// Payload, which can be a quantized 3d vector or a quantized quaternion
	// depending on what type of channel this data belongs to
	uint16_t _v[3]			= {};
};
```



