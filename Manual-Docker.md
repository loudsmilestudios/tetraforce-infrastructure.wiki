# Just do it manually

An alternative when running on a VPS, you can just manually run the docker containers as needed and expose them to different ports.

This can be done with:

`docker pull [image_name]` - Download the docker image

`docker run -d -p [HOST_MACHINE_PORT]:[SERVER_PORT] [image_name]` - Start container

Very simple, but extremely messy and not too scalable or stable.