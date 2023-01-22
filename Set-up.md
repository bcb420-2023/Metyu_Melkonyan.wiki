# Account Set up Due 13 Jan Friday 1pm
<br> Account was set up and the [guide](https://bcb420-2023.github.io/General_course_prep/journal.html)  was followed

## Objective
1. Learning more abour writing in Markdown
2. Downloading Docker and installing into my both PC and my M1 Macbook
3. Creating a new iamge from BCB420 container

## Duration
Estimated time ~ 1
Time Taken ~ 1 hour and 30 minutes
Started Date: 2023-01-07
End Date: 2023-01-10

## Procedure
1. Issue was sent to the course repository
2. Student wiki was created 
3. Wiki was designed for appropriateness
4. Docker installation completed
<br>`$ docker --version`
<br> `Docker version 20.10.21, build baeda1f`
5. Docker container winter 2023 was used
* Docker file of `FROM risserlin/bcb420-base-image`
* `docker run --rm -p 8787:8787 -e PASSWORD=password rocker/rstudio`
* `rocker/rstudio           latest    2e736c1e5b90   3 weeks ago   1.8GB`
6. Localhost:8787 navigate on the web browser. Rstudio credentials entered and a newRscript was saved on the home directory on the server
7. Documented my progress on Github Wiki

## Conclusion
1. I was able to install Docker on both my laptop and my PC
2. Rstudio server is working on PC but not M1 Macbook
3. I created a container and run it with BCB420 files generated

## Reference
* [https://hub.docker.com/repository/docker/risserlin/bcb420-base-image](https://hub.docker.com/repository/docker/risserlin/bcb420-base-image)
* [https://bcb420-2023.github.io/General_course_prep/journal.html](https://bcb420-2023.github.io/General_course_prep/journal.html)



