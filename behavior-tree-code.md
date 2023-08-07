```c++
#include <iostream>
#include <vector>
#include <cassert>
#include <functional>

struct IDui16
{
	uint16_t id : 15;
	uint16_t isNull : 1;
};

using BehaviorID = IDui16;
class BehaviorTree;
class BehaviorTreeComponent
{
	friend BehaviorTree;
public:
	BehaviorTreeComponent(const BehaviorTree& behaviorTree) : behaviorTree(&behaviorTree) {}
	~BehaviorTreeComponent() = default;

private:
	const BehaviorTree* behaviorTree = nullptr;
	std::vector<BehaviorID> _behaviorStack;
};
class BehaviorTree
{
public:
	enum class Status
	{
		Invalid,
		Success,
		Failure,
		Running,
	};

	struct Node abstract // 16Bytes, because of virtual table (align of 8Bytes);
	{
		BehaviorID	parent;
		BehaviorID	nextSibling;
		BehaviorID	firstChild;

		virtual Status	onUpdate(BehaviorTreeComponent& component)				abstract;
		virtual void	onStart(BehaviorTreeComponent& component)				abstract;
		virtual void	onEnd(BehaviorTreeComponent& component, Status status)	abstract;
	};

	struct Composite abstract : Node
	{
		BehaviorID currentChild;
		BehaviorID getChild
	};

	struct Select final : Composite
	{
		virtual Status	onUpdate(BehaviorTreeComponent& component)				override
		{

		}
		virtual void	onStart(BehaviorTreeComponent& component)				override
		{

		}
		virtual void	onEnd(BehaviorTreeComponent& component, Status status)	override
		{
			if (child)
		}
	};

	struct Sequence final : Composite
	{
		virtual Status	onUpdate(BehaviorTreeComponent& component)				override
		{}
		virtual void	onStart(BehaviorTreeComponent& component)				override
		{}
		virtual void	onEnd(BehaviorTreeComponent& component, Status status)	override
		{}
	};

	struct Decorator : Node
	{

	};

	struct Action : Node
	{

	};

public:
	void update(float deltaTime, BehaviorTreeComponent& component)
	{
		if (component._behaviorStack.empty())
		{
			_tree[0]->onStart(component);
			component._behaviorStack.push_back(BehaviorID{ 0, 0 });
		}

		const BehaviorID currentBehavior = component._behaviorStack.back();
		
	
		const Status status = _tree[currentBehavior.id]->onUpdate(component);
		if (status != Status::Running)
		{
			this->endAction(component, status);
		}
	}

	void endAction(BehaviorTreeComponent& component, Status status)
	{
		assert(!component._behaviorStack.empty());
		_tree[component._behaviorStack.back().id]->onEnd(component, status);
		component._behaviorStack.pop_back();
	}

private:
	// Represent tree
	// The children are gathered in order.
	std::vector<Node*> _tree;
};

class AIController {};

int main()
{
	static BehaviorTree bt;
	BehaviorTreeComponent component(bt);
	bt.update(1.0f, component);

	return 0;
}
```