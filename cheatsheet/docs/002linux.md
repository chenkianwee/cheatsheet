# Linux commands

## Ubuntu
### User

sudo root
```
sudo su - root
```
### Installation
Update the OS
```
sudo apt-get update
```
```
sudo apt-get upgrade
```

Remove unnecessary files after an OS upgrade.
```
sudo apt-get autoremove
```

Install an app
```
sudo apt-get app_name
```

Check if program is installed
```
sudo apt list --installed | grep program_name
```
```
sudo apt list --installed program_name
```
```
sudo apt list --installed program_name | less
```
```
sudo apt list --installed program_name | more
```

Remove program
```
sudo apt-get remove --auto-remove program_name
```

Purge program remove all config files
```
sudo apt purge program_name
```

### File System
Check size of a directory
```
$ du -sh /path/to/folder
```

Check volumes in system
```
$ df -h
```

check the size of top level directories 
```
sudo du -sh /*
```

List a directory
```
ls
```

List with details, or show all hidden files
```
ls -la file/foldername
```
```
ls -l file/foldername
```

Will be able to see size in human readable way
```
ls -lh file/foldername
```

Only see the hidden file
```
ls -ld .?* 
```

Copy file
```
$ cp /path/to/file1 /path/to/file2

$ cp -r /path/to/folder /path/to/folder
```

Remove a file.
```
$ rm filename
```
Create a file
```
# touch filename
```
Remove a folder.
```
$ rm -r foldername
$ rm -rf foldername #delete all folders in folders
```
Change permission
```
$ chmod g=rw filename
```
```
u=owner
g=group users
o=other users
a=all users

r=read
w=write
-=no permission
```
Change owner
```
sudo chown -cR owner:group folder path

sudo chown -c owner:group file path
```
Add directory
```
$ sudo mkdir
```
Copy files from local machine to a remote machine
```
$ scp C:\local\machine\file\path username@chaosbox.com:/your/path/on/remote/machine
```
Zip a file
```
zip archivename.zip filename1
```

Zip a directory
```
zip -r archivename.zip directory_name
```

zip a folder but exclude certain folder
```
zip -r ../archive.zip folder2zip -x "folder2zip/folder2/*"
```

zip a folder but include certain folder
```
zip -r ../archive.zip folder2zip folder2zip/folder2include
```

Unzip a file
```
unzip filename
```

Search for a file or directory with a name
```
grep -r -i "name2search" /directory/to/search
```
### Terminal
Ctrl+K: Cut the part of the line after the cursor, adding it to the clipboard.

Ctrl+U: Cut the part of the line before the cursor, adding it to the clipboard.

Ctrl+Y: Paste the last thing you cut from the clipboard. The y here stands for “yank”

### Printer
- Stop Ubuntu From Automatically Adding Printers
- https://xenomorph.net/linux/ubuntu/issues/automatic-printers/
- https://askubuntu.com/questions/345083/how-do-i-disable-automatic-remote-printer-installation

    - open this file /etc/avahi/avahi-daemon.conf
        - add this line/uncomment this line enable-dbus=no

    - stop cups browsed
        ```
        sudo systemctl stop cups-browsed
        sudo systemctl disable cups-browsed
        ```
    - turn it back on with 
        ```
        sudo systemctl start cups-browsed
        ```
### Shellscript
Execute a shellscript
```
$ sudo sh shellscript_name
```

### Internet
Download a file from website with curl
```
$ curl -L https://github.com/chenkianwee/masa3db/archive/0.02.zip > masa3db-0.02.zip
```

connect to wifi using cmd
```
nmcli d wifi list

nmcli d wifi connect "test wifi network" password "secret"
```

### Read and Write Text
Read a text file
```
cat filename.txt
```
Create a text file
```
cat > filename.txt
```

### System
Check running service
```
$ systemctl status process_name
```
Stop running service
```
$ systemctl stop process_name
```
Start running service
```
$ systemctl start process_name
```
Check distribution
```
$ cat /etc/os-release
```

- check for running processes
```
ps aux | grep python # greps filter the process and look for python processes

pgrep -af python

``` 

### Network
- https://itsfoss.com/check-ip-address-ubuntu/

Get ip
```
hostname -i

hostname
```
```
ip addr show
```

