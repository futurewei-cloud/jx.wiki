In the open source projects, we often have a lot of dependencies on other open source projects.  In Kubernetes, it depends on etcd as the storage which is a separated open source project.  Here is an example how an upgrade starts and where it ends. 

In Kubernetes 1.13, [the bug 72102 of kube-apiserver](https://github.com/kubernetes/kubernetes/issues/72102) was found. Due to this bug, kube-apiserver is not able to connect to etcd. 
In etcd, two bugs are opened and resolved.  One of commit in [10911 pull](https://github.com/etcd-io/etcd/pull/10911/commits) uses the new "credentials" package which switches from grpc package to etcd clientv3 package. It also upgrade gRPC1.22. 
This fix in etcd also addresses the issue in Kubernetes. Thus, Kubernetes community decides to upgrade to etcd v3.3.15.  

Another [pull request #81434](https://github.com/kubernetes/kubernetes/pull/81434) is created to update to etcd v3.3.15.  The thread discusses some issues related to the version of etcd.   

Finally the [pull request # 84329](https://github.com/kubernetes/kubernetes/pull/84329) is created to update default etcd server to 3.4.3. 

The process to get the image pushed: 
* build and push etcd-related images to gcr.io/k8s-image-staging
* test the new images in K8s cluster
* promote images from staging repo to gcr.io/google-containers via registry promoter.


