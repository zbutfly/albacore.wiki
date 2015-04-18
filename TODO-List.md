# TODO Items List for Albacore project.

## Version 2.0.4

- Code obfuscation as default build action in parent pom.
- Automatically standard statements generation on mybatis initialization.
  - Now seven basic statements: `"insertXXX"`, `"deleteXXX"`, `"updateXXX"`, `"selectXXX"`, `"countXXXByCriteria"`, `"selectXXXByCriteria"`, `"countXXXByCriteria"`
  - And four sub-statements: `"fields"`, `"values"`, `"set"`, `"where"`