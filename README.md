# Zigbee2MQTT Helm Chart

Deploys [Zigbee2MQTT](https://www.zigbee2mqtt.io) with a Zigbee coordinator on the network.

```sh
helm repo add zigbee2mqtt https://tonylea.github.io/helm-chart-zigbee2mqtt
helm install zigbee2mqtt zigbee2mqtt/zigbee2mqtt --values my-values.yaml
```

## Values

| Value | Default |
| --- | --- |
| `image.tag` | `2.14.4` |
| `mqtt.server` | required, such as `mqtt://broker:1883` |
| `mqtt.existingSecret` | required |
| `zigbee.existingSecret` | required |
| `zigbee.channel` | `11` |
| `coordinator.address` | required, such as `tcp://192.0.2.10:6638` |
| `coordinator.adapter` | required, such as `zstack` or `ember` |
| `homeAssistant.discovery` | `false` |
| `availability` | `false` |
| `persistence.size` | `100Mi` |
| `persistence.storageClass` | the cluster default |
| `httpRoute.enabled` | `false` |
| `httpRoute.parentRefs` | `[]` |
| `httpRoute.hostnames` | `[]` |
| `resources` | `{}` |
| `podAnnotations` | `{}` |
| `nodeSelector` | `{}` |

## Secrets

| Secret | Key | Value |
| --- | --- | --- |
| `mqtt.existingSecret` | `username` | text |
| | `password` | text |
| `zigbee.existingSecret` | `networkKey` | JSON array of 16 numbers, 0 to 255 |
| | `panId` | number, 1 to 65534 |
| | `extPanId` | JSON array of 8 numbers, 0 to 255 |

Restart the pod after changing a Secret.
Changing a `zigbee.existingSecret` value means pairing every device again.
