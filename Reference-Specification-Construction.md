## Constructing a Reference Specification

If you are interested in creating a new reference specification to be hosted here, the following picture depicts the entire process, where each spec may be developed in this repository via branches and pull requests.

![Collaborative process for developing reference specifications](http://www.gliffy.com/go/publish/image/7367451/L.png)

### Initial Spec

The process start with a reference specification that can be improved with information gathered from other members of the community. Previously to this step, the initial specification may have been produced manually or may be the result of a previous execution of this process.

### Expand Spec

The goal of this step is to incorporate in the specification valid situations previously absent in the initial specification. These additional scenarios may be included by other people in the form of known variations known to be good by other contributors.

One strategy may be to include all the public methods of a class or package (which can be available via Reflection or documentation of the system), given they are known to be unharmful calls at a given state. Some steps may be added and form invalid sequences of calls, which may be removed in the followin step.

### Prune Spec

Similarly to the expansion step, this step is responsible for removing invalid scenarios from the current specifications.  Invalid situations may be caused by defects in the specification or eventually may arise as a side effect from the previous step.

The community may contribute with files indicate invalid sequences, like the ones monitored by programs like [JavaMOP](http://fsl.cs.illinois.edu/index.php/JavaMOP)

### Refined Spec

After augmenting the specification and removing invalid information from it, a new and refined specification is available. This new specification may then be used in other tasks to check its quality and discover new situations that may require further improvements of the reference specification.



