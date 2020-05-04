# 1、安装gazabo
Gazebo 10 ---- Ubuntu 16.04

//方式1，失败
curl -sSL http://get.gazebosim.org | sh


//方式2，可用
sudo sh -c 'echo "deb http://packages.osrfoundation.org/gazebo/ubuntu-stable `lsb_release -cs` main" > /etc/apt/sources.list.d/gazebo-stable.list'

wget https://packages.osrfoundation.org/gazebo.key -O - | sudo apt-key add -

sudo apt-get update

sudo apt-get install libgazebo10

sudo apt-get install gazebo10

# 2、运行gazebo
eg:加载/usr/share/gazebo-xxx/worlds目录中的world。

gazebo worlds/pioneer2dx.world
