People are often confused Jenkins X is simply to install Jenkins inside Kubernetes cluster.  This is an misunderstanding.  

Prior to Jenkins, the Jenkins community created Kubernetes plugin for Jenkins to run slaves as pods inside Kubernetes cluster.  According to Kubernetes-plugin document, the design was based on the very early draft of the open source project Kubernetes back in 2014. However, Kubernetes have been evolving since the initial introduction, the current architecture and operation of Kubernetes are very different from the [2014 version](https://res.infoq.com/articles/scaling-docker-with-kubernetes/en/resources/architecture-large.png)  
The new Jenkins X must be cloud-native, cloud-agnostic, can be scaled, must follow that everything as code principle.  

JenkinsX社区在2015年根据最早的Kubernetes模型架构，推出了能够在Jenkins平台上的Kubernetes 插件。但是这个插件的使用方式，和现在Kubernetes期望的运行方式大相径庭。 这个插件本身还是能够继续运行，但是它传承的是2015时候对Kubernetes平台架构的理解，从现在看已经慢慢落伍，在今后的几年内会被下一代的Jenkins X取代。
这个插件主要是把Jenkins的slaves以docker的形式在Kubernetes平台上运行，但是它的最大问题是插件本身尝试通过各种配置强行调度在Kubernetes Pods上运行的Slaves。但是Kubernetes最大的优势就是它本身的自我运行和调节，插件这个功能强行取得了Kubernetes的这个优势。如果真的用上Kubernetes的功能，这些配置可能就没有任何意义了。 
新的Jenkins X不仅仅将老的Jenkins流水线的master，slaves放到Kubernetes上，更主要的是用Kubernetes native的方式重新定义流水线和它的组件，抛弃了旧版在JVM上跑到Jenkins，最大化的利用了Kubernetes平台的优势。它的特点包括必须是为Cloud native云原生的，能在各个云服务上运行而不是局限于一个云服务，所有的配置都和代码放在一起，能够很快的弹性伸缩。  

Here is one example: one of Internet Travel companies in China built internal [CICD Pipeline](https://mp.weixin.qq.com/s/ECP_GSg0f86Hvb--ypHlsQ