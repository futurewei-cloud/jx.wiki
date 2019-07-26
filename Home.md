# CDF Open Source Jenkin X discussion forum

# Introduction
Open Source of the original Jenkins project has master node as a single point of failure.  It is not easy to scale out.  There are more than 2000 plug-in available among Jenkins community.  However, it is challenge to understand all and configure them properly for the users.  
* 2000 多个Plug-in，用户流程，配置复杂，小白上手不容易
* Master 单点，横向扩展不易

Jenkins X was created to solve the problems listed above.  It adopts Kubernetes as the platform and creates custom resources and controllers to manage the environment promotion and 

