## Load Container from tar
`sudo docker load -i ninemenimg6.tar`

## Run NineMensMorris on Ubuntu Docker
`sudo docker run -it -e DISPLAY=${DISPLAY} -v /tmp/.X11-unix:/tmp/.X11-unix --rm your_org/ninemensmorris:latest xterm`