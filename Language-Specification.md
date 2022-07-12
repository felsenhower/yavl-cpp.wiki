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

All types are declared under the key `Types` (a YAVL document may also contain optional [Meta Fields](#meta-fields)). Depending on the kind of the children, different types will be generated:

- If the child is a **scalar**, an **alias** (`typedef`) will be generated (like `String`).
- If the child is a **sequence**, an **enum** will be generated (like `EnumType`).
- If the child is a **map**, a **struct** will be generated (like `TopType`).

Therefore, the header that is generated from this example (without data-bindings, see [Command Line Interface](Command-Line-Interface)) looks like this:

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

`yavl-compile` does not check any type names you specify. If you make a mistake, the generated header will be wrong.

However, some types will automagically have valid data-bindings (if you choose to emit them).

The following data structures work out of the box:

- Scalar types:
    - Built-in types (e.g. `int`, `bool`, `double`, ...)
    - Types included from headers (e.g. `uint32_t` from `<cstdint>`)
    - `std::string`
- Sequence types:
    - `std::vector`
    - `std::array`
    - Fixed-size C arrays (e.g. `int foo[5]`)
    - `std::set`
    - `std::unordered_set`
    - `std::tuple`
    - [`tsl::ordered_set`](https://github.com/Tessil/ordered-map)
- Map types:
    - `std::map`
    - `std::unordered_map`
    - [`tsl::ordered_map`](https://github.com/Tessil/ordered-map)
- Optional fields:
    - `std::optional`

> :information_source: **Note:** I would like to support more types in the future (e.g. 
`std::any`,
`std::bitset`,
`std::deque`,
`std::forward_list`,
`std::list`,
`std::multimap`,
`std::multiset`,
`std::pair`,
`std::queue`,
`std::stack`,
`std::unordered_multimap`,
`std::unordered_multiset`,
`std::variant`).
> 
> For a container `foo<T>`, this is only a matter of implementing the following two functions in `include/yavl-cpp/convert.h`:
> ```C++
> template<typename T>
> inline void operator>>(const YAML::Node &node, foo<T> &obj) {
>   // Load node into obj.
> }
> 
> template<typename T>
> inline YAML::Emitter &operator<<(YAML::Emitter &output, const foo<T> &input) {
>   // Write input to output.
>   return output;
> }
> ```
> So feel free to make a Pull Request. :)

## Type declarations

### Sequence Types

<details>
  <summary>Example spec (click to expand!)</summary>

```YAML
Types:
    TopType:
        vector_var: std::vector<int>
        array_var: std::array<int, 5>
        c_array_var: int[5]
        ordered_set_var: tsl::ordered_set<int>
        set_var: std::set<int>
        unordered_set_var: std::unordered_set<int>
        tuple_var: std::tuple<int, std::string>
``` 
</details>

<details>
  <summary>Matching sample (click to expand!)</summary>

```YAML
vector_var: [1, 2, 3, 4, 5]
array_var: [6, 7, 8, 9, 10]
c_array_var: [11, 12, 13, 14, 15]
ordered_set_var: [16, 17, 18, 19, 20]
set_var: [21, 22, 23, 24, 25]
unordered_set_var: [26, 27, 28, 29, 30]
tuple_var: [5, "foobar"]
```
</details>

<details>
  <summary>Generated code (click to expand!)</summary>

```C++
struct TopType {
  std::vector<int> vector_var;
  std::array<int, 5> array_var;
  int c_array_var[5];
  tsl::ordered_set<int> ordered_set_var;
  std::set<int> set_var;
  std::unordered_set<int> unordered_set_var;
  std::tuple<int, std::string> tuple_var;
};

```
</details>

The following types can be auto-converted from and to YAML sequences:

| Data structure | Notes |
|-|-|
| `std::vector<T>`: | Type of the values gets checked. |
| `std::array<T, N>`: | Like `vector`, but length also gets checked. |
| `T[N]` (C-style array): | Like `array`. Note that the syntax in YAVL is `field: int[5]` and the syntax in C++ is `int field[5]`. For complicated arrays, a type alias might be more suitable. |
| `tsl::ordered_set<T>`: | Like `vector`, but items must not be duplicate. |
| `std::set<T>`: | Like `ordered_set`, but the insertion order gets lost. |
| `std::unordered_set<T>`: | Like `set`, but may be heavier and faster. |
| `<std::tuple<T...>`: | The types must match exactly. |

### Map Types

<details>
  <summary>Example spec (click to expand!)</summary>

```YAML
Types:
    StructType:
        f12: int
        f11: int
        f10: int
    TopType:
        struct_var: StructType
        ordered_map_var: tsl::ordered_map<std::string, int>
        map_var: std::map<std::string, int>
        unordered_map_var: std::unordered_map<std::string, int>
``` 
</details>

<details>
  <summary>Matching sample (click to expand!)</summary>

```YAML
struct_var:
    f12: 1
    f11: 2
    f10: 3
ordered_map_var:
    f9: 4
    f8: 5
    f7: 6
map_var:
    f6: 7
    f5: 8
    f4: 9
unordered_map_var:
    f3: 10
    f2: 11
    f1: 12
```
</details>

<details>
  <summary>Generated code (click to expand!)</summary>

```C++
struct StructType {
  int f12;
  int f11;
  int f10;
};

struct TopType {
  StructType struct_var;
  tsl::ordered_map<std::string, int> ordered_map_var;
  std::map<std::string, int> map_var;
  std::unordered_map<std::string, int> unordered_map_var;
};
```
</details>

Maps can be used in different ways:

The easiest is simply declaring them under `Types`.
If you declare a type in your YAVL file that is a **map** itself, `yavl-compile` will generate a C++ `struct` from it. Its fields must then be key-value pairs of field names and types. You have to ensure yourself that the types you specify are valid, i.e. either built-in, declared in a header you include, or specified in the YAVL file above.

When reading YAML into generated structs, the names of the keys and their types have to match exactly. No fields may miss (except for [optional fields](#optional-fields)), and no extra keys may be present.

Alternatively, you can use the following STL/TSL containers:

| Data structure | Notes |
|-|-|
| `tsl::ordered_map<K,T>`: | Types must match, no duplicate keys allowed. |
| `std::map<K,T>`: | Like `ordered_map`, but insertion order gets lost. |
| `std::unordered_map<K,T>`: | Like `map`, but may be heavier and faster. |

As you can see in the example above, both generated structs and STL/TSL maps can be read from YAML maps. The only difference is that you can freely choose the keys when using STL/TSL maps. However keep in mind that only with `tsl::ordered_map`, the order of the fields from the YAML document is preserved.

### Optional Fields

<details>
  <summary>Example spec (click to expand!)</summary>

```YAML
Types:
    TopType:
        optional_1: std::optional<int>
        optional_2: std::optional<int>
        optional_3: std::optional<int>
``` 
</details>

<details>
  <summary>Matching sample (click to expand!)</summary>

```YAML
optional_1: 5
optional_2: null
```
</details>

<details>
  <summary>Generated code (click to expand!)</summary>

```C++
struct TopType {
  std::optional<int> optional_1;
  std::optional<int> optional_2;
  std::optional<int> optional_3;
};
```
</details>

Normally, when reading from a YAML document into a generated struct, the fields have to match exactly. No fields can be omitted or added.

However, if you declare a field as `std::optional<T>`, the field might hold a valid value of `T`, `null` or might even miss from the YAML document.

### Enum Types

<details>
  <summary>Example spec (click to expand!)</summary>

```YAML
Types:
    EnumType:
        - small
        - medium
        - large
    TopType:
        enum_var: EnumType
``` 
</details>

<details>
  <summary>Matching sample (click to expand!)</summary>

```YAML
enum_var: medium
```
</details>

<details>
  <summary>Generated code (click to expand!)</summary>

```C++
enum EnumType {
  small,
  medium,
  large
};

struct TopType {
  EnumType enum_var;
};
```
</details>

When a type specified in a YAVL spec is a **sequence**, an `enum` will be generated. This enum contains the valid choices of the type. In the corresponding YAML document, this field has to be a **string** which holds either of the choices.

### Type Aliases

<details>
  <summary>Example spec (click to expand!)</summary>

```YAML
Types:
    MyInt: int
    MyIntArray: int[5]
    TopType:
        my_int: MyInt
        my_int_array: MyIntArray

``` 
</details>

<details>
  <summary>Matching sample (click to expand!)</summary>

```YAML
my_int: 5
my_int_array: [0,1,2,3,4]
```
</details>

<details>
  <summary>Generated code (click to expand!)</summary>

```C++
typedef int MyInt;

typedef int MyIntArray[5];

struct TopType {
  MyInt my_int;
  MyIntArray my_int_array;
};
```
</details>

When a type in your YAVL document is a **scalar**, a `typedef` will be generated that simply defines your type name to be the specified value.

## Meta Fields

> :information_source: **Note:** There is a file `spec_spec.yaml` which contains the spec for spec files, and therefore also for itself.
>
> The corresponding header is located in `include/yavl-cpp/spec.h`.
>
> Below is a list of Meta Fields and their type as declared in the spec spec.
>
> All of these fields are declared as `std::optional<...>`, so you can omit all of these fields!

- **`ExtraIncludes: std::optional<std::vector<std::string>>`**:
  <p>Adds more <code>#include</code>s to the generated header. This is usually not necessary, since the headers for all supported types are already included in the `convert.h` which itself gets included if you choose to emit readers, writers, or a validator (default).
  I simply chose to include this flag in all examples so that the generated headers are also valid if you choose to only emit the declarations.</p>
  <p>Example:

  ```YAML
  ExtraIncludes: [<string>]
  ```
  </p>
- **`CustomCodeGenerator: std::optional<std::tuple<std::string, std::string>>`**:
  <p>Specifies a custom code generator. The first string is the path of a python
  module (relative to the spec), the second is the name of a class that is located
  in this python module which inherits from the <code>CodeGenerator</code> class that is
  defined in <code>src/yavl.py</code>.</p>
  <p>You can use to overwrite any behaviour of the code generator this way.
  </p>
  <p>Example: <code>examples/custom_code_generator_spec.yaml</code> contains:

  ```YAML
  CustomCodeGenerator: ["custom_code_generator.py", "MyCustomCodeGenerator"]

  Types:
      TopType:
          foo: int
          bar: double
  ```

  The class `MyCustomCodeGenerator` defined in `examples/custom_code_generator.py`
  overwrites the `emit_map_declaration` method so that a `typedef` is emitted
  for every struct definition:

  ```C
  typedef struct TopType {
    int foo;
    double bar;
  } TopType;
  ```
  </p>