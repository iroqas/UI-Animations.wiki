Welcome to the UI-Animations wiki!
# Introduction
The UIAnimationiBase is the base class of any UI animation script. This allows having a common interface for all UI animations.

# Diagram

```mermaid
classDiagram
class UIAnimationBase{
<<Abstract Class>>
	+LeanTweenType easeIn
	+LeanTweenType easeOut
	+UIAnimStatestate
	+FindTarget()
    	+Show(float animDelay, float animLength, Canvas canvas, GameObject target, UnityAction onFinish)*
    	+Hide(float animDelay, float animLength, Canvas canvas, GameObject target, UnityAction onFinish)*
}

class UIAnimState{
    	<<enumeration>>
    	SHOWN
    	HIDDEN
    	TRANSITIONING_TO_SHOW
    	TRANSITIONING_TO_HIDE
}

UIAnimationBase *-- UIAnimState

```

# Elements explained

## 