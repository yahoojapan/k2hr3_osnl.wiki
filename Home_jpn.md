# K2HR3 OpenStack通知リスナー[![To English](../wiki/images/jp.png)](Home)

K2HR3 OpenStack通知リスナー（k2hr3_osnl）は、OpenStackのインスタンス情報をK2HR3に同期させるためのプログラムです。
OpenStackとK2HR間のデータ同期の仕組みは、次のようになっています。

* インスタンス作成時のデータ同期
  * OpenStackで作成されたインスタンス情報は、cloud-initがK2HR3に登録します。
* インスタンス削除時のデータ同期
  * OpenStackから削除されたインスタンス情報は、k2hr3_osnlがK2HR3から削除します。

インスタンス削除時のデータ同期は次のような流れです。
* インスタンスが削除されると、OpenStackの関連サービスは、メッセージキューに削除されたインスタンスの情報を通知します。
* k2hr3_osnlは、OpenStack novaとOpenStack neutronが通知するメッセージを受け取ります。
* 通知メッセージの中には、削除されたインスタンスの情報（インスタンスID、ホスト名、IPアドレス）が含まれています。
* 削除されたインスタンスの情報をパラメータにつけて、K2HR3のAPIを呼び出し、削除されたインスタンスの情報をK2HR3から削除します。

設定に関する詳しい情報は、https://k2hr3-osnl.readthedocs.io/en/latest/usage.html をみてください。

# FAQ

## k2hr3_osnlが動作するOpenStackのバージョンを教えてください。

私たちは、OpenStack Rockyで動作確認しました。それ以外のバージョンでは確認していませんが、重要となるのは、通知メッセージのフォーマットとドライバの設定になります。我々は関連するソフトウエアの設定をほぼデフォルトの状態で動作確認しました（neutronに関しては設定変更しています）。

* OpenStack nova, neutronの通知メッセージのフォーマット
  * https://k2hr3-osnl.readthedocs.io/en/latest/usage.html#parsing-a-message-from-openstack-neutron をみてください。
  * https://k2hr3-osnl.readthedocs.io/en/latest/usage.html#parsing-versioned-messages-from-openstack-nova をみてください。
* oslo.messaging
  * https://k2hr3-osnl.readthedocs.io/en/latest/usage.html#listening-to-openstack-service-backend をみてください。

## k2hr3_osnlが動作するPythonのバージョンを教えてください。

Python-3.5以上です。

## k2hr3_osnlが動作するメッセージキューサーバを教えてください。

私たちは、RabbitMQを使いました。[oslo.messagingがサポートしている](https://docs.openstack.org/oslo.messaging/latest/admin/drivers.html)必要があります。


