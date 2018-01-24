# Rancher Alert API spec

## Notifier

### 

* Email
```
{
   "displayName":"EmailNotififer",
   "description":"This is a email notifier",
   "emailConfig":{
      "smtpHost":"192.168.1.121",
      "smtpPort":"465",
      "smtpUsername":"admin",
      "smtpPassword":"admin",
      "receiver":"admin@test.com",
      "requireTLS":true
   }
}
```

* Slack
```
{
   "displayName":"SlackNotififer",
   "description":"This is a slack notifier",
   "slackConfig":{
      "webhookURL":"slack.com/xxx"
      "channel": "#test"
   }
}
```

* Pagerduty
```
{
   "displayName":"PagerdutyNotififer",
   "description":"This is a pagerduty notifier",
   "pagerdutyConfig":{
      "serviceKey":"xxxxx"
   }
}
```

* Webhook
```
{
   "displayName":"WebhookNotififer",
   "description":"This is a webhook notifier",
   "webhookConfig":{
      "url":"xxxxx"
   }
}
```

### 

* List all notifiers   
GET /v3/clusters/cluster-id/alerting/v1/notifiers

* Get notifier  
GET /v3/clusters/cluster-id/alerting/v1/notifiers/{id}

* Create a new notifier     
POST /v3/clusters/cluster-id/alerting/v1/notifiers

* Test a new notifier     
POST /v3/clusters/cluster-id/alerting/v1/notifiers?action=test

* Delete a notifier    
DELETE /v3/clusters/cluster-id/alerting/v1/notifiers/{id}





## Alert


### 
```
{
    "actions": {},
    "createTypes": {
        "alert": "http://127.0.0.1:8888/v1/alerting.cattle.io/alerts"
    },
    "data": [
        {
            "actions": {
                "activate": "http://127.0.0.1:8888/v1/alerting.cattle.io/alerts/default:default:alert-7vpkz?action=activate",
                "deactivate": "http://127.0.0.1:8888/v1/alerting.cattle.io/alerts/default:default:alert-7vpkz?action=deactivate",
                "mute": "http://127.0.0.1:8888/v1/alerting.cattle.io/alerts/default:default:alert-7vpkz?action=mute",
                "unmute": "http://127.0.0.1:8888/v1/alerting.cattle.io/alerts/default:default:alert-7vpkz?action=unmute"
            },
            "annotations": {},
            "baseType": "alert",
            "created": "2018-01-23T22:54:26Z",
            "createdTS": 1516748066000,
            "creatorId": "",
            "description": "alert desc",
            "displayName": "alert1",
            "id": "default:default:alert-7vpkz",
            "initialWait": "5m",
            "links": {
                "remove": "http://127.0.0.1:8888/v1/alerting.cattle.io/alerts/default:default:alert-7vpkz",
                "self": "http://127.0.0.1:8888/v1/alerting.cattle.io/alerts/default:default:alert-7vpkz",
                "update": "http://127.0.0.1:8888/v1/alerting.cattle.io/alerts/default:default:alert-7vpkz"
            },
            "name": "alert-7vpkz",
            "namespaceId": "default",
            "nodeRule": null,
            "notifierId": "default:notifier-l2gl5",
            "podRule": {
                "type": "/v1/alerting.cattle.io/schemas/podRule",
                "unhealthy": true
            },
            "removed": null,
            "repeatInterval": "1h",
            "severity": "info",
            "state": "active",
            "targetID": "abc",
            "targetSelector": {
                "a": "b"
            },
            "targetType": "pod",
            "type": "alert",
            "uuid": "5c86003d-0090-11e8-b712-0800276107d8",
            "workloadRule": null
        }
    ],
    "filters": {
        "creatorId": null,
        "description": null,
        "displayName": null,
        "initialWait": null,
        "namespaceId": null,
        "notifierId": null,
        "repeatInterval": null,
        "severity": null,
        "startedAt": null,
        "state": null,
        "targetID": null,
        "targetType": null,
        "uuid": null
    },
    "links": {
        "self": "http://127.0.0.1:8888/v1/alerting.cattle.io/alert"
    },
    "pagination": {
        "limit": 1000
    },
    "resourceType": "alert",
    "sort": {
        "links": {
            "description": "http://127.0.0.1:8888/v1/alerting.cattle.io/alert?sort=description",
            "displayName": "http://127.0.0.1:8888/v1/alerting.cattle.io/alert?sort=displayName",
            "initialWait": "http://127.0.0.1:8888/v1/alerting.cattle.io/alert?sort=initialWait",
            "repeatInterval": "http://127.0.0.1:8888/v1/alerting.cattle.io/alert?sort=repeatInterval",
            "severity": "http://127.0.0.1:8888/v1/alerting.cattle.io/alert?sort=severity",
            "startedAt": "http://127.0.0.1:8888/v1/alerting.cattle.io/alert?sort=startedAt",
            "state": "http://127.0.0.1:8888/v1/alerting.cattle.io/alert?sort=state",
            "targetID": "http://127.0.0.1:8888/v1/alerting.cattle.io/alert?sort=targetID",
            "targetType": "http://127.0.0.1:8888/v1/alerting.cattle.io/alert?sort=targetType",
            "uuid": "http://127.0.0.1:8888/v1/alerting.cattle.io/alert?sort=uuid"
        },
        "order": "asc",
        "reverse": "http://127.0.0.1:8888/v1/alerting.cattle.io/alert?order=desc"
    },
    "type": "collection"
}


```

###

* List all alerts   
GET /v3/clusters/cluster-id/alerting/v1/alerts

* Get alert  
GET /v3/clusters/cluster-id/alerting/v1/alerts/{id}

* Create a new alert     
POST /v3/clusters/cluster-id/alerting/v1/alerts

* Delete an alert   
DELETE /v3/clusters/cluster-id/alerting/v1/alerts/{id}

* Deactivate an alert    
POST /v3/clusters/cluster-id/alerting/v1/alerts/{id}?action=deactivate

* Activate an alert    
POST /v3/clusters/cluster-id/alerting/v1/alerts/{id}?action=activate

* Mute an alert    
POST /v3/clusters/cluster-id/alerting/v1/alerts/{id}?action=mute

* Unmute an alert    
POST /v3/clusters/cluster-id/alerting/v1/alerts/{id}?action=unmute
