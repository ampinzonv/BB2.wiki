# Installing BioBASH

This is silly, but before installing BioBASH you need to download it to your computer.
There are two ways of downloading BioBASH. The first one is by cloning the repository. The second one is downloading the pre-packed source code.

## Option one: Cloning the repository
Cloning the repository will allow you to download latest "bleeding edge" (yet not fully tested) features. So be careful about this.
Since this appears to be an advanced option I am sure that if you are interested on it, you know how to clone a repository from GitHub.
So go ahead.

## Option two: Downloading the pre-packed release
This is the recommended option for users that want to install BioBASH for general analysis.
1) Get the [latest release](https://github.com/ampinzonv/BB2/releases/latest) in [.tar.gz] or [.zip] format.
2) Uncompress accordingly:

`tar -xvf vX.Y.Z.tar.gz`

`unzip  vX.Y.Z.zip`

## Installing BioBASH
Move into the unzipped folder (BB2-X.Y.Z) and run the **installbiobash** script:

`./installbiobash` For installation as user or

`sudo ./installbiobash` for system wide installation as super user.

Follow the on-screen directions for installation.
