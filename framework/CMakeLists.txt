langulus_init_git_submodule(Core)

if(LANGULUS_OPTION_TESTING)
   langulus_init_git_submodule(Testing)
endif()

langulus_init_git_submodule(CT)
langulus_init_git_submodule(Logger)
langulus_init_git_submodule(Percist)
langulus_init_git_submodule(RTTI)
langulus_init_git_submodule(PORI)

if(LANGULUS_OPTION_MANAGED_MEMORY)
   langulus_init_git_submodule(Fractalloc)
endif()

langulus_init_git_submodule(SIMD)
langulus_init_git_submodule(Annies)
langulus_init_git_submodule(Flow)
langulus_init_git_submodule(Things)
langulus_init_git_submodule(Math)

# Combine all submodules as one library                                         
add_langulus_library(Langulus
   SOURCES  $<TARGET_OBJECTS:LangulusLogger>
            $<TARGET_OBJECTS:LangulusPORI>
            $<TARGET_OBJECTS:LangulusFractalloc>
            $<TARGET_OBJECTS:LangulusPercist>
            $<TARGET_OBJECTS:LangulusAnnies>
            $<TARGET_OBJECTS:LangulusFlow>
            $<TARGET_OBJECTS:LangulusMath>
            $<TARGET_OBJECTS:LangulusThings>
            Langulus.cpp
)

#target_include_directories(Langulus
#   PUBLIC   $<TARGET_PROPERTY:LangulusThings,INTERFACE_INCLUDE_DIRECTORIES>
#)

target_link_libraries(Langulus
   PUBLIC   LangulusThings
)

target_compile_definitions(Langulus
   PRIVATE  LANGULUS_EXPORT_ALL
)

target_compile_options(Langulus PRIVATE -flto=full)
