# Rancher Alert API spec

## Notifier

### Schema
notifier:    
```
{
    "actions": {},
    "baseType": "schema",
    "collectionActions": {
        "test": {
            "input": "notifier"
        }
    },
    "collectionFilters": {
        "creatorId": {
            "modifiers": [
                "eq",
                "ne",
                "in",
                "notin"
            ]
        },
        "description": {
            "modifiers": [
                "eq",
                "ne",
                "in",
                "notin"
            ]
        },
        "displayName": {
            "modifiers": [
                "eq",
                "ne",
                "in",
                "notin"
            ]
        },
        "namespaceId": {
            "modifiers": [
                "eq",
                "ne",
                "in",
                "notin"
            ]
        },
        "uuid": {
            "modifiers": [
                "eq",
                "ne",
                "in",
                "notin"
            ]
        }
    },
    "collectionMethods": [
        "POST",
        "GET"
    ],
    "id": "notifier",
    "links": {
        "collection": "http://127.0.0.1:8888/v1/alerting.cattle.io/notifiers",
        "self": "http://127.0.0.1:8888/v1/alerting.cattle.io/schemas/notifier"
    },
    "pluralName": "notifiers",
    "resourceFields": {
        "annotations": {
            "create": true,
            "nullable": true,
            "type": "map[string]",
            "update": true
        },
        "created": {
            "create": false,
            "nullable": true,
            "type": "date",
            "update": false
        },
        "creatorId": {
            "create": false,
            "type": "reference[user]",
            "update": false
        },
        "description": {
            "create": true,
            "nullable": true,
            "type": "string",
            "update": true
        },
        "displayName": {
            "create": true,
            "nullable": true,
            "type": "string",
            "update": true
        },
        "emailConfig": {
            "create": true,
            "nullable": true,
            "type": "emailConfig",
            "update": true
        },
        "labels": {
            "create": true,
            "nullable": true,
            "type": "map[string]",
            "update": true
        },
        "name": {
            "create": true,
            "nullable": true,
            "type": "dnsLabel",
            "update": false
        },
        "namespaceId": {
            "create": true,
            "nullable": true,
            "required": true,
            "type": "reference[namespace]",
            "update": false
        },
        "ownerReferences": {
            "create": false,
            "nullable": true,
            "type": "array[ownerReference]",
            "update": false
        },
        "pagerdutyConfig": {
            "create": true,
            "nullable": true,
            "type": "pagerdutyConfig",
            "update": true
        },
        "removed": {
            "create": false,
            "nullable": true,
            "type": "date",
            "update": false
        },
        "slackConfig": {
            "create": true,
            "nullable": true,
            "type": "slackConfig",
            "update": true
        },
        "uuid": {
            "create": false,
            "nullable": true,
            "type": "string",
            "update": false
        },
        "webhookConfig": {
            "create": true,
            "nullable": true,
            "type": "webhookConfig",
            "update": true
        }
    },
    "resourceMethods": [
        "PUT",
        "DELETE"
    ],
    "type": "schema",
    "version": {
        "group": "alerting.cattle.io",
        "path": "/v1/alerting.cattle.io",
        "subContext": {
            "clusters": true
        },
        "version": "v1"
    }
}
```

emailConfig:    
```
{
    "actions": {},
    "baseType": "schema",
    "id": "emailConfig",
    "links": {
        "self": "http://127.0.0.1:8888/v1/alerting.cattle.io/schemas/emailConfig"
    },
    "pluralName": "emailConfigs",
    "resourceFields": {
        "receiver": {
            "create": true,
            "nullable": true,
            "type": "string",
            "update": true
        },
        "requireTLS": {
            "create": true,
            "nullable": true,
            "type": "boolean",
            "update": true
        },
        "smtpHost": {
            "create": true,
            "nullable": true,
            "type": "string",
            "update": true
        },
        "smtpPassword": {
            "create": true,
            "nullable": true,
            "type": "string",
            "update": true
        },
        "smtpPort": {
            "create": true,
            "nullable": true,
            "type": "string",
            "update": true
        },
        "smtpUsername": {
            "create": true,
            "nullable": true,
            "type": "string",
            "update": true
        }
    },
    "type": "schema",
    "version": {
        "group": "alerting.cattle.io",
        "path": "/v1/alerting.cattle.io",
        "subContext": {
            "clusters": true
        },
        "version": "v1"
    }
}

```

pagerdutyConfig:
```
{
    "actions": {},
    "baseType": "schema",
    "id": "pagerdutyConfig",
    "links": {
        "self": "http://127.0.0.1:8888/v1/alerting.cattle.io/schemas/pagerdutyConfig"
    },
    "pluralName": "pagerdutyConfigs",
    "resourceFields": {
        "serviceKey": {
            "create": true,
            "nullable": true,
            "type": "string",
            "update": true
        }
    },
    "type": "schema",
    "version": {
        "group": "alerting.cattle.io",
        "path": "/v1/alerting.cattle.io",
        "subContext": {
            "clusters": true
        },
        "version": "v1"
    }
}

```

