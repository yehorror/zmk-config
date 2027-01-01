if(CONFIG_ZMK_DISPLAY AND CONFIG_NICE_VIEW_DUAL_BATTERY_WIDGET)
  # Reuse the drawing helpers of ZMK's own nice_view shield
  set(NICE_VIEW_WIDGETS ${CMAKE_SOURCE_DIR}/boards/shields/nice_view/widgets)

  zephyr_library_include_directories(${CMAKE_SOURCE_DIR}/include)
  zephyr_library_include_directories(${NICE_VIEW_WIDGETS})
  zephyr_library_sources(status.c)
  zephyr_library_sources(${NICE_VIEW_WIDGETS}/bolt.c)
  zephyr_library_sources(${NICE_VIEW_WIDGETS}/util.c)
endif()
