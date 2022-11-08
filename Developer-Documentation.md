# High-level Architecture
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

# Mutation Architecture
<p align="center">
<img src="https://user-images.githubusercontent.com/57175876/198527221-58d1deac-528f-4e71-be28-f039f3a31209.png" alt="drawing" width="800"/>
</p>

The mutator depends on MutationASTNodeRetriever, which will go through the code coverage, and obtain all AST nodes that can be mutated. It is then passed to the MutationParser, which will take an AST node, and create a specific MutationCommand to mutate the node. Both the parser and AST node retriever are meant to be extended so specific usages the different types of mutators will require.

# Sequence Diagram
<p align="center">
<img src="https://user-images.githubusercontent.com/57175876/200529124-6d0bb249-fb8c-48a6-b8d7-7e7e97c66990.png" alt="drawing" width="800"/>
</p>

1. Compile working project
2. Collect coverage
3. Clone project
4. Mutate part of the coverage in the clone
5. Collect traces for both working and buggy versions


