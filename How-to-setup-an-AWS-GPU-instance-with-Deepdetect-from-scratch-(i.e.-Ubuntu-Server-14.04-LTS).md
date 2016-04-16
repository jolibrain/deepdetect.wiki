The following assumes you have launched a Ubuntu Server 14.04 LTS (HVM), SSD Volume Type, on g2.x2large from the AWS EC2 dashboard. 

On the console of your instance do the following steps:

`# Update the system, see also https://devtalk.nvidia.com/default/topic/880246/cuda-7-5-unstable-on-ec2-/`    
`mkdir Downloads`  
`export DEBIAN_FRONTEND=noninteractive`  
`sudo apt-get update -q -y`  
`sudo apt-get -q -y -o Dpkg::Options::="--force-confdef" -o Dpkg::Options::="--force-confold" install linux-generic`    

`# Install CUDA Toolkit 7.5`  
`cd Downloads`  
`wget http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1404/x86_64/cuda-repo-ubuntu1404_7.5-18_amd64.deb`  
`sudo dpkg -i cuda-repo-ubuntu1404_7.5-18_amd64.deb`  
`sudo apt-get update -q -y`  
`sudo apt-get install cuda -q -y`  
`sudo echo ' /usr/local/cuda/lib64`  
`/usr/local/cuda/lib' | sudo tee -a /etc/ld.so.conf.d/cuda.conf > /dev/null `    

`# Set environment variables `  
`cd ..`  
`echo -e "\nexport PATH=/usr/local/cuda/bin:$PATH" >> .bashrc`  
`echo -e "\nexport LD_LIBRARY_PATH=/usr/local/cuda/lib64" >> .bashrc`  

`# Reboot the instance`  
`sudo reboot`  

`# Install samples and check GPU`  
`cuda-install-samples-7.5.sh ~/`  
`cd NVIDIA_CUDA-7.5_Samples/1_Utilities/deviceQuery`  
`make`  
`./deviceQuery ` 

`# Install cuDNN v4`  
`# Get an account or login at https://developer.nvidia.com/rdp/form/cudnn-download-survey`  
`# Fill out the questionnaire, then download cuDNN v4 Library for Linux`  
`# Upload it to the Download directory of your Amazon instance`  
`# At the end of those steps you should have got a file cudnn-7.0-linux-x64-v4.0-prod.tgz in ~/Downloads`  
`cd ~/Downloads/`  
`tar -xvzf cudnn-7.0-linux-x64-v4.0-prod.tgz`  
`sudo cp cuda/include/cudnn.h /usr/local/cuda-7.5/include/`  
`sudo cp cuda/lib64/libcudnn* /usr/local/cuda-7.5//lib64/`  

`# Install git, cmake, dependencies of Deepdetect, see also http://www.deepdetect.com/overview/installing/`  
`cd ~/`  
`sudo apt-get install build-essential libgoogle-glog-dev libgflags-dev libeigen3-dev libopencv-dev libcppnetlib-dev libboost-dev libcurlpp-dev libcurl4-openssl-dev protobuf-compiler libopenblas-dev libhdf5-dev libprotobuf-dev libleveldb-dev libsnappy-dev liblmdb-dev libutfcpp-dev cmake git`  

`# Clone Deepdetect master and build`  
`git clone https://github.com/beniz/deepdetect.git`  
`cd deepdetect`  
`mkdir build`  
`cd build`  
`cmake .. -DBUILD_TESTS=ON -DUSE_CUDNN=ON`  
`make`  

You are then set to use Deepdetect by starting it to e.g. listen on 0.0.0.0 on port 5010 as follows:  
`cd ~/deepdetect/build/main`  
`./dede -host 0.0.0.0 -port 5010`  
