# Forced dependency versions
provides a way to force a specific version of a dependency - ignoring all conflicts. See [Issue 697](https://github.com/python-poetry/poetry/issues/697) to understand the pain :)

Sadly, many packages fail to specify their dependencies properly, or bound them with an excessively narrow version range.
If you found yourself in a situation where dependency resolution fails to find a solution due to such dependent package, you are encouraged to contact the package maintainer and report this issue (asking them to broaden the version range.) 
In the meanwhile, If you still want to use that package, you can force the correct dependency version in your project.

```toml
# pyproject.toml

# ...

[tool.poetry.dependencies]
package-to-force = {version="^1.2.3", forced=true}

# ...
```

## Forcing caveats 
Forcing a dependency version is a non-transitive operation. This means that if your project is a library and you forced some dependency version, your users will not be forced to use that version. While this is a good thing as otherwise, libraries that you are using may override your dependency decisions. This also means that users of libraries that force a dependency may have to re-force that dependency themselves. This makes the "force" solution more ideal for applications rather than libraries.
