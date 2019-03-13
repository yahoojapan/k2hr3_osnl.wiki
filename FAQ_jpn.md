# よくある質問

## k2hr3_osnlの動作環境を教えてください。

我々のテストしている環境は次のとおりです。

* Linux
  * Debian-9, Fedora-28(29), CentOS-7, Ubuntu-18.04
* OpenStack
  * OpenStack Rocky
* MessageQueue
  * RabbitMQ 3.6.5
* Python
  * Python 3.5 or 3.x higher

## 通知メッセージのフォーマットとドライバの設定を教えてください。

次の通りです。neutronは、設定変更が必要な場合があります。

* OpenStack nova, neutronの通知メッセージのフォーマット
  * https://k2hr3-osnl.readthedocs.io/en/latest/usage.html#parsing-a-message-from-openstack-neutron をみてください。
  * https://k2hr3-osnl.readthedocs.io/en/latest/usage.html#parsing-versioned-messages-from-openstack-nova をみてください。
* oslo.messaging
  * https://k2hr3-osnl.readthedocs.io/en/latest/usage.html#listening-to-openstack-service-backend をみてください。