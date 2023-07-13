```c++
	class Skeleton
	{
		friend class ASF;

	public:
		~Skeleton() = default;

	public:
		DirectX::XMMATRIX			getBoneMatrix(size_t index)		const;
		inline size_t				getBoneCount()				const { return _boneMatrices.size(); }
		inline size_t				getParentBoneIndex(size_t index)	const { return _parentList[index]; }
		inline std::vector<uint8_t> const&	getHierarchy()				const { return _boneHierarchy; }

	private:
		Skeleton() = default;

	private:
		std::vector<DirectX::XMFLOAT4X4>	_boneMatrices;
		std::vector<std::uint8_t>		_parentList;
		std::vector<std::uint8_t>		_boneHierarchy;
	};
```

```c++
class Animation
{
public:
	struct Frame
	{
		uint32_t		key	= std::numeric_limits<uint32_t>::max();
		DirectX::XMFLOAT4	v	= {};
	};

	struct BoneAnimation
	{
		std::vector<Animation::Frame>	scale;
		std::vector<Animation::Frame>	rotation;
		std::vector<Animation::Frame>	position;
	};
public:
	Animation() = default;
	Animation(const ASF* acclaimSkeleton, const AMC* acclaimMotion);
	~Animation() = default;

	bool			initializeAnimation(const ASF* acclaimSkeleton, const AMC* acclaimMotion);
	void			compressAnimation();
	inline size_t		getDuration()				const { return _duration; }
	inline size_t		getBoneAnimationCount()		const { return _boneAnimation.size(); }

	DirectX::XMVECTOR 	getBoneRotation(size_t boneIndex, uint32_t key, uint32_t offset = 0) const;
	DirectX::XMVECTOR	playBoneAnimationCatmullRom(std::vector<Animation::Frame> const& frames, uint32_t key, uint32_t offset = 0);
	DirectX::XMVECTOR	playBoneAnimationCatmullRomCyclic(std::vector<Animation::Frame> const& frames, uint32_t key, uint32_t offset = 0) const;
private:
	void			fitBoneAnimationCatmullRom(std::vector<Animation::Frame>& frames, float threshold = 0.00005f);
	void			fitBoneAnimationCatmullRomCyclic(std::vector<Animation::Frame>& frames, float threshold = 0.00005f);

private:
	size_t					_duration			= 0;
	std::vector<BoneAnimation>		_boneAnimation;
};
```
```c++
class AnimationController : public IAnimationController
{

public:
	AnimationController(const Animation* animation);
	~AnimationController() = default;

	void update(float deltaTime)	override;
	DirectX::XMVECTOR getBoneRotation(size_t boneIndex, uint32_t offset = 0) const override;
private:
	const Animation*				_animation		= nullptr;
};
```
```c++
class AnimationBlender : public IAnimationController
{
public:
	AnimationBlender(const Animation* base, const Animation* blend);
	~AnimationBlender() = default;

	void update(float deltaTime)override;
	void addBlendWeight(float weight);

	DirectX::XMVECTOR getBoneRotation(size_t boneIndex, uint32_t offset = 0) const override;

private:
	const Animation*	_baseAnimation	= nullptr;
	const Animation*	_blendAnimation	= nullptr;

	float				_blendWeight	= 0.5f;
	float				_blendSync		= 1.0f;
};
```
