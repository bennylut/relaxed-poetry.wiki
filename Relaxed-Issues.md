The following is a list of issues that has a relaxed behavior in relaxed-poetry. 

### [Issue 4035](https://github.com/python-poetry/poetry/issues/4035)
- **Description:** When specifying additional sources in pyproject.toml as "secondary", the  behavior of the original Poetry is to include this source in all of it's scans for dependency resolution for adding or installing packages. This is almost entirely unnecessary in many cases, as a secondary source is normally only needed to install very specific packages and would not normally host any other packages from pypi (and if they do, it's likely not "secondary" then but "default".)
- **Relaxation:** secondery source is used only if a dependency definition explicitly specifies it in it's source parameter.
- **Example use case:**
(based on [piroro-hs's solution to Issue 4231](https://github.com/python-poetry/poetry/issues/4231#issuecomment-871442657)) 
installing pytorch with cuda 11 is now much less slower since relaxed-poetry does not consider the "pytorch" source for regular dependencies.  
```toml
[tool.poetry.dependencies]
torch = { version = "=1.9.0+cu111", source = "pytorch" }
torchvision = { version = "=0.10.0+cu111", source = "pytorch" }

[[tool.poetry.source]]
name = "pytorch"
url = "https://download.pytorch.org/whl/cu111/"
secondary = true
```
   