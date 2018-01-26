This is a scenario that we are all faced with.  How do you handle/receive incoming payments to your full node?

Always have listener running and check it every x number of minutes...
I personally set mine to one minute.  All we are doing is calling the **listtransactions** RPC command and 
looking for the "receive" value in the category attribute that is returned in the JSON block. 
I've also included a Litecoin RPC library as well to illustrate how to add any number of cryptocurrencies to the mix.
Notice that they are both callback functions, keep your code asynchronous, so don't wait for one listTransaction iteration to complete and then start the next.  Start them all at once!  When a transaction is found as in` **if(trans.category == 'receive')**`, then `**transaction.add(trans.txid, '[crypto]', () => { })**` is called.

[app.js]
------------------------------------------------------------------
    app.db.transactions.updateAll(() => {
      setInterval(() => { 
        app.db.transactions.updateAll(() => {
        })
      }, 60000) // 60.000 = 1 min

[models/transactions.js]
-----------------------------------------------------------------
	transaction.updateAll = (cb) => {
		app.crypto.litecoin.cmd([{
			method: 'listtransactions',
			params: ['*']
		}], (err, tx_recs) => {
			tx_recs.forEach(trans => {
				if(trans.category == 'receive')
					transaction.add(trans.txid, 'ltc', () => {
					})
			})
		})
		Promise.resolve(app.crypto.bitcoin_cash.listTransactions()).then(tx_recs => {
			tx_recs.forEach(trans => {
				if(trans.category == 'receive')
					transaction.add(trans.txid, 'bch', () => {
					})
			})
		})
		return cb()
	}


**transaction.add function**
-------------------------------------------------