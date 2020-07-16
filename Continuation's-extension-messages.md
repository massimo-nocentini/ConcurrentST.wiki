# `Continuation>>#prependBlock:`

This message returns a new continuation that will evaluate the block given as argument and throw the result to the continuation. The implementation is somewhat tricky:
```smalltalk
prependBlock: aBlock
    ^ self class currentDo: [ :k1 | 
          self value:
              (aBlock value: (self class currentDo: [ :k2 | k1 value: k2 ])) ]
```
The continuation bound to `k2` will pass its argument to `aBlock`; then, we use the continuation bound to `k1` to pass `k2` out as the result of `#prependBlock:`. Such message is dispatched by `BlockClosure` objects
```smalltalk
<- anObject
    ^ anObject prependBlock: self
```
and stressed by the corresponding test case
```smalltalk
testPrependBlock
    self
        assert: (Continuation currentDo: [ :k | 
                 | kk |
                 kk := [ :v | v + 1 ] <- k.
                 2 + (kk value: 3) ])
        equals: 4.
    self
        assert: (Continuation currentDo: [ :k | 
                 | kk |
                 kk := [ :v | v + 1 ] <- k.
                 (k value: 2) + (kk value: 3) ])
        equals: 2.
    self
        assert: (Continuation currentDo: [ :k | 
                 | kk |
                 kk := [ :v | v + 1 ] <- k.
                 (kk value: 3) + (k value: 2) ])
        equals: 4
```
A `Continuation` includes the exception handler context of the point at which it was bound. Thus, if evaluation of `aBlock` raises an exception, control will be passed to the handler that was in effect when `#prependBlock:` was sent:
```smalltalk
testPrependBlockRaisingException
    self
        assert: ([ 
             Continuation currentDo: [ :k | 
                 | kk |
                 kk := [ :v | Error signal ] <- k.
                 2 + (kk value: 3) ] ]
                 on: Error
                 do: [ 0 ])
        equals: 0.
    self
        assert: ([ 
             Continuation currentDo: [ :k | 
                 | kk |
                 kk := [ :v | Error signal ] <- k.
                 (k value: 2) + (kk value: 3) ] ]
                 on: Error
                 do: [ 0 ])
        equals: 2
```