## Running the node

Check [README](https://github.com/idena-network/idena-go/blob/master/README.md#running-idena-go) for running Idena node with a custom config.

When you run node for the first time `datadir` folder is created at the same path where the node is located. Node generates coinbase address with a private key. Private key is saved it into `datadir/keystore/nodekey` file (non encrypted).  

## Node api key

Node api key is saved in the `datadir/api.key` file. 

## Calling node RPC

We can emulate the node RPC calls with `curl` as following: 

``` 
curl -X POST http://127.0.0.1:9009 \ 
      -d '{ "method": "dna_identity", \
            "params": [null], \
            "id": 1, \
            "key": "092d1be40c...9f62a6b17900" \
          }' \
      -H 'Content-Type: application/json' 
```

<details><summary>See response example</summary>
<p>

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "address": "0xba157a87456dcd353db8f6f1e9648d75d2c35018",
    "profileHash": "",
    "stake": "0",
    "invites": 0,
    "age": 0,
    "state": "Undefined",
    "pubkey": "",
    "requiredFlips": 0,
    "availableFlips": 0,
    "flipKeyWordPairs": null,
    "madeFlips": 0,
    "totalQualifiedFlips": 0,
    "totalShortFlipPoints": 0,
    "flips": null,
    "online": false,
    "generation": 0,
    "code": "0x",
    "invitees": null,
    "penalty": "0",
    "lastValidationFlags": null
  }
}
```
</p>
</details>

**Note:**
1. `id` is randomly selected id for the querry 
2. `key` parameter is the node api key 

You can use http://rpc.idena.io for emulating node API calls.


## Transaction query
