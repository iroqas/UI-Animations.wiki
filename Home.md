Welcome to the UI-Animations wiki!

```mermaid
classDiagram
class UIAnimationBase{
<<Abstract Class>>
	+LeanTweenType easeIn
	+LeanTweenType easeOut
	+UIAnimStatestate
    	+Show(float animDelay, float animLength, Canvas canvas, GameObject target, UnityAction onFinish)*
    	+Hide(float animDelay, float animLength, Canvas canvas, GameObject target, UnityAction onFinish)*
}

class UIAnimationBase:::abstract{
<<Abstract Class>>
	+LeanTweenType easeIn
	+LeanTweenType easeOut
	+UIAnimStatestate
    	+Show(float animDelay, float animLength, Canvas canvas, GameObject target, UnityAction onFinish)
    	+Hide(float animDelay, float animLength, Canvas canvas, GameObject target, UnityAction onFinish)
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