### Path
Check the path list
```
echo $PATH
```
Add path to the back of the path list
```
export PATH=$PATH:/home/your/path
```
Add path to the front of the path list
```
export PATH=/home/your/path:$PATH
```
To permanently add the path for yourself (local user), you need to put the command in the .bashrc file or .profile file.
```
cd ~
gedit .bashrc
gedit .profile
```
To permanently add the path for everyone who uses the system, you need to put the command in the /etc/profile file.
```
sudo gedit /etc/profile
```

### SSH
- https://linuxconfig.org/quick-guide-to-enabling-ssh-on-ubuntu-24-04
- https://linux-tips.us/use-your-hostname-with-ssh-instead-of-your-ip-address-in-ubuntu/

- to ssh into a remote computer just need to add .local to the hostname of the computer

### Nvidia CUDA
Configure ubuntu to detect nvidia gpu
- https://www.linuxbabe.com/desktop-linux/switch-intel-nvidia-graphics-card-ubuntu
- install nvidia cuda : 
    - https://linuxize.com/post/how-to-install-nvidia-cuda-toolkit-on-ubuntu-26-04/
    - https://linuxcapable.com/how-to-install-cuda-on-ubuntu-linux/

- use this command to check which is the recommended driver
    ```
    sudo ubuntu-drivers devices
    ```

- before installing the driver. Check if you already have any nvidia driver installed. If so, remove them, so that you can install a fresh new driver
    ```
    sudo apt purge nvidia-*
    ```

- install the recommended device. My screen blackout when installing it. I had to force restart my computer. Everything seems to be fine after my hard restart. 
    ```
    sudo apt-get install nvidia-driver-535
    ```

- You can check if your system detects the graphic card by going to Settings -> about
- you can change the primary graphic card to use with the nvidia-settings application

#### Freezing when connected to external monitor
- make sure the resolution and refresh rate is the same

### Adjusting swap memory for smoother operation
- https://oneuptime.com/blog/post/2026-01-15-setup-swap-space-ubuntu/view

- Creating a swap file is generally recommended because it is easier to create, resize, and manage than partitioning a disk space.

- Step 1: Check Current Swap Status Before making any changes, check if you currently have any swap space enabled:
    ```
    sudo swapon --show
    free -h
    ```

- Step 2: Create a New Swap File (Example) Let's create a 4GB swap file for demonstration purposes. You can adjust the size (4G) based on your needs.
- Create the file: Use the fallocate command to quickly create a file of the desired size.
    ```
    sudo fallocate -l 4G /swapfile
    ```

- Set correct permissions: Ensure only root can read/write the file for security.

    ```
    sudo chmod 600 /swapfile
    ```

- Set up the swap area: Format the file as a Linux swap space.

    ```
    sudo mkswap /swapfile
    ```

- Enable the swap file: Turn the new swap space on immediately.
    ```
    sudo swapon /swapfile
    ```

- Step 3: Make the Swap Permanent (Crucial). To ensure the swap file is automatically enabled every time you boot your computer, you must add an entry to the /etc/fstab file. Open the fstab file for editing:
    ```
    sudo nano /etc/fstab
    ```

- Add the following line to the end of the file:
    ```
    /swapfile none swap sw 0 0
    ```

- Step 4: Verify the Changes. Check the status one last time to confirm everything is working correctly:
    ```
    sudo swapon --show
    free -h
    ```
#### Editing the swap memory
- This process involves temporarily disabling the swap, shrinking the file, and then re-enabling it with the new, smaller size.

- Step 1: Check Current Status. First, confirm the name of your swap file and its current configuration. Note down the exact path of your swap file (e.g., /swapfile).

    ```
    sudo swapon --show
    free -h
    ```

- Step 2: Disable the Swap File. You must turn off the swap space before you can modify the file size. (Replace /path/to/your/swapfile with the actual path you found in Step 1.)
    ```
    sudo swapoff /path/to/your/swapfile
    ```

- Step 3: Resize (Reduce) the Swap File. You will use the truncate command to reduce the file size. You need to specify the new, smaller size. Example: If your current file is 8GB and you want to reduce it to 4GB: (Replace 4G with the desired smaller size.)
    ```
    sudo truncate -s 4G /path/to/your/swapfile
    ```

- Step 4: Reformat the Swap File. After resizing, you must reformat the file so that the kernel recognizes it as a valid swap area.
    ```
    sudo mkswap /path/to/your/swapfile
    ```

- Step 5: Re-enable the Swap File. Turn the newly sized and formatted swap space back on.
    ```
    sudo swapon /path/to/your/swapfile
    ```

