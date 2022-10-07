To integrate a feed into your smart contract, all you need to do is add a request to the Registry contract with some amount of native tokens as a bounty and submit the address of the contract containing your `onDVRequestFilled` callback. A keeper will publish your data, and call the `onDVRequestFilled` function in exchange for your bounty. Some important things to remember: 
* Make sure your bounty is high enough to be profitable for the keepers. Take into consideration the price of the data feed you want to use (if there is a fee) as well any network fees. 
* Ensure the `onDVRequestFilled` function reverts if `msg.sender` is not the registry contract.
See the solidity example below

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