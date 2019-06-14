# C++20 Modules and HPX

Hi all,
While it is very early on in my investigation of providing support for C++20 modules, I have a couple initial thoughts I’d like to bounce off the community for some feedback.  Any comments would be greatly appreciated. 

## Design and Documenting design decisions
- I am intending to create a wiki page as a working document detailing the design of the C++ modules implementation for HPX.  Unless there is a preferred location for it, I will create this in my own fork of the repo, since that’s where I have permissions.
https://github.com/ShmuelLevine/hpx/wiki/Cpp-Modules

- I think that it would be preferable to raise major decisions on the mailing list and then document them afterwards, rather than asking the community to refer to changes directly within the wiki.  The latter likely will involve difficulty in identifying changes unless they are explicitly identified in a post to the mailing list – but if a post including a reference to the revised section is already required, then it seems to me that it would be easiest for all parties to just put the actual details in that post.

## Module structure and partitions
- C++ modules are not hierarchical, in that ‘.’ (period) is a character and contains no semantic information.  IOW:

      import "hpx" 
      import "hpx.components" // this is *required* and not included as a submodule of the first import statement

- Therefore, as per an earlier message from Mikael, it seems reasonable that there will be a (mostly) 1:1 correspondence between the C++20 modules and the HPX modules being created as part of the modularization subproject.  Modules can export other modules, but this is something that is done explicitly at the module level and is not implied by the user’s import statements, as noted in the code fragment above.

- Where a module now consists of multiple files containing interface and implementation details, these will probably take advantage of module partitions.  For example, 
    - hpx.parallel.algorithms
        - hpx.parallel.algorithms:adjacent_find
        - hpx.parallel.algorithms:all_any_none
        - hpx.parallel.algorithms:copy
        - ...

2.	macros

- Macros are never exported by modules.  Therefore, in order to make any macros available to the users of the library, the macro definitions will need to be moved into a separate file, which is included into the user code with an `#include` statement.
- Not all macros need to be placed into these files; rather only those macros that are to be visible to users (this is a transitive requirement, so given, for example:

       #define A(x) /* do something interesting with x */
       #define B(x) A(x)
       #define C(x) B(x)

all of these macros need to be in a separate header file, to ensure that they are visible in the calling scope.