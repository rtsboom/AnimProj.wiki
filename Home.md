
![image](https://github.com/yudaegam/AnimProj/assets/61501369/a0314b99-6baa-4aa7-aef1-1d7fdacb4eb4)

## 1. Win32, D3D11 랜더링 환경(프레임워크) 구축 
[마이크로소프트 그래픽스 샘플](https://github.com/microsoft/DirectX-Graphics-Samples/tree/master/Samples/Desktop/D3D12HelloWorld) 참고하여 작성하였습니다.  

## 2. ASF, AMC 파일 기반 랜더링 및 애니메이션
ASF 파일은 본(뼈)의 방향과 길이와 회전 정보를 제공합니다.  
주의할 점은, 방향과 회전 정보가 전역좌표계를 기준으로 합니다.  
또한 위치(Translation) 정보가 따로 없어서(root만 제공), 방향과 길이 정보를 활용하여 위치 정보를 계산해야 합니다.  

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

## 커브 피팅, 캣멀롬 스플라인

