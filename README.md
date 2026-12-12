# C++ Module 08: containers and iterators

Three exercises from the 42 C++ modules.

- **ex00** `easyfind(container, value)` uses `std::find` on any container of `int`s and throws if the value isn't there.
- **ex01** `Span` holds up to N integers and returns the shortest and the longest distance between any two of them. Numbers can be added one by one or from an iterator range, which makes testing with 10 000 numbers easy.
- **ex02** `MutantStack` is a `std::stack` you can iterate over. It inherits from `std::stack` and exposes the iterators of the container underneath (`std::deque` by default).

```sh
cd ex01 && make && ./Span
```
