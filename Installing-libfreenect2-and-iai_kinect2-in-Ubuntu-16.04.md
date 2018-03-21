These are mostly updated and summarized install instructions taken from:
[libfreenect install guide](https://github.com/OpenKinect/libfreenect2/blob/master/README.md#linux)
and [iai_kinect2 install guide](https://github.com/code-iai/iai_kinect2#install)

## NVIDIA CUDA 9.1
### Get deb repository from here:

[Ubuntu 16.04 CUDA 9.1.85](http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1604/x86_64/cuda-repo-ubuntu1604_9.1.85-1_amd64.deb)

### Install it:

``` bash
sudo dpkg -i cuda-repo-ubuntu1604_9.1.85-1_amd64.deb 
sudo apt-key adv --fetch-keys http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1604/x86_64/7fa2af80.pub 
sudo apt-get update 
sudo apt-get install cuda nvidia-modprobe opencl-headers nvidia-opencl-dev
```

Add these lines to you `~/.bashrc`:
```
export LD_LIBRARY_PATH="/usr/local/cuda/lib64:${LD_LIBRARY_PATH}"
export PATH="/usr/local/cuda/bin:${PATH}"
```

Create system-wide configuration of the library path:
```
echo "/usr/local/cuda/lib64" | sudo tee /etc/ld.so.conf.d/cuda.conf
sudo ldconfig
```



## LIBFREENECT2
### Source repository is hosted here:

[https://github.com/OpenKinect/libfreenect2](https://github.com/OpenKinect/libfreenect2)

### Install dependencies on Ubuntu Xenial:
There may be some more...

``` bash
sudo apt-get install build-essential cmake pkg-config libusb-1.0-0-dev libturbojpeg libjpeg-turbo8-dev libglfw3-dev libopenni2-dev 
```

### Cloning and installing sources:
Note compiling options.. 

``` bash
cd ~ 
git clone https://github.com/OpenKinect/libfreenect2.git 
cd libfreenect2 
mkdir build && cd build 
cmake ..  -DENABLE_CXX11=ON -DENABLE_OPENCL=ON 
make 
sudo make install 
sudo cp ../platform/linux/udev/90-kinect2.rules /etc/udev/rules.d/ 
## Testing
Run the following:
./bin/Protonect
```

## INSTALLING IAI_KINECT2
Once libfreenect2 is working, just clone and install it as follows:


``` bash
cd ~/catkin_ws/src/ 
git clone https://github.com/code-iai/iai_kinect2.git 
cd iai_kinect2 
rosdep install -r --from-paths . 
# [IT WILL THROW SOME AESTHETIC ERRORS] 
cd ~/catkin_ws 
catkin_make -DCMAKE_BUILD_TYPE="Release"  -Dfreenect2_DIR=/usr/local 
```