- Step 6: Final Verification. Check the status one last time to ensure the new size is active and correct.
    ```
    sudo swapon --show
    free -h
    ```

#### Change swappiness
- By adjusting swappiness, you tell the kernel how to decide which memory pages to move to disk, which can improve responsiveness during normal operation.
- Step 1: Check Current Swappiness Value. Check the current setting:
    ```
    cat /proc/sys/vm/swappiness
    ```

- Step 2: Change the swappiness Value. To change the value, you need to edit the system configuration file /etc/sysctl.d/99-custom-swappiness.conf. Open the configuration file:
    ```
    sudo nano /etc/sysctl.d/99-custom-swappiness.conf
    ```

- Add or modify the line for vm.swappiness at the bottom of the file: To make it less aggressive (preferring to drop cache over swapping):
    ```
    vm.swappiness=10
    ```

- To use the default setting​:
    ```
    vm.swappiness=60
    ```

- Step 3: Apply the Changes. For the changes to take effect immediately without rebooting, run the following command:
    ```
    sudo sysctl -p
    ```

### Thunderbird outlook sync
- https://support.mozilla.org/en-US/questions/1363441

1. Install these 2 add-on
    - tbsync
    - provider for exchange active sync

2. once installed go to tbsync -> account action -> add account -> microsoft office 365
    - key in the necessary credentials

### Make appimage as an ubuntu desktop app
- https://askubuntu.com/questions/902672/registering-appimage-files-as-a-desktop-app?rq=1
- https://askubuntu.com/questions/162612/how-can-i-add-an-application-to-the-list-of-open-with-applications

1. Make sure the appimage is executable
    ```
    chmod u+x path/to/appimage
    ```
2. You might need to install the libfuse library for the appimage to work.
    - https://github.com/OpenShot/openshot-qt/issues/4789
    ```
    sudo apt install libfuse2
    ```

3. for librecad
    ```
    [Desktop Entry]
    Type=Application
    Name=Librecad
    Comment=Librecad
    Exec=/home/usr/Applications/LibreCAD-2.2.0.2-x86_64.AppImage %F
    Terminal=false
    Categories=Librecad,cad
    ```
3. put the file in ~/.local/share/applications 

### FreeCAD default app for .fcstd extension
- https://forum.freecad.org/viewtopic.php?style=5&f=4&t=63536
- https://askubuntu.com/questions/1180012/how-to-change-default-program-for-files-ending-in-one-extension

- This is for freecad installed with snap.
1. Go to /usr/share/mime/packages, cut and paste the following xml (freecad.xml) file into it.
```
<?xml version="1.0" encoding="UTF-8"?>
<mime-info xmlns='http://www.freedesktop.org/standards/shared-mime-info'>
	<mime-type type="application/x-extension-fcstd">
		<sub-class-of type="application/zip"/>
		<comment>FreeCAD document files</comment>
		<glob pattern="*.fcstd"/>
	</mime-type>
</mime-info>
```
```
sudo cp path/to/freecad.xml /usr/share/mime/packages/
```
2. Once you have copied the file. Go to /var/lib/snapd/desktop/applications/freecad_freecad.desktop and you can see the desktop file. Make sure the following is in the file.
```
MimeType=application/x-extension-fcstd
```
3. Update your mimetype database with the following command.
```
sudo update-mime-database /usr/share/mime
```
4. Now you should be able to double click fcstd files and open it with freecad.

### Openstudio default app for .osm extension
1. Go to /usr/share/applications and go to the openstudioapp.desktop file. Make sure the following is in the file
```
MimeType=application/x-openstudio;
```
2. Go to /usr/share/mime/packages, cut and paste the following xml (openstudioapp.xml) file into it.
```
<?xml version="1.0" encoding="UTF-8"?>
<mime-info xmlns='http://www.freedesktop.org/standards/shared-mime-info'>
	<mime-type type="application/x-openstudio">
		<comment>Openstudio Application document files</comment>
		<glob pattern="*.osm"/>
	</mime-type>
</mime-info>
```
```
sudo cp path/to/openstudioapp.xml /usr/share/mime/packages/
```
3. Update your mimetype database with the following command.
```
sudo update-mime-database /usr/share/mime
```

### LibreOffice
Zotero plugin for libreoffice
https://www.libreofficehelp.com/how-to-fix-libreoffice-requires-a-java-runtime-environment-error/

