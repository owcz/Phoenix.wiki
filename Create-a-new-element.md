1. Clone `git://anongit.freedesktop.org/gstreamer/gst-template.git`
1. Using the shell (bash/msys/msys2 on Windows) go to `gst-template/gst-plugin/src`
1. `REAL_NAME=YourName EMAIL_ADDRESS=YourEmail@gmail.com ../tools/make_element LibretroElement`
1. .c and .h should appear in the folder from step 2
1. Copy to `Phoenix/backend/gstreamer/element/whatever.*`
1. Add to the `CMakeLists.txt` file in that folder
1. Run formatter on .c and .h files
1. Change .h to `#pragma once`
1. Add `#include "version.h"` to `whatever.c`
1. Change `VERSION` (whatever.c:279) to `PHOENIX_VER_STR`
1. Fill out metadata at `gst_element_class_set_details_simple` and `GST_PLUGIN_DEFINE`