# FAQ

## Tell me the recommended environment for k2hr3_osnl.

we tested the k2hr3_osnl in the following environments.

* Linux
  * Debian-9, Fedora-28(29), CentOS-7, Ubuntu-18.04
* OpenStack
  * OpenStack Rocky
* MessageQueue
  * RabbitMQ 3.6.5
* Python
  * Python 3.5 or 3.x higher

## Tell me the OpenStack Notification messages formats and the oslo.messaging drivers settings.

See the following pages. You might need to change OpenStack neutron settings(especially the oslo.messaging driver setting).

* The messaging formats of OpenStack nova, neutron
  * https://k2hr3-osnl.readthedocs.io/en/latest/usage.html#parsing-a-message-from-openstack-neutron
  * https://k2hr3-osnl.readthedocs.io/en/latest/usage.html#parsing-versioned-messages-from-openstack-nova
* oslo.messaging
  * https://k2hr3-osnl.readthedocs.io/en/latest/usage.html#listening-to-openstack-service-backend

