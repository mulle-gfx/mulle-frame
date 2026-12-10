# mulle-frame

#### 💺 mulle-frame combines mulle-geometry with mulle-bitmap

The process of transforming drawing code into bitmaps is called "rasterization".
Whenever the drawing changes, the bitmap has to be updated. This update is
called a "frame". The bitmap which is drawn to, is conventionally called
the "framebuffer".

In MulleUI you don't have direct access to the framebuffer, as its on the
GPU (usually), but you can read pixels from it.

This library forms the relationship between mulle-geometry and mulle-bitmap
and introduces the frame as a concept. This is abstract though, it doesn't
provide access to actual Operating System framebuffers. That's the job of the
window libraries of MulleUI.



| Release Version                                       | Release Notes  | AI Documentation
|-------------------------------------------------------|----------------|---------------
| ![Mulle kybernetiK tag](https://img.shields.io/github/tag/mulle-gfx/mulle-frame.svg) [![Build Status](https://github.com/mulle-gfx/mulle-frame/workflows/CI/badge.svg)](//github.com/mulle-gfx/mulle-frame/actions) | [RELEASENOTES](RELEASENOTES.md) | [DeepWiki for mulle-frame](https://deepwiki.com/mulle-gfx/mulle-frame)




## Documentation & Guides

* [API Summary](asset/dox/api/toc)
* [Coder Guide](asset/howto/coder/mulle-frame)

## Usage

Describe a window once, in logical points, and derive the framebuffer size
in pixels (e.g. for retina displays):

``` c
#include <mulle-frame/mulle-frame.h>

int  main( void)
{
   struct CGFrameInfo  frame = CGFrameInfoSFMake( CGRectMake( 0, 0, 640, 360),
                                                  CGPixelSizeMake( 1280, 720),
                                                  2.0);

   printf( "frame  %g x %g\n",
           CGFrameInfoGetFrameSize( &frame).width,
           CGFrameInfoGetFrameSize( &frame).height);
   printf( "pixels %ld x %ld (pixelRatio %.2f)\n",
           CGFrameInfoGetFramebufferSize( &frame).width,
           CGFrameInfoGetFramebufferSize( &frame).height,
           CGWindowInfoGetPixelRatio( &frame.window));
   return( 0);
}
```

`pixelRatio` is derived as `framebuffer / frame`, so a 640x360 window on a
retina display is backed by 1280x720 pixels.


### You are here

![Overview](overview.dot.svg)





## Add





### Add mulle-frame as a cmake subproject

In your code include its header:

``` c
#include <mulle-frame/mulle-frame.h>
```

Add mulle-frame and its dependencies to your `CMakeLists.txt` with
[FetchContent](https://cmake.org/cmake/help/latest/module/FetchContent.html):

``` cmake
include( FetchContent)

include_directories( SYSTEM "${CMAKE_BINARY_DIR}/include")

set( STDTHREADS_TAG "master" CACHE STRING "branch or tag to fetch stdthreads from")

FetchContent_Declare( STDTHREADS
   GIT_REPOSITORY 
   GIT_TAG        "${STDTHREADS_TAG}")
FetchContent_MakeAvailable( STDTHREADS)

set( PTHREAD_TAG "master" CACHE STRING "branch or tag to fetch pthread from")

FetchContent_Declare( PTHREAD
   GIT_REPOSITORY 
   GIT_TAG        "${PTHREAD_TAG}")
FetchContent_MakeAvailable( PTHREAD)

set( MULLE__CORE_TAG "master" CACHE STRING "branch or tag to fetch mulle-core from")

FetchContent_Declare( MULLE__CORE
   GIT_REPOSITORY https://github.com/mulle-core/mulle-core.git
   GIT_TAG        "${MULLE__CORE_TAG}")
FetchContent_MakeAvailable( MULLE__CORE)

set( MULLE__GEOMETRY_TAG "master" CACHE STRING "branch or tag to fetch mulle-geometry from")

FetchContent_Declare( MULLE__GEOMETRY
   GIT_REPOSITORY https://github.com/mulle-gfx/mulle-geometry.git
   GIT_TAG        "${MULLE__GEOMETRY_TAG}")
FetchContent_MakeAvailable( MULLE__GEOMETRY)

set( ZLIB_TAG "master" CACHE STRING "branch or tag to fetch zlib from")

FetchContent_Declare( ZLIB
   GIT_REPOSITORY https://github.com/madler/zlib.git
   GIT_TAG        "${ZLIB_TAG}")
FetchContent_MakeAvailable( ZLIB)

set( MULLE__BITMAP_TAG "master" CACHE STRING "branch or tag to fetch mulle-bitmap from")

FetchContent_Declare( MULLE__BITMAP
   GIT_REPOSITORY https://github.com/mulle-gfx/mulle-bitmap.git
   GIT_TAG        "${MULLE__BITMAP_TAG}")
FetchContent_MakeAvailable( MULLE__BITMAP)

set( MULLE__FRAME_TAG "master" CACHE STRING "branch or tag to fetch mulle-frame from")

FetchContent_Declare( MULLE__FRAME
   GIT_REPOSITORY https://github.com/mulle-gfx/mulle-frame.git
   GIT_TAG        "${MULLE__FRAME_TAG}")
FetchContent_MakeAvailable( MULLE__FRAME)

target_link_libraries( ${PROJECT_NAME} PUBLIC mulle-frame)
```

Or add to your mulle-sde project with:

``` sh
mulle-sde add github:mulle-gfx/mulle-frame
```

## Install

Use [mulle-sde](https://mulle-sde.github.io/) to build and install mulle-frame and all dependencies:

``` sh
mulle-sde install --prefix /usr/local \
   https://github.com/mulle-gfx/mulle-frame/archive/latest.tar.gz
```

### Manual Installation

Install the requirements:

| Requirements                                 | Description
|----------------------------------------------|-----------------------
| [mulle-geometry](https://github.com/mulle-gfx/mulle-geometry)             | 🔭 Basic geometric types
| [mulle-bitmap](https://github.com/mulle-gfx/mulle-bitmap)             | 👾 Integer-based bitmap handling

Download the latest [tar](https://github.com/mulle-gfx/mulle-frame/archive/refs/tags/latest.tar.gz) or [zip](https://github.com/mulle-gfx/mulle-frame/archive/refs/tags/latest.zip) archive and unpack it.

Install **mulle-frame** into `/usr/local` with [cmake](https://cmake.org):

``` sh
PREFIX_DIR="/usr/local"
cmake -B build                               \
      -DMULLE_SDK_PATH="${PREFIX_DIR}"       \
      -DCMAKE_INSTALL_PREFIX="${PREFIX_DIR}" \
      -DCMAKE_PREFIX_PATH="${PREFIX_DIR}"    \
      -DCMAKE_BUILD_TYPE=Release &&
cmake --build build --config Release &&
cmake --install build --config Release
```


## Author

[Nat!](https://mulle-kybernetik.com/weblog) for Mulle kybernetiK  



