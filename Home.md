# Adopt a Pet PoC Details

* The latest code is in the master branch
* The latest code is deployed and running at the below location:  
[AAP PoC](http://54.164.45.232/#/)
* Swagger for two services is located at  
[Swagger Docs](http://54.164.45.232:3000/apidocs/index.html#/)
* Each high level directories has readme file with some details. The interaction model and technology choice is at the below location:  
[AAP ReadMe ](https://github.com/rmadabusi/aap_poc)
* Kibana reports are consolidated and available at the below location:  
[Usage Metrics](http://ec2-54-164-45-232.compute-1.amazonaws.com:5601/app/kibana#/dashboard/USAGE_METRICS)
* App directory has two versions: one with slush and another with no_slush. The App deployed on the PoC server is based on No slush but we have done our best to create the slush code base with Gulp. Please check the code base located at the below location:  
[App with Slush](https://github.com/rmadabusi/aap_poc/tree/master/app/app_slush)
* Created multiple docker files to demonstrate microservice concept and located at the below location. We didn't get time to do it with Docker compose  
[Docker Files](https://github.com/rmadabusi/aap_poc/tree/master/utilities/docker)
* Instructions to build dockers are as follows:

    The following steps needs to be followed to build, and deploy containers.
	
        1. Git Clone the source from Git.
		
        2. Run a shell script.
		
        3. Afterwards start the integration tests.
		
        
    1. Git Clone:
        For getting the source code from Git use the below url.

        Url: git clone https://github.com/rmadabusi/aap_poc
    2. Run a shell script:
        After getting the code to your local, there will be a shell script named as aap_driver.sh in the root directory to start execution,
        
        Run Command: sh aap_driver.sh
        
        Script Description:
        - This script will install the pre-requistic packages needed to run continous integration.(Docker, Ant, Java).
        - This script will build all the modules source code, create distribution and integrate them in the Docker container.
        - This also contains an automation process to Start the Stopped process or restart a process if already in Running state.
        - This script contains a built-in sricpt named docker.sh with the help of this docker script the deployment and integration mechanisms will take place as part of the contineous integration.
        - The list of containers will be deployed and running,
            
        |Containers|Ports|Linking Containers|
        | ------------- |:-------------:| -----:|
        |app|80|api_gateway|
        |api_gateway|3000|pet_family_service, pet_color_service, pet_usagemetric_service, pet_clan_service|
        |pet_usagemetric_service|2000|elasticsearch|
        |pet_family_service|2001|elasticsearch|
        |pet_color_service|2002|elasticsearch|
        |pet_clan_service|2003|elasticsearch|
        |kibana|5601|elasticsearch|
        |elasticsearch|9200,9300|-|

* List of URLs to access application,  
   **App:**

        - http://<ip>/
    
    **API Gateway:**

        - http://<ip>:3000/pets/colors/1,2

        - http://<ip>:3000/pets/families/1
    
    **Micro-services:**

    Helper services are available in all micro-services,

        - http://<ip>:<port>/aap/status - Provide health of both running service and database

        - http://<ip>:<port>/aap/health - Provide health of running service

        - http://<ip>:<port>/aap/metrics - Provide metrics details in current API

        - http://<ip>:<port>/aap/mappings - Provide available web services in current API

    
    **Usagemetric:**

        - http://<ip>:2000/aap/pets/usagemetrics [POST]

    **Pet Family:**

        - http://<ip>:2001/aap/pets/families/1,2

    **Pet Color:**

        - http://<ip>:2002/aap/pets/colors/1,2

    **Pet Clan:**

        - http://<ip>:2003/aap/pets/clans/1,2
    
    **ElasticSearch:**

        - http://<ip>:9200/metadata/_search?q=*: *
    **Kibana:**

        - http://<ip>:5601
         
    **Note:** \<ip\> - host where docker's containers is running. Above setup used in Ubuntu:14.04 as base





