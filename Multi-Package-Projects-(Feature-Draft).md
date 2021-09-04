:warning: **This is a feature draft, the development of this feature is ongoing and it is not available in the current version**

When working on large projects there is a good chance that your project is divided across several packages. 

For example, 
Say that we are building a library that can also act as a standalone tool, we want to provide both programmatic api access and cli access. 
If we build it in a single package, the programmatic api consumer will have to also depend on the libraries that are requires for the cli although it doesn't needs it. Splitting the package into two packages one for the library and one for the cli (which requires the library internally) allows the api user to depend only on the library while a cli user can depend on the cli package. 

In this document, we will refer to this type of project as a multi-package project. Relaxed Poetry (RP) has a support for such projects which makes managing them a lot easier. 

## Multi-Package Project structure
A multi-package project is a directory that contains a pyproject.toml with the following table:

```toml
# pyproject.toml

[tool.relaxed-poetry.sub-projects]
sub-project-1 = 'path-to-sub-project-1'
sub-project-2 = 'path-to-sub-project-2'
# ...
```

This directory defines the "parent" project for all the given sub-projects.

While you can supply any path to a sub-project, it is advisable to have it nested inside the multi-package project path, and specify it relative to the multi-project location.

When invoking the `rp` cli on a parent project its behavior is modified as follows:
- `install`, `update`, `build` and `publish` commands are propagated to each of the sub-projects
- `config` will create a shared configuration (see REF-SHARED-CONFIG)
- The rest of the commands are unavailable.

## Sub-project structure
Sub-projects are just a regular relaxed-poetry projects, if the sub-project is located in a directory that cannot be found inside a parent project directory (in other words it is not nested inside a parent project) then the parent project must be defined in the `pyproject toml` as follows:

```toml
# pyproject.toml

[tool.relaxed-poetry]
parent-project = 'path-to-parent-project'

```

## Sibling dependencies
a sub-project can depend on its sibling using  a sibling dependency:

```toml
# pyproject.toml

[tool.poetry.dependencies]
sibling-1 = { sibling="sibling-1" }

```

Note that you don't need to specify the version as it is taken directly from the sibling. The dependency work similar to path dependency with `develop=true` but when building, the path is removed and actual version will be used.

## Shared configuration
Any configuration that is made to the parent project is seen as the default by the sub-project. Like any default configuration, its value can be overridden if specified directly in the sub-project.

## Shared properties and build profiles
Any property that is defined in the parent project is seen in any of the sub project (and can be overridden if assigned a new value in the `[tool.relaxed-poetry.properties]` table. Similarly any profile that exists in the parent (automatic and manual) is available in the sub-project.