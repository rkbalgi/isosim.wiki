ISOSIM is now available docker image is now available at [https://hub.docker.com/r/rkbalgi/isosim](https://hub.docker.com/r/rkbalgi/isosim)

Just do a `docker pull rkbalgi/isosim` to pull the image

The http port can be passed as a ENV variable HTTP_PORT (default is 8080)


The following volumes can be passed to your docker run command - 
1. /etc/isosim/web - Can contain your custom html/css/images etc
2. /etc/isosim/specs - Your message specifications. This directory should contain a file isoSpecs.spec

Once done, you should be able to run using the below docker command

> docker run -d -p 8080:8080 docker.io/rkbalgi/isosim/latest