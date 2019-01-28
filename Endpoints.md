> We use JSON RPC to call API. If you don't know it yet, go to this [link](https://github.com/ethereum/wiki/wiki/JSON-RPC#json-rpc-api).

## JSON RPC API
#### contract_run
**Headers**

- authorization - In case your function requires

**Parameters**

- Your Contract Address
- Your Method
- Your Params

**Returns**

- Result of your function

_or_
- If you use a function is not viewFuncs, it will return "PROCCESSING" or reason why your function can not apply.

**Example**

```
curl --location --request POST "http://35.247.154.90:8181"
  --header "Content-Type: application/json" 
  --header "authorization: `your private key`"
  --data "{
	"jsonrpc":"2.0",
	"method":"contract_run",
	"params":["`your contract address`", "`your function`", `your param`, `your param`],
	"id":1
}"
```

