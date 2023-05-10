Feeds provide data to be submitted on-chain. Anyone can set up and register a new feed so be sure to only use ones that: 
* You set up yourself.
* You trust.
* Have verified source code.

# BasicAPI Feed
The BasicAPI Feed is created by Dataverse to enable fetching of any API data. The input URL/IPFS hash should link to JSON data in this format: 

```
{url: "http://yoururl.com", path: ["0", "text"]}
```

The `url` field should be the API you want to fetch. Use the `path` field to return a specific subsection of the data. If your data is inside an array, use the array index in the path field. The resulting response is passed back to your smart contract as a string. Check out the [source code](https://github.com/Fluffy9/Dataverse-Server/)

## Requesting Data

_**The feed can be slow sometimes for whatever reason. If so, refresh the page.**_

Send a `GET` request to the API server endpoint. Additional server endpoints are documented in the Endpoints section. The URL/IPFS hash should be sent as a query parameter named `input`. Refer to the example below:

`GET http://{SERVER}/api?input={URL/IPFS hash}`

## Endpoints
Server 1: [http://bm5b3m3371fph2ju1e0b15ei9k.ingress.bdl.computer//api?input=http://bm5b3m3371fph2ju1e0b15ei9k.ingress.bdl.computer/test](http://bm5b3m3371fph2ju1e0b15ei9k.ingress.bdl.computer/api?input=http://bm5b3m3371fph2ju1e0b15ei9k.ingress.bdl.computer/test) 

Example Input: [http://bm5b3m3371fph2ju1e0b15ei9k.ingress.bdl.computer/test](http://bm5b3m3371fph2ju1e0b15ei9k.ingress.bdl.computer/test)

## Response
The response will be a JSON object with the required `data` field and a `signature` field
```
{"data":"0x000000000000000000000000000000000000000000000000000000000000006000000000000000000000000000000000000000000000000000000000000000c0000000000000000000000000000000000000000000000000000000006347180b000000000000000000000000000000000000000000000000000000000000003b687474703a2f2f68386a6d6e6e3066646c64333962326870316c357630633661382e696e67726573732e616b742e636f6d70757465722f746573740000000000000000000000000000000000000000000000000000000000000000000000000b6874747062696e2e6f7267000000000000000000000000000000000000000000","signature":"0x5889ed90de597032c03d71655f6e67c2945656a4f1e1f1a147784cfbe50fad0f1b41c443cbe3ac60eb6ec072a8afaf21501fdab5b99533e1f96c550c790c3e1c1c"}
```
 

# Building a feed

To build your own feed you simply need to:
1. Choose a private key that your feed will use to sign. Add this key to the Registry contract
2. Set up a server to receive an input URL/IPFS hash
3. ??? (get data based of the input file, or whatever else your feed should do)
4. Return a signed message using the aforementioned private key that includes the input URL/IPFS hash, the resulting data as a string, and a timestamp in seconds. Like so: 
```
        let encoded = ethers.utils.defaultAbiCoder.encode([ "string", "string", "uint256" ], [req.query.input, message, Math.trunc(Date.now()/1000)])
        const signature = await wallet.signMessage(ethers.utils.arrayify(ethers.utils.keccak256(encoded)));
        message = { 
            data: encoded,
            signature: signature
        }
```
Ensure you instruct the consumers of your feed to format their input file in whatever way makes sense for your application. This could be some JSON data or anything else. Similarly, make it known what data you'll return and in what format. Your can write your feed service in any language you want, and use any method of delivery. This may be an API endpoint or a downloadable file. You may even charge for access to the data. Make sure you publish instructions so that keepers know how to utilize your feed. 
 
# Decentralizing your feed
It's also recommended that you make the source code to your feed public and auditable to help build trust. You may also want to use a decentralized compute solution to host the server for your feed. Take a look at the [source code](https://github.com/Fluffy9/Dataverse-Server/) written for our own server for more ideas on this. 