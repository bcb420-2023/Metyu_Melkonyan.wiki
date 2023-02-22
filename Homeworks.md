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

# Homework Assignment (Journal entry) - Annotation sources: OncoKB
## Objectives 
* Finding an annotation source through webs earching and literature review.

## Duration
Estimated time : 2 ~ hour Time takne ~ 2.5 hour

## Questions

1. What sort of data is it? What sort of information does it offer us?

[OncoKB](https://www.oncokb.org/) is a curated cancer annotation resource for oncogenic effect and treatment implications. It has been developed by Memorial Sloan Kettering Cancer Center. OncoKB database. I will be using this information to better annotate different oncogene function as well as their role in Pancreas Cancer. Functional prediction and tumour initiaton and progression is among the information i will beseeking from this annotaiton source. This comprenesive annotaiton source allows me to also navigate through OncoKB which is an important databse for  tumour structural prediction.

2. When and where was it published? Was it published?

May 17 2017 is the publication date.It was published in Virginia by the JCO Clinical Cancer Informatics. There are [papers](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5586540/) related to the it's usage.[Genome Nexus](https://pubmed.ncbi.nlm.nih.gov/35148171/) is an important tool that includes OncoKB as well as many other annotation resource for a wide variety of application.

3. Is this annotation set updated regularly or is it a static source?

Yes it has been updated regularly. The last update was on February 10 2023. 

4. Where can I find this data? (link to the download web address or ftp site or publication where it can be found)

The Dataset can be found  [Here](https://www.oncokb.org/cancerGenes) Also, [API](https://api.oncokb.org/)

5. How is the data formatted and released? Does it exist in some sort of standard file format?

OncoKB annotations are available through the website. The format of the data includes 5.,983 tumour samples for 19 cancer samples. These tumour samples were tested based on levels of resistance against certain treatments used such as FDA-approved drugs. Actionable alterations in tumour cell structure is one another factor that determined the data format. Cancer types differ in tehir response to treatments and this can lead to different treatments against particular cancer types. Lastly, tumour type characteristics determine the clinical implications. The clinical implications are then sotred in the cBioPortal or other databases.

6. What identifiers are associated with these annotations?

OcoKB metrics are standard of care, strongclinical evidence,hypothetical therapeutic implications,biological information only. These metrics define the indeitifiers of OncoKB.










# Homework Assignment (Journal entry) - G:Profiler
# Homework Assignment (Journal entry) - GSEA

## Reference List for the Homeworks




