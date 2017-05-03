Welcome to the openstackShell wiki!
01.#this script is intented to restart your openstack built by devstack.  
02.#Test CentOS+DevStack sucess  
03.#if you have some problems with this script, please contact exchen007@gmail.com  
04.#blog http://blog.csdn.net/sysprogram  
05.  
06./usr/bin/python /usr/bin/glance-registry --config-file=/etc/glance/glance-registry.conf &> glance-registry.log &  
07./usr/bin/python /usr//bin/glance-api --config-file=/etc/glance/glance-api.conf &> glance-api.log &  
08./usr/bin/python /usr/bin/nova-conductor &> nova-conductor.log &  
09.sg libvirtd /usr/bin/nova-compute --config-file /etc/nova/nova.conf &> nova-compute.log &  
10./usr/bin/python /usr/bin/nova-compute --config-file /etc/nova/nova.conf &> nova-compute.log &  
11./usr/bin/python /usr/bin/nova-cert &> nova-cert.log &  
12./usr/bin/python /usr/bin/nova-network --config-file /etc/nova/nova.conf &> nova-network.log &  
13./usr/bin/python /usr/bin/nova-scheduler --config-file /etc/nova/nova.conf &> nova-scheduler.log &  
14./usr/bin/python /usr/bin/nova-novncproxy --config-file /etc/nova/nova.conf --web /opt/stack/noVNC &> nova-novncproxy.log &  
15./usr/bin/python /usr/bin/nova-xvpvncproxy --config-file /etc/nova/nova.conf &> nova-xvpvncproxy.log &  
16./usr/bin/python /usr/bin/nova-consoleauth &> nova-consoleauth.log &  
17./usr/bin/python /usr/bin/nova-objectstore &> nova-objectstore.log &  
18./usr/bin/python /usr/bin/cinder-api --config-file /etc/cinder/cinder.conf &> cinder-api.log &  
19./usr/bin/python /usr/bin/cinder-scheduler --config-file /etc/cinder/cinder.conf &> cinder-scheduler.log &  
20./usr/bin/python /usr/bin/cinder-volume --config-file /etc/cinder/cinder.conf &> cinder-volume.log &  
21./usr/bin/python /usr/bin/nova-api &> nova-api.log &  
22./usr/bin/python /opt/stack/keystone/bin/keystone-all --config-file /etc/keystone/keystone.conf --log-config /etc/keystone/logging.conf -d --debug &> keystone-all.log &  
23./usr/sbin/httpd -D FOREGROUND &> httpd.log &  
24./bin/sh /usr/bin/mysqld_safe --basedir=/usr &> mysqld_safe.log &  
25./usr/sbin/rabbitmq-server &> rabbitmq-server.log &  
