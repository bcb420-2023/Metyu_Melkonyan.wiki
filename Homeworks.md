# Homework assignment (Journal entry) - Docker
## Objective
* Create your own Docker image built from the course base docker image
* Add additional libraries to the image:
* Create a container with your Docker image
* Use your image to create a basic RNotebook that does the following 
   * Create a 5 by 10 matrix of random integers
   * Define column names as cond1, cond2, cond3, cond4, cond5, ctrl1, ctrl2, ctrl3, ctrl4, ctrl5
   * Define row names as gene1, gene2, gene3 ...
   * Compute the fold change for each gene.
   * Push your Docker file and your basic RNotebook to your github repo
   * Log your progress in your journal

## Duration
Estimated time : 1 ~ hour
Time takne ~ 1.5 hour
## Procedures
1. Creating and image with Rnotebook
2. Image was build with  `docker build -t homework1 .`
3. Ran the container with `docker run -e PASSWORD=secretroom -v ${PWD}:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image`
4. Created Rnotebook on the local Rstudio server

## Conclusion

Homework allowed me to build an image run it as a container  and also I learnt how to work with an Rnotebook file as different markdown notations I have learnt.

### Notes

I had problems loading my repo to github that's why I had to pass the deadline. Sorry for the inconvenience

# Homework Assignment (Journal entry) - Annotation sources
## Objectives 
* Finding an annotation source through webs earching and literature review.
<br>
## Questions
1. What sort of data is it? What sort of information does it offer us?



# Homework Assignment (Journal entry) - G:Profiler
# Homework Assignment (Journal entry) - GSEA

## Reference List for the Homeworks




