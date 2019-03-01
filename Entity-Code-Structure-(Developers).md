The code structure of Entities in EffectiveCouscous is similar to its Transform Code Structure.
This is because if we want to integrate various tools and their corresponding entities, we also need to easily maintain/add 
Entities.

However, there might be slight differences, given the requirements for class inheritance are also slightly different from
those of Transforms.
The Entity code structure is roughly the following:

* Each major Entity type has a base directory (eg. `host/` for hosts, `service/` for services, `credential/` for credentials, etc).
* Each major Entity Subtype has its own Python module (eg. `base.py`, for Metasploit Service, `web.py` for Web services, `samba.py` for samba services, etc.)

A Python import example:
```python
from EffectiveCouscous.entities.service.web import MicrosoftHTTPAPI
```

Where:
* **EffectiveCouscous.entities** is the base directory for all entities.
* **service** is the major Entity type.
* **web** is the Entity subtype. (Could have been ssh, smtp, etc...)
* **MicrosoftHTTPAPI** is a particular Service Entity.
