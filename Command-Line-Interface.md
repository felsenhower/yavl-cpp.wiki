# Command Line Interface

## YAVL Compiler

<details>
  <summary>Full usage (click to expand!)</summary>

```
usage: yavl-compile [-h] [--no-validate-spec] [--no-emit-declarations] [--no-emit-readers] [--no-emit-writers] [--no-emit-validator] [--no-emit-databindings] <spec.yaml> <header.h>

Generate a C/C++ HEADER file from a YAVL SPEC.

positional arguments:
  <spec.yaml>           The YAVL spec to compile.
  <header.h>            The target header file.

options:
  -h, --help            show this help message and exit
  --no-validate-spec    Don't validate the spec before compiling (compiling may fail unexpectedly).
  --no-emit-declarations
                        Don't emit type declarations.
  --no-emit-readers     Don't emit code to convert from YAML to generated types.
  --no-emit-writers     Don't emit code to convert from generated types to YAML.
  --no-emit-validator   Don't emit code to validate a YAML document.
  --no-emit-databindings
                        Shorthand for --no-emit-readers --no-emit-writers --no-emit-validator.
```
</details>

`yavl-compiler` is used to create a header file containing data structure declarations and / or data-bindings from a YAVL spec.

To create a header `simple.h` from `examples/simple_spec.yaml`, run

```bash
$ ./yavl-compile examples/simple_spec.yaml simple.h
```

<details>
  <summary>See <code>examples/simple_spec.yaml</code> (click to expand!)</summary>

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
  <summary>See <code>simple.h</code> (click to expand!)</summary>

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

If you're only interested in the data-structure declarations and not in in the readers, writers and validators, run `yavl-compile` with `--no-emit-databindings`. This is useful if you want to generate valid C code (the rest depends on `yaml-cpp` and therefore requires C++). Furthermore, in this case, you are also restricted to types that are available in C, so no STL.

If, on the other hand, you are interested only in everything **but** the declarations, run `yaml-compile` with `--no-emit-declarations`. This is useful if you want to keep the declarations and data-bindings in separate headers.

## YAVL Spec Validator

```
Usage: ./yavl-validate-spec SPEC

Check, if the given yaml document is a valid YAVL spec.
```

`yavl-validate-spec` can be used to validate if a YAML file is a given YAVL spec.

## YAVL Sample Validator

```
Usage: ./yavl-validate-sample DOC LIB TYPENAME
```

`yavl-validate-sample` can be used to check if a YAML document matches a spec. For this, the spec has to be compiled to a header using `yavl-compile` and a dynamic library `.so` file has to be created which includes your generated header.

> :warning: **Attention: This is potentially dangerous!** Never do this in a working environment you don't trust 100 %. This is purely for demonstration purposes.

The arguments are:
- `DOC`: The YAML sample to check.
- `LIB` The compiled dynamic library containing the spec.
- `TYPENAME`: The typename defined in the spec that `DOC` should match.

Take a look inside [`validate.sh`](#validatesh) to find out how this works in detail, or, even more simple, just use `validate.sh`.

## Scripts

### `validate.sh`

`validate.sh` can be used to check if a YAML document matches a spec.

> :warning: **Attention: This is potentially dangerous!** This script uses `yavl-compile` to generate, `g++` to compile, and `yavl-validate-sample` to execute potentioally malicious code. Never do this in a working environment you don't trust 100%. This is purely for demonstration purposes.

The following will check if the document `examples/simple_sample_correct.yaml` matches the type `TopType` that is defined in the spec `examples/simple_spec.yaml`:

```bash
$ ./validate.sh examples/simple_sample_correct.yaml examples/simple_spec.yaml TopType
Compiling spec...
Compiling shared object...
Validating...
Validation successful!
```

When executed with a sample that **doesn't** match the spec, the script will throw an error message and return `EXIT_FAILURE`:

```bash
$ ./validate.sh examples/simple_sample_incorrect.yaml examples/simple_spec.yaml TopType
Compiling spec...
Compiling shared object...
Validating...
Validation failed!
Error: 
  Missing key "my_str" during conversion to type "TopType"
```

### `test.sh`

The `examples` directory contains a number of specs with a correct and an incorrect sample each.

`test.sh` is a simple script which ...
- ... verifies that the header compiled from the spec spec is identical to the header in the include directory (which shows that `yavl-compile` is deterministic)
- ... verifies that the spec spec matches itself
- ... verifies that each spec in the `examples` directory matches the spec spec
- ... verifies that each correct sample in the `examples` directory matches their corresponding spec
- ... verifies that each incorrect sample in the `examples` directory does not match their corresponding spec (it is only checked that the exit code is non-zero)

> :warning: **Attention: This is potentially dangerous!** This script uses `yavl-compile` to generate, `g++` to compile, and `yavl-validate-sample` to execute potentioally malicious code. Never do this in a working environment you don't trust 100%. This is purely for demonstration purposes.