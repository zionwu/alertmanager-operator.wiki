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
   "displayName":"AlertName",
   "description":"This is an alert",
   "severity":"info", // info/warning/critical
   "notifierId":"notifier123",
   "initialWait":"5m",
   "repeatInterval":"1h",
   "targetType":"workload", // workload/node/pod
   "targetID":"wl123",
   "targetSelector":[
      {
         "label":"a",
         "value":"b"
      },
      {
         "label":"c",
         "value":"d"
      }
   ],
   "podRule":{
      "unhealthy":true
   },
   "workloadRule":{
      "unavailablePercentage":30
   },
   "nodeRule":{}, // TBD
   "startedAt":"2018-01-15T23:47:00Z",
   "state":"alerting"  // alerting/active/inactive/muted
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
