 # Language Specification

YAVL is a subset of YAML and is used to specify C/C++ headers which contain data structure definitions and data bindings. A simple YAVL document looks like this:

```YAML
ExtraIncludes: [<vector>, <string>]

Types:
    String: std::string
    EnumType:
        - first_choice
        - second_choice
    TopType:
        my_vec: std::vector<std::string>
        my_enum: EnumType
        my_int: int
        my_str: String
```

All types are declared under the key `Types`. Depending on the kind of the children, different types will be generated:

- If the child is a **scalar**, an **alias** (`typedef`) will be generated.
- If the child is a **sequence**, an **enum** will be generated.
- If the child is a **map**, a **struct** will be generated.

Therefore, the header that is generated from this example (without data-bindings, see [Command Line Interface]()) looks like this:

```C++
#pragma once

#include <vector>
#include <string>

typedef std::string String;

enum EnumType {
  first_choice,
  second_choice
};

struct TopType {
  std::vector<std::string> my_vec;
  EnumType my_enum;
  int my_int;
  String my_str;
};
```

This is a valid YAML document that matches the `TopType`:

```YAML
my_vec: ["monkey", "bread", "tree"]
my_enum: first_choice
my_int: 5
my_str: foo
```

The `yavl-compiler` does not check any type names you specify. If you make a mistake, the generated header will be wrong.

However, some types will automagically have valid data-bindings (if you choose to emit them).

The following data structures work out of the box:

- Scalar types:
    - Built-in types (`int`, `bool`, `double`, ...)
    - `std::string`
- Sequence types:
    - `std::vector`
    - `std::array`
    - Fixed-size C arrays (e.g. `int foo[5]`)
    - `std::set`
    - `std::unordered_set`
    - `std::tuple`
- Map types:
    - `std::map`
    - `std::unordered_map`

I would like to support more types in the future (`std::any`,
`std::bitset`,
`std::deque`,
`std::forward_list`,
`std::list`,
`std::multimap`,
`std::multiset`,
`std::optional`,
`std::pair`,
`std::queue`,
`std::stack`,
`std::unordered_multimap`,
`std::unordered_multiset`,
`std::variant`), feel free to make a Pull Request. :)

## Sequence Types

<table>
<tr>
<td> Example spec </td> <td> Valid sample </td> <td> Generated code </td>
</tr>
<tr>
<td>

```YAML
Types:
    TopType:
        vector_var: std::vector<int>
        array_var: std::array<int, 5>
        c_array_var: int[5]
        set_var: std::set<int>
        unordered_set_var: std::unordered_set<int>
        tuple_var: std::tuple<int, std::string>
```

</td>
<td>
    
```YAML
vector_var: [1, 2, 3, 4, 5]
array_var: [6, 7, 8, 9, 10]
c_array_var: [11, 12, 13, 14, 15]
set_var: [16, 17, 18, 19, 20]
unordered_set_var: [21, 22, 23, 24, 25]
tuple_var: [5, "foobar"]
```
</td>
<td>

```C++
struct TopType {
  std::vector<int> vector_var;
  std::array<int, 5> array_var;
  int c_array_var[5];
  std::set<int> set_var;
  std::unordered_set<int> unordered_set_var;
  std::tuple<int, std::string> tuple_var;
};
```

</td>
</tr>
</table>

The following types can be auto-converted from and to YAML sequences:

| Data structure           | Notes                                                                                                                                                               |
|--------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `std::vector<T>`:        | Type of the values gets checked.                                                                                                                                    |
| `std::array<T, N>`:      | Like `vector`, but length also gets checked.                                                                                                                        |
| `T[N]` (C-style array):  | Like `array`. Note that the syntax in YAVL is `field: int[5]` and the syntax in C++ is `int field[5]`. For complicated arrays, a type alias might be more suitable. |
| `std::set<T>`:           | Like `vector`, but items must not be duplicate.                                                                                                                     |
| `std::unordered_set<T>`: | Like `set`, but the order gets lost.                                                                                                                                |
| `<std::tuple<T...>`:     | The types must match exactly.  

## Type Aliases




## Map Types


## Enum Types