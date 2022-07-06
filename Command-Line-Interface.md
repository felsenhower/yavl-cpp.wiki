# Command Line Interface

## YAVL Compiler

<details>
  <summary>Full usage (click to expand!)</summary>

```
Usage: ./yavl-compiler [OPTION...] SPEC HEADER
Generate a C/C++ HEADER file from a YAVL SPEC.

Options:
  --help                  Print this help.
  --no-emit-declarations  Don't emit type declarations.
  --no-emit-readers       Don't emit code to convert from YAML to generated types.
  --no-emit-validator     Don't emit code to validate a YAML document.
  --no-emit-writers       Don't emit code to convert from generated types to YAML.
  ```
</details>

`yavl-compiler` is used to create a header file containing data structure declarations and / or data-bindings from a YAVL spec.

To create a header `simple.h` from `examples/simple_spec.yaml`, run

```bash
$ ./yavl-compiler examples/simple_spec.yaml simple.h
```

<details>
  <summary>See `examples/simple_spec.yaml` (click to expand!)</summary>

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

</details>

<details>
  <summary>See `simple.h` (click to expand!)</summary>

```C++
#pragma once

#include <yaml-cpp/yaml.h>
#include "yavl-cpp/runtime.h"

#include <vector>
#include <string>

typedef std::string String;

enum EnumType {
  first_choice,
  second_choice
};

inline void operator>>(const YAML::Node &input, EnumType &output) {
  std::string tmp;
  input >> tmp;
  if (tmp == "first_choice") {
    output = first_choice;
  } else if (tmp == "second_choice") {
    output = second_choice;
  } else {
    throw YAVL::BadConversionException(input, "EnumType");
  }
}
inline YAML::Emitter& operator<<(YAML::Emitter &output, const EnumType &input) {
  if (input == first_choice) {
    output << "first_choice";
  } else if (input == second_choice) {
    output << "second_choice";
  }
  return output;
}

struct TopType {
  std::vector<std::string> my_vec;
  EnumType my_enum;
  int my_int;
  String my_str;
};

inline void operator>>(const YAML::Node &input, TopType &output) {
  const std::set<std::string> keys = {
    "my_vec",
    "my_enum",
    "my_int",
    "my_str"
  };
  for (const auto &key : keys) {
    if (!input[key]) {
      throw YAVL::MissingKeyException("TopType", key);
    }
  }
  for (const auto &it : input) {
    const std::string key = it.first.as<std::string>();
    if (!keys.contains(key)) {
      throw YAVL::SuperfluousKeyException("TopType", key);
    }
  }
  input["my_vec"] >> output.my_vec;
  input["my_enum"] >> output.my_enum;
  input["my_int"] >> output.my_int;
  input["my_str"] >> output.my_str;
}

inline YAML::Emitter& operator<<(YAML::Emitter &output, const TopType &input) {
  output << YAML::BeginMap;
  output << YAML::Key << "my_vec";
  output << YAML::Value << input.my_vec;
  output << YAML::Key << "my_enum";
  output << YAML::Value << input.my_enum;
  output << YAML::Key << "my_int";
  output << YAML::Value << input.my_int;
  output << YAML::Key << "my_str";
  output << YAML::Value << input.my_str;
  output << YAML::EndMap;
  return output;
}

inline std::vector<std::string> get_types() {
  return {
    "String",
    "EnumType",
    "TopType"
  };
}

inline std::tuple<bool, std::optional<std::string>> validate_simple(const YAML::Node &node, const std::string type_name) {
  if (type_name == "String") {
    return validate<String>(node);
  } else if (type_name == "EnumType") {
    return validate<EnumType>(node);
  } else if (type_name == "TopType") {
    return validate<TopType>(node);
  }
  return std::make_tuple(false, std::nullopt);
}
```

</details>

If you're only interested in the data-structure declarations and not in in the readers, writers and validators, run `yavl-validator` with `--no-emit-readers --no-emit-writers --no-emit-validator`. This is useful if you want to generate valid C code (the rest depends on `yaml-cpp` and therefore requires C++). Furthermore, in this case, you are also restricted to types that are available in C, so no STL.

If, on the other hand, you are interested only in everything **but** the declarations, run `yaml-validator` with `--no-emit-declarations`. This is useful if you want to keep the declarations and data-bindings in separate headers.




## YAVL Validator

## Scripts

### `validate.sh`

### `test.sh`