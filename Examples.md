# Examples
- [Important note](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#important-note)
- [CartesianProduct](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#cartesian-product)
- [Chaining](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#chaining)
- [ChunkIf](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#chunk-if)
- [Chunks](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#chunks)
- [Concatenate](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#concatenate)
- [Enumerate](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#enumerate)
- [Except](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#except)
- [Exclude](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#exclude)
- [Filter](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#filter)
- [Flatten](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#flatten)
- [Generate](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#generate)
- [GroupBy](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#group-by)
- [Join](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#join)
- [JoinWhere](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#join-where)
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
- [Equal](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#equal)
- [FunctionTools](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#function-tools)
  - [Mean](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#mean)
  - [Median](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#median)
  - [Sum to](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#sum-to)
  - [Unlines](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#unlines)
  - [Lines](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#lines)
  - [Pairwise](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#pairwise)
  - [As](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#as)
  - [First or default](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#first-or-default)
  - [Last or default](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#last-or-default)
  - [Position](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#position)
  - [Filter map](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#filter-map)
  - [Reverse](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#reverse)
  - [Concat as string view (C++17 or higher)](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#concat-as-string-view)
  - [Last, first](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#last-first)
  - [length, isEmpty](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#length-isempty)
  - [Contains](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#contains)
  - [Select](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#select)
  - [Zip with](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#zip-with)
  - [Trim](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#trim)
  - [Keys, Values](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#keys-values)
  - [trimString](https://github.com/MarcDirven/cpp-lazy/wiki/Examples#trimString)

# Important note
To garantee the best performance, some iterators have custom `next`/`distance` implementations. If you use these functions, please be sure to do it as follows:
```cpp
auto view = lz::chunks(array, 3);
// Calculate distance:
using std::distance; using lz::distance;
auto distance = distance(view.begin(), view.end());

// Get nth element:
using std::next; using lz::next;
auto nth = next(view.begin(), 4);
```

If, for some reason, you do not wish do do this, then be sure to use `lz::next/lz::distance` for the following iterators:
- `CartesianProductIterator` created by `lz::cartesian::begin`
- `Range` created by `lz::range::begin`
- `TakeEveryIterator` created by `lz::takeEvery::begin`
- `ChunksIterator` created by `lz::chunks::begin`
- `FlattenIterator` created by `lz::flatten::begin`

## Cartesian product
This iterator makes all the possible combinations of the entered iterables/iterators.
```cpp
std::vector<int> vec = {1, 2, 3};
std::vector<char> chars = {'a', 'b', 'c'};

auto cartesian = lz::cartesian(vec, chars);

for (auto&& tup : cartesian) {
    auto&& first = std::get<0>(tup);
    auto&& snd = std::get<1>(tup);

    fmt::print("{} {}\n", first, snd);
}
// Output:
// 1 a
// 1 b
// 1 c
// 2 a
// 2 b
// 2 c
// 3 a
// 3 b
// 3 c
```

## Chaining
For this feature, one must `#include <Lz/Lz.hpp>`. The following examples don't do anything special, but it's to give you an idea of how they work.
### Example 1
```cpp
constexpr int size = 16;
std::array<int, size> arr = lz::range(size).toArray<size>(); // Creates an array of [0, 16)
std::array<int, size> arr2 = lz::range(size).toArray<size>(); // Creates an array of [0, 16)
int result = lz::toIter(arr) // Make an iter chain view object
        .as<int&>() // Convert every item in the array to an int& (which basically is already the case, but could be as<float>() as well)
        .map([](int& i) -> int& { return i; }) // Map every item in the array, return a reference to the item
        .forEach([x = 0](int& i) mutable { i = x++;}) // Overwrite every item in the sequence generated so far with a counter from [0, 16)
        .zip(arr2) // Zip array 2, creating a tuple as its next value type
        .map([](std::tuple<int, int> tup) { return std::get<0>(tup); }) // the previous iterator gave us a tuple as value type, return the first value
        .concat(arr2) // concatenates another sequence, making the sequence arr + arr 2 (a size of 16 * 2) in total
        .foldl(0, [](int acc, int next) { return acc + next; }); // sum all the elements using a left fold on the concatted sequence
// This is equivalent to 1 + 2 + 3 + 4 + .. 16 + 1 + 2 + 3 + 4 + .. 16, because we just concatted arr2.
// result == 240
```

### Example 2
```cpp
constexpr int size = 16;
std::array<int, size> arr = lz::repeat(1, size).toArray<size>(); // Creates an array of 16 ones

bool isAllSame = lz::toIter(arr) // Make an iter chain view object
        .take(size) // take 16 items
        .takeWhile([](int i) { return i == 1; }) // take while 1 is equal to 1 (always the case)
        .dropWhile([](int i) { return i != 1; }) // drop while 1 is not equal to 1 (never the case)
        .enumerate() // Create a pair where the .first is the corresponding index and .second is the element itself
        .all([](std::pair<int, int> i) { return i.second == 1; }); // Folds the sequence that returns whether all elements are equal to 1
// isAllSame == true
```

## Chunks
Chops a sequence in sequences of `chunkSize`.
```cpp
std::vector<int> v = {1, 2, 3, 4, 5, 6, 7, 8};
auto chunks = lz::chunks(v, 3);

for (auto&& chunk : chunked) {
	fmt::print("This chunk has length {}\n", std::distance(chunk.begin(), chunk.end()));
	for (const int i : chunk) {
		fmt::print("{}\n", i);
	}
}

// Output
// This chunk has length 3
// 1
// 2
// 3
// This chunk has length 3
// 4
// 5
// 6
// This chunk has length 2
// 7
// 8
```

## Chunk if
Creates a sub-iterator based on a predicate.
```cpp
std::string s = "hello world; this is a message;";
auto chunked = lz::chunkIf(s, [](const char c) { return c == ';'; });

for (auto&& chunk : chunked) {
	for (const char c : chunk) {
		fmt::print("{}", c);
	}
	fmt::print('\n');
}
// Output
// sub string = 'hello world'
// sub string = ' this is a message'
```

## Concatenate
This iterator can be used to merge two or more containers together. The size of the arrays are 4 here, but they can be all have different sizes.
```cpp
std::array<int, 4> a{1, 2, 3, 4};
std::array<int, 4> b{5, 6, 7, 8};

auto concat = lz::concat(a, b);
std::cout << concat << '\n';
// Output: 1 2 3 4 5 6 7 8
for (int i : concat) {
    // process i...
}

std::cout << '\n';

std::array<int, 4> c{9, 10, 11, 12};
std::array<int, 4> d{13, 14, 15, 16};

auto concat2 = lz::concat(a, b, c, d);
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

std::sort(toExcept.begin(), toExcept.end()); // Always sort before creating except object
for (int i : lz::except(values, toExcept)) {
    std::cout << i << '\n';
}
// yields (container element by reference if '&' is used):
// 1
// 5
```

## Exclude
Excludes indexes `[from, to)`.
```cpp
std::vector<int> vec = {1, 2, 3, 4, 5};
fmt::print("{}\n", lz::exclude(vec, 2, 4)); // Exclude idx 2 to idx 4 [2, 4). Index [2, 3] is excluded
// output: 1, 2, 5
```

## Filter
Filters out elements given by a function predicate
```cpp
std::vector<int> toFilter = {1, 2, 3, 4, 5, 6};
auto filter = lz::filter(toFilter, [](const int i) { return i % 2 == 0; });
std::cout << filter << '\n';
// Output: 2 4 6
for (int i : filter) {
    // Process i...
}
```

## Flatten
This iterator can flatten any dimensional iterable. From 1D to 2D to 3D to 16D. This iterator is also bidirectional.
```cpp
std::vector<std::vector<int>> vec = {{1,2,3},{},{4,5,6}};
for (int i : lz::flatten(vec)) {
    // process i
} // output = 1 2 3 4 5 6

// Or, combine it with some other iterator
auto mapper = lz::map(vec, [](const std::vector<int>& v) -> const std::vector<int>& {
    return v; // dummy value
});
for (int i : lz::flatten(mapper)) {
    // process i
} // output = 1 2 3 4 5 6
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
auto gen = lz::generate(generator, amount);
std::cout << gen << '\n';
// Output: 0 1 2 3
for (int i : gen) {
    // Process i...
}
```

## Group by
Chops a sequence into chunks, given a predicate.
```cpp
std::vector<std::string> vec = {
	"hello", "hellp", "i'm", "done"
};
// Sort first
std::sort(vec.begin(), vec.end(), [](const std::string& a, const std::string& b) { return a.length() < b.length(); });
auto grouper = lz::groupBy(vec, [](const std::string& a, const std::string& b) { return a.length() == b.length(); });

for (auto&& pair : grouper) {
	fmt::print("String length group: {}\n", pair.first.length());
	for (const auto& str : pair.second) {
		fmt::print("value: {}\n", str);
	}
}

/* Output:
String length group: 3
value: i'm
String length group: 4
value: done
String length group: 5
value: hello
value: hellp
 * */

fmt::print("\n");

std::sort(vec.begin(), vec.end(), [](const std::string& a, const std::string& b) { return a.length() > b.length(); });
auto grouperDesc = lz::groupBy(vec, [](const std::string& a, const std::string& b) { return a.length() == b.length(); });
for (auto&& pair : grouperDesc) {
	fmt::print("String length group: {}\n", pair.first.length());
	for (const auto& str : pair.second) {
		fmt::print("value: {}\n", str);
	}
}
/* Output:
String length group: 5
value: hello
value: hellp
String length group: 4
value: done
String length group: 3
value: i'm
 * */
```

## Join
Can be used to join a container to a sequence of `std::string`. Uses `fmt` library to convert ints, floats 
etc to `std::string`. If the container type is `std::string`, then the elements are accessed by reference, otherwise 
they are accessed by value.
```cpp
const std::vector<std::string> strings = {"hello", "world"};
auto join = lz::join(strings, ", ");
std::cout << join << '\n';
// Output: Hello, world

 // if the container type is std::string, a std::string by reference is returned
for (std::string& s : join) {
    // Process s...
}
const std::vector<int> ints = {1, 2, 3};
auto intJoin = lz::join(ints, ", ");
std::cout << intJoin << '\n';
// Output: 1, 2, 3

// if the container type is not std::string, a std::string by value is returned
for (std::string i : intJoin) {
    // Process i...
}
```

## Join where
```cpp
struct Customer {
    int id;
};

struct PaymentBill {
    int customerId;
    int id;
};

std::vector<Customer> customers{
    Customer{25},
    Customer{1},
    Customer{39},
    Customer{103},
    Customer{99},
};
std::vector<PaymentBill> paymentBills{
    PaymentBill{25, 0},
    PaymentBill{25, 2},
    PaymentBill{25, 3},
    PaymentBill{99, 1},
    PaymentBill{2523, 52},
    PaymentBill{2523, 53},
};

/* This is not necessary, however, this will improve performance, because the second sequence should be sorted.
 * Use of lz::length(customers) > lz::length(paymentBills) is also possible of course.
 * */
if (std::distance(customers.begin(), customers.end()) > std::distance(paymentBills.begin(), paymentBills.end())) {
        std::sort(paymentBills.begin(), paymentBills.end(), [](const PaymentBill& a, const PaymentBill& b) { return a.customerId < b.customerId; });
	auto joined = lz::joinWhere(customers, paymentBills,
				    [](const Customer& p) { return p.id; },
				    [](const PaymentBill& c) { return c.customerId; },
				    [](const Customer& p, const PaymentBill& c) { return std::make_tuple(p, c); });

	for (std::tuple<Customer, PaymentBill> join : joined) {
		fmt::print("{} and {} are the same. The corresponding payment bill id is {}\n",
				   std::get<0>(join).id, std::get<1>(join).customerId, std::get<1>(join).id);
	}
	/* // Output:
	 25 and 25 are the same. The corresponding payment bill id is 0
	 25 and 25 are the same. The corresponding payment bill id is 2
	 25 and 25 are the same. The corresponding payment bill id is 3
	 99 and 99 are the same. The corresponding payment bill id is 1
	 */
}
// paymentBills sequence is larger, sort customers instead
else {
        std::sort(customers.begin(), customers.end(), [](const Customer& a, const Customer& b) { return a.id < b.id; });
	auto joined = lz::joinWhere(paymentBills, customers,
		                    [](const PaymentBill& p) { return p.customerId; },
				    [](const Customer& c) { return c.id; },
				    [](const PaymentBill& p, const Customer& c) { return std::make_tuple(p, c); });

	for (std::tuple<PaymentBill, Customer> join : joined) {
		fmt::print("{} and {} are the same. The corresponding payment bill id is {}\n",
				   std::get<1>(join).id, std::get<0>(join).customerId, std::get<0>(join).id);
	}
	/* // Output:
	 25 and 25 are the same. The corresponding payment bill id is 0
	 25 and 25 are the same. The corresponding payment bill id is 2
	 25 and 25 are the same. The corresponding payment bill id is 3
	 99 and 99 are the same. The corresponding payment bill id is 1
	 */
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

auto mapper = lz::map(s, [](const SomeStruct& s) { return s.s; });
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
auto rng = lz::random(min, max, amount);
std::cout << rng << '\n';
// Output: random number between [0, 1] random number between [0, 1] random number between [0, 1] random number between [0, 1]

for (float i : rng) {
    // process i...
}

// You could also use:
int myRandomInt = rng.nextRandom();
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
// Alternative: lz::split(toSplit, ' ') (using a char is faster, so use it whenever possible)
auto splitter = lz::split(toSplit, std::move(delim));
std::cout << splitter << '\n';
// Output: Hello world
// 
// If C++ 17 or higher, use for (std::string_view s : lz::split) else use for (fmt::string_view substring : lz::split)
// If LZ_STANDALONE is defined and C++ version is less than 17, use std::string
for (fmt::string_view substring : splitter) {
    std::cout << substring << '\n';
}
```

## Take
Takes a certain range of elements/slices a range of elements/takes/drops elements while a certain predicate function returns `true`.
```cpp
std::vector<int> seq = {1, 2, 3, 4, 5, 6};
auto takeWhile = lz::takeWhile(seq, [](const int i) { return i != 4; });
std::cout << takeWhile << '\n';
// Output: 1 2 3

for (int i : takeWhile) {
    // process i...
}

const size_t amount = 2;
auto take = lz::take(seq, amount);
std::cout << take << '\n';
// Output: 1 2

for (int i : take) {
    // process i...
}

auto slice = lz::slice(seq, 1, 4);
std::cout << slice << '\n';
// Output: 2 3 4

for (int i : slice) {
    // process i...
}

constexpr std::size_t size = 4;
std::array<int, size> arr = { 1, 1, 2, 1 };
auto dropped = lz::dropWhile(arr, [](const int i) { return i == 1; });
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
auto takeEvery = lz::takeEvery(sequence, 2);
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
operator< is required (if sort is used using operator<) or add a custom operator < in its second parameter
std::sort(vector.begin(), vector.end());
auto unique = lz::unique(vector);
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

c = 'a';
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

c = 'a';
std::vector<char> copyToVec;
using lz::distance; using std::distance; // optional
copyToVec.reserve(distance(generator.begin(), generator.end())); // optional
generator.copyTo(std::back_inserter(copyToVec));
// copyToVec = {a, b, c, d}

c = 'a';
std::vector<int> transformToVec;
using lz::distance; using std::distance; // optional
transformToVec.reserve(distance(generator.begin(), generator.end())); // optional
generator.transformTo(std::back_inserter(transformToVec), [](const char i) {
    return i + 1;
});
// transformToVec = {b, c, d, e}

c = 'a';
// Must match a constructor of template parameter Container (in this case std::vector)
std::vector<int> anotherWay(10);
auto iter = lz::toIter(anotherWay).map([](int i) { return i + 1; });
// C++17
auto cpy = iter.to<std::vector<long>>(std::execution::seq, 100); // cpy = std::vector<long> {1,2,3,4,5,6,7,8,9} with size = 100
// pre c++17
auto cpy = iter.to<std::vector<long>>(100); // cpy = std::vector<long> {1,2,3,4,5,6,7,8,9} with size = 100
```

## Equal
These functions are automatically included when including a `lz` `.hpp` file. Example:
```cpp
lz::equal(lz::range(30), lz::range(30)); // true
```

## Function tools
### Mean
```cpp
std::vector<int> ints = {1, 2, 3, 4};
double avg = lz::mean(ints); // avg == (1. + 2. + 3. + 4.) / 4.)
```

### Median
```cpp
std::vector<int> ints = {1, 2, 3, 4};
double median = lz::median(ints); // median == (2 + 3) / 2.)
```

### Sum to
```cpp
lz::sumTo(4) // == 10
lz::sumTo(5, 10) // == 45
lz::sumTo(4, 10) // == 49
lz::sumTo(-4) // == -10
lz::sumTo(-4, 3) // == -4
lz::sumTo(-4, -10) // == -49
lz::sumTo(-10, -20) // == -165
```

### Unlines
```cpp
std::vector<std::string> strings = {"hello", "world", "what's", "up"};
auto unlines = lz::unlines(strings).toString(); // unlines == "hello\nworld\nwhat's\nup"
```

### Lines
```cpp
std::string string = "aa\nbb\nbb";
auto lines = lz::lines(string).toVector(); // lines == std::vector<std::string>{"aa", "bb", "bb"}
```

### Pairwise
```cpp
std::vector<int> ints = {1, 2, 3, 4};
auto x = lz::pairwise(ints);
// x.toVector() == std::vector<std::tuple<int, int>>{std::make_tuple(1, 2), std::make_tuple(2, 3), std::make_tuple(3, 4)}
for (std::tuple<int, int> curNext: x) {
    // std::get<0>(curNext) == current, std::get<1>(curNext) == neighbour of current
}
```

### As
```cpp
auto floats = lz::as<float>(ints);
// floats == {1., 2., 3., 4.}
```

### First or default
Returns the first occurence in a sequence, given either by a search value or search predicate.
```cpp
std::string toFind = "hel";
std::string def = "default";

toFind = lz::findFirstOrDefault(s, toFind, def);
// toFind == "default"

toFind = "hello";
toFind = lz::findFirstOrDefault(s, toFind, def);
// toFind == "hello"

toFind = lz::findFirstOrDefaultIf(s, [](const std::string& s) {
    return s.find('\'') != std::string::npos; // ' is present in the sequence
}, def);
// toFind == "what's"

toFind = lz::findFirstOrDefaultIf(s, [](const std::string& s) {
    return s.find('z') != std::string::npos; // z is not present in the sequence
}, "default");
// toFind == "default"
```

### Last or default
Returns the last occurence in a sequence, given either by a search value or search predicate.
```cpp
s = {"hello world", "what's up"};
toFind = "hel";
def = "default";

toFind = lz::findLastOrDefault(s, toFind, def);
// toFind == "default"

toFind = "what's up";
// toFind == "what's up"

toFind = lz::findLastOrDefaultIf(s, [](const std::string& s) {
    return s.find('\'') != std::string::npos;
}, def);
// toFind == "what's up"

toFind = lz::findLastOrDefaultIf(s, [](const std::string& s) {
    return lz::contains(s, 'q');
}, def);
// toFind == def
```

### Position
```cpp
std::vector<char> c = {'a', 'b', 'c', 'd'};
std::size_t pos = lz::indexOf(c, 'b');
// pos == 1

pos = lz::indexOf(c, 'e');
// pos == lz::npos

std::vector<std::string> strings = {"hello", "world"};
pos = lz::indexOfIf(strings, [](const std::string& s) {
    return s.find('o') != std::string::npos;
});
// pos == 0

pos = lz::indexOfIf(strings, [](const std::string& s) {
    return s.find('q') != std::string::npos;
});
// pos == lz::npos
```

### Filter map
```cpp
std::string s = "123,d35dd";
auto f = lz::filterMap(s, 
                       [](const char c) { return static_cast<bool>(std::isdigit(c)); }, // if this is true...
                       [](const char c) { return static_cast<int>(c - '0'); }); // return this
// f == { 1, 2, 3, 3, 5 };
```

### Reverse
```cpp
std::string s = "hello";
// lz::reverse(s) == "olleh", use .toString() to convert or...
for (char c : lz::reverse(s)) {}
```

### Concat as string view
```cpp
std::string world = "world ";
auto concat = lz::concatAsStringView("hello ", world, "what's ", "Up");
// concat == "hello world what's Up", use .toString() to convert or...
for (char c : concat) {}
```

### Last first
```cpp
std::vector<int> vec = {1, 3, 5, 7, 9};
lz::first(vec) // == 1
lz::last(vec) // == 9
```

### Length isEmpty
```cpp
std::vector<int> vec = {1, 3, 5, 7, 9};
auto filterEven = lz::filter(vec, [](const int i) { return i % 2 == 0; }); // Take all even numbers
auto filterUneven = lz::filter(vec, [](const int i) { return i % 2 != 0; }); // take all uneven numbers

lz::length(filterEven) // == 0
lz::isEmpty(filterEven) // true
// lz::length(filterUneven) == vec.size()
```
### Contains
Do not use contains for `std::string`, unless you want to use parallel search (C++17). Instead use `std::string::find`. It does work however, `std::string::find` tends to be more optimized for strings rather than `std::find`.
```cpp
auto x = {1, 2, 3, 4};
lz::contains(x, 4) // true
lz::contains(x, 5) // false
```

### Select
Selects given elements from `iterable` if corresponding `selector` index is `true`, or convertible to `true`.
```cpp
auto range = lz::range(10); // { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 }
auto selectors = { true, false, true, false, true, false, true, false, true, false };
auto selected = lz::select(range, selectors);
// selected == { 0, 2, 4, 6, 8 }
```

### Zip with
Zips n containers and applies the function given as argument, containing each of the containers' value types:
```cpp
std::vector<int> v = {1,2,3};
std::vector<int> v2 = {1,2,3};

auto zipper = lz::zipWith([](int a, int b) { // a = v[n], b = v2[n]
    return a + b;
}, v, v2).toVector();
// zipper == std::vector<int>{2,4,6}
```

### Trim
```cpp
std::string toTrim = "\n\n   Hello world   \t\t";
auto trimmed = lz::trim(toTrim, std::isspace, std::isspace); // first isspace is for beginning, last isspace is for endings
// trimmed == "Hello world"
```

### Keys, values
Returns the first (keys) or second (values) from a tuple-like interface, using `std::get`.
```cpp
std::map<int, int> myMap = {{1, 2}, {2, 3}, {3, 4}};
std::vector<int> values = lz::values(myMap).toVector(); // {2, 3, 4}
std::vector<int> keys = lz::keys(myMap).toVector(); // {1, 2, 3}

// This would also work:
std::vector<std::tuple<int, int>> myVec = {{1, 2}, {2, 3}, {3, 4}};
std::vector<int> values = lz::values(myVec).toVector(); // {2, 3, 4}
std::vector<int> keys = lz::keys(myVec).toVector(); // {1, 2, 3}
```

### TrimString
Trims a `std::string` front and end using the function `std::isspace`. It skips all of the leading spaces/newlines/tabs and trailing spaces/newlines/tabs. Note, when using `operator<<` to print this view, please be aware that a standard delimiter of `' '` is used. If you want to disable this, then instead use `stream << trimmed.toString()`.
```cpp
std::string trimMe = "\t\t\nhello world.   ";
fmt::print("{}\n", trimMe.toString());
// Output: 
// 'hello world.'
```