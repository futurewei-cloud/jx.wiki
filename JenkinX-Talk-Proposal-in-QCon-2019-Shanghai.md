#从Jenkin到云原生的Jenkins X的大跃进

Jenkins已经存在十几年了，在中国的使用率还很高。但是如果你现在还在想怎么改进Jenkins，那么你就Out了。今年年初，由CloudBee，谷歌，华为等公司一同创立的CDF - 程序发布基金会上重磅推出了四个相关的开源项目。来自美国Futurewei Tech的朱健俊（Jeff）会给参加QCon中国的程序员们介绍下一代的CI/CD系统Jenkins X。  这个讲座会介绍新一代基于Kubernetes的架构，和其相关的云原生的程序发布的流程。 这个新的系统里面集成了很多现在流行的开源软件，包括了Draft, Skaffod, Prow, Tekton, Kaniko, Vault等。 我们也会从一个App代码仓库开始演示一个发布到Kubernetes系统的流程，让大家领会到新系统的特性。  

# TITLE: Leaping from Long Lived Jenkins to Cloud Native Jenkins X  
Jenkins has been around for many years. In the Cloud Native era of Kubernetes, Jeff needs to introduce new Jenkins X tool from CDF to Chinese developers attending QCon Shanghai for a Cloud Native CI/CD toolset. We will talk about the general GitOps process and also cover the architecture of Jenkins X. Jenkins X is built on Kubernetes and integrated with many open source tools including (the original)Jenkins, Draft, Skaffold, Nexus, Helm, Docker Registry, Prow, Kaniko, Tekton, Vault.  We will demo a Voting App deployment to Kubernetes infrastructure using Jenkins X (NodeJS, .NET, Python, Redis, PostgresQL). We will also discuss the long-term reduced maintenance cost found by cutting out long-lived Jenkins master. This talk will be mainly in Chinese. 


