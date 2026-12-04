# Zigbee2MQTT Helm Chart

Deploys [Zigbee2MQTT](https://www.zigbee2mqtt.io), which bridges a Zigbee network to an MQTT broker through a coordinator reached over the network, using its official image, [`ghcr.io/koenkk/zigbee2mqtt`](https://github.com/Koenkk/zigbee2mqtt/pkgs/container/zigbee2mqtt).

```sh
helm repo add zigbee2mqtt https://tonylea.github.io/helm-chart-zigbee2mqtt
helm install zigbee2mqtt zigbee2mqtt/zigbee2mqtt --values my-values.yaml
```

```yaml
mqtt:
  server: mqtt://mqtt.example.com:1883
  existingSecret: zigbee2mqtt-mqtt
zigbee:
  existingSecret: zigbee2mqtt-network
coordinator:
  address: tcp://192.0.2.10:6638
  adapter: zstack
```

## Secrets

Both Secrets must exist in the release's namespace.

The MQTT Secret has the keys `username` and `password`:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: zigbee2mqtt-mqtt
stringData:
  username: zigbee2mqtt
  password: example-password
```

The Zigbee network Secret has the keys `networkKey`, `panId` and `extPanId`.
`networkKey` is a JSON array of 16 numbers from 0 to 255, `panId` is a number from 1 to 65534, and `extPanId` is a JSON array of 8 numbers from 0 to 255.
Keep the values for the life of the network: changing them makes every paired device rejoin.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: zigbee2mqtt-network
stringData:
  networkKey: "[11, 201, 37, 142, 5, 98, 250, 73, 16, 189, 64, 3, 227, 118, 90, 45]"
  panId: "6754"
  extPanId: "[221, 17, 34, 51, 68, 85, 102, 119]"
```

Changing a Secret needs a pod restart.

## Values

| Value | Default |
| --- | --- |
| `image.tag` | `2.14.4` |
| `mqtt.server` | none; required |
| `mqtt.existingSecret` | none; required |
| `zigbee.existingSecret` | none; required |
| `zigbee.channel` | `11` |
| `coordinator.address` | none; required |
| `coordinator.adapter` | none; required |
| `homeAssistant.discovery` | `false` |
| `availability` | `false` |
| `persistence.size` | `100Mi` |
| `persistence.storageClass` | empty; the cluster default |
| `httpRoute.enabled` | `false` |
| `httpRoute.parentRefs` | `[]` |
| `httpRoute.hostnames` | `[]` |
| `resources` | `{}` |
