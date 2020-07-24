# General Information

Check [README](https://github.com/idena-network/idena-go/blob/master/README.md#running-idena-go) for running Idena node with a custom config.

When you run node for the first time `datadir` folder is created at the same path where the node is located. Node generates coinbase address with a private key. Private key is saved it into `datadir/keystore/nodekey` file (non encrypted).  

## Node api key

Node api key is saved in the `datadir/api.key` file. 

# Calling node API

We can emulate the node API calls with `curl` as following: 

``` 
curl -X POST http://127.0.0.1:9009 \ 
      -d '{ "method": "dna_identity", \
            "params": [null], \
            "id": 1, \
            "key": "123..890" \
          }' \
      -H 'Content-Type: application/json' 
```

<details><summary>See successful response example</summary>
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

## Get transaction

Request body example:

```json
{
  "method": "bcn_transaction",
  "params": [
    "0x64a2c19d34b9454eabc7508274147865bc7d8e839dc83e15714328f7ccb659d5"
  ],
  "id": 2,
  "key": "123..890"
}
```

<details><summary>See successful response example</summary>
<p>

```json
{
  "jsonrpc": "2.0",
  "id": 12,
  "result": {
    "hash": "0x64a2c19d34b9454eabc7508274147865bc7d8e839dc83e15714328f7ccb659d5",
    "type": "send",
    "from": "0xcbb98843270812eece07bfb82d26b4881a33aa91",
    "to": "0x943832afd0c54136eeb4bbda2cfb8579f86f63cc",
    "amount": "242.76",
    "tips": "0",
    "maxFee": "0.0078489448352552",
    "nonce": 95,
    "epoch": 50,
    "payload": "0x",
    "blockHash": "0xca9d59199eda7f3fa88b94cc388d5666f50ea8f9f2560d7a6029cc4b696db1d7",
    "usedFee": "0.004257682339879",
    "timestamp": 1595347883
  }
}
```
</p>
</details>

Method returns `null` if transaction is not indexed by the node:

```json 
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": null
}
```
Node is indexing transactions for the coinbase address and for all created [accounts](#accounts). 

# Accounts

You can create many wallet addresses with the node API. Once the new account is created the newly generated private key is saved into the `datadir/keystore` folder. All transactions for the created addresses are indexed by the node. 

## Add account

Request body example:

```json
{
  "method": "account_create",
  "params": [
    "mypassword"
  ],
  "id": 90,
  "key": "123...890"
}
```
In order to send the coins from the created address account must be unlocked if the password was specified.
You can specify `[null]` for the `"params"` if the account should not be locked with a password.

Successful response example:

```json
{
  "jsonrpc": "2.0",
  "id": 90,
  "result": "0xbd50995b77834aad3247a47d060161561a789535"
}
```
## Get accounts

Request body example:

```json
{
  "method": "account_list",
  "params": [],
  "id": 91,
  "key": "123...890"
}
```

Successful response example:

```json
{
  "jsonrpc": "2.0",
  "id": 91,
  "result": [
    "0xbd50995b77834aad3247a47d060161561a789535"
  ]
}
```







## Unlock accounts

Request body example:

```json
{
  "method": "account_unlock",
  "params": [
    "0xbd50995b77834aad3247a47d060161561a789535",
    "mypassword",
    null
  ],
  "id": 92,
  "key": "123...890"
}
```

Successful response example:

```json
{
  "jsonrpc": "2.0",
  "id": 92,
  "result": null
}
```

Failed response example:
```json
{
  "jsonrpc": "2.0",
  "id": 92,
  "error": {
    "code": -32000,
    "message": "could not decrypt key with given passphrase"
  }
}
```



