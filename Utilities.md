## SequentialAnimationFX

SequentialAnimationFX plays a list of Animations in sequential order.

### Exemples :
```
SequentialAnimationFX sequentialAnimationFX 
    = new SequentialAnimationFX(text, new BounceIn(), new BounceOut());
sequentialAnimationFX.play();
```
With different nodes for each animations
```
SequentialAnimationFX sequentialAnimationFX 
    = new SequentialAnimationFX(new BounceIn(text1), new BounceOut(text2));
sequentialAnimationFX.play();
```