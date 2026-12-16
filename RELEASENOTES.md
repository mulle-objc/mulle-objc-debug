### 0.26.2





* Add mulle-core and mulle-core-all-load to the CMake FetchContent example, with configurable `MULLE__CORE_TAG` and `MULLE__CORE__ALL__LOAD_TAG` cache variables


* Point mulle-sde links to https://mulle-sde.github.io/
* Rename the "Legacy Installation" heading to "Manual Installation"

### 0.26.1




* Add mulle-core and mulle-core-all-load to the CMake FetchContent example, with configurable `MULLE__CORE_TAG` and `MULLE__CORE__ALL__LOAD_TAG` cache variables


* Point mulle-sde links to https://mulle-sde.github.io/
* Rename the "Legacy Installation" heading to "Manual Installation"

## 0.26.0



feature: support concurrent hashtables for html/dot dumping

* new ``mulle_buffer_html_concurrent_hashtable`` API for dumping concurrent hashtable contents
* dotdump now renders hashtables for classestoload/categoriestoload waitqueues
* updated CMake to propagate all-load and startup dependencies transitively for `add_subdirectory` consumers


## 0.25.0

Various small improvements
