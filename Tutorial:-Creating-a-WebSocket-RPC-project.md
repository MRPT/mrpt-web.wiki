This tutorial is meant for developers who wish to build Remote Procedure Call ([RPC](https://en.wikipedia.org/wiki/Remote_procedure_call)) based applications for their robot systems. The mrpt-web library follows the [mrpt-web transport protocol](https://github.com/rachit173/mrpt-web/wiki).

The tutorial assumes one has been built the mrpt-web and the [mrpt](https://github.com/MRPT/mrpt) library(may be required for some library functions).

The boiler plate code presented in the tutorial can be found [here](will add github link later).

Add a folder <your-project-name> inside mrpt-web/apps folder. For the purpose of the tutorial, the project name is rpc-app-sample.
The project tree should look like this.
```
apps
├── app1
│   ├── ....
├── app2
│   ├── ....
└── rpc-app-sample
    ├── CMakeLists.txt
    ├── ex.h
    ├── ex.cpp
    └── main.cpp
```

The CMakeLists.txt should link the app executable with jsoncpp_lib_static and mrpt-web library. A possible file would be:
```
set(LIB_SRC
ex.cpp
)

add_library(rpc_sample ${LIB_SRC})

add_executable(rpc-app-sample
	main.cpp
)
target_link_libraries(rpc_sample
PUBLIC
jsoncpp_lib_static
mrpt-web
)
target_link_libraries(rpc-app-sample
PUBLIC
rpc_sample
${CMAKE_THREAD_LIBS_INIT}
mrpt-web
jsoncpp_lib_static
Boost::system
)
``` 
Also in the CMakeLists.txt of the root of mrpt-web library, add the new app,
```
# Lib:
add_subdirectory(libs/web)
add_subdirectory(apps/app1)
add_subdirectory(apps/app2)
add_subdirectory(apps/rpc-app-sample) # add this line
```