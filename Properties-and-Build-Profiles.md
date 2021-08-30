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
2. By manual and automatic build profiles - see the Build Profiles section down this page 

Relaxed-Poetry determine the property value by executing the following steps:
1. The default property value which is given in pyproject.toml/tool.relaxed-poetry.properties is assigned
2. Automatic build profiles run, and may change the property values
3. Manual build profiles run, and may change the property values
4. Environment variables are consulted and may replace the property values 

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

## Manual build profiles
A manual build profile is just a file, `rp-build/profiles/X.toml` located in your project directory where `X` is the profile name.
The file content is a single toml-table : `tool.relaxed-poetry.properties` which contains the required property overrides (any other table will be ignored).

For example, a manual profile named 'cuda-11' can be added as follows:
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

## Automatic Build Profiles
An automatic build profile is a python module, `rp-build/profiles/X.py` located in your project directory where `X` is the profile name.
The module will get executed within an "automatic-build-profile-context" when relaxed-poetry reads `pyproject.toml` and will be allowed to submit new property values (as described bellow). 

### Automatic Build Profile Context
An automatic build profile module should only use the standard python 3.5+ library, and the following predefined globals: 
```python
props: Properties
execution: Execution
```

With the following protocols:

```python
class Properties(Protocol):

    @abstractmethod
    def __getitem__(self, property_name: str) -> Any:
        """
        :param property_name: the property name to get
        :return: the current property value
        """

    @abstractmethod
    def __setitem__(self, property_name: str, val: Any):
        """
        :param property_name: the property name to set
        :param val: the new value to assign to this property
        """


class Execution(Protocol):

    @property
    @abstractmethod
    def command_name(self) -> str:
        """
        :return the currently running command name (install, update, build, etc.)
        """

```

### Example

A common use-case is to have a profile for local development where you want to have some dependencies point to a local editable copy, or use a hardware-specific version (hardware optimized numpy or torch). In this use-case, we want to activate some sort of "local" profile while developing our app/lib. Since the build/publish commands needs to create a general - non development distribution we want to run them without the local profile. 

This can of-course be achieved using manual build profiles but it is cumbersome and error prone. We can instead use automatic profiles, simply by adding the following to `rp-build/profiles/local-dev.py`: 

```python
# rp-build/profiles/local-dev.py

if execution.command_name not in ('build', 'publish'):
    props["some-dep"] = { "path": '../some-dep-local-copy', "develop": True }
``` 

(We probably also want to add `rp-build/profiles/local-dev.py` to `.gitignore` as it is specific to our machine)




