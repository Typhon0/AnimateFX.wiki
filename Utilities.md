## SequentialAnimationFX

SequentialAnimationFX plays a list of animations in sequential order.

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

## ParallelAnimationFX

ParallelAnimationFX plays a list of animations in parallel.

### Exemples :
```
ParallelAnimationFX parallelAnimationFX 
    = new ParallelAnimationFX(text, new BounceIn(), new BounceOut());
parallelAnimationFX.play();
```
With different nodes for each animations
```
ParallelAnimationFX parallelAnimationFX 
    = new ParallelAnimationFX(new BounceIn(text1), new BounceOut(text2));
parallelAnimationFX.play();
```