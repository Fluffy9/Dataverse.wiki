Since the protocol is new, there aren't any keeper bots yet. Instead we've set up a UI allowing anyone to fill requests manually. This is called the "Keeper's Dashboard".  All you need to do is connect your wallet and keep the webpage open. When a profitable request is available, you'll be able to click the "Execute" button.

This dashboard will likely become obsolete as soon as enough volume flows into the protocol and competition increases. For MEVoors wanting to automate this process, take a look at the `store/index.js` file. 

## Near

Currently, keepers cannot be integrated on Near. Instead, the data provider oracle publishes data on chain directly. This will change as signing utilities on Near mature