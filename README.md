# CRTP benchmark
Comparing performance of virtual methods to CRTP
# Results
Release build
```
Number of shapes : 1000000
Iterations       : 100

Virt. single vect. : 398.517 ms
Virt. 2 vectors    : 165.035 ms
CRTP               : 119.694 ms
Simple classes     : 120.313 ms

Acceleration comparison

Gain from CRTP compared to virtual             : 3.329x
Gain from split. in 2 vec. and remove pointers : 2.415x
CRTP compared to no pointers virtual           : 1.379x
Gain from simple classes compared to virtual   : 3.312x
Simple classes compared to CRTP                : 0.995x
```

Debug build
```
Number of shapes : 1000000
Iterations       : 100

Virt. single vect. : 2010.545 ms
Virt. 2 vectors    : 540.800 ms
CRTP               : 754.919 ms
Simple classes     : 450.678 ms

Acceleration comparison

Gain from CRTP compared to virtual             : 2.663x
Gain from split. in 2 vec. and remove pointers : 3.718x
CRTP compared to no pointers virtual           : 0.716x
Gain from simple classes compared to virtual   : 4.461x
Simple classes compared to CRTP                : 1.675x
```
# Conclusions
- When we allow compiler's optimization CRTP is as fast as simple classes without inheritance. Small differences is just a noise.
- MSVC can optimize virtual methods very well if we provide predictable environment
