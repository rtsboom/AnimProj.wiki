# 구현 목표: 오브젝트 풀을 구현하되, 인스턴스드 랜더링과 연계가 되도록 구현  
캐릭터 200개 랜더링할 때
캐릭터 1개마다 본을 표현하는 매쉬(큐브) 41개, 본과 본 사이 표현하는 매쉬(기둥) 41개  
캐릭터 하나 당 매쉬 82개를 랜더링 -> 캐릭터 1개마다 매트릭스가 82개 필요합니다.  

Directx11 에서 상수 버퍼(constant buffer) 1개 당 64KB까지 업로드 가능합니다.  
따라서 상수 버퍼 1개 당 매트릭스 1024 개를 업로드할 수 있습니다. (64Byte * 1024 = 64KB)  

41 * 200 = 8200  
8200 / 1024 = 8.007, 올림하여 매쉬(큐브, 기둥)마다 9개의 상수 버퍼가 필요합니다.  
총 18개의 상수 버퍼가 생성됩니다.  
한 번의 드로우콜에 매쉬 인스턴스들을 1024개씩 랜더링하여, 18번의 드로우콜으로 캐릭터 200개를 랜더링하였습니다.  
![image](https://github.com/yudaegam/AnimProj/assets/61501369/b23aa9d0-667d-44c2-8c42-57c0bb2402fb)

https://github.com/yudaegam/AnimProj/assets/61501369/de702b7b-6044-4075-9a71-d9ff0cdb710e

## 구현 세부사항
- OOP 를 포기하고, 완전히 데이터 중심적으로 개발(Data Oriented Design)한다면 쉽게 구현할 수 있습니다.  
 그러나 게임엔진과 거리가 멀어집니다.  

- 캐릭터가 컴포넌트를 가지는 구조를 유지한 채(게임엔진의 성질을 유지한 채) 매트릭스만 컴팩트한 상태를 만들자.  
- 컴포넌트 단계에서 sparse-dense array 구조를 도입(ECS 아키택처, [entt](https://skypjack.github.io/2020-08-02-ecs-baf-part-9/) 라이브러리에서 사용하는 방식)  


```c++
	class Character
	{
	public:
		Character(ID3D11Device* device);
		Character(Character& other) = delete;
		Character(Character&& other) noexcept;
		~Character();

		Character& operator=(Character const& other) = delete;
		Character& operator=(Character&& other) noexcept;

	public:
		void update(float deltaTime, ID3D11DeviceContext* deviceContext);
		void processInput(float deltaTime);
		void setPosition(float x, float y, float z);

	public:
		float								_moveTime			= 0.0f;
		float								_jumpTime			= 0.0f;
		float								_attackTime			= 0.0f;
		bool								_isMoving			= false;
		bool								_isJumping			= false;
		bool								_isAttacking			= false;

	public:
		SkeletonComponent*			_skeletonComp;
		std::shared_ptr<SceneComponent>		_sceneComp;
		std::shared_ptr<AnimationComponent>	_animationComp;
	};
```

```c++
	class SkeletonComponent
	{
		friend class SkeletonRenderingSystem;
	public:
		~SkeletonComponent();
		SkeletonComponent(const Skeleton& skeleton, DirectX::XMFLOAT4X4* boneGTs, DirectX::XMFLOAT4X4* boneToBoneGTs);
		
	private:
		static std::vector<uint32_t>				_s_ownerIDs;
		static std::vector<DirectX::XMFLOAT4X4>			_s_boneMatrixPool;
		static std::vector<DirectX::XMFLOAT4X4>			_s_boneToBoneMatrixPool;
		static std::vector<std::unique_ptr<SkeletonComponent>>	_s_components;

	public:
		static void create(SkeletonComponent** skeletonComp, const Skeleton& skeleton);
		static void destroy(SkeletonComponent** skeletonComp);
	
	public:
		void update(const Transform* pose, DirectX::XMVECTOR const& worldPosition, DirectX::XMVECTOR const& QWorldRotation);

	private:
		const Skeleton*					_skeleton				= nullptr;

		DirectX::XMFLOAT4X4*				_boneGTs;
		DirectX::XMFLOAT4X4*				_boneToBoneGTs;
	};
```

```c++
	class SkeletonRenderingSystem
	{
	public:
		SkeletonRenderingSystem();
		~SkeletonRenderingSystem();
		SkeletonRenderingSystem(SkeletonRenderingSystem const&)	= delete;
		SkeletonRenderingSystem(SkeletonRenderingSystem&&)	= delete;

	public:
		void update(ID3D11Device* device, ID3D11DeviceContext* deviceContext);
		void render(ID3D11DeviceContext* deviceContext, const Mesh* boneMesh, const Mesh* boneToBoneMesh);

	private:
		std::vector<ComPtr<ID3D11Buffer>>	_boneWorldCBuffers;
		std::vector<ComPtr<ID3D11Buffer>>	_boneToBoneWorldCBuffers;
	};
```

## 한계 및 고려사항
- 컴포넌트마다 중복되는 코드가 발생합니다. (스태틱 변수들)  
 탬플릿을 하드하게 사용해야 합니다. 탬플릿을 사용한다는 느낌을 넘어서 메타프로그래밍이 되어버립니다.  