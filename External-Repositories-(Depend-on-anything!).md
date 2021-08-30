**The following is a documentation for a feature that is still under construction and will not work in the current version**

In many scenarios in our projects we had a situation where we depends on the availability of some external data or application, for example, depending on the installation of `git` or some downloadable dataset/resource , or a downloadable data science model, etc. On those situations most python packages resort to installation during runtime or writing their own `setup.py`. The main problem with these approaches is that the external data we are depending on is consumed in a non managed way (no versioning, transitive dependencies, etc.). 

The thing is, that we already have a dependency manager in our hand - so it make sense to use it to manage those external dependencies also.

## External Repository

An external repository is a python module `rp-build/repositories/X.py` located in your project, where X is the repository name. 
the module must expose the following interface:

```python

def match_best(requirement: ResourceRequirement) -> Optional[Resource]:
    """
    :param requirement: describes the required resource
    :return: the best available resource matching this requirement  
    """


def install(resource: Resource):
    """
    install the resource. 
    :param resource: (the same value as returned by #match_best - so you can store additional information in it) 
    """

```

where the following protocols apply:
```python


class ResourceRequirement:
    
    def __init__(self, name: str, min_version: str, max_version: Optional[str] = None, source: str = "default" ):
        """
        construct the ResourceRequirement
        """


    @property
    def name(self) -> str:
        """
        :return: the name of the required resource
        """

    @property
    def min_version(self) -> str:
        """
        :return: the minimal required version 
        """

    @property
    def max_version(self) -> str:
        """
        :return: the maximal required version 
        """

    @property
    def source(self) -> str:
        """
        :return: the name of the source for this resource
        """


class Resource:

    def __init__(self, name: str, version: str, dependencies: Optional[List[ResourceRequirement]]=None):
        """
        construct the resource object
        """

    @property
    def name(self) -> str:
        """
        :return: the name of the resource
        """

    @property
    def version(self) -> str:
        """
        :return: the version string
        """

    @property
    def dependencies(self) -> List[ResourceRequirement]:
        """
        :return: list of dependencies that must be installed in before installing this resource (can be empty)
        """

```

External repositories code is executed inside the environment of the project after installing all the non-external dependencies known in the pyproject.toml. This means that you can use and package installed on the environment up to this phase.

## Recipes

The best way to understand how to use external source and what they are good for is to look at some common examples, the following is several use cases that seem common.

### External Data science models
We will use the `deeppavlov` library for this one, after installing it you can download a selected model by running the code:
```python
from deeppavlov import configs, build_model
build_model(configs.ner.ner_ontonotes_bert_torch, download=True)
```

And for our example, we will assume that we depending on this model in order to run and want it to be ready for us to use after our package installed. 

We can express this dependency in the following way: 

```toml

# pyproject.toml

[tool.poetry.dependencies]
ner--ner-ontonotes-bert-torch = {version="*", source="deeppavlov_models"}

```

and then create an external repository: deeppavlov_models

```python
# rp-build/repositories/deeppavlov_models.py

def match_best(requirement: ResourceRequirement) -> Optional[Resource]:
    return Resource(requirement.name, "1.0.0")


def install(resource: Resource):
    from deeppavlov import configs, build_model
    group, model = resource.name.split("--")
    group = getattr(configs, group)
    model = getattr(group, model.replace('-', '_'))
    build_model(model, download=True)
```

### External Programs
This is a bit more complex example that show how external source can depend on another external source. 

Assume that you are developing an application for linux that depends on the availability of the famous `cowsay` command. This command might not be installed on your client machine. You don't want to install this command directly on your client computer (as it may have dependencies that will break their system). 

[junest](https://github.com/fsquillace/junest/blob/master/README.md#quickstart) is amazing for these situations, it allows you to install software on a local "sandboxed" linux image without root privileges. And so, you want cowsay to be installed inside junest which mean that now you also depends on it.

in order to achieve that you need two external sources, one for junest and the other for installing packages in junest:

```toml
# pyproject.toml

[tool.poetry.dependencies]
pygit2 = "^1.6.1" # we will need git available to download junest

```

```python
# rp-build/repositories/junest.py

import os
JUNEST_HOME=f"{os.getcwd()}/commands/image"
JUNEST=f"{os.getcwd()}/commands/bin/junest"


def match_best(requirement: ResourceRequirement) -> Optional[Resource]:
    if requirement.name == 'junest':
        return Resource(requirement.name, "latest")
    return None


def install(resource: Resource):
    import pygit2

    pygit2.clone_repository("git://github.com/fsquillace/junest", "commands")
    os.environ["JUNEST_HOME"] = JUNEST_HOME
    os.system(f"{JUNEST} setup")
    os.system("{JUNEST} -f pacman -Syy")

    # create a script that run a command via junest
    run_script = "commands/run"
    with open(run_script, "w+") as f:
        f.write(f"""#!/bin/bash
        CMD="$1"; shift; exec env JUNEST_HOME='{JUNEST_HOME}' {JUNEST} -f $CMD "$@"
        """)

    st = os.stat(run_script)
    os.chmod(run_script, st.st_mode | stat.S_IEXEC)

```

Next we will add a source that can install packages on junest image (we could have use the same source and add the functionality to it but for the sake of the example we will add another)

```python
# rp-build/repositories/aur.py

import os

JUNEST = "commands/run"

def match_best(requirement: ResourceRequirement) -> Optional[Resource]:
    return Resource(requirement.name, "latest", [ResourceRequirement('junest', '*', 'junest')])


def install(resource: Resource):
    os.system(f"{JUNEST} pacman --noconfirm -S {resource.name}")

```

Note that the resource returned from `match_best` specify a dependency from another source. Therefore all we need to do now to depend on `cowsay` is to execute : 

```console
> rp add cowsay --source=aur
```

And finally use it in our application

```python
say.py
import os

os.system("commands/run cowsay 'hello relaxed-poetry!'")
```