1. Install the zotero plugin manually. Go to where your zotero is installed. If installed using snap it will be here '/snap/zotero-snap/current/integration/libreoffice/Zotero_LibreOffice_Integration.oxt'

2. Copy and paste the file to Desktop

3. Go to libreoffice Writer -> Tools -> Extension -> Add select the file Zotero_LibreOffice_Integration.oxt and install it


#### Install new fonts
- https://www.libreofficehelp.com/install-fonts-libreoffice-openoffice/#GNULinux_Ubuntu_Linux_Mint_Fedora_etc
- download the font file ttf or otf here (https://www.dafont.com/search.php?q=linux+libertine) 
- extract and put it in the share font folder in ubuntu, /usr/share/fonts.

### Install Inkscape
- with ubuntu 24.04 you can just install it using the snap store. It is the latest of inkscape.
- https://www.linuxcapable.com/how-to-install-inkscape-on-ubuntu-linux/

1. Install dependencies
    ```
    sudo apt install software-properties-common apt-transport-https
    ```
2. Import the PPA
    ```
    sudo add-apt-repository ppa:inkscape.dev/stable -y
    ```
3. Install inkscape
    ```
    sudo apt install inkscape
    ```

### Install .run files
- https://www.wikihow.com/Execute-.RUN-Files-in-Linux

1. Make your file executable
    ```
    sudo chmod +x yourfilename.run
    ```

2. execute your file with this command
    ```
    sudo ./yourfilename.run
    ```

### 7zip
- https://www.e2encrypted.com/howtos/how-to-securely-encrypt-decrypt-with-7zip-via-command-line/

Install 7zip
```
sudo apt install 7zip
```
zip a file with encryption
```
7zz a -mhe=on nameofyourfile.7z path/2/zip -p
```
extract a file
```
7zz x nameofyourfile.7z
```

### ffmpeg
- https://linuxconfig.org/recording-live-streams-on-linux-with-ffmpeg-examples-included
- https://stackoverflow.com/questions/67320808/splitting-an-audio-file-into-equal-lenght-segments-using-ffmpeg
- ffmpeg to record audio output - https://trac.ffmpeg.org/wiki/Capture/PulseAudio
- ffmpeg and youtube-dl: https://linuxconfig.org/how-to-rip-songs-from-youtube-videos
- ytdlp: https://www.unixmen.com/yt-dlp-download-youtube-videos/

combine mp4/mp3 into a single file.
```
ffmpeg -f concat -safe 0 -i files.txt -c copy output.webm
```
    files.txt needs to contain the files to be combined
        ```
        file ./Kooha-2025-09-04-17-43-30.webm
        file ./Kooha-2025-09-04-17-48-17.webm
        ```

split mp3 into equal segments, -f indicates the the segment muxer to use, -segment_time 2 is each segment is 2 seconds long 
```
ffmpeg -i input.mp3 -f segment -segment_time 2 output_%03d.mp3
```

split mp3 according to start end time
```
ffmpeg -i input.mp3 -ss 00:01:00 -to 00:02:00 -c copy output.mp3
```

split mp3 according to start end time
```
# reencode the video
ffmpeg -i input.mp4 -ss 00:01:30 -t 00:01:15 output.mp4

# just copy the video
ffmpeg -i input.mp4 -ss 00:01:30 -t 00:01:15 -c copy output.mp4
```

convert .webm to .mp4
```
ffmpeg -i input.webm' -c:v libx264 -c:a aac output.mp4
```
```
if you get similar error [libx264 @ 0x55de9ce50a40] height not divisible by 2 (1850x977) add the -vf command
ffmpeg -i input.webm' -c:v libx264 -c:a aac -vf "pad=ceil(iw/2)*2:ceil(ih/2)*2" output.mp4
```

compress mp4 good quality
```
ffmpeg -i input.mp4 -vcodec h264 -acodec mp2 out.mp4
```

compress mp4 ok quality but smaller
```
ffmpeg -i input.mp4 -s 1280x720 -acodec copy -y output.mp4
```

compress mp4 lowest quality
```
ffmpeg -i input.mp4 -vcodec h264 -b:v 1000k -acodec mp3 output.mp4
```

get only the audio, -ab can be 128k or 256k
```
ffmpeg -i "something.mkv" -ab 320k 'something.mp3'
```

install yt-dlp, daily motion
```
pip install yt-dlp[default,curl-cffi]
```

download video with url
```
yt-dlp -o new_name.mp4 "something.com"
```

download audio-only with url 
```
yt-dlp -x --extract-audio --audio-format mp3 --audio-quality 128k -o something.m4a something.com
```

### fixing slow  copying of large file to usb with fat32 system

- open the file 
    ```
    sudo nano /etc/sysctl.conf
    ```
- add in the following line
    ```
    vm.dirty_background_ratio = 5
    vm.dirty_ratio = 10
    ```
- activate the change
    ```
    sudo sysctl -p
    ```

## RaspberryPi
- change wifi cmd
```
sudo raspi-config
```

- Use wifi for internet when ethernet cable is plugged in

```
# show the connection table, ethernet will be higher on the table
nmcli connection show

# give your wifi a lower metric and move it up the table, needs to be above ethernet
sudo nmcli connection modify "YourWiFiName" ipv4.route-metric 50

# give your ethernet a higher metric and move it down the table, needs to be below wifi
sudo nmcli connection modify "Wired connection 1" ipv4.route-metric 100

# restart both network for it to take effect
sudo nmcli connection up "YourWiFiName"
sudo nmcli connection up "Wired connection 1"
```

## Fix window time syncing issue with ubuntu dual boot
- change window time to utc - https://www.youtube.com/watch?v=xO0lPxrtFCw
    - https://askubuntu.com/questions/169376/clock-time-is-off-on-dual-boot#:~:text=If%20you%20were%20to%20just,default/rcS%20and%20press%20Enter%20.&text=If%20you%20do%2C%20change%20UTC,sure%20it%20says%20UTC=no%20.

1. In Windows, go to Settings > Time & language > Date & time.
2. Toggle Set time automatically off.
3. Click Sync now under "Sync your clock" to manually set the time.
4. You will need to perform a registry edit to make Windows use UTC.
5. Press Windows Key + R, type regedit, and press Enter.
6. Navigate to HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\TimeZoneInformation.
7. Right-click in the right pane, choose New > DWORD (32-bit) Value, and name it RealTimeIsUniversal.
8. Double-click the new value, set its Value data to 1, and click OK.
9. Restart your computer. 

## GlobalProtect installation with ubuntu 24.04
- princeton university guide - https://princeton.service-now.com/service?id=kb_article&sys_id=125a7bb11b6b4850435885d56b4bcb05
- northwestern university guide - https://services.northwestern.edu/TDClient/30/Portal/KB/ArticleDet?ID=1420

### recommended
- globalprotect-openconnect: https://github.com/yuezk/GlobalProtect-openconnect
1. Install the following globalproectec open connect with these commands.
    ```
    sudo add-apt-repository ppa:yuezk/globalprotect-openconnect
    sudo apt-get update
    sudo apt-get install globalprotect-openconnect
    ```
2. once installed follow the princeton university guide article to log into vpn.
3. The GUI requires a license but you can just use the commandline to connect with the following command
    ```
    sudo gpclient connect vpn.princeton.edu
    ```
4. To disconnect either kill the process using ctrl+c or the following command on another terminal
    ```
    sudo gpclient disconnect -v
    ```

### Does not work
1. <del>Download the global protect installation file using the princeton university guide</del>
2. <del>install it with the following command</del>
    ```
    sudo apt-get install libqt5webkit5
    sudo dpkg -i GlobalProtect_UI_deb-6.2.1.1-276.deb
    ```
3. <del>Once installed go to the installed directory</del>
    ```
     cd /opt/paloaltonetworks/globalprotect
    ```
4. <del>Add  \<default-browser\>yes\</default-browser\> under \<Settings\> (Note: Do not add quotations.)</del>
    ```
    sudo nano pangps.xml
    ```
5. <del>Go to the startup application program and untick globalprotect so that it does not auto start everytime.</del>

## Princeton University Printer
1. Go to the ubuntu software center and download the printer settings application from the debian packages channel
2. Go to Add -> Network Printer -> LPD/LPR Host or Printer
    ```
    (refer to the printer config instruction from the university)
    Host: username@ss226w.princeton.edu
    queue: TigerPrint 
    ```
3. For the printer driver Generic -> PostScript -> Generic PostScript Printer Foomatic 
4. Might need to be connected to vpn to print, currently doesnt work for direct print from browser.

## TigerLab printer for Ubuntu
- Use the web interface

1. go to the ip address 192.168.xx.xx and login with our company code and can do direct print from there.