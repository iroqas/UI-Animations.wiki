Welcome to the UI-Animations wiki!
# Introduction
The UIAnimationiBase is the base class of any UI animation script. This allows having a common interface for all UI animations.

# Dependencies
* Requires LeanTween asset.

# Diagram

```mermaid
classDiagram

class MonoBehaviour


class UIAnimationBase{
<<Abstract Class>>
	+LeanTweenType easeIn
	+LeanTweenType easeOut
	+UIAnimState state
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

MonoBehaviour <|-- UIAnimationBase 
UIAnimationBase *-- UIAnimState

```

# Elements explained

## class UIAnimationBase
This class represents the abstraction of a UI animation.

### LeanTeenType easeIn
Allows choosing which kind of ease will be used to handle the transition from **hidden** to **shown**.

### LeanTeenType easeOut
Allows choosing which kind of ease will be used to handle the transition from **shown** to **hidden**.

### UIAnimState state
Represents the current state of the animation. Check details [here](## Enum UIAnimState).

## Enum UIAnimState
