The most commented [Issue](https://github.com/python-poetry/poetry/issues/2094) in poetry talk about dependency-version resolution speed. Throuth to be told, this is not exactly Poetry's issue but an issue with Python's ecosystem ([a great explanation](https://python-poetry.org/docs/faq/#why-is-the-dependency-resolution-process-slow))

While there can only be so much that can be done to reduce this overhead, there are still some improvements that can help. 

## Dependency Pre-Fetching

This is actually a very simple enhancement, all it does is to prefetch probable dependency version information in parallel while the dependency solving process is running. This, although simple, improve performance almost by 4 times in average on internal projects. For example, Issue 2094, describe the following scenario:
 1. create an empty project
 2. add `allennlp` dependency
 3. wait. 

Of course, to be fair we will also fully delete poetry's cache directory. 
When reproducing this issue on my machine the `Resolving dependencies...` process takes 121 seconds on poetry but only 35 seconds on relaxed-poetry. this of-course depends on internet connection speed, but If anyone else test it and have a different result I will be more than happy to add it here.

## Checking Secondary sources only on demand

As can be read in [Issue 4035](https://github.com/python-poetry/poetry/issues/4035), when specifying additional sources in pyproject.toml as "secondary", the  behavior of the original Poetry is to include this source in all of it's scans for dependency resolution for adding or installing packages. This can make the resolution process much slower as the additional source may be a slow one and in addition it double the outgoing requests. 

This behavior is also non-intuitive, as a secondary source is normally only needed to install very specific packages and would not normally host any other packages from pypi (and if they do, it's likely not "secondary" then but "default".)

To mitigate this issue, in relaxed-poetry, secondery source is used only if a dependency definition explicitly specifies it in it's source parameter.

**Example:**
(based on [piroro-hs's solution to Issue 4231](https://github.com/python-poetry/poetry/issues/4231#issuecomment-871442657)) 
installing pytorch with cuda 11 is now much faster since relaxed-poetry does not consider the "pytorch" source for regular dependencies.  
```toml
[tool.poetry.dependencies]
torch = { version = "=1.9.0+cu111", source = "pytorch" }
torchvision = { version = "=0.10.0+cu111", source = "pytorch" }

[[tool.poetry.source]]
name = "pytorch"
url = "https://download.pytorch.org/whl/cu111/"
secondary = true
```
   
## Improved Caching 
Another major improvement is achieved by improving poetry's cache mechanism. First by unifying the dependency resolution and dependency installation caches and second by choosing better versions to cache. 