Welcome to the Dataverse wiki!

Dataverse is a specialized oracle service to provide off-chain data to your smart contracts. While there are several competitors in the oracle space, Dataverse focuses on connectivity and flexibility over validity of data. This makes it a better choice for building hybrid smart contracts that utilize arbitrary API data than any other protocol. Our solution also utilizes MEV (keepers) in a way that makes it easy and secure on both EVM and non-EVM blockchains

## Use Cases

Any project that requires unique or proprietary data is a good use case for Dataverse. Unlike other oracle providers, there's no need for a lot of money or asking permission to set up a data feed. 

Things Dataverse is particularly suited for include: 

* Metaverse applications,
* GameFi,
* NFTs,
* Sybil resistance,
* KYC, 
* Governance,
* Arbitration

Dataverse is not optimized for price feeds out of the box. While Dataverse can securely publish price data on chain, price feeds require multiple sources and an aggregation strategy to be resistant to manipulation. This could certainly be built on top of the protocol, but is not the core focus of the protocol.

## How it works

There are 3 parties in Dataverse protocol, who work together in a mutually beneficial way. 

### Providers
Providers provide data as a trustworthy source. For a lot of use cases such as in GameFi, the provider will also be the developer consuming the data. Public providers can publish their source code. This can be cross-referenced with the checksum on the application to validate that the source code that is published is the code that is running. 

Anyone can set up a data source to securely provide data for others. Dataverse already has implemented a free "BasicAPI" provider, which returns data from any public JSON API. Providers can also choose to charge fees for access. Setting up a provider involves: 

* Writing an application to fetch the data from an input URL/IPFS hash
* Returning the input URL/IPFS hash, the result, and a timestamp encoded and signed with your unique private key

### Developers
Developers can integrate with the providers they trust. This can mean integrating with only providers who's source code is public. Because the providers sign the data they return, there is no chance of manipulation. As long as the bounty set is higher than the cost of provider fees + network fees your data request will be reliably executed by Keepers 

Anyone can easily implement Dataverse in their smart contracts to request off-chain data. This involves:

* Adding a request to the registry contract with a small bounty.
* Writing a callback function which will consume the data

### Keepers
Keepers will compete to fill data request for profit. This competition means that data will be published as soon as possible. Only signed data is accepted, which eliminates tampering. 

Anyone can set up a keeper bot to earn income from publishing data on-chain. Setting up a keeper involves: 

* Taking into consideration the potential profit (profit = bounty - provider fees - network fees).
* Take into consideration competition from other keepers. 
* When profitable, submit the input URL/IPFS hash to the data provider. Submit it's response to the Dataverse Registry contract in exchange for the bounty
