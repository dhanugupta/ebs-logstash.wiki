# EBS AWS - logstash
Deploying logstash with Elastic Bean Stalk via ebextensions method.

Note: This tutorial assumes that you have knowledge about deploying elastic bean stalk aws via Dockerrun.aws.json

# Dockerrun.aws.json
This is sample aws json format, which support multiple container AWS feature.
I am using tomcat8.0 public image as an example, you can update with any docker image from public or private respository.

```
{
  "AWSEBDockerrunVersion": 2,
  "volumes": [
    {
      "name": "tomcat-app",
      "host": {
        "sourcePath": "/var/app/current/tomcat-app"
      }
    }
  ],
  "containerDefinitions": [
    {
      "name": "tomcat-app",
      "image": "tomcat:8.0",
      "essential": true,
      "memory": 512,
      "portMappings": [
        {
          "hostPort": 80,
          "containerPort": 8080
        }
      ],
      "environment":[
          { "name" : "ENV", "value" : "qa" }
      ],
      "mountPoints": [
        {
          "sourceVolume": "awseb-logs-tomcat-app",
          "containerPath": "/usr/local/tomcat/logs"
        },
        {
          "sourceVolume": "tomcat-app",
          "containerPath": "/usr/local/tomcat/webapps/ROOT",
          "readOnly": true
        }
      ]
    }
  ]
}
```

#Install logstash
To install logstash on deployment create .ebextensions/02-logstash.config file with following content:
```files:
    /etc/yum.repos.d/logstash.repo:
        mode: "000644"
        owner: root
        group: root
        content: |
            [logstash-1.4]
            name=logstash repository for 1.4.x packages
            baseurl=http://packages.elasticsearch.org/logstash/1.4/centos
            gpgcheck=1
            gpgkey=http://packages.elasticsearch.org/GPG-KEY-elasticsearch
            enabled=1

commands:
    100-install-logstash:
        command: "yum -y install logstash-1.4.2"
    200-install-contrib-plugin:
        command: "wget -O /tmp/logstash-contrib-1.4.2.tar.gz http://download.elasticsearch.org/logstash/logstash/logstash-contrib-1.4.2.tar.gz && tar zxf /tmp/logstash-contrib-1.4.2.tar.gz -C /opt/logstash --strip 1 && touch /tmp/logstash-contrib-installed"
        test: "[ ! -f /tmp/logstash-contrib-installed ]" 
```

# Parse Tomcat Logs
Elasticbeanstalk (EBS) deployment by default logs log under "/var/log/containers/<CONTAINER-NAME>".
Create logstash configuration for parsing tomcat log in .ebextensions/logstash/tomcat.conf as:
```
input {
file {
    path => "/var/log/containers/tomcat-app/*"
    type => "mc-tomcat-access-test"
 }
}

filter {
  grok {
    match => ["message", "%{GREEDYDATA}"]
  }
}

output {
 elasticsearch_http {
        host => ‘<elasticsearchinstanceurl>’
        port => 80
        user => “<username>”
        password => “<password>“
        flush_size => 1
}
}
```
This script will start sending tomcat-app container logs to elasticsearch instance. you can update it with elastic search host/username/password information.

# Post hook run script
Create the .ebextensions/01-pre.config file with following contents:
```
commands:
    100-create-posthook-dir:
        command: "mkdir /opt/elasticbeanstalk/hooks/appdeploy/post"
        test: "[ ! -d /opt/elasticbeanstalk/hooks/appdeploy/post ]"
container_commands:
    100-chmod-posthooks:
        command: "chmod +x .ebextensions/hooks/appdeploy/post/*"
    200-copy-posthooks:
        command: "cp .ebextensions/hooks/appdeploy/post/* /opt/elasticbeanstalk/hooks/appdeploy/post/"
```
Above script will create hooks directory for ElasticBeanstalk and copy the post hooks to it.

Next step is to run the logstash as a background process.

Create the .ebextensions/hooks/appdeploy/post/logstash-background-job.sh script which will start logstash after deployment:
```
#!/usr/bin/env bash

for pid in `ps aux | grep /etc/logstash/conf.d | grep -v grep | tr -s ' ' | cut -d ' ' -f 2`
do
    kill -9 $pid
done

export HOME=/var/lib/logstash

/opt/logstash/bin/logstash \
    -f /etc/logstash/conf.d \
    -l /var/log/logstash/logstash.log \
    > /var/log/logstash/logstash.stdout \
    2> /var/log/logstash/logstash.err \
    &
```
# Elastic search instance log display
Once you deploy your zipped application on ebs, you will soon see the logs flowing to elastic search instance like this:

![alt text](https://github.com/dhanugupta/ebs-logstash/blob/master/es-logs.png)

# Download the zipped format

You can download the files from [https://github.com/dhanugupta/ebs-logstash](ebs logstash repo). Delete the image and zipped them and upload to EBS Instance.