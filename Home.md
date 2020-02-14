# Wellcome to **cpppm** Wiki !
A project manager for c++


## What is *cpppm*

*cpppm* is c++ project manager (not a build system), it aims to provide an easy way to craft c++ projects for building, running, testing and managing dependencies somewhat like *npm* does for *node*.

*cpppm* focuses on giving the whole flexibility of python for managing your project. Like so you can mix it with any other
python package for crafting amazing projects.

## Installation
*cpppm* is available on [PyPi](https://pypi.org/project/cpppm)
```bash
pip install cpppm
```

## Quick start

- main.cpp
```cpp
#include <iostream>

int main(int argc, char** argv) {
    std::cout << "Hello " << argc > 1 ? argv[1] : "world" << " !\n";
    return 0;
}
```
- *project.py*:
```python
from cpppm import Project, main

project = Project('Hellocpppm')
hello = project.executable('hello')
hello.sources = 'main.cpp'
main()
```

Now you can run your *hello* target:
```bash
$ python ./project.py run hello cpppm
Hello cpppm !
```