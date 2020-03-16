## Build instructions

To build Cabinet peer to peer filesystem, make sure Docker is installed in your computer. Docker can be installed based on your OS as provided by the instructions here: [https://docs.docker.com/install](https://docs.docker.com/install/) 

Once Docker is installed, open a terminal and clone the Cabinet repository by running: 

`git clone https://github.com/harini-venkatesan/Cabinet.git` and
`cd Cabinet`

From inside the directory, run 

`sudo docker build -t cabinet .`

Building the image will take around 5 minutes since Cabinet requires libfuse and openDHT, and installing the two frameworks takes some time. Once it has been built, you will see a series of letters and numbers following `Successfully built`. For instance, after running the build command, if you see `Successfully built b7960a69258c`, the series of number and letters is your docker image. 

## Run instructions

Before running, set up a bootstrap node for the DHT as follows: 

`sudo docker run -d -p4222:4222/udp aberaud/opendht dhtnode -b bootstrap.jami.net -p 4222 -s`

This sets up port 4222 on `bootstrap.jami.net` as our bootstrapped node. 

Now that the boostrapped node is running on a docker container, test to make sure it is created by running:

`sudo docker ps -a`

This should list all the docker containers created and running. It should list the container with the image number shown above and an image named `aberaud/opendht`. 

Now, to run our docker image, run: 

`sudo docker run --privileged --name cabinet_p2p b7960a69258c` where the string at the end should be the image number given to you. 

We run the docker container with `--privileged` in order to give root permissions to our FUSE filesystem. 

### Deploy Cabinet filesystem

While the image is running on the background, open another terminal

`sudo docker exec -it cabinet_p2p /bin/bash`

This opens a bash terminal within our docker image. If you run `ls` you should see all the files in the working directory of the docker container. 

To mount the filesystem, first create a directory to set as the root of our filesystem by running `mkdir p2p_root`.

Then, to compile our code, run 
``g++ p2p.cpp -std=c++14 -o p2p `pkg-config fuse --cflags --libs` -lopendht -lgnutls``

To run, `./p2p -f p2p_root`

The log of actions inside dht can be seen in the terminal that is running the filesystem. 

Now, open a new terminal and run the docker image, then cd into p2p_root to perform p2p filesystem instructions. 

### Test peer-to-peer system on a network

To test our filesystem across multiple computers, we use different docker containers on a network. To do so, make sure the image we built earlier is running on different containers. For instance: 

`sudo docker run --privileged --name cabinet1 b7960a69258c` and `sudo docker run --privileged --name cabinet2 b7960a69258c` in two separate terminals. 

Let the docker containers run in the background. Open a new terminal. Now, to create a docker network: 

`sudo docker network create p2pnetwork`

After that connects, add the containers to the network:

`sudo docker network connect p2pnetwork cabinet1`

`sudo docker network connect p2pnetwork cabinet2`

You can inspect by running `sudo docker network inspect p2pnetwork` and see if the containers are part of the network. 

Now run both the containers in two separate terminals:

`sudo docker exec -it cabinet1 /bin/bash`
`sudo docker exec -it cabinet2 /bin/bash`

Compile and run the code using the instructions given above in both the terminals. You can now run all the commands across both the containers. 

## Stop docker container

In order to stop the docker container from running: 

`sudo docker stop cabinet_p2p`
