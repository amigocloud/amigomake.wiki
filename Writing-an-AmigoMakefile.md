### Actions

Actions are defined in the AmigoMakefile as functions with two parameters: the platform, and amigomake arguments

The only reserved action is **init**. It is optional, but if defined it is _always_ called by amigomake right after the platform is initialized.

**init** should be used to set up reusable code/packages for other actions

Example:
```python
def init(platform, params):
    global package
    package = CPackage('./', CPackage.EXECUTABLE, 'TestPackage')
```

By default if no action is passed to amigomake the **build** action is called. For this reason creating the **build** action is highly recommended.

### Configure

Before the platform is initialised, if present, the **configure** function will be called from the AmigoMakefile.

It should be defined with one parameter: amigomake arguments

**configure** is recommended for overriding commandline arguments, and setting up code that does not depend on the platform

Example:
```python
import amigo_config

def configure(params):
    amigo_config.GCC = True #Only compile using gcc regardless of command line arguments
```

###Imports

It may be necessary to import certain packages from amigomake.

CPackage:

Used to create a C/C++ package for some path. It can output a static or shared library or an executable.
```python
from cpackage import CPackage
```
AmigoConfig:

Used to access global amigo config values
```python
import amigo_config

amigo_config.CXX11
amigo_config.GCC
amigo_config.VERBOSE
```
Platforms:

These are necessary for adding conditional logic depending on the platform type
```python
from ios_platform import IOSPlatform
from x86_platform import X86Platform
from android_platform import AndroidPlatform
```
Predefined External Packages:
```python
import packages
import boost_package
```







