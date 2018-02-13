# ByteArray

A ByteArray is a raw data container. The actual content doesn't matter, only the size and maximum size.

The ByteArray class is pooled (see [the pool wiki](https://github.com/gautier-lefebvre/cppframework/wiki/Pool)).

This wiki is an overview of the class, to get a complete description, see the [doxygen documentation](https://github.com/gautier-lefebvre/cppframework/wiki/Building-the-framework-and-documentation#generating-the-documentation).

## Create a ByteArray

You can create a ByteArray by getting it from the ByteArray pool (remember that you need to initialize the Pool).
```c++
fwk::ByteArray::initPool(0, 10, "ByteArray");

// get a 500 bytes ByteArray.
fwk::ByteArray *foo = fwk::ByteArray::getFromPool(500);
// foo->getSize() == 0;
// foo->getSizeMax() == 500;
```

## Push data
### Push back
```c++
uint32_t i = 5, j = 10;
std::string s("foobar");

foo->push(i);
// foo->getSize() == sizeof(uint32_t);

foo->push(s.c_str(), s.length());
// foo->getSize() == sizeof(uint32_t) + s.length();

foo->pushStr(s);
// foo->getSize() == sizeof(uint32_t) + s.length() + s.length();

// foo == [0, 0, 0, 5, 'f', 'o', 'o', 'b', 'a', 'r', 'f', 'o', 'o', 'b', 'a', 'r'];
//         [    i   ]  [             s            ]  [             s            ]
```

### Push front
```c++
fwk::ByteArray *bar = fwk::ByteArray::getFromPool(100);

bar->push(i);
bar->push_frontStr(s);
bar->push_front(j);
// bar == [0, 0, 0, 10, 'f', 'o', 'o', 'b', 'a', 'r', 0, 0, 0, 5];
//         [     j   ]  [             s            ]  [    i   ];

```

## Extract data
```c++
uint32_t i = 15;
uint32_t j;
fwk::ByteArray * bytearray = fwk::ByteArray::getFromPool(static_cast<size_t>(sizeof(uint32_t)));

bytearray->push(i);
// bytearray == [0, 0, 0, 15];

// get data at offset 0
bytearray->get(&j, sizeof(uint32_t), 0);
// j == 15;
// bytearray == [0, 0, 0, 15];

// extract data
bytearray->extract(&j, sizeof(uint32_t), 0);
// j == 15;
// bytearray == [];
```

### Extract to another ByteArray
```c++
fwk::ByteArray * destBytearray = fwk::ByteArray::getFromPool(15);

bytearray->push(i);
// bytearray == [0, 0, 0, 15];
bytearray->push(i);
// bytearray == [0, 0, 0, 15, 0, 0, 0, 15];

bytearray->extract(destBytearray, sizeof(uint32_t), 0);
// bytearray == [0, 0, 0, 15];
// destBytearray == [0, 0, 0, 15];

bytearray->get(destBytearray, sizeof(uint32_t), 0);
// bytearray == [0, 0, 0, 15];
// destBytearray == [0, 0, 0, 15, 0, 0, 0, 15];
```

## Altering capacity
### Resize

```c++
fwk::ByteArray* foo = fwk::ByteArray::getFromPool(100);
// foo->getSizeMax() == 100;

// resize if necessary, and discard current data
foo->resize(50);
// does nothing, as 50 < 100;

// force resize, and discard current data
foo->resize(50, true);
// foo->getSizeMax() == 50;

// force resize, and keep current data
foo->resize(50, true, true);
```

### Move end
```c++
fwk::ByteArray* foo = fwk::ByteArray::getFromPool(100);
// foo->getSizeMax() == 100;
// foo->getSize() == 0;

foo->moveEnd(10);
// foo->getSize() == 10;
// foo == [0, 0, 0, 0, 0, 0, 0, 0, 0, 0];
```

### Move start
```c++
fwk::ByteArray* foo = fwk::ByteArray::getFromPool(100);

uint32_t i = 20;
foo->push(i);
// foo->getSizeMax() == 100;
// foo->getSize() == sizeof(uint32_t);
// foo == [0, 0, 0, 20];

foo->clearStart(sizeof(uint32_t));
// foo->getSizeMax() == 100;
// foo->getSize() == 0;
// foo == [];
```