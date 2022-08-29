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

	+GetTarget()*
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
Represents the current state of the animation. Check details [here](##Enum-UIAnimState).

### <<abstract>> void GetTarget()
Returns the target of the animation. This is usually the GameObject's reference that contains the UI Animation script.

### <<abstract>> void Show(float animDelay, float animLength, Canvas canvas, GameObject target, UnityAction onFinish)
Triggers the transition from Hidden to Shown. 

* _float animDelay_: Time to wait before animation starts.
* _float animLength_: The time that will last the animation.
* _Canvas canvas_: Reference to the canvas where the target GameObject it's been represented.
* _UnityAction onFinish_: Callback that will be called when the animation is finished.


### <<abstract>> void Hide(float animDelay, float animLength, Canvas canvas, GameObject target, UnityAction onFinish)
Triggers the transition from Shown to Hidden. 

* _float animDelay_: Time to wait before animation starts.
* _float animLength_: The time that will last the animation.
* _Canvas canvas_: Reference to the canvas where the target GameObject it's been represented.
* _UnityAction onFinish_: Callback that will be called when the animation is finished.


## Enum UIAnimState
