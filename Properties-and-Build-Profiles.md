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
There are two types of build profiles: manual and automatic, they are described in the following sections. 

 while automatic profiles are activated automatically and can for example, adjust some build properties to a specific machine (e.g., depend on a cuda-11 versions of a library if cuda-11 is installed on the installing machine)

## Manual build profiles
A manual build profile is just a file, `rp-build/profiles/X.toml` located in your project directory where `X` is the profile name.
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
other-lib-dep="=1.2.3"

[tool.poetry.dependencies]
torch="$torch-dep"
torchvision="$torchvision-dep"
other-lib="$other-lib-dep"

[[tool.poetry.source]]
name = "pytorch"
url = "https://download.pytorch.org/whl/cu111/"
secondary = true

#...

``` 

Activating manual profiles can be done via a flag (`--profiles p1,p2,p3`) in any `rp` (relaxed-poetry) command

```bash
> rp --profiles cuda-11 install
```
Which will result in the following dependencies:
```toml
torch-dep = { version = "=1.9.0+cu111", source = "pytorch" }
torchvision-dep = { version = "=0.10.0+cu111", source = "pytorch" }
other-lib="=1.2.3"
```

you can also activate multiple profiles at once and they will override properties by the given order.

For example, given the previous example and an additional profile:

```toml
# rp-build/profiles/local-develop

[tool.relaxed-poetry.properties]
torch-dep = { version = "=1.8.0+cu111", source = "pytorch" }
other-lib = {path="../path-to-other-lib", develop=true}
```

Executing the following command

```bash
> rp --profiles cuda-11,local-develop install
```

Will result in the dependencies

```toml
torch-dep = { version = "=1.8.0+cu111", source = "pytorch" }
torchvision-dep = { version = "=0.10.0+cu111", source = "pytorch" }
other-lib={path="../path-to-other-lib", develop=true}
```


