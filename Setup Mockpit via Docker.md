Mockpit Docker images are available on Docker Hub under [sranmanpreet](https://hub.docker.com/r/sranmanpreet).

## Download the Images

Currently, Mockpit maintains separate images for `mockpit-server` and `mockpit-client`. Both images are required to run the application. These images are generated whenever there is a push to the master branch or a new release of Mockpit is made.

To obtain the image with the latest master branch code, use this command in your terminal:

```
docker pull sranmanpreet/mockpit-server
docker pull sranmanpreet/mockpit-client
```
This command automatically fetches the :latest tag of the image.

For a release image, use this command:
```
docker pull sranmanpreet/mockpit-server:<version>-RELEASE
docker pull sranmanpreet/mockpit-client:<version>-RELEASE
```
Replace `<version>` with the version of Mockpit you intend to use. View all available docker image tags for mockpit-server here and for mockpit-client here.

Example command for version 1.0.0:
```
docker pull sranmanpreet/mockpit-server:1.0.0-RELEASE
docker pull sranmanpreet/mockpit-client:1.0.0-RELEASE
```

# Starting the Server
To start the mockpit-server and bind it to a port, use the following Docker command:

 ```
docker run -e "SPRING_DATASOURCE_URL=<your databse jdbc url>" -e "SPRING_DATASOURCE_USERNAME=<your database username>" -e "SPRING_DATASOURCE_PASSWORD=<your database password>" -p <port>:8080 mockpit-server:<tag>
 ```
* Replace datasource properties according to your database.
* Replace `<port>` with the port at which you want to access the application.
* Replace `<tag>` with the tag of the images that you have downloaded.

For instance, if you downloaded version 1.0.0 and want to access the application on port 8080, the command becomes:
 ```
docker run -e "SPRING_DATASOURCE_URL=jdbc:postgresql://host.docker.internal:5432/mockpitdb" -e "SPRING_DATASOURCE_USERNAME=postgres" -e "SPRING_DATASOURCE_PASSWORD=postgres" -p 8080:8080 mockpit-server:1.0.0-RELEASE
 ```
 
# Starting the Client
To start the mockpit-client and bind it to a port, use the following Docker command:

```
docker run -p <port>:80 -e backendUrl=<mockpit-server url> sranmanpreet/mockpit-client:<tag>
```
- Set `backendUrl` to your Mockpit server's URL.
- Replace `<port>` with the port at which you want to access the application.
- Replace `<tag>` with the tag of the downloaded images.

For example, if you downloaded version 1.0.0 and want to access the application on port 4200, the command becomes:

```
docker run -p 4200:80 -e backendUrl=http://localhost:8080 sranmanpreet/mockpit-client:1.0.0-RELEASE
```
Mockpit will be accessible at http://localhost:4200.
