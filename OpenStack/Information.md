
# Details on the Openstack
__Services i install and configure before the main components of OpenStack__

Open the OpenStack folder and you will find a bunch of servers.
I install them and configure them in this order:
1. NTP - *clock sync*
2. MariaDB - *data base*
3. RabbitMQ - *broker*
4. Nginx - *reversed proxy*
5. memcached - *high performance caching system*
6. ETCD - *snapshot and source of truth*

__Main Components of OpenStack__

|       SERVICE          |       Codename     |
| ---------------------- | ------------------ |
|Identity Service        | Keystone           |
|Compute Service         | Nova               |
|Image Service           | Glance             |
|Dashboard               | Horizon            |
|Object Storage          | Swift              |
|Block Storage           | Cinder             |
|Network Service         | Neutron            | 
|Load Balancing Service  | Octavia            |
|Orchestration Service   | Heat               | 
|Metering Service        | Ceilometer         | 
|Rating Service          | CloudKitty         |
|Database Service        | Trove              |
|Container Service       | Magnum             |
|Data Processing Service | Sahara             |
|Bare Metal Provisioning | Ironic             |
|Shared File System      | Manila             |
|DNS Service             | Designate          |
|Key Manager Service     | Barbican           |

IMAGE STILL NEEDS UPDATE:


![alt image](https://github.com/RickWard-101/debian-network-configs/blob/885d13a306af80a9f2282b3d773debccd44b2fcd/openstack.png)


