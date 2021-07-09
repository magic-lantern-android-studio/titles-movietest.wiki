This page provides information on how to build _**ffmpeg**_ for the Android platform using **MobileFFmpeg**.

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
        <i>MobileFFmpeg has been deprecated. FFmpegKit should be used instead.</i>
      </td>
    </tr>
  </tbody>
</table>

# Table of Contents

* [Resources](#resources)
* [Build Instructions](#build-instructions)
  * [Download Source](#download-source)
  * [Build Source](#build-source)
* [Troubleshooting](#troubleshooting)

# Resources

* **mobile-ffmpeg Github**: https://github.com/tanersener/mobile-ffmpeg
* **mobile-ffmpeg Example**: https://www.geeksforgeeks.org/how-to-use-ffmpeg-in-android-with-example/

# Build Instructions

Use the following instructions to build ffmpeg for Android (using MobileFFmpeg).

## Download Source

Download MobileFFmpeg source using the following command:

~~~~
git clone git@github.com:tanersener/mobile-ffmpeg.git
~~~~

## Build Source

To build the source, use the android.sh script:

~~~~
export ANDROID_HOME=/home/msm/Projects/Android/SDK
export ANDROID_NDK_ROOT=/home/msm/Projects/Android/SDK/ndk/21.1.6352462

./android.sh --enable-libxml2
~~~~

The output will be staged in the “_prebuilt_” directory, under the respective architecture directory:

* prebuilt/android-arm 
* prebuilt/android-arm64 
* prebuilt/android-arm-neon
* prebuilt/android-x86 
* prebuilt/android-x86_64

# Troubleshooting

The _build.log_ file will contain a detailed list of messages to help diagnose the build. 

You can disable targets from the command-line. For example, to disable the arm-v7a target use:

~~~~
./android.sh --disable-arm-v7a --enable-libxml2
~~~~
