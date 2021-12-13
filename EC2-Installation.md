Connecting to the instance using the Key We created before ([Generate a Key](https://github.com/FrancoisDigitel/Private-Darkflame-Server/wiki/EC2-Configuration))


## Update the Server
 Ubuntu needs to be fully up to date to mitigate any problems. To upgrade Ubuntu use the following command

`sudo apt-get update -y && sudo apt-get upgrade -y`

After the update, it's good to Restart the Server just to make sure everything is done correctly.

`sudo reboot now`

Install needed software

`sudo apt install Python3 build-essential gcc cmake zlib1g-dev`