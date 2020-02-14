# Create a folder for the workshop

In you catkin workspace, create a folder which will contain all the code for the workshop

    mkdir ~/catkin_ws/src/rws2020

# Create a git hub repository and clone
Go to

    https://github.com/

and sign in (register if you have not before). Create your first repository, naming of the repository should be: 

    rws2020_<f><lastname>

if you are called **f**irstname **lastname**. 
In my case, Miguel Oliveira, I created the repository rws2018_moliveira.

Now you can clone the repo (check in your github page the url of your repo)
   
    cd ~/catkin_ws/src/rws2020
    git clone https://github.com/miguelriemoliveira/rws2020_moliveira.git

# Create a ROS package inside the repo

    cd ~/catkin_ws/src/rws2020/rws2020_moliveira
    catkin_create_pkg player_moliveira std_msgs rospy roscpp

package name should be player_flastname, if you are called **f**irstname **lastname**. _std_msgs rospy roscpp_ are other ros packages from which our package depends. Other may be added later, but its better to always put these from the start.

# Sync your git repo

Now that we have created a new ros package inside the repo, we should synchronize our local copy of the repo with the master version.

    cd ~/catkin_ws/src/rws2020/rws2020_moliveira
    git status
    git add player_moliveira
    git status
    git commit -m "Added a ros package"
    git push

# Setting up an IDE

It is important that you have a good Integrated Development Environment configured before you start.

There are several from which to choose:

* [VSCode](https://github.com/miguelriemoliveira/rws2020_moliveira/wiki/IDE---VSCode-for-ROS) 
* [CLion](https://github.com/miguelriemoliveira/rws2019_moliveira/wiki/IDE-CLION-for-ROS)
* vim (for the insane! no links for this one...)


