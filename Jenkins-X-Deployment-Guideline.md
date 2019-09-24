Prerequisites （先要条件）：
Jenkins X 有个基本原则，它并没有试图把所有的功能都重新写一遍。它需要的功能，如果业界已经有了开源软件，就采取拿来主义。 
### Kubernetes集群
首先我们需要一个稳定的，而且有多个集群的Kubernetes系统。 Jenkins X号称已经支持阿里云，国内的其他云也应该做一些尝试，看看Kubernetes系统能不能装上Jenkins X。但是Jenkins X本身对各个云的对接需要添加，国内的其他共有云：华为云，百度云，腾讯云都需要在JenkinsX上增加接口。私有云下的Kubernetes集群应该能够安装Jenkins X。
### GIT
Jenkins X 设计只能支持 Git。现在研发的时候基本上用了GitHub。其他的Git都需要再验证，可能要增加支持。 
### Tekton vs Jenkins 流水线
在按照Jenkins X的时候有两个选择，一个是采用已有的Jenkins来编辑定义流水线，另外一种是采用Tekton来做流水线。 前者是为了照顾Jenkins已有客户迁移到新的系统。后者是推荐给愿意启用新的服务，也是最终的牵引方向。
### 其他组件
Jenkins X 还会在自身安装过程中安装很多其他组件。这些组件很有可能需要网络连接，在各自的公共镜像仓库中下载这些最新的版本。这些包括Helm， Draf, Skaffold, Pows, Jenkins, Nexus, Docker Registry。
在安装Jenkins的过程中还会遇到其他的一些问题，比方说 Ingress, DNS, domains, certificates。
### 安装方式
Jenkins X最早在2018年开始的时候，用的是jx create cluster， 或者 jx install，其中遇到很多用户问题，尤其是在开发过程中的版本升级。在2019 8月的DevOps大会上，**开源社区推出了jx boot新的方式来安装**。这个方式还需要尝试一下，也是推荐方式：https://jenkins-x.io/docs/reference/boot/