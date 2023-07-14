## 스켈레톤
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
## 애니메이션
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
## 애니메이션 컨트롤러(플레이어)
```c++
class IAnimationController
{
public:
	IAnimationController() = default;
	virtual ~IAnimationController() = default;

	virtual void			update(float deltaTime);
	virtual DirectX::XMVECTOR	getBoneRotation(size_t boneIndex, uint32_t offset = 0) const abstract;


	void play();
	void pause();
	void reset();
	void setCyclic(bool onoff);
	bool isRunning() const;
	void addBlendWeight(float weight);

protected:
	bool				_isRunning	= true;
	bool				_isCyclic	= true;
	float				_runningTime	= 0.0f;
	float				_blendWeight	= 0.0f;
	std::vector<DirectX::XMVECTOR>	_rotations;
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
	const Animation*	_animation	= nullptr;
};
```
```c++
class AnimationBlender : public IAnimationController
{
public:
	AnimationBlender(const Animation* base, const Animation* blend);
	~AnimationBlender() = default;

	void update(float deltaTime)override;

	DirectX::XMVECTOR getBoneRotation(size_t boneIndex, uint32_t offset = 0) const override;

private:
	const Animation*	_baseAnimation	= nullptr;
	const Animation*	_blendAnimation	= nullptr;

	float			_blendSync	= 1.0f;
};
```
### Idle to Walk
![IdleWalk](https://github.com/yudaegam/AnimProj/assets/61501369/db373ccd-4081-4a4d-b7b0-2c9d7453510f)
### Walk to Run
![WalkRun](https://github.com/yudaegam/AnimProj/assets/61501369/4e685500-0e06-41b4-972e-cb934291c422)

