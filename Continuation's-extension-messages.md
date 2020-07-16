```smalltalk
prependBlock: aBlock
    ^ self class currentDo: [ :k1 | 
          self value:
              (aBlock value: (self class currentDo: [ :k2 | k1 value: k2 ])) ]
```
dispatched by `BlockClosure`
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