People are often confused Jenkins X is simply to install Jenkins inside Kubernetes cluster.  This is an misunderstanding.  

Prior to Jenkins, the Jenkins community created Kubernetes plugin for Jenkins to run slaves as pods inside Kubernetes cluster.  According to Kubernetes-plugin document, the design was based on the very early draft of the open source project Kubernetes back in 2014. However, Kubernetes have been evolving since the initial introduction, the current architecture and operation of Kubernetes are very different from the [2014 version](https://res.infoq.com/articles/scaling-docker-with-kubernetes/en/resources/architecture-large.png)  
JenkinsX社区在2015年根据最早的Kubernetes模型架构，推出了Kubernetes 插件。但是这个插件的使用方式，和现在Kubernetes期望的运行方式大相径庭。 这个插件本身还是能够继续运行，但是它传承的是2015时候对Kubernetes平台架构的理解，从现在看已经慢慢落伍，在今后的几年内会慢慢被下一代的Jenkins X慢慢取代。

Here is one example: one of Internet Travel companies in China built internal [CICD Pipeline](https://mp.weixin.qq.com/s/ECP_GSg0f86Hvb--ypHlsQ