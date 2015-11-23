[**HOME**](Home) > [**NFJS 2015**](NFJS 2015) > [**Next Generation Web Apps**](Next Generation Web Apps)

Ken Sipe
@kensipe
https://github.com/kensipe
https://github.com/kensipe/mesos-example-java-framework

Apache Mesos
https://mesosphere.com/

Rendler - a reference application for mesos

Mesos is an open source implementation of the Google Borg

What is Mesos:

- Open Source Apache Project
- Cluster Resource Manager
- Scalable to 10,000's of nodes
- Fault Tolerant

Mesos let you treat a cluster of nodes...as one big computer

It's like a cloud Operating System.  It's handling scheduling of processes. It provides an abstraction on top of the cluster.

###Mesos - Overview

- Mesos Master
- Framework Scheduler (Drive)
- Mesos Slave
  - Handles resource offering
  - Isolation, Reporting
  - Framework Executor
  
It sounds like Mesos does things backwards.  You wait until you recieve an offer of resources and then you say whether you want to use those resources.  So a slave becomes available, and it will notify you that it has resources.  Then you can say, Yeah, I want to use those to run a redis server. Go do it!

All internal communication is Protocol Buffers. Google ProtoBufs

Offers come with 2 things:

- Resources - disk, ram, ports
- Attributes (tags) - gpu, ssd, websphere

Marathon is a scheduler

Task could be a Thread or a Process. 

Check out Playa Mesos for running your own VBox/Vagrant instance
https://github.com/mesosphere/playa-mesos

