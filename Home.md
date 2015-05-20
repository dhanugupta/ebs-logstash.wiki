# ebs-logstash
Deploying logstash with Elastic Bean Stalk via ebextensions method.

Note: This tutorial assumes that you have knowledge about deploying elastic bean stalk aws via Dockerrun.aws.json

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