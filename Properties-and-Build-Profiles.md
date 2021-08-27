# Properties
Properties can be added to `pyproject.toml` via the section `tool.relaxed-poetry.properties`. Once added, they serve as value placeholders. Their values are accessible anywhere within the file by using the notation $X, where X is the property. 

## Example
```toml
[tool.relaxed-poetry.properties]
tensorflow-dep=">2.6.0"
local-lib-dep=">1.2.3"

[tool.poetry.dependencies]

# Shared property:
tensorflow-text = "$tensorflow-dep"
tensorflow = "$tensorflow-dep"

# Allow local-lib version to be overridden while developing (for example to a path-dependency)
# through build profiles or system-environments
local-lib = "$local-lib-dep"

# Regular values still work of-course
other-lib = ">1.0.0"
```

## Override property values
Property values can be overridden in two methods
1. By environment variable with the same name of the property
```bash
> export local-lib-dep='{path="path-to-local-lib", develop=true}'
> rp install # or update or anything you like
```
The environment variable will be evaluated as json, so string values should be double quoted:
```bash
> export local-lib-dep='">1.2.3"' # notice the double quote - ' and then "
```
2. By build profiles - the preferred way, see the Build Profiles section down this page

## Substitution
Property value substitution will happen only for a string that starts with "$" and then follow an existing property name
```toml
[tool.relaxed-poetry.properties]
prop1="prop1-value"

[some.other.section]

# will get substituted into "prop1-value"
some-key="$prop1"

# will not get substituted, as no property named prop2 exists
some-other-key="$prop2"

# will not get substituted, only full value replacement is allowed
yet-another-key="a string with $prop1 in it"
```

The substituted value can be anything supported by toml
```toml
[tool.relaxed-poetry.properties]
bool-prop=true
str-prop="hello"
dict-prop={ x = 1 }
list-prop=[1,2,3]
# you get the point.. 
```

Properties can substitute values within other properties. 
notice though, that circular property-referencing will result with an error.

```toml
[tool.relaxed-poetry.properties]
some-prop=true
some-other-prop={ x = "$some-prop" }
```

## Use cases and recommendations 
As seen in the sections above, the main (but not only) use case for properties is to specify dynamic versioning information. 
When doing so, notice that when building the project, relaxed-poetry uses the versions after the substitution and store them in the different distribution types (wheel and sdist). In other words, no dynamic versioning will happen on the client (installer) side.

# Build Profiles
Build profiles allows you to group together set of property overrides and run them on demand.

## How to create build profiles?
There are two types of build profiles:

**Static build profiles**: a file, `rp-build/profiles/X.toml` located in your project directory where `X` is the profile name.
The file content is a single toml-table : `tool.relaxed-poetry.properties` which contains the required property overrides (any other table will be ignored).

For example, a static profile named 'cuda-11' can be added as follows:
```toml
# rp-build/profiles/cuda-11
[tool.relaxed-poetry.properties]
torch-dep = { version = "=1.9.0+cu111", source = "pytorch" }
torchvision-dep = { version = "=0.10.0+cu111", source = "pytorch" }
```

```toml
# pyproject.toml

#...

[tool.relaxed-poetry.properties]
torch-dep = "=1.9.0"
torchvision-dep = "=0.10.0"

[tool.poetry.dependencies]
torch="$torch-dep"
torchvision="$torchvision-dep"

[[tool.poetry.source]]
name = "pytorch"
url = "https://download.pytorch.org/whl/cu111/"
secondary = true

#...

``` 

You can then activate the profile in any `rp` command
```bash
> rp --profile cuda-11 install
```


