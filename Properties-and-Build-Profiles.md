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
2. By build profiles - the preferred way, see the Build Profiles section down this page

## Substitution
not within strings - full values only

## Usage recommendations

