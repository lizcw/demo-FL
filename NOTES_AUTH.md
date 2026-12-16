# Notes for Flower Authentication

Reference: [Supernode Authentication](https://github.com/flwrlabs/flower/tree/main/examples/supernode-authentication)

## [SERVER] Flower Config

```shell
flwr config list
```

1. Update the flower config
```yaml
[superlink]
default = "demo-connection"

... other connections can be here

[superlink.demo-connection]
address = "127.0.0.1:8000" # Control API of SuperLink
root-certificates = "<absolute path>/demo-FL/certificates/ca.crt"
```

## Obtain or Generate certificates
- [SERVER] Obtain official certificates for the host domain OR use LetsEncrypt to generate them (Nectar) for the Server certificates.
- [NODE] Generate private-public key pairs for each Node 
```
1. SERVER: 
    - certificates
        ┡━ ca.crt
        ┡━ ca.key
        ┡━ server.key
        └─ server.pem
2. NODE (each):
    - keys
        ┡━ supernode.credentials
        └─ supernode.credentials.pub
```

### Testing
For test purposes, use the script to generate fake certificates.
```bash
python scripts/generate_creds.py
```

## [SERVER] Start server
*Note: default is --fleet-api-address "0.0.0.0:9092" so not required if not different*

```bash
flower-superlink \
    --ssl-ca-certfile certificates/ca.crt \
    --ssl-certfile certificates/server.pem \
    --ssl-keyfile certificates/server.key \
    --enable-supernode-auth \
    --fleet-api-address "0.0.0.0:9092"
```

## [NODE] Register each node
- Register the node's **public** key with the server

```shell
flwr supernode register keys/supernode_credentials.pub demo-connection \
    --name "Hospital A" \
    --location "Brisbane, Australia"

# It will print something like:
# ✅ SuperNode 16019329408659850374 registered successfully.
```

## [SERVER] View registered nodes
```shell
flwr supernode list demo-connection
```

### [NODE] Test datasets
Test datasets can be generated with a script.
```bash
python3 scripts/prepare_dataset.py
```


## [NODE] Connecting SuperNodes

In a new terminal window, start the first long-running Flower client (SuperNode):

```bash
flower-supernode \
    --root-certificates certificates/ca.crt \
    --auth-supernode-private-key keys/supernode_credentials \
    --superlink "127.0.0.1:9092" \
    --node-config 'dataset-path="datasets/cifar10_part_1"' \
    --host "127.0.0.1" \
    --port 9094
```

## Run FL round (test connections)
```bash
flwr run . demo-connection --stream > run.log
```
