# Random

This is a wrapper of the random C functions.

## Set seed

```c++
// set manual seed
unsigned int seed = 687687;
fwk::Random::setSeed(seed);

// or
// equivalent to fwk::Random::setSeed(time(NULL));
fwk::Random::init();
```

## Get int

```c++
// get nb between 0 and 2 (inclusive)
uint32_t nb = fwk::Random::getInt(0, 2);
```
