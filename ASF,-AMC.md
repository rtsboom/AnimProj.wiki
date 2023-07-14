ASF 는 스켈레톤, AMC 는 모션 데이터를 제공합니다.  
ASF 에서 제공하는 데이터는 전역좌표계를 기준으로 합니다.  
AMC 에서 제공하는 데이터는 로컬좌표계를 기준으로 합니다.  

ASF 의 본데이터 섹션에서 제공하는 Rotation(Axis) 정보는 Pre-Rotation 입니다.  
다시 말하면 부모 본의 Rotation 라고 할 수 있습니다.  

따라서 올바른 본의 로컬 좌표계 기준의 트렌스폼 행렬을 구하기 위하여 일련의 작업이 필요합니다.  
1. 각 본의 전역 좌표계 기준의 Translation 을 로컬 좌표계 기준의 Translation 으로 변환합니다.  
$Dir_{local} R_{global} = Dir_{global}$  
$Dir_{local} = Dir_{global} R_{global}^{-1}$

2. 각 본의 전역 좌표계 기준의 Rotation 을 로컬 좌표계 기준의 Rotation 으로  변환합니다.  
$R_{global} = R_{local} R_{Pglobal}$  
$R_{local} = R_{global} R_{Pglobal}^{-1}$

3. 로컬 좌표계 기준의 Rotation 을 부모 본으로 전달합니다.
4. 3번 과정에서 부모가 자식을 여러개 가지는 경우, 더미 본을 추가합니다.

![Inkedimage006](https://github.com/yudaegam/AnimProj/assets/61501369/82291c33-4655-483c-98ab-79d61e345763)





![t_pose](https://github.com/yudaegam/AnimProj/assets/61501369/1266d608-9d8f-4694-9927-c02a0b5fb7d3)


![hand](https://github.com/yudaegam/AnimProj/assets/61501369/55ce8f68-66d1-4822-a1e3-118253e20a61)



```c++
std::vector<uint8_t> newHierarchy;
for (size_t boneIndex : _boneHierarchy)
{
	_boneRotations[boneIndex] = XMFLOAT4{ 0.f, 0.f, 0.f, 1.f };

	newHierarchy.push_back(static_cast<uint8_t>(boneIndex));

	// find all children of this bone
	std::vector<size_t> childs;
	auto it = _parentList.begin();
	while ((it = std::find(it, _parentList.end(), static_cast<uint8_t>(boneIndex))) != _parentList.end())
	{
		childs.push_back(std::distance(_parentList.begin(), it));
		it++;
	}

	if (childs.size() == 1)
	{
		_boneRotations[boneIndex] = correctRotations[childs.front()];
		continue;
	}

	for (size_t childIndex : childs)
	{
		const size_t dummyBoneIndex = _boneRotations.size();
		newHierarchy.push_back(static_cast<uint8_t>(dummyBoneIndex));
		_parentList[childIndex] = static_cast<uint8_t>(dummyBoneIndex);

		_boneRotations.push_back(correctRotations[childIndex]);
		_boneTranslations.emplace_back();

		_parentList.push_back(static_cast<uint8_t>(boneIndex));
	}
}

_boneHierarchy = newHierarchy;
```