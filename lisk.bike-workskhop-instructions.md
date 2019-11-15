# Login to the VPS  
* ssh to lisk@vpsxx.addbrainz.org (X = 01,02,03, etc.)
* user / password -> ask
* psql password (insert in index.js) -> ask



# Navigate to the test script folder  

`cd lisk.bike/app/imports/api/lisk-blockchain/tests`  

# create an account 
* Goal: create a new user account on the lisk blockchain and fund it using a faucet transaction
* You can track the transaction using the lisk explorer
* The account info (passphrase, address) is saved in a file on the VPS

`node create-account.test.js <yourname>`
* if you leave out the name, the address of the account is used as name

open the lisk explorer on your VPS by navigating to <VPS url>:6040 and find the transaction named in the output. Look at the transaction data.

# what is new?

You created an **account** using a **passphrase**. Then you created a **custom transaction** with the **address** and **public key** from your account. Next you **signed** the transaction with the **private key** from your account. The transaction was sent to the **blockchain** using the **APIClient**. Finally you looked up the transaction on the blockchain using **lisk-explorer**.

Now use the nano editor on the VPS to explore the source code:

`nano create-account.test.js` 

For now, leave the faucet transaction alone, we will look at that later on.























