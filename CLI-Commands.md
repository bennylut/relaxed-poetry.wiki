Relax-Poetry (RP) modifies some of Poetry's commands.
In order to avoid confusion, this page will include the modifications done for all the commands with references to the original Poetry documentation.

To get help from the command-line, simply call `rp` to see the complete list of commands, then --help combined with any of those can give you more information.

## Global options
Same as [original](https://python-poetry.org/docs/cli/#global-options), with the following changes:

#### Flags Added
- `--profile <p1,p2,...,pn>` - Activates a set of [manual build profiles](https://github.com/bennylut/relaxed-poetry/wiki/Properties-and-Build-Profiles#manual-build-profiles) (p1,p2,...,pn) for the given command. 

## new
This command were completely rewritten in relaxed-poetry

#### Behavior changes
Creates new projects and other components, see: [Extended documentation](https://github.com/bennylut/relaxed-poetry/wiki/Components-and-Projects-Scaffolding)  

## init
Same as [original](https://python-poetry.org/docs/cli/#init)

## install
Same as [original](https://python-poetry.org/docs/cli/#install), with the following changes:

#### Behavior changes
* On multi-package projects, propagate the operation for all sub projects

## update
Same as [original](https://python-poetry.org/docs/cli/#update)

## add
Same as [original](https://python-poetry.org/docs/cli/#add)

## remove 
Same as [original](https://python-poetry.org/docs/cli/#remove)

## show
Same as [original](https://python-poetry.org/docs/cli/#show)

## build
Same as [original](https://python-poetry.org/docs/cli/#build), with the following changes:


#### Behavior changes
* On multi-package projects, propagate the operation for all sub projects
* `rp build` command automatically attempts to bound your python version constraint using your dependencies and store the bounded value in the built distributions. See [this explanation](https://github.com/bennylut/relaxed-poetry/wiki/Relaxed-version-enforcement#python-version-bounds) for the reasons behind this behavior. 



#### Flags Added
- `--keep-python-bounds`, `-k`: don't automatically bound your python version constraint, keep it as it is in the `pyproject.toml` file.

## publish
Same as [original](https://python-poetry.org/docs/cli/#publish), with the following changes:

#### Behavior changes
* On multi-package projects, propagate the operation for all sub projects

## config
Same as [original](https://python-poetry.org/docs/cli/#config)

## run
Same as [original](https://python-poetry.org/docs/cli/#run)

## shell
Same as [original](https://python-poetry.org/docs/cli/#shell)

## check
Same as [original](https://python-poetry.org/docs/cli/#check)

## lock
Same as [original](https://python-poetry.org/docs/cli/#lock), with the following changes:

#### Behavior changes
* On multi-package projects, propagate the operation for all sub projects
* The lock file is located in the project directory under `etc/rp/lock.toml`

## version
Same as [original](https://python-poetry.org/docs/cli/#version)

## export
Same as [original](https://python-poetry.org/docs/cli/#export)

## cache
Same as [original](https://python-poetry.org/docs/cli/#env)



