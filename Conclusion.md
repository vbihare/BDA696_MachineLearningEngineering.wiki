This project helped me understand baseball a little better, and considering all the stats baseball has we can do and experiment a lot of analysis

The final step of the project is docker deployment. 2 docker containers were created to run deploy the project. Then using the Dockerfile we made sure all the required files are available in the docker, we also created a bash script to run SQL and python. The output was then mounted on the 'result' volume. The volume will contain all our plots and stats/features we have created.

Test- To replicate, make sure that all project files are present in the local directory along with the baseball.sql file. Go to the terminal to access the directory, then use the 'docker-compose' command to create the containers and mount the results to the 'result' volume.

Next : [Future work ](https://github.com/vbihare/BDA696_MachineLearningEngineering/wiki/Future-Works-and-Recommendation)