slackConfig:    
```
{
    "actions": {},
    "baseType": "schema",
    "id": "slackConfig",
    "links": {
        "self": "http://127.0.0.1:8888/v1/alerting.cattle.io/schemas/slackConfig"
    },
    "pluralName": "slackConfigs",
    "resourceFields": {
        "channel": {
            "create": true,
            "nullable": true,
            "type": "string",
            "update": true
        },
        "webhookURL": {
            "create": true,
            "nullable": true,
            "type": "string",
            "update": true
        }
    },
    "type": "schema",
    "version": {
        "group": "alerting.cattle.io",
        "path": "/v1/alerting.cattle.io",
        "subContext": {
            "clusters": true
        },
        "version": "v1"
    }
}

```

webhookConfig:
```
{
    "actions": {},
    "baseType": "schema",
    "id": "webhookConfig",
    "links": {
        "self": "http://127.0.0.1:8888/v1/alerting.cattle.io/schemas/webhookConfig"
    },
    "pluralName": "webhookConfigs",
    "resourceFields": {
        "url": {
            "create": true,
            "nullable": true,
            "type": "string",
            "update": true
        }
    },
    "type": "schema",
    "version": {
        "group": "alerting.cattle.io",
        "path": "/v1/alerting.cattle.io",
        "subContext": {
            "clusters": true
        },
        "version": "v1"
    }
}

```


### Example
 
