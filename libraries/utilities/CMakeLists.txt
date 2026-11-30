list( APPEND CMAKE_MODULE_PATH "${CMAKE_SOURCE_DIR}/libraries/fc/GitVersionGen" )
include( GetGitRevisionDescription )
get_git_head_revision(GIT_REFSPEC GRAPHENE_GIT_REVISION_SHA)
get_git_unix_timestamp(GRAPHENE_GIT_REVISION_UNIX_TIMESTAMP)
# The build string is the release version plus the abbreviated commit hash, e.g.
# 1.2.0-19944518. Without git (a source archive) it is the bare version.
# GRAPHENE_BUILD_TAG names who built it, between the two: 1.2.2-carbon-19944518. The CI of a
# repository sets it for its own builds; a build without it has none.
set(GRAPHENE_BUILD_TAG "" CACHE STRING "Who built the node, in the build string (letters and digits)")
if(NOT GRAPHENE_BUILD_TAG MATCHES "^[a-z0-9]*$")
    message(FATAL_ERROR "GRAPHENE_BUILD_TAG must be lowercase letters and digits: ${GRAPHENE_BUILD_TAG}")
endif()
set(GRAPHENE_VERSION_AND_TAG "${GRAPHENE_VERSION}")
if(GRAPHENE_BUILD_TAG)
    set(GRAPHENE_VERSION_AND_TAG "${GRAPHENE_VERSION}-${GRAPHENE_BUILD_TAG}")
endif()
if(GRAPHENE_GIT_REVISION_SHA MATCHES "^[0-9a-f]+$")
    string(SUBSTRING "${GRAPHENE_GIT_REVISION_SHA}" 0 8 GRAPHENE_GIT_REVISION_SHORT_SHA)
    set(GRAPHENE_GIT_REVISION_DESCRIPTION "${GRAPHENE_VERSION_AND_TAG}-${GRAPHENE_GIT_REVISION_SHORT_SHA}")
else()
    set(GRAPHENE_GIT_REVISION_DESCRIPTION "${GRAPHENE_VERSION_AND_TAG}")
endif()
# Also for the Windows version resource of witness_node (programs/witness_node)
set(GRAPHENE_GIT_REVISION_DESCRIPTION "${GRAPHENE_GIT_REVISION_DESCRIPTION}" CACHE INTERNAL "Build string")

file(GLOB HEADERS "include/graphene/utilities/*.hpp")

set(sources
   key_conversion.cpp
   string_escape.cpp
   tempdir.cpp
   words.cpp
   elasticsearch.cpp
   ${HEADERS})

configure_file("${CMAKE_CURRENT_SOURCE_DIR}/git_revision.cpp.in" "${CMAKE_CURRENT_BINARY_DIR}/git_revision.cpp" @ONLY)
list(APPEND sources "${CMAKE_CURRENT_BINARY_DIR}/git_revision.cpp")

find_curl()

include_directories(${CURL_INCLUDE_DIRS})
add_library( graphene_utilities
             ${sources}
             ${HEADERS} )
if(CURL_STATICLIB)
  SET_TARGET_PROPERTIES(graphene_utilities PROPERTIES
  COMPILE_DEFINITIONS "CURL_STATICLIB")
endif(CURL_STATICLIB)
target_link_libraries( graphene_utilities fc ${CURL_LIBRARIES})
target_include_directories( graphene_utilities
                            PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}/include" )
if (USE_PCH)
  set_target_properties(graphene_utilities PROPERTIES COTIRE_ADD_UNITY_BUILD FALSE)
  cotire(graphene_utilities)
endif(USE_PCH)

install( TARGETS
   graphene_utilities

   RUNTIME DESTINATION bin
   LIBRARY DESTINATION lib
   ARCHIVE DESTINATION lib
)
install( FILES ${HEADERS} DESTINATION "include/graphene/utilities" )
