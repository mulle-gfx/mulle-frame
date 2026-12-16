### 0.8.2




* Explain how to add mulle-frame as a cmake subproject via FetchContent, including its dependencies and target linkage
* Add the mulle-sde add alternative
* Simplify the install instructions and reference the latest tar/zip archives



* Note that mulle-frame is a component of the mulle-gfx library and is usually not added individually
* Replace the CMake FetchContent subproject instructions with mulle-sde and clib add methods
* Simplify the CMake install example and add a "Install with mulle-sde" heading

### 0.8.1




* Explain how to add mulle-frame as a cmake subproject via FetchContent, including its dependencies and target linkage
* Add the mulle-sde add alternative
* Simplify the install instructions and reference the latest tar/zip archives



* Note that mulle-frame is a component of the mulle-gfx library and is usually not added individually
* Replace the CMake FetchContent subproject instructions with mulle-sde and clib add methods
* Simplify the CMake install example and add a "Install with mulle-sde" heading

## 0.8.0



feature: support `add_subdirectory` consumption with transitive dependency targets

* Library can now be built and linked as a subdirectory of another CMake project
* Dependencies resolve to CMake targets and are propagated transitively via ``target_link_libraries`,` so consumers only need to link the library
* Whole-archive (all-load) dependencies keep their semantics for in-tree consumers
* Multi-reflect header trees are filtered so only the active config headers are used at build time


### 0.7.56

Various small improvements
