To integrate a feed into your smart contract, all you need to do is add a request to the Registry contract with some amount of native tokens as a bounty and submit the address of the contract containing your `onDVRequestFilled` callback. A keeper will publish your data, and call the `onDVRequestFilled` function in exchange for your bounty. Some important things to remember: 
* Make sure your bounty is high enough to be profitable for the keepers. Take into consideration the price of the data feed you want to use (if there is a fee) as well any network fees. 
* Ensure the `onDVRequestFilled` function reverts if `msg.sender` is not the registry contract.
See the solidity example below
* A limited amount of gas will be sent to callback functions. Ensure you're not making extraneous computationally expensive actions in the callback or it may never be called.

```
pragma solidity 0.8.7;

interface IDVRegistry {
    struct Request {
        // URL/IPFS hash
        string input;
        // The address of the oracle you want to use
        address oracle;
        // The address that creates/cancels the request
        address requestor;
        // The address of the contract that will be called with the resulting data. Must implement `onDVRequestFilled`
        address callback;
        // The amount of bounty in native coins to incentivise keepers to fill your request
        uint256 bounty;
        // When your request becomes active
        uint256 timestamp;
        // When your request is no longer active
        uint256 expires;
        // Whether your request is active or not
        bool active;
    }
    function newRequest(string memory input, address oracle, uint256 bounty, address requestor) external payable;
}

contract Integration {
    address registry;
    constructor(address _registry){
        registry = _registry;
    }
    function requestData(address oracle, string memory input, uint256 bounty) public payable {
        IDVRegistry(registry).newRequest{value: msg.value}(input, oracle, bounty, address(this));
    }
    /** Returns the original request and the resulting data string */
    function onDVRequestFilled(bytes memory data) public returns (string memory){
        require(msg.sender == registry);
        (/*IDVRegistry.Request memory request*/, string memory result) = abi.decode(data, (IDVRegistry.Request, string));           
        return result;
    }
}
```

## Near scaffold

The same applies for Near however, there is currently no Keeper support so requests are filled by the data provider. 

```
// Find all our documentation at https://docs.near.org
import { NearBindgen, near, call, view, initialize, validateAccountId, bytes, assert, LookupMap } from 'near-sdk-js';
import { blockTimestamp, predecessorAccountId, signerAccountId } from 'near-sdk-js/lib/api';
import { AccountId } from "near-sdk-js/lib/types";


@NearBindgen({ requireInit: true })
class Scaffold {
  registry: string;
  requests: Array<string>;
  results: Array<string>;
  items: number;
  constructor() {
    this.registry = "";
    this.requests = new Array();
    this.results = new Array()
    this.items = 0;
  }

  @initialize({})
  init({ _registry }: { _registry: string }) {
    validateAccountId(_registry);
    this.registry = _registry;
  }
  @call({ payableFunction: true})
  requestData({_oracle, _input, _bounty}: {_oracle: string, _input: string, _bounty: string }): void {
    const promise = near.promiseBatchCreate(this.registry);
    near.promiseBatchActionFunctionCall(
      promise,
      "newRequest",
      bytes(JSON.stringify({_input: _input, _oracle: _oracle, _bounty: _bounty, _expiresIn: 86_400_000_000_000, _callback: near.currentAccountId()})),
      near.attachedDeposit(),
      30_000_000_000_000
    );
  }
  @call({})
  onDVRequestFilled({_request, _result}: {_request: string, _result: string}): string {
    assert(predecessorAccountId() == this.registry, "Unauthorized");
    const requests = this.requests.push(_request)
    const results = this.results.push(_result)
    this.items = requests
    near.log("EVENT_JSON:" + JSON.stringify({
      standard: "nep171",
      version: "1.0.0",
      event: "result",
      data: _result,
    }))
    return _request;
  }
  @view({})
  getResults({_i}:{_i: number}): string {
    return JSON.stringify({length: this.items, request: this.requests[_i], result: this.results[_i]})
  }
}
```