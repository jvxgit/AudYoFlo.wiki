In this document, we will install AudYoFlo on a fresh installation of Ubuntu 26.04 LTS. For the description of the initial setup, we start right away with a fresh installation of Ubuntu 26.04 LTS. So far, no additional components have been added.

# Install Dependencies for Code Development and Involved Functions

## Update Linux System to Contain Required Libraries

At first, we need to install some development and runtime dependencies:

``` 
sudo apt install -y valgrind cmake build-essential curl libgl1-mesa-dev curl libglew-dev libsdl2-dev libsdl2-image-dev libglm-dev libfreetype-dev freeglut3-dev libxmu-dev flex bison portaudio19-dev libsndfile1-dev libfftw3-dev alsa-utils libasound2-dev octave octave-signal octave-control octave-dev libboost-dev libeigen3-dev libopencv-dev python3-opencv libpcap-dev ninja-build python3-pip meson git libspandsp-dev 7zip 7zip-standalone python3.14-venv rustup libpipewire-0.3-dev libx264-dev libx265-dev clang
```

<img width="1462" height="132" alt="image" src="https://github.com/user-attachments/assets/11223c7f-8cbf-4f60-af29-4b584d9f6685" />

<img width="1080" height="550" alt="image" src="https://github.com/user-attachments/assets/0e9ed761-225d-4b0c-b9aa-83e6323b1c9a" />

## Install Python Tools

In the next step, we need to install tools for python3:

```
python3 -m venv python/venv
source python/venv/bin/activate
pip install aqtinstall
pip install numpy
pip install pybind11
```

<img width="1143" height="572" alt="image" src="https://github.com/user-attachments/assets/7e244387-c951-47b7-b153-86a4bfbbf121" />

## Install Rust Tools

For Rust, we activate Rust and install `cbindgen`,

```
rustup default stable
cargo install cbindgen
```

<img width="1133" height="461" alt="image" src="https://github.com/user-attachments/assets/befd9cdd-4d93-4549-ac7a-ecdc7158bab5" />

## Install Visual Studio Code

First, download the `deb` package from [here](https://code.visualstudio.com/docs/setup/linux). The package will be available in `Downloads` and can be installed with 

``` 
sudo apt-get install ./Downloads/code_1.124.0-1781066808_amd64.deb
```

<img width="1365" height="460" alt="image" src="https://github.com/user-attachments/assets/cbc07c1f-eddf-49e5-a06a-aa9ae790d237" />

Within VS Code, activate the Flutter and the Python plugins,

<img width="1198" height="560" alt="image" src="https://github.com/user-attachments/assets/e6965c11-2a51-4a76-b22b-ee2f56186569" />

<img width="1198" height="560" alt="image" src="https://github.com/user-attachments/assets/a7a4c0f8-480f-4b69-bc0f-b6d4dad43e56" />

<img width="1198" height="560" alt="image" src="https://github.com/user-attachments/assets/82bba35c-50bf-4ac5-8778-9577710926e2" />

# Prepare System for VST

``` 
sudo apt install -y libxcb-util-dev libxcb-cursor-dev libxcb-keysyms1-dev libxcb-xkb-dev libxkbcommon-x11-dev libcairo-dev libpango1.0-dev libgtkmm-3.0-dev libsqlite3-dev
```

# Clone AudYoFlo Sources

In the first step, we open Webbroser and visit the project [here](https://github.com/jvxgit/AudYoFlo),

<img width="1670" height="572" alt="image" src="https://github.com/user-attachments/assets/46b0ec11-0e8e-4df9-aea5-a52c2ab7d53c" />

In the next step, we create a development folder and clone the project using the command

```
git clone https://github.com/jvxgit/AudYoFlo.git
```

<img width="1462" height="150" alt="image" src="https://github.com/user-attachments/assets/5d526feb-93a3-49ea-9f61-df298ce5c782" />

Create a build folder and copy the compile script:

<img width="1231" height="158" alt="image" src="https://github.com/user-attachments/assets/96d61bb0-b4a6-4301-a0b8-7f3d3c69056b" />

In the script, make some specific modifications to setup the python path,

``` 
## Python Options
source ~/python/venv/bin/activate
export PYBIND_PATH=~/python/venv/lib/python3.14/site-packages/pybind11/share/cmake/pybind11
```

<img width="1048" height="560" alt="image" src="https://github.com/user-attachments/assets/efe73cfe-a5ee-40b4-ac37-331f65d4bc5d" />

Then, run the command to create the build tools:

```
./compiled.sh rt-bt
```

The build runs and finishes successfully,

<img width="1703" height="884" alt="image" src="https://github.com/user-attachments/assets/a61436f7-52d6-445a-b18f-0ef761cdf9da" />

Now, we run the full build command,

``` 
./compiled.sh cc && ./compiled.sh rt
```

<img width="1703" height="884" alt="image" src="https://github.com/user-attachments/assets/41fdb61e-d73c-4cb6-bb30-c891ff55d6a2" />


