# Design Spec

This spec decribes what we are going to do and how we have done it on the current stage.

## Overview
For details about functionality, please refer to this [doc](./Monitoring-Design.docx)

The monitoring contains two seperate stacks. One is for alerting with built-in monitoring, which is using AlertManager and will be on by default. The other is using Prometheus, which user can monitor their own endpoints and add custom alert rules. 

The alerting stack consists of 2 components: native AlertManager, AlertManager operator. AlertManager operator which provides GDAPI for alert/notifier/recipient, stores data to k8s CRD and makes changes to configuration of alert manager. It watches alert rules in the CRD and watches k8s resources to check if the any rules is valid, if so sends an alert to the AlertManager.  

The monitroing stack consists of 2 compoents: native Prometheus and Prometheus operator. The Prometheus operator  watches alert CRD for custom alert rules, make change to configuration of Prometheus based on endpoint and custom alert rules.    

architecture: 
<br>
![new architecture]( https://github.com/zionwu/alertmanager-operator/blob/master/docs/new-architecture.png)
<br>

<br>


## Implementation

### CRD

#### Notifier


```yaml
apiVersion: apiextensions.k8s.io/v1beta1
kind: CustomResourceDefinition
metadata:
  name: notifiers.monitoring.rancher.io
spec:
  group: monitoring.rancher.io
  version: v1beta1
  scope: Cluster
  names:
    plural: notifiers
    singular: notifier
    kind: Notifier
---
apiVersion: monitoring.rancher.io/v1beta1
kind: Notifier
metadata:
  name: notifier-email
emailConfig:
  # SMTP authentication information.
  smtpAuthIdentity: identity1
  smtpAuthSecret: <secret>
  smtpAuthPassword: <secret>
  smtpAuthUsername: viky
  # The sender address.
  smtpFrom: zion@rancher.coom
  # The SMTP host through which emails are sent.
  smtpSmartHost: '127.0.0.1'
  smtpRequiredTls: false
---
apiVersion: monitoring.rancher.io/v1beta1
kind: Notifier
metadata:
  name: notifier-slack
slackConfig:
  slackApiUrl: <secret>ho
---
apiVersion: monitoring.rancher.io/v1beta1
kind: Notifier
metadata:
  name: notifier-pagerduty
pagerdutyConfig:
  # The URL to send API requests to
  pagerdutyUrl: zion.pagerduty.com

```

#### Recipient


``` yaml
apiVersion: apiextensions.k8s.io/v1beta1
kind: CustomResourceDefinition
metadata:
  name: recipients.monitoring.rancher.io
spec:
  group: monitoring.rancher.io
  version: v1beta1
  scope: Namespaced
  names:
    plural: recipients
    singular: recipient
    kind: Recipient

---
apiVersion: monitoring.rancher.io/v1beta1
kind: Recipient
metadata:
  name: receiver123

emailRecipient:
  address: test@rancher.com
slackRecipient:
  channel: #test
pagerdutyRecipient:
  serviceKey: <secret>


```

#### Alert:

```yaml
apiVersion: apiextensions.k8s.io/v1beta1
kind: CustomResourceDefinition
metadata:
  name: alerts.monitoring.rancher.io
spec:
  group: monitoring.rancher.io
  version: v1beta1
  scope: Namespaced
  names:
    plural: alerts
    singular: alert
    kind: Alert
---

apiVersion: monitoring.rancher.io/v1beta1
kind: Alert
metadata:
  name: uuid

description: asd
severity: critical
targetType: pod/node/deployment/statefulSet/daemonSet/replicationController/replicaSet
targetId: 1s1
nodeRule: Ready/DiskPressure/MemoryPressure/OutOfDisk
recipientID: testabc
````

### Alert rule

#### node
use conditions in status:    
1. when Ready is False    
2. when DiskPressure is True   
3. when MemoryPressure is True   
4. when OutOfDisk is True   

#### pod
if any container in the pod is not in running state.

#### deployment
condition.Type == "Available" and condition.Status ==  False

#### replicaSet
status.AvailableReplicas is less than spec.replica.

#### replicationController
status.AvailableReplicas is less than spec.replica.

#### daemonSet
status.NumberAvailable is less than status.DesiredNumberScheduled.

#### statefuleSet
status.ReadyReplicas is less than spec.Replicas


### AlertManager Operator
The AlertManager Operator has the following fucntionality:
1. expose GDAPI for UI to invokes
2. transfer the data UI passing to the CRD and store it to k8s
3. make change to configuration of AlertManager based on the data.
4. invoke AlertManager API to get the acive alert.

#### GDAPI
Currently UI can't invoke the k8s API server directly, to complete the prototype, the operator will expose GDAPI for UI to operate the CRD object. 

The version is v5 because the service right now is running on local laptop and for UI to decide wheather the calls should go to cattle or local. All methods for the resources are allowed for testing. Some will be removed in the future, for example, only get/list/update is allowed for notifier resource.

The following API are provided:
```
//framework route
	r.Methods(http.MethodGet).Path("/").Handler(versionsHandler)
	r.Methods(http.MethodGet).Path("/v5").Handler(versionHandler)
	r.Methods(http.MethodGet).Path("/v5/apiversions").Handler(versionsHandler)
	r.Methods(http.MethodGet).Path("/v5/schemas").Handler(api.SchemasHandler(schemas))
	r.Methods(http.MethodGet).Path("/v5/schemas/{id}").Handler(api.SchemaHandler(schemas))

	//notifier route
	r.Methods(http.MethodGet).Path("/v5/notifiers").Handler(f(schemas, s.notifiersList))
	r.Methods(http.MethodGet).Path("/v5/notifier").Handler(f(schemas, s.notifiersList))
	r.Methods(http.MethodPost).Path("/v5/notifiers").Handler(f(schemas, s.createNotifier))
	r.Methods(http.MethodPost).Path("/v5/notifier").Handler(f(schemas, s.createNotifier))
	r.Methods(http.MethodGet).Path("/v5/notifiers/{id}").Handler(f(schemas, s.getNotifier))
	r.Methods(http.MethodDelete).Path("/v5/notifiers/{id}").Handler(f(schemas, s.deleteNotifier))
	r.Methods(http.MethodPut).Path("/v5/notifiers/{id}").Handler(f(schemas, s.updateNotifier))

	//recipient route
	r.Methods(http.MethodGet).Path("/v5/recipient").Handler(f(schemas, s.recipientsList))
	r.Methods(http.MethodGet).Path("/v5/recipients").Handler(f(schemas, s.recipientsList))
	r.Methods(http.MethodPost).Path("/v5/recipients").Handler(f(schemas, s.createRecipient))
	r.Methods(http.MethodPost).Path("/v5/recipient").Handler(f(schemas, s.createRecipient))
	r.Methods(http.MethodGet).Path("/v5/recipients/{id}").Handler(f(schemas, s.getRecipient))
	r.Methods(http.MethodDelete).Path("/v5/recipients/{id}").Handler(f(schemas, s.deleteRecipient))
	r.Methods(http.MethodPut).Path("/v5/recipients/{id}").Handler(f(schemas, s.updateRecipient))

	//alert route
	r.Methods(http.MethodGet).Path("/v5/alert").Handler(f(schemas, s.alertsList))
	r.Methods(http.MethodGet).Path("/v5/alerts").Handler(f(schemas, s.alertsList))
	r.Methods(http.MethodPost).Path("/v5/alert").Handler(f(schemas, s.createAlert))
	r.Methods(http.MethodPost).Path("/v5/alerts").Handler(f(schemas, s.createAlert))
	r.Methods(http.MethodGet).Path("/v5/alerts/{id}").Handler(f(schemas, s.getAlert))
	r.Methods(http.MethodDelete).Path("/v5/alerts/{id}").Handler(f(schemas, s.deleteAlert))
	r.Methods(http.MethodPut).Path("/v5/alerts/{id}").Handler(f(schemas, s.updateAlert))
```

#### AlertManager configuration
Under following cases the configuration of AlertManager will be changed:
1. if a new recipient is created. A new receiver block will be added to the configuration.
2. if the notifier is updated, operator will update all the receivers belongs to the same namespace as the notifier. Because the notifier is per namespace, the global config can't be set, every receiver has to contain the notifier info.
3. if an alert is added/updated/deleted, a route will be crearted/updated/deleted from the configuration.

the genrated configuration
```yaml
global:
 # The default SMTP From header field.
  smtp_from: zion@rancher.com
  # The default SMTP smarthost used for sending emails.
  smtp_smarthost: 192.112.121.1
  # SMTP authentication information.
  smtp_auth_username: zion
  smtp_auth_password: abc2123
  smtp_auth_secret: xxxx
  smtp_auth_identity: zion
  # The default SMTP TLS requirement.
  smtp_require_tls: true 

  # The API URL to use for Slack notifications.
  slack_api_url: xxxx

  pagerduty_url: https://events.pagerduty.com/generic/2010-04-15/create_event.json
  
route:
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 3h
  
  routes:
    # fist level matches env
    - match: 
        env: default
      routes:
        # second level matches alert item
        - match: 
            alert_id: 12hjdsd
          receiver: r1
        - match:
            alert_id: 123asdf
          receiver: r2
    - match: 
        env: app1
      routes:
        - match:
            alert_id: 12hjd1d
          receiver:  r3
# A list of notification receivers.
receivers:
  - name: r3
    email_config:
      - send_resolved: false 
        to: zion@rancher.com
  - name: r2
    slack_configs:
      - channel: '#alerts'       
  - name: r1
    pagerduty_configs:
      - service_key: 'key123'      

```

#### Active Alert API
Operator will invokes API of AlertManager when alert get/list is called to check if the state of the alert is active. the API to call is *http://192.168.99.100:31285/api/v1/alerts\?filter\=\{environment\=default\}*



### Prometheus Operator
The Prometheus Operator has not yet been implemented. The original desigin is:
1. Provider GDAPI for UI to operate the endpoint CRD.
2. watch rancher metadata, find out the ip and port for the endppint and make change to configuration.
3. watch Alert CRD, if there is custom alert rules add it to the configuration.

