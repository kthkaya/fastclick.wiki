# Overview

![Scenario](https://image.ibb.co/mkuc9x/ovsclick.png)



# 1) Creating a docker image
Create a file named Dockerfile on the host machine and paste the following.

```
FROM ubuntu:latest

######################
#Initial Preparations#
######################

RUN echo "Initial Preparations ..."

RUN apt-get update && apt-get install -y \
	build-essential automake git gcc tar wget python-pip libcap-ng-dev libnuma-dev \
	gawk pciutils linux-headers-$(uname -a | awk '{print $3}') nano kmod apt-utils \
	iproute2 zlib1g-dev
RUN pip install -U pip six

#################
#Installing DPDK#
#################
RUN echo "Installing DPDK ..."

ENV INSTALL_PATH "/usr/src"
ENV RTE_SDK "$INSTALL_PATH/dpdk-17.11" 
ENV RTE_TARGET "x86_64-native-linuxapp-gcc" 
ENV DPDK_BUILD "$RTE_SDK/$RTE_TARGET"

RUN cd $INSTALL_PATH; \
wget http://fast.dpdk.org/rel/dpdk-17.11.tar.xz; \
tar xf dpdk-17.11.tar.xz; \
rm dpdk-17.11.tar.xz; \
cd $RTE_SDK; \
make install -j4 T=$RTE_TARGET DESTDIR=install

######################
#Installing fastclick#
######################
RUN echo "Installing fastclick ..."

ENV CLICK_DIR "$INSTALL_PATH/fastclick"
ENV GIT_URL "https://github.com/tbarbette/fastclick"

RUN cd $INSTALL_PATH; \
git clone $GIT_URL; \
cd $CLICK_DIR; \
trframework/build_click.sh

######
#Done#
######
RUN echo "Done."
CMD ["/bin/bash"]
```

Above Dockerfile is completely self-contained and does not need/share/copy files from the host. It fetches everything from their sources and installs them. You can edit it to make fastclick work with the desired DPDK version.

Next, create a docker image using this docker file. Run the following command under the same folder with the docker file.
```
docker build -t fastclick .   
```

Finally, instantiate a container from the fastclick image using the following command, where _myContName_ is name of your preference for the instance.
```
 docker run -ti --name="myContName" -v /dev/hugepages:/dev/hugepages -v /usr/local/var/run/openvswitch:/var/run/openvswitch --privileged fastclick:latest
```

# 2) Preparing OVS DPDK
Install OVS with DPDK

OVS

```
ovs-vsctl add-br br0 -- set bridge br0 datapath_type=netdev
ovs-vsctl add-port br0 SRC-eth0 -- set Interface SRC-eth0 type=dpdkvhostuser ofport_request=1
ovs-vsctl add-port br0 NF-eth0 -- set Interface NF-eth0 type=dpdkvhostuser ofport_request=2
ovs-vsctl add-port br0 NF-eth1 -- set Interface NF-eth1 type=dpdkvhostuser ofport_request=3
ovs-vsctl add-port br0 SNK-eth0 -- set Interface SNK-eth0 type=dpdkvhostuser ofport_request=4
```

Above rules will create unix socket files under _/usr/local/var/run/openvswitch/_. Next, install rules so that traffic flow is strictly defined as SRC->NF->SNK and SRC<-NF<-SNK

```
ovs-ofctl add-flow br0 "in_port=1 action=output:2" 
ovs-ofctl add-flow br0 "in_port=2 action=output:1" 
ovs-ofctl add-flow br0 "in_port=3 action=output:4"
ovs-ofctl add-flow br0 "in_port=4 action=output:3"
```

packetprinter.click
```//-------------------Declarations-------------------------------
NF-v0_IN   ::  FromDPDKDevice(0, PROMISC true);
NF-v0_OUT  ::  ToDPDKDevice(0);

NF-v1_IN  ::  FromDPDKDevice(1, PROMISC true);
NF-v1_OUT ::  ToDPDKDevice(1);

PacketPrinter :: Printer(CONTENTS true, MAXLENGTH 1500)

//-------------Logic----------------- 
NF-v0_IN -> PacketPrinter -> NF-v1_OUT;
NF-v1_IN -> PacketPrinter -> NF-v0_OUT;
```

We define the DPDK EAL arguments that we need to pass to click as following.
```
export EAL_PARAMS="-l 5-7 --master-lcore 5 -n 1 \
-m 1024 --file-prefix=nf --no-pci \
--vdev=virtio_user0,path=/usr/local/var/run/openvswitch/NF-eth0,mac=00:00:91:00:00:01 \
--vdev=virtio_user1,path=/usr/local/var/run/openvswitch/NF-eth1,mac=00:00:91:00:00:02"
```
--vdev argument has to start with "virtio_user" followed by a number as interface index. **IMPORTANT:** This argument is host scoped and not container scoped. If you plan to run a multi-container scenario, each container must have unique indexes.

Finally, run click
```
click --dpdk $EAL_PARAMS -- packetprinter.click
```

Providing the virtio user interface as a From/ToDPDKDevice is a matter of specifying the path to the socket file that OVS created, in the EAL parameters. So if you want to containerize click, just map the _/usr/local/var/run/openvswitch_ folder on the host to the container (additionally you need to map the hugepages mount to the container as well).


