This page provides information on how to build _**ffmpeg**_ for the Android platform using **FFmpegKit**.

<table>
  <thead>
    <tr>
      <td align="left">
        :information_source: Information
      </td>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Currently, only the x86-64 architecture appears to be building successfully. The remaining architectures fail with the following error:<br><br>
        <i>jni/../ffmpeg-kit-android-lib/src/main/cpp/fftools_ffmpeg.c:507:32: error: suggest braces around initialization of subobject [-Werror,-Wmissing-braces]</i>
      </td>
    </tr>
  </tbody>
</table>

# Table of Contents

* [Resources](#resources)
* [Build Instructions](#build-instructions)
  * [Download Source](#download-source)
  * [Build Source](#build-source)
* [Hints](#hints)
  * [Disable Targets](#disable-targets)
* [Troubleshooting](#troubleshooting)

# Resources

* **FFmpegKit**: https://tanersener.github.io/ffmpeg-kit/
* **ffmpeg-kit** Github: https://github.com/tanersener/ffmpeg-kit
* **ffmpeg-kit-test** Github: https://github.com/tanersener/ffmpeg-kit-test
* Latest prebuilt release: https://github.com/tanersener/ffmpeg-kit/releases/tag/v4.4

# Build Instructions

Use the following instructions to build ffmpeg for Android (using FFmpegKit).

## Download Source

Download FFmpegKit source using the following command:

~~~~
git clone git@github.com:tanersener/ffmpeg-kit.git
~~~~

## Build Source

To build the source, use the android.sh script:

~~~~
export ANDROID_SDK_ROOT=/home/msm/Projects/Android/SDK
export ANDROID_NDK_ROOT=/home/msm/Projects/Android/SDK/ndk/21.1.6352462

./android.sh --enable-libxml2
~~~~

The output will be staged in the “_prebuilt_” directory, under the respective architecture directory:

* prebuilt/android-arm 
* prebuilt/android-arm64 
* prebuilt/android-arm-neon
* prebuilt/android-x86 
* prebuilt/android-x86_64

# Hints

## Disable Targets

You can disable targets from the command-line. For example, to disable the arm-v7a target use:

~~~~
./android.sh --disable-arm-v7a --enable-libxml2
~~~~

# Troubleshooting

The _build.log_ file will contain a detailed list of messages to help diagnose the build. 
