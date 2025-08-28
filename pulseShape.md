### Function Call

```
function filterCoeffs = pulseShape(pulseType, SpS, N, alpha, Ts)
```

- nrz
- rrc

只有rrc需要后面的参数

N=1024 default.总函数中为paramTx.Ntaps

alpha as the升余弦参数paramTx.alphaRRC

Ts为symbol时间