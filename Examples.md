# Examples
- [Affirm](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#affirm)
- [Concatenate](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#concatenate)
- [Enumerate](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#enumerate)
- [Except](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#except)
- [Filter](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#filter)
- [Generate](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#generate)
- [Join](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#join)
- [Map](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#map)
- [Random](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#random)
- [Range](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#range)
- [Repeat](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#repeat)
- [StringSplitter](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#stringsplitter)
- [Take/slice/take range/take while/drop while](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#take)
- [TakeEvery](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#takeevery)
- [Unique](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#unique)
- [Zip](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#zip)
- [To container](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#to-container)
- [FunctionTools](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#function-tools)
  - [Mean](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#mean)
  - [Median]()
  - [Sum to]()
  - [Unlines]()
  - [Lines]()
  - [Transform accumulate (< C++ 17 only)]()
  - [Pairwise]()
  - [Zip with]()
  - [As]()
  - [First or default]()
  - [Last or default]()
  - [Position]()
  - [FilterMap]()
  - [String replace]()
  - [Concat as string view (C++17 or higher)]()
  - [Last, first]()
  - [length, isEmpty]()
  - [Contains]()

## Affirm
Checks the whole sequence for `predicate`. If predicate returns false, the exception given as parameter is thrown:
```cpp
std::array<int, 4> array = {1, 2, 3, 4};
auto affirm = lz::affirm(array, std::logic_error("logic error"), [](const int i) {
    // If i != 3, the value is returned. If i == 3, an exception is thrown
    return i != 3;
});

auto beg = affirm.begin();
auto end = affirm.end();

// With while loop, able to continue
while (beg != end) {
    try {
        std::cout << *beg << '\n';
    }
    catch (const std::logic_error& err) {
        std::cout << err.what() << '\n';
    }
    ++beg;
}
```
## Concatenate
This iterator can be used to merge two or more containers together. The size of the arrays are 4 here, but they can be all have different sizes.
```cpp
std::array<int, 4> a{1, 2, 3, 4};
std::array<int, 4> b{5, 6, 7, 8};

const auto concat = lz::concat(a, b);
std::cout << concat << '\n';
// Output: 1 2 3 4 5 6 7 8
for (int i : concat) {
    // process i...
}

std::cout << '\n';

std::array<int, 4> c{9, 10, 11, 12};
std::array<int, 4> d{13, 14, 15, 16};

const auto concat2 = lz::concat(a, b, c, d);
std::cout << concat2 << '\n';
// Output: 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16
for (int i : concat2) {
    // process i...
}
```

## Enumerate
When iterating over this iterator, it returns a `std::pair` where the `.first` is the index counter and the `.second` the element of the container by reference. Note that using `operator<<` for printing requires a `operator<<` for `std::pair<X, Y>`.
```cpp
std::vector<int> toEnumerate = {1, 2, 3, 4, 5};

for (std::pair<int, int> pair : lz::enumerate(toEnumerate)) {
    std::cout << pair.first << ' ' << pair.second << '\n';
}
// yields:
// [(index element)by value] [(container element) by reference (if '&' is used)]
//          0                               1
//          1                               2
//          2                               3
//          3                               4
//          4                               5
```

## Except
Excepts/skips elements in container `iterable`, contained by `toExcept`, e.g. `lz::except({1, 2, 3}, {1, 2})` will result in `{ 3 }`.
```cpp
std::vector<int> values = {1, 2, 3, 4, 5};
std::vector<int> toExcept = {2, 3, 4};

for (int i : lz::except(values, toExcept)) {
    std::cout << i << '\n';
}
// yields (container element by reference if '&' is used):
// 1
// 5
```

## Filter
Filters out elements given by a function predicate
```cpp
std::vector<int> toFilter = {1, 2, 3, 4, 5, 6};
const auto filter = lz::filter(toFilter, [](const int i) { return i % 2 == 0; });
std::cout << filter << '\n';
// Output: 2 4 6
for (int i : filter) {
    // Process i...
}
```

## Generate
Returns the value of a given function `amount` of times. This is essentially the same as `yield` in 
Python or `yield return` in C#.
```cpp
int myIncreasingCounter = 0;
constexpr int amount = 4;
auto generator = [&myIncreasingCounter]() {
    return myIncreasingCounter++;
};
const auto gen = lz::generate(generator, amount);
std::cout << gen << '\n';
// Output: 0 1 2 3
for (int i : gen) {
    // Process i...
}
```

## Join
Can be used to join a container to a sequence of `std::string`. Uses `fmt` library to convert ints, floats 
etc to `std::string`. If the container type is `std::string`, then the elements are accessed by reference, otherwise 
they are accessed by value.
```cpp
const std::vector<std::string> strings = {"hello", "world"};
const auto join = lz::join(strings, ", ");
std::cout << join << '\n';
// Output: Hello, world

 // if the container type is std::string, a std::string by reference is returned
for (std::string& s : join) {
    // Process s...
}
const std::vector<int> ints = {1, 2, 3};
const auto intJoin = lz::join(ints, ", ");
std::cout << intJoin << '\n';
// Output: 1, 2, 3

// if the container type is not std::string, a std::string by value is returned
for (std::string i : intJoin) {
    // Process i...
}
```

## Map
Selects certain values from a type given a function predicate/applies a function to each value in the iterable. Must return something.
```cpp
struct SomeStruct {
    std::string s;
    int a{};
};

std::vector<SomeStruct> s = {
    SomeStruct{"Hello"},
    SomeStruct{"World"}
};

const auto mapper = lz::map(s, [](const SomeStruct& s) { return s.s; });
std::cout << mapper << '\n';
// Output: Hello World

// Yields by value if lambda does not use: "[](std::string&) -> std::string& {}":
for (std::string i : mapper) {
    // process i...
}
```

## Random
Returns a random number `amount` of times.
```cpp
const float min = 0;
const float max = 1;
const size_t amount = 4;
const auto rng = lz::random(min, max, amount);
std::cout << rng << '\n';
// Output: random number between [0, 1] random number between [0, 1] random number between [0, 1] random number between [0, 1]

for (float i : rng) {
    // process i...
}
```

## Range
Creates a sequence of numbers e.g. `lz::range(30)` creates a range of ints from [0, 30).
```cpp
for (int i : lz::range(3)) {
    std::cout << i << '\n';
}
// Yields: (by value)
// 0
// 1
// 2
// or ofcourse (yields: 0 1 2):
std::cout << lz::range(3) << '\n';
```

## Repeat
Repeats an element `amount` of times.
```cpp
auto toRepeat = 155;
auto amount = 4;

for (int i : lz::repeat(toRepeat, amount)) {
    std::cout << i << '\n';
}
// Yields (by reference if '&' is used):
// 155
// 155
// 155
// 155
```

## StringSplitter
Splits a string on a given delimiter.
```cpp
std::string toSplit = "Hello world ";
std::string delim = " ";
const auto splitter = lz::split(toSplit, std::move(delim));
std::cout << splitter << '\n';
// Output: Hello world
// 
// If C++ 17 or higher, use for (std::string_view s : lz::split) else use for (std::string& substring : lz::split)
for (std::string& substring : splitter) {
    std::cout << substring << '\n';
}
```

## Take
Takes a certain range of elements/slices a range of elements/takes/drops elements while a certain predicate function returns `true`.
```cpp
std::vector<int> seq = {1, 2, 3, 4, 5, 6};
const auto takeWhile = lz::takeWhile(seq, [](const int i) { return i != 4; });
std::cout << takeWhile << '\n';
// Output: 1 2 3

for (int i : takeWhile) {
    // process i...
}

const size_t amount = 2;
const auto take = lz::take(seq, amount);
std::cout << take << '\n';
// Output: 1 2

for (int i : take) {
    // process i...
}

const auto slice = lz::slice(seq, 1, 4);
std::cout << slice << '\n';
// Output: 2 3 4

for (int i : slice) {
    // process i...
}

constexpr std::size_t size = 4;
std::array<int, size> arr = { 1, 1, 2, 1 };
const auto dropped = lz::dropWhile(arr, [](const int i) { return i == 1; });
std::cout << dropped << '\n';
// output: 2 1

for (int i : dropped) {
    // process i...
}
```

## TakeEvery
Skips `offset` values in every iteration. E.g. `lz::takeevery({1, 2, 3, 4, 5}, 2)` will result in 
`{1, 3, 5}`.
```cpp
std::vector<int> sequence = {1, 2, 3, 4, 5};
const auto takeEvery = lz::takeEvery(sequence, 2);
std::cout << takeEvery << '\n';
// Output: 1 3 5

for (int i : takeEvery) {
    // process i...
}
```

## Unique
Can be used to only get the unique values in a sequence.
```cpp
std::vector<int> vector = {5, 3, 2, 5, 6, 42, 2, 3, 56, 3, 1, 12, 3};
// Operator== and operator< are required (std::adjacent_find (==) and std::is_sorted (<))
const auto unique = lz::unique(vector);
std::cout << unique << '\n';
// Output: 1 2 3 4 5 6 12 42 56
for (int i : unique) {
    // process i...
}
```

## Zip
Can be used to iterate over multiple containers and stops at the shortest container length. The items 
contained by `std::tuple` (which the `operator*` returns), returns a `std::tuple` by value and its contained elements by
reference (`std::tuple<TypeA&, TypeB&[...]>`).
```cpp
std::vector<int> a = {1, 2, 3, 4};
std::vector<int> b = {1, 2, 3};

for (std::tuple<int&, int&> tup : lz::zip(a, b)) {
    std::cout << std::get<0>(tup) << ' ' << std::get<1>(tup) << '\n';
}
// Yields (by reference if '& is used):
// 1 1
// 2 2
// 3 3
```

## To container
Every sequence created by the `lz` library, has the following functions: `toVector`, `to`, `toArray`, `toMap` and 
`toUnorderedMap`. Every overload can specify additional template parameters such as `Allocator`. Examples:
```cpp
char c = 'a';
auto generator = lz::generate([&c]() {
    return c++;
}, 4);

// To vector:
auto vec = generator.toVector();
for (char c : vec) {
    std::cout << c << '\n';
}
// Yields:
// a
// b
// c
// d
std::cout << '\n';
c = 'a';

// To set
auto set = generator.to<std::set>();
for (char c : set) {
    std::cout << c << '\n';
}
// Yields:
// a
// b
// c
// d
std::cout << '\n';
c = 'a';

// To list
auto list = generator.to<std::list>();
for (char c : set) {
    std::cout << c << '\n';
}
// Yields:
// a
// b
// c
// d
std::cout << '\n';
c = 'a';

// To map
std::map<char, char> map = generator.toMap([](const char c) { return static_cast<char>(c + 1); });
for (std::pair<char, char> pair : map) {
    std::cout << pair.first << ' ' << pair.second << '\n';
}
// Yields:
// b a
// c b
// d c
// e d

// To unordered_map
std::map<char, char> map = generator.toUnorderedMap([](const char c) { return static_cast<char>(c + 1); });
for (std::pair<char, char> pair : map) {
    std::cout << pair.first << ' ' << pair.second << '\n';
}
// Yields:
// b a
// c b
// d c
// e d
```

## Function tools
### Mean
### 