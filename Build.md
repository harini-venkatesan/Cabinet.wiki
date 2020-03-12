## Build instructions

To build Cabinet peer to peer filesystem, make sure Docker is installed in your computer. Docker can be installed based on the instructions here: [https://docs.docker.com/install](https://docs.docker.com/install/) based on your OS. 

Once Docker is installed, open a terminal and clone the Cabinet repository by running: 

`git clone https://github.com/harini-venkatesan/Cabinet.git` and
`cd Cabinet`

From inside the directory, run 

`sudo docker build -t cabinet .`

Building the image will take around 5 minutes since Cabinet requires libfuse and openDHT, and installing the two frameworks takes some time. Once it has been built, you will see a series of letters and numbers following `Successfully built`. For instance, after running the build command, if you see `Successfully built b7960a69258c
`, the series of number and letters is your docker image. 

## Run instructions

Before, running let us set up a bootstrap node for the DHT as follows: 

`sudo docker run -d -p4222:4222/udp aberaud/opendht dhtnode -b bootstrap.jami.net -p 4222 -s`

This sets up port 4222 on `bootstrap.jami.net` as our bootstrapped node. 

Now that the boostrapped node is running on a docker container, test to make sure it is created by running

`sudo docker ps -a`

This should list all the docker containers created and running. It should list the container with the image number shown above and an image named `aberaud/opendht`. 

Now, to run our docker image, run: 

`sudo docker run --privileged --name cabinet_p2p b7960a69258c` where the string at the end should be the image number given to you. 

We run the docker container with `--privileged` in order to give root permissions to our FUSE filesystem. 

### Deploy Cabinet filesystem

While the image is running on the background, open another terminal

`sudo docker exec -it cabinet_p2p /bin/bash`

This opens a bash terminal within our docker image. If you run `ls` you should see all the files in the working directory of the docker container. 

To mount the filesystem, first create a directory to set as the root of our filesystem by running `mkdir root_file`.

Then, to compile our code, run 
``g++ p2p.cpp -std=c++14 -o p2p `pkg-config fuse --cflags --libs` -lopendht -lgnutls``

To run, `./p2p -f files`

To see the filesystem work across multiple docker containers, open two other terminals, and in both run:

`sudo docker exec -it cabinet_p2p /bin/bash`

Once inside the docker container, `cd files` and run any of the commands that can be run within the filesystem as shown in the FUSE functions wiki: https://github.com/harini-venkatesan/Cabinet/wiki/FUSE-Functions

The log of actions inside dht can be seen in the terminal that is running the filesystem. 

## Stop docker container

In order to stop the docker container from running, run: 

`sudo docker stop cabinet_p2p`

In order to unmount a filesystem, run: 

`umount files`