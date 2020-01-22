# Time Management
* Date: 2020-01-08,10
* Start: 9:00, 22:00
* End: 10:00, 23:00(modified the steps, inserted images)
## objective
* Download and install [Docker](https://www.docker.com/products/docker-desktop)
* Create a new image and container from the bcb420 Dockerfile
## progress
* worked through [Docker guide](https://docker-curriculum.com)
* steps
1. `mkdir Users/helending/Desktop/bcb420`
2. `cd Users/helending/Desktop/bcb420`
3. `touch Dockerfile`
4. Used the [BCB420 dockerfile](https://github.com/bcb420-2020/General_Course_Info/blob/master/Dockerfile)
5. Created image by: `docker build -t bcb420_image .`
6. Checked the image by: `docker images` --> `bcb420_image` is listed in the `REPOSITORY`
![bcb420_container](https://user-images.githubusercontent.com/35897075/72198463-a538ea80-33fb-11ea-8fe9-8bc9cb1b1ecd.png)
7. Build container by: `docker create --name bcb420_container -p 80:80 bcb420_image`
8. Checked the container by: `docker ps -a` --> container exists with `bcb420_image`
![bcb420_image](https://user-images.githubusercontent.com/35897075/72198464-a833db00-33fb-11ea-9fc0-9b9485da7d2f.png)
## conclusion and outlook
* Docker can help create a consistent environment
* Next step: review
# Notes and References
* Create image: `docker build [OPTIONS] PATH | URL | -`
* Create container: `docker create [OPTIONS] IMAGE [COMMAND] [ARG...]`
* Run Docker: `docker run -e PASSWORD=<YOUR_PASS> -p 8787:8787 rocker/rstudio`
  * log in with username `rstudio` with password `<YOUR_PASS>`
* [Image upload on GitHub](https://ardalis.com/add-images-easily-to-github)
* [Docker commands](https://docs.docker.com/engine/reference/commandline/image_build/)