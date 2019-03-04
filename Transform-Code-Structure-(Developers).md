Transforms are stored in Python files, and these Python files themselves are organized in a directory tree that follows this structure:

* Each Tool has its own transform directory (eg. metasploit/ for Metasploit)
* Each Tool component has its own directory (eg. `db/` for Database, `rpc/` for rpc related transforms...)
* Each big Entity Type (`Base` Hosts/Services/Credentials, `Web`/`SSH` services, `Windows` hosts, and many others) has its own directory.
* In each Tool component directory, each functional domain has its own directory. (eg. `enumerate/` for all enumeration transforms, `push_pull/` for all update transforms, etc.)
* In each of these functional directories are the Python files, named after the Entities used as input. (eg. `ipv4address.py` contains all transforms with IPv4Address as input, `host.py` for all Host-related Entities, etc.) This rule is not always perfectly enforced, such as for hosts: `host.py` regroups all transforms applying to a Host, no matter which Entity it is.

An example of this directory structure is the following, presented as a Python import (sometimes used like this):
```python
   from EffectiveCouscous.transforms.metasploit.base.db.enumerate.netblock import EnumerateWorkspaceIP
```
Here:
* **EffectiveCouscous.transforms** is the directory containing all project transforms.
* **metasploit** contains all transforms related to Metasploit.
* **db** is the component directory.
* **enumerate** is the functional directory.
* **netblock** is the Python file containing all transforms using Netblock as input.

*You might have noticed that this directory structure is supposed to somehow mimic the Transform Categorization rules presented in the [Transforms List](https://github.com/maxlandon/EffectiveCouscous/wiki/Transforms-List).*