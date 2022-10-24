<p align="center">
<img src="https://user-images.githubusercontent.com/57175876/197587699-7181d990-24a8-4b49-9bee-a0d7ce9ff8be.png" alt="drawing" width="800"/>
</p>
At a high level, the system has a Mutation Manager that the user will interact with, via a command-line interface, or programmatically using its API. 

It contains a mutator, which is inherited by 3 different types of mutators that seed bugs differently. The modules are:
- Semantic
  - Uses semantic matching of the bugs and the target. We have used the idea of SemSeed for its implementation.
- Heuristic
  - Seeds bugs using syntax matching.
- Targeted 
  - Targeted module allows users to specify the type of bug to inject e.g. concurrency bugs. It has not yet been implemented.

The mutator will create mutation commands, which can be executed to mutate the project.

All of them depend on a common set of utility classes. Such as trace collection, singleton for randomness, etc.
