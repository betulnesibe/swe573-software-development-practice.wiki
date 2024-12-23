# Deployment Status

The project has two branches regarding deployment. 
## Eureka-nexus-m Branch
* Deployment platform: Google Cloud Run
* [Deployment URL](https://eureka-nexus-391682758262.us-central1.run.app/)
* [Branch URL](https://github.com/betulnesibe/swe573-software-development-practice/tree/eureka-nexus-m )
* Explanation: This branch contains the dockerized version of the project. While dockerization was successfully implemented, the deployment on Google Cloud Run encountered issues related to multimedia management. These bugs hindered the seamless functioning of the project in this environment. To ensure a functional demo and deployment, rapid adjustments were necessary, as the absence of a working deployment is unacceptable from a customer's perspective. Consequently, the project was migrated to render.com for deployment. 

## Main Branch
* Deployment platform: render.com
* [Deployment URL](https://eurekanexus.onrender.com/)
* [Branch URL](https://github.com/betulnesibe/swe573-software-development-practice )
* Explanation: The main branch of the project is deployed on render.com, which is the demoed version of the project. Since render.com does not require Docker, dockerization was not utilized for this deployment. Instead, the platform-specific deployment instructions were followed to ensure a smooth and functional release.
