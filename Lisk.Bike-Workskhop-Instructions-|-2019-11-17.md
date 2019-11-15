# Instructions Lisk.Bike Workshop

Welcome to the step-by-step guide to using the Lisk.Bike application with Lisk Alpha SDK. This app showcases the possibilities of Lisk custom transactions in the real world.

Before you can use the Lisk SDK you have to install some packages. In order to give you a flying start, we created a VPS with everything installed. 

NB. Follow the Lisk tutorial [Hello World](https://lisk.io/documentation/lisk-sdk/tutorials/hello-world.html) if you want to install the software on your own pc. You **do not** have to do this for our tutorial. We did the work for you on the VPS.

## 1. Log on to your pre-installed VPS instance  
Use your terminal application to ssh into the VPS.

    ssh lisk@liskX.lisk.bike
    # (X = 01,02,03, etc.)

Ask for the password.

## 2. Take a look at the running blockchain process
Your VPS is a node that runs its own instance of the Lisk.bike blockchain. You can see the new blocks being forged.
  
`pm2 logs blockchain`

## 3. Get familiar with the document structure 
The application is a combination of JavaScript files for the app itself and the custom transactions. You find the custom transaction files here:

    cd ~/lisk-bike/app/imports/api/lisk-blockchain/transactions

To see the custom transaction types, type in `ls` to view all of them.

## 4. Interact with the blockchain with JavaScripts

We created JavaScript files to use the transactions. You find these files in the directory “tests” in the directory “lisk-blockchain”.

    cd ~/lisk-bike/app/imports/api/lisk-blockchain/tests

You start with an empty setup. So follow the instructions to work through the whole flow of the system we created for Lisk.Bike.

### Create wallets

Create three wallets: one for the user that owns the bicycle, one for the bicycle itself and one for the user that will rent the bicycle. The console shows you the created wallet.

The command takes the name of the new account as parameter: This name is used to store your account info in a file on disk, so that you don't have to remember the corresponding public and private keys and blockchain address. 

    node create-account.test.js owner  
    node create-account.test.js bike1
    node create-account.test.js renter

#### What just happened?

- You created an **account** using a **passphrase**.
- Then you created a **custom (faucet) transaction** with the **address** and **public key** from your account.
- Next you **signed** the transaction with the **private key** from your account.
- The transaction was sent to the **blockchain** using the **APIClient**.
- Finally you looked up the transaction on the blockchain using **lisk-explorer**.

### Register your bicycles

Now you can let the world know that you want to share your bicycle: You do this by registering your bicycle account on the blockchain. 

The command takes two parameters: name of the owner account and name of the bicycle account. Use the same names that you used in the previous step.

    node create-bike.test.js owner bike1

The console shows you the characteristics of the bike as registered on the blockchain.

If you want to add multiple bicycles to your fleet, you can register more bike wallets and create additionals bicycles.

#### What just happened?

- You created a **custom transaction** that tagged the bicycle account.
- Next you **signed** the transaction with the **private key** from the bike owner account.
- The transaction was sent to the **blockchain** using the **APIClient**.

### Look at the blockchain

Now you can check the bicycles that are present on the blockchain. Keep in mind that the list shows all the bicycles in the ecosystem, so there can be more than just your own bikes!

    node list-bikes.test.js

If you want to see more details, try 

    node list-bikes.test.js details

This is also a good time to look at the accounts that you are using. Use the command below to check the owner, renter and bike accounts. Look at the account state and the transactions that have been recorded.

    node list-account.test.js owner
    node list-account.test.js bike1
    node list-account.test.js renter

### Rent a bicycle

Now it is time to rent a bicycle: Use the renter account to rent one of the available bicycles. Use can use the list-bikes.test.js script to find one. Look at the rental state at the end of the lines to find available bikes.

    node rent-bike.test.js renter bike1

The console shows you which wallet rented which bike. If you’re already renting a bike or are trying to rent a bike that is already rented, you get an error message.

Now take another look at the accounts that you are using. Can you spot the differences?

    node list-account.test.js owner   
    node list-account.test.js bike1
    node list-account.test.js renter

### Return the bicycle

Lock the rented bicycle using the script below. 

    node return-bike.test.js bike1

The console gives you a message about returning the bike. The payment is automatically made and the remainder of the deposit comes back to the renter’s wallet. Use the list-account.test script to check the transactions.

## 5. Explore the source code of a custom transaction

When you take a closer look into the custom transaction files, you see that they have their own identifier (this is called a TYPE). This helps to find the transactions on the blockchain.

Use the nano editor on the VPS to explore the source code:  

    nano create-bike.js

What is the TYPE of the custom transactions that Lisk.Bike uses?

- create-bike.js :
- faucet.js :
- rent-bike.js :
- return-bike.js :
- update-bike-location.js :

## 6. Find the custom transaction on the blockchain

In the Lisk block explorer, you can investigate the transactions that get written into the blockchain.

a. Find the transactions you did at step 4 in the block explorer. Go on your local machine to explorer.example.com

Another way to explore the blockchain is to use the Lisk API to ask for information.

b. Get a list of the transactions you did at step 4 with the use of the API. Go on your local machine to:

`http://liskxx.lisk.bike/api/transactions`

`http://liskxx.lisk.bike/api/transactions?type=<the TYPE you want to see>`

____

## Navigate to the test script folder  

    cd lisk.bike/app/imports/api/lisk-blockchain/tests

# create an account 
* Goal: create a new user account on the lisk blockchain and fund it using a faucet transaction
* You can track the transaction using the lisk explorer
* The account info (passphrase, address) is saved in a file on the VPS

`node create-account.test.js <yourname>`
* if you leave out the name, the address of the account is used as name

open the lisk explorer on your VPS by navigating to <VPS url>:6040 and find the transaction named in the output. Look at the transaction data.

Now use the nano editor on the VPS to explore the source code:

`nano create-account.test.js` 

For now, leave the faucet transaction alone, we will look at that later on.
