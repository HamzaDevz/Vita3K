add_library(
	io
	STATIC
	include/io/device.h
	include/io/filesystem.h
	include/io/functions.h
	include/io/io.h
	include/io/state.h
	include/io/types.h
	include/io/util.h
	include/io/vfs.h
	include/io/VitaIoDevice.h
	src/device.cpp
	src/filesystem.cpp
	src/io.cpp
	src/state_functions.cpp
)

target_include_directories(io PUBLIC include)
target_link_libraries(io PUBLIC dirent mem rtc util kernel)

# Built on demand: it still makes its threads with the pre-refactor ThreadState constructor
option(VITA3K_IO_TTY_TESTS "Build the Android terminal read tests" OFF)
if(ANDROID AND VITA3K_IO_TTY_TESTS)
	add_executable(io-tty-tests EXCLUDE_FROM_ALL tests/tty_tests.cpp)
	target_link_libraries(io-tty-tests PRIVATE io vita3k)
endif()