```
{
    "actions": {
        "test": "http://127.0.0.1:8888/v1/alerting.cattle.io/notifiers?action=test"
    },
    "createTypes": {
        "notifier": "http://127.0.0.1:8888/v1/alerting.cattle.io/notifiers"
    },
    "data": [
        {
            "actions": {},
            "annotations": {},
            "baseType": "notifier",
            "created": "2018-01-23T22:33:59Z",
            "createdTS": 1516746839000,
            "creatorId": "",
            "description": "test notifier23",
            "displayName": "webhook1",
            "emailConfig": null,
            "id": "default:notifier-l2gl5",
            "links": {
                "alerts": "http://127.0.0.1:8888/v1/alerting.cattle.io/alerts?notifierId=default%3Adefault%3Adefault%3Anotifier-l2gl5",
                "remove": "http://127.0.0.1:8888/v1/alerting.cattle.io/notifiers/default:default:default:notifier-l2gl5",
                "self": "http://127.0.0.1:8888/v1/alerting.cattle.io/notifiers/default:default:default:notifier-l2gl5",
                "update": "http://127.0.0.1:8888/v1/alerting.cattle.io/notifiers/default:default:default:notifier-l2gl5"
            },
            "name": "notifier-l2gl5",
            "namespaceId": "default",
            "pagerdutyConfig": null,
            "removed": null,
            "slackConfig": null,
            "type": "notifier",
            "uuid": "8114392b-008d-11e8-b712-0800276107d8",
            "webhookConfig": {
                "type": "/v1/alerting.cattle.io/schemas/webhookConfig",
                "url": "abc.com"
            }
        }
    ],
    "filters": {
        "creatorId": null,
        "description": null,
        "displayName": null,
        "namespaceId": null,
        "uuid": null
    },
    "links": {
        "self": "http://127.0.0.1:8888/v1/alerting.cattle.io/notifier"
    },
    "pagination": {
        "limit": 1000
    },
    "resourceType": "notifier",
    "sort": {
        "links": {
            "description": "http://127.0.0.1:8888/v1/alerting.cattle.io/notifier?sort=description",
            "displayName": "http://127.0.0.1:8888/v1/alerting.cattle.io/notifier?sort=displayName",
            "uuid": "http://127.0.0.1:8888/v1/alerting.cattle.io/notifier?sort=uuid"
        },
        "order": "asc",
        "reverse": "http://127.0.0.1:8888/v1/alerting.cattle.io/notifier?order=desc"
    },
    "type": "collection"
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

### Schema
```
{
    "actions": {},
    "baseType": "schema",
    "collectionFilters": {
        "creatorId": {
            "modifiers": [
                "eq",
                "ne",
                "in",
                "notin"
            ]
        },
        "description": {
            "modifiers": [
                "eq",
                "ne",
                "in",
                "notin"
            ]
        },
        "displayName": {
            "modifiers": [
                "eq",
                "ne",
                "in",
                "notin"
            ]
        },
        "initialWait": {
            "modifiers": [
                "eq",
                "ne",
                "in",
                "notin"
            ]
        },
        "namespaceId": {
            "modifiers": [
                "eq",
                "ne",
                "in",
                "notin"
            ]
        },
        "notifierId": {
            "modifiers": [
                "eq",
                "ne",
                "in",
                "notin"
            ]
        },
        "repeatInterval": {
            "modifiers": [
                "eq",
                "ne",
                "in",
                "notin"
            ]
        },
        "severity": {
            "modifiers": [
                "eq",
                "ne",
                "in",
                "notin"
            ]
        },
        "startedAt": {
            "modifiers": [
                "eq",
                "ne",
                "in",
                "notin"
            ]
        },
        "state": {
            "modifiers": [
                "eq",
                "ne",
                "in",
                "notin"
            ]
        },
        "targetID": {
            "modifiers": [
                "eq",
                "ne",
                "in",
                "notin"
            ]
        },
        "targetType": {
            "modifiers": [
                "eq",
                "ne",
                "in",
                "notin"
            ]
        },
        "uuid": {
            "modifiers": [
                "eq",
                "ne",
                "in",
                "notin"
            ]
        }
    },
    "collectionMethods": [
        "GET",
        "POST"
    ],
    "id": "alert",
    "links": {
        "collection": "http://127.0.0.1:8888/v1/alerting.cattle.io/alerts",
        "self": "http://127.0.0.1:8888/v1/alerting.cattle.io/schemas/alert"
    },
    "pluralName": "alerts",
    "resourceActions": {
        "activate": {},
        "deactivate": {},
        "mute": {},
        "unmute": {}
    },
    "resourceFields": {
        "annotations": {
            "create": true,
            "nullable": true,
            "type": "map[string]",
            "update": true
        },
        "created": {
            "create": false,
            "nullable": true,
            "type": "date",
            "update": false
        },
        "creatorId": {
            "create": false,
            "type": "reference[user]",
            "update": false
        },
        "description": {
            "create": true,
            "nullable": true,
            "type": "string",
            "update": true
        },
        "displayName": {
            "create": true,
            "nullable": true,
            "type": "string",
            "update": true
        },
        "initialWait": {
            "create": true,
            "nullable": true,
            "type": "string",
            "update": true
        },
        "labels": {
            "create": true,
            "nullable": true,
            "type": "map[string]",
            "update": true
        },
        "name": {
            "create": true,
            "nullable": true,
            "type": "dnsLabel",
            "update": false
        },
        "namespaceId": {
            "create": true,
            "nullable": true,
            "required": true,
            "type": "reference[namespace]",
            "update": false
        },
        "nodeRule": {
            "create": true,
            "nullable": true,
            "type": "nodeRule",
            "update": true
        },
        "notifierId": {
            "create": true,
            "type": "reference[notifier]",
            "update": true
        },
        "ownerReferences": {
            "create": false,
            "nullable": true,
            "type": "array[ownerReference]",
            "update": false
        },
        "podRule": {
            "create": true,
            "nullable": true,
            "type": "podRule",
            "update": true
        },
        "removed": {
            "create": false,
            "nullable": true,
            "type": "date",
            "update": false
        },
        "repeatInterval": {
            "create": true,
            "nullable": true,
            "type": "string",
            "update": true
        },
        "severity": {
            "create": true,
            "options": [
                "info",
                "critical",
                "warning"
            ],
            "type": "enum",
            "update": true
        },
        "startedAt": {
            "create": false,
            "nullable": true,
            "type": "string",
            "update": false
        },
        "state": {
            "create": false,
            "nullable": true,
            "type": "string",
            "update": false
        },
        "targetID": {
            "create": true,
            "nullable": true,
            "type": "string",
            "update": true
        },
        "targetSelector": {
            "create": true,
            "nullable": true,
            "type": "map[string]",
            "update": true
        },
        "targetType": {
            "create": true,
            "options": [
                "node",
                "pod",
                "workload"
            ],
            "type": "enum",
            "update": true
        },
        "uuid": {
            "create": false,
            "nullable": true,
            "type": "string",
            "update": false
        },
        "workloadRule": {
            "create": true,
            "nullable": true,
            "type": "workloadRule",
            "update": true
        }
    },
    "resourceMethods": [
        "GET",
        "PUT",
        "DELETE"
    ],
    "type": "schema",
    "version": {
        "group": "alerting.cattle.io",
        "path": "/v1/alerting.cattle.io",
        "subContext": {
            "clusters": true
        },
        "version": "v1"
    }
}

```


### Example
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

### Rule

#### Pods 
1. restart times in 5 mins
2. running or not
3. scheduled or not

#### Workload
1. actually replicas/desired replicas
2. available replicas/desired replicas

#### Nodes(from heapster/cadvisor, or build our own daemonset)
1. %Disk
2. %Mem
3. %CPU
4. Ready/Up/Down

#### System services
1. dns
2. etcd
3. controller manager
4. scheduler
5. network
