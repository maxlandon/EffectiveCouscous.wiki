### I - General Structure
Integration of Metasploit objects into a Maltego-conforming object-hierarchy is of paramount importance, as it conditions the success of this project. Given the importance of Metasploit, it will be used as the base namespace for almost -if not all- Entity Classes. 
(See Section **Entity Tree Logic** for explanations about this choice.)

Upon acknowledgement of each framework's strengths, some arbitrary choices are needed to preserve them:

#### 1) Entity Tree Logic
In order to integrate several tools in EffectiveCouscous, it is important to devise a unified Entity tree (and namespace), for easier management.

* **Observation**: Ideally, it should allow any given Entity type to be used by any concerned tool, while never restraining its use by other tools of the same category: for instance, a Service Entity should already have Metasploit, Nikto and Burpsuite Attributes (even if some attributes are not assigned/used yet), so that this Entity can be easily added, modified, deleted or used from/to any of these tools. 
* **Choice**: Any Entity should have an attribute tree which root should be the 'biggest' tool in EffectiveCouscous. So, because Metasploit is the biggest tool at the moment, it should be first in the class hierarchy, and will add Metasploit attributes. Then, if PowerShell Empire is the second biggest tool acting on a given entity, it should be second in the class hierarchy. 

*This subject only concerns the Python transforms & entity code logic, so this point will seem to be abstract for users not accustomed to the project's code base. Therefore, for fully understanding this point, please carefully read the [Entity code structure](https://github.com/maxlandon/EffectiveCouscous/wiki/Entity-Code-Structure-(Developers)) and the [Transform code structure](https://github.com/maxlandon/EffectiveCouscous/wiki/Transform-Code-Structure-(Developers)). Nonetheless it is very important.*
 
### II - Metasploit-specific 
#### 1) Workspace Integration
* **Observation**: Maltego is efficient at representing network structures from a functional standpoint. Yet it can actually represent numerous kinds of networks, not only ones made of computer systems. On the other hand, Metasploit heavily relies on the use of Workspaces, which have their own limitations, such as having different class C networks in the same workspace. MSF workspaces however greatly help with loot, creds, and services management.
* **Choice**: - There are no Workspace Entities in Maltego. Because a workspace imposes boundaries only on Metasploit work, and that it can englobe either a single host, netblock or multiples ones, it should not interfere in Maltego' representation of data. - Therefore, in Maltego a workspace is simply a set of dynamic properties that are added to a Maltego Entity, such as a Netblock or a Host. - From this "entity-as-workspace", can be retrieved things such as credentials applying to a whole domain, or to a host computer. - Even a single host can be a workspace, and its IP being the workspace boundary, and maybe even opened in a different graph.

*Netblock entity tied to a workspace with dynamic properties, and transforms dedicated to workspace netblock-as-workspace*
![netblock-as-workspace](https://github.com/maxlandon/EffectiveCouscous/blob/v0.2/docpics/netblock-as-workspace.png)

#### 2) Database Interaction
* **Observation**: The Metasploit JSON API offers a high level of granularity. Therefore one needs to determine how is to be used this granularity. Example: A credential has a full set of nested attributes, by which it is possible to filter after receiving the JSON dict. But some of these attributes are not useful as filters.
* **Choice**: Using the right level of granularity (which means, how many operations can I do via transforms on an entity such as a Credential?). It is achieved by correctly categorizing all the transforms for a given entity as input. See "Transform Rules" in the [Transforms List](https://github.com/maxlandon/EffectiveCouscous/wiki/Transforms-List) section for explanations.

#### 3) Transfrom Categorization
* **Observation**: There is the possiblity of using a set of categories for transform categorization. For each Canari package, there is possibility of using as many sets as wished, but with no further subclassing in the Maltego Client.
* **Choice**: This means there are two filters for transform 'exposition': the type of Input, and the Transform Set. The first filter will act as a Workflow filter, while the second will act as a Tool filter. (This is somewhat related to the previous point.)

*IPv4Address entity tied to a Metasploit Host just with its HostID property, and transforms dedicated to this "IP-as-Host" ip-as-host* 
![ip-as-host](https://github.com/maxlandon/EffectiveCouscous/blob/v0.2/docpics/ip-as-host.png)

*Metasploit Service entity and its transforms for pull/push properties to/from Metasploit (a 2-way refresh) and an Enum Creds transform, picking the appropriate Creds in the DB.*
![msf-service](https://github.com/maxlandon/EffectiveCouscous/blob/v0.2/docpics/msf-service.png)

