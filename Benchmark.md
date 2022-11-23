The current Benchmark tested a bunch of different iterations and acess techniques. However the most interesting one is the `QueryBenchmark`. 
It tests `world.Query` against `world.HPQuery` and a `world.Query(in desc, (in Entity) => { entity.Get<T>... }` variant. 

```CSHARP
public struct Transform{ float x; float y; float z; }
public struct Velocity{ float x; float y; }
```

The used structs are actually quite big, the smaller the components, the faster the query. However i wanted to create a realistic approach and therefore used a combination of Transform and Velocity. 


# NET.7
|            Method |  Amount |          Mean |         Error |      StdDev | Allocated |
|------------------ |-------- |--------------:|--------------:|------------:|----------:|
|             Query |   10000 |     20.648 us |    16.4985 us |   0.9043 us |         - |
|       EntityQuery |   10000 |     17.791 us |     1.1502 us |   0.0630 us |         - |
|       StructQuery |   10000 |      7.517 us |     5.6294 us |   0.3086 us |         - |
| StructEntityQuery |   10000 |      7.851 us |     0.9644 us |   0.0529 us |         - |
|   PureEntityQuery |   10000 |    513.765 us |   297.3252 us |  16.2974 us |         - |
|             Query |  100000 |    199.354 us |     0.8275 us |   0.0454 us |         - |
|       EntityQuery |  100000 |    200.223 us |    23.0012 us |   1.2608 us |         - |
|       StructQuery |  100000 |     75.616 us |    46.9128 us |   2.5714 us |         - |
| StructEntityQuery |  100000 |     79.390 us |     8.5673 us |   0.4696 us |         - |
|   PureEntityQuery |  100000 |  5,032.846 us | 2,116.4383 us | 116.0091 us |         - |
|             Query | 1000000 |  2,257.803 us |    52.4331 us |   2.8740 us |         - |
|       EntityQuery | 1000000 |  2,661.399 us |    74.9702 us |   4.1094 us |         - |
|       StructQuery | 1000000 |  1,556.662 us |   734.0822 us |  40.2375 us |         - |
| StructEntityQuery | 1000000 |  1,746.782 us |   627.7881 us |  34.4112 us |         - |
|   PureEntityQuery | 1000000 | 50,894.500 us | 1,944.0534 us | 106.5601 us |         - | 

# Legend

Legends
- amount    : Value of the 'amount' parameter  
- Mean      : Arithmetic mean of all measurements  
- Error     : Half of 99.9% confidence interval  
- StdDev    : Standard deviation of all measurements  
- Median    : Value separating the higher half of all measurements (50th percentile)  
- Allocated : Allocated memory per single operation (managed only, inclusive, 1KB = 1024B)  
- 1 μs      : 1 Microsecond (0.000001 sec)  