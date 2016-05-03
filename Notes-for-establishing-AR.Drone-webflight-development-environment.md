We found that the nodejs ardrone api can support the left, right, front, back control, therefore, we moved to try that nodejs api.

# Install [ardrone-webflight](https://github.com/eschnou/ardrone-webflight)
```
git clone https://github.com/eschnou/ardrone-webflight.git # This one can be replaced by a simple download.
cd ardrone-webflight
npm install
bower install
```

# Install Bower
Before installing Bower, git should be installed with 
```sudo apt-get install git```.
Bower is a command line utility. Install it with npm.
```npm install -g bower```

If problem of “can’t finding the node” appear,
You should search the error message and use a command to link the nodejs file folder to the node folder. 

If you want to use the video plugin, you will need to install the [FFMPEG](https://github.com/cnpcshangbo/ardrone-webflight/wiki/_new#install-ffmpeg).
# Install FFMPEG
## on Windows
Read [tutorial](http://www.wikihow.com/Install-FFmpeg-on-Windows)  
Or you can use [download link] (https://ffmpeg.zeranoe.com/builds/win64/static/ffmpeg-20160322-git-30d1213-win64-static.7z) from [page](https://ffmpeg.zeranoe.com/builds/)

## For Ubuntu:
See [tutorial](http://www.faqforge.com/linux/how-to-install-ffmpeg-on-ubuntu-14-04/)  
Or you can just run the following code:
```
sudo add-apt-repository ppa:mc3man/trusty-media
sudo apt-get update
sudo apt-get dist-upgrade
sudo apt-get install ffmpeg
```
