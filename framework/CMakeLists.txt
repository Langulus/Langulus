langulus_init_git_submodule(Core)

langulus_init_git_submodule(CT)
langulus_init_git_submodule(Logger)
langulus_init_git_submodule(Percist)

if(LANGULUS_OPTION_TESTING)
   langulus_init_git_submodule(Testing)
endif()

langulus_init_git_submodule(RTTI)
langulus_init_git_submodule(Fractalloc)
langulus_init_git_submodule(SIMD)
langulus_init_git_submodule(Annies)
langulus_init_git_submodule(Flow)
langulus_init_git_submodule(Math)
langulus_init_git_submodule(Things)

# Combine all submodules as one library                                         
add_langulus_component(Langulus
   SOURCES Langulus.cpp
   COMPONENTS LangulusThings
)
