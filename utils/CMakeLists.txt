add_subdirectory(common)

if(JPEG_FOUND)
  add_subdirectory(jpgicc)
endif()

add_subdirectory(linkicc)
add_subdirectory(psicc)

if(TIFF_FOUND)
  add_subdirectory(tificc)
endif()

add_subdirectory(transicc)
