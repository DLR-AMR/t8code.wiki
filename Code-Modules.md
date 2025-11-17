## Development Modules

We split the code into different development modules that are maintained by a module maintainer.

_A **_development module_** is a part of the code that is independent of the other parts and interacts with these via interfaces._

We see this definition as the ideal. Some of the modules below may not be strictly separated via interfaces, but it should be our long-term goal to achieve full module separation.

## Module maintainers

Each module has a designated module maintainer. 
The role of the module maintainer is to be a person of contact for anybody working on parts of the module.

The overall aim should be to organize development and to minimize duplicate work.

### Tasks

The module maintainer:

- Has an overview of the module's functionality.
- Has an overview of current and planned developments that concern the module.
- Knows the future perspective of the module and takes it into account when planning new additions.
- Coordinates feature development in regards to the module.
- Consults developers when they develop features that affect the module.

**Every developer is responsible for contacting the affected module maintainer as early as possible in the development process of new features.**

## The modules

The following is a list of all modules that we currently defined in t8code.

| Module | Description | Module maintainer |
| --     | --          | --                |
| Cmesh  | All cmesh functionalities that are not covered by individual modules | tbd. |
| Forest | All forest functionalities that are not covered by individual module | tbd. |
| Benchmarks | The benchmarks in [benchmarks](https://github.com/DLR-AMR/t8code/tree/6c74bfa006984b1813fc44ef9c4fe7f6a760075c/benchmarks) | tbd. |
| C Interface | The interface to C | tbd. |
| CAD | All CAD related functions | Sandro Elsweijer |
| CI  | Our CI system, including local scripts and github and other settings  | tbd. |
| Documentation | The documentation system | tbd. |
| Eclass and Shape | The eclass and element shape implementations (Two separate systems). | tbd. |
| Example | The examples from the https://github.com/DLR-AMR/t8code/tree/c6ce49798b8c52573212ab04b0d80914208f5158/example folder. | tbd. |

