# Creating a server and mounting a block storage device.

## Goals
- Create a server on packet.net
- Create a block storage volume
- Attach the volume to the server with the packet API and tools
- Create a partion and filesystem on the volume
- Mount the volume to the server

This article assumes that you have installed the packet CLI and set a default profile. Refer to [this page](README.md) to see how to do it.

## Create the server
Ubuntu running on a Type 0 server
```
$ packet baremetal create-device --facility ewr1 --hostname ebsarrtest01 --os-type ubuntu_16_04_image
```
