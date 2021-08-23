OpenPose can be a beast and it's not that intuitive (especially for programming noobs like myself). 

I have a windows machine, so I'm going to discuss my process with that. 

### Step 1: Figure out your computers [[NVIDIA GPU]] situation, download it if you need to. 

---

 ### Step 2: [[Install_CUDA]]

---

### Step 4a: Install OpenPose : Attempt 1
- Go [here]([https://github.com/CMU-Perceptual-Computing-Lab/openpose/releases/tag/v1.7.0](https://github.com/CMU-Perceptual-Computing-Lab/openpose/releases/tag/v1.7.0 "https://github.com/CMU-Perceptual-Computing-Lab/openpose/releases/tag/v1.7.0") and download the zip file (preferably the `-gpu-` version, but if your computer doesn't have a CUDA compatible Nvidia GPU, you might need to go with the `-cpu-` version, which will be easier to get running but MUCH slower)

- Once you've unzipped that file, move the entire `openpose` folder to the C:\\ folder (so it's path is `C:\openpose`
- once you've downloaded, moved, and unzipped that, go into the `/models` folder and double click on `getCOCO_and_MPII_optional.bat`
- open a Command Prompt window (open the start menu and search for `cmd`) and type `C:\openpose\bin\OpenPoseDemo.exe`
or 
`bin\\OpenPoseDemo.exe`

Hopefully that will work, but in the very likely event you run into issues, keep reading.

I'm kept getting this error, which was eventually resolved by manually overriding the models folder download (see step 4b below)
![[Pasted image 20210428201002.png]]

---
### Step 4b: Install OpenPose : Attempt 2

I'm going to walk through my experience following these [Windows Portable Demo Instructions](https://github.com/CMU-Perceptual-Computing-Lab/openpose/blob/master/doc/installation/0_index.md#windows-portable-demo "https://github.com/CMU-Perceptual-Computing-Lab/openpose/blob/master/doc/installation/0_index.md#windows-portable-demo")

Following those steps was pretty self explanatory for me until I got to step 3, reading the instructions file within the openpose downloaded folder, where it tells you to:
![[Pasted image 20210430144622.png]]

Doing that lead to this problem:
![https://cdn.discordapp.com/attachments/831561212805513216/837719592804941824/unknown.png](https://cdn.discordapp.com/attachments/831561212805513216/837719592804941824/unknown.png)

Where my system just kept failing and retrying to open/run/extract that getbasemodels.bat file. 

So begins the [[Models_folder_manual_override]] saga, we manually went around it (somehow, I don't understand) by downloading the zip file from the internet!

After doing that manual override, I finally had OpenPose on my system. 

---
### Once you have OpenPose installed... 
[[Try_to_Run_Openpose]]


#gpu
#nvidia
#openpose
#powershell
#cuda
