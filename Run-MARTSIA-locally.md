- [Set the environment](#set-the-environment)
- [Initialize the MARTSIA application](#initialize-the-martsia-application)
- [Document ciphering](#document-ciphering)
- [Access to data](#access-to-data)

## Set the environment
After deploying the contract, move to the `MARTSIA-demo/src` folder.
Here, open the .env file with a text editor as follows:
```terminal
edo@docker-container:/MARTSIA-demo/src#:~$ nano .env
```
(The container comes endowed with `nano`, but feel free to install alternative IDEs of your choice).
Below, you can find a default example of which entries the file contains:
```python
# Smart Contract Address
CONTRACT_ADDRESS_MARTSIA="<smart_contract_address>"

# Environment variables
HEADER=64
SERVER_SNI_HOSTNAME="<common_name>"

# Fill in the following names, addresses and keys
AUTHORITY1_NAME="<name1>"
AUTHORITY1_ADDRESS="<address1>"
AUTHORITY1_PRIVATEKEY="<key1>"

AUTHORITY2_NAME="<name2>"
AUTHORITY2_ADDRESS="<address2>"
AUTHORITY2_PRIVATEKEY="<key2>"

AUTHORITY3_NAME="<name3>"
AUTHORITY3_ADDRESS="<address3>"
AUTHORITY3_PRIVATEKEY="<key3>"

AUTHORITY4_NAME="<name4>"
AUTHORITY4_ADDRESS="<address4>"
AUTHORITY4_PRIVATEKEY="<key4>"

CERTIFIER_ADDRESS="<address5>"
CERTIFIER_PRIVATEKEY="<key5>"

# Add addresses and private keys of the actors involved in your run below (change the actor names, if need be)
MANUFACTURER_ADDRESS="<address6>"
MANUFACTURER_PRIVATEKEY="<key6>"

INTERNATIONAL_SUPPLIER_ADDRESS="<address7>"
INTERNATIONAL_SUPPLIER_PRIVATEKEY="<key7>"

NATIONAL_CUSTOMS_ADDRESS="<address8>"
NATIONAL_CUSTOMS_PRIVATEKEY="<key8>"

INTERNATIONAL_CUSTOMS_ADDRESS="<address9>"
INTERNATIONAL_CUSTOMS_PRIVATEKEY="<key9>"

INTERNATIONAL_CARRIER_ADDRESS="<address10>"
INTERNATIONAL_CARRIER_PRIVATEKEY="<key10>"
```
Here we have the association between private keys and addresses to the core components of MARTSIA and its actors (please find more information about their functionalities on the [MARTSIA conference paper](https://arxiv.org/abs/2303.17977) and on the [MARTSIA extended paper](https://arxiv.org/abs/2308.03791)). 
**Notice** that the private keys are _not_ supposed to be stored in a file in-clear in production environments. We do so in this demo for the sake of simplicity.

By default, the file should look like this and should already be ready to run with the right accounts from Ganache. The only difference should be the parameter "CONTRACT_ADDRESS_MARTSIA". If you chose another "Common Name" during the generation of the SSL Certificates for the server, you need to change also the "SERVER_SNI_HOSTNAME" parameter.
```python
# Smart Contract Address
CONTRACT_ADDRESS_MARTSIA="0x3D163a2e9AbD5142FB118C44204e9556d1a61C19"

# Environment variables
HEADER=64
SERVER_SNI_HOSTNAME="DI-Sapienza"

# Names, addresses and keys
AUTHORITY1_NAME="AUTH1"
AUTHORITY1_ADDRESS="0x990B35b0946844c93A5cCdB2Cf2E1bCCE775b973"
AUTHORITY1_PRIVATEKEY="0x82edae5058787369345860519751063348d9e2f096c4900c41d4953b3158d024"

AUTHORITY2_NAME="AUTH2"
AUTHORITY2_ADDRESS="0xf7a75671d5c56e470Ef40306A0ca1E8dECd7FbF7"
AUTHORITY2_PRIVATEKEY="0x0a59677ac470f0ca51722be4515f195a20cc72d4ec31fa456956cd3b46da763f"

AUTHORITY3_NAME="AUTH3"
AUTHORITY3_ADDRESS="0x76Dd4d87d2147a076B065342D7610Fe3A55Cd248"
AUTHORITY3_PRIVATEKEY="0xf3ab959c7e4d6803eb9783349f52e89c17546f3d9fae5d054d141bce728540ef"

AUTHORITY4_NAME="AUTH4"
AUTHORITY4_ADDRESS="0x3ca857e3e6C6d7F68944C6FE7EBa6fE28D5ba1aa"
AUTHORITY4_PRIVATEKEY="0x266e685c4d12ba5549553f1c33ac41f524104ed002c9b99dcf62bcc582d120e8"

CERTIFIER_ADDRESS="0x4f21892f99a0bEC105A6c130c7B0D5613C117A11"
CERTIFIER_PRIVATEKEY="0x0118552def9b0b3b1963d644bf7dd57456f9ae9597c227de2e1d3ba1a3fd2e74"

# Addresses and private keys of the actors involved in your run below (change the actor names, if need be)
MANUFACTURER_ADDRESS="0x7364cc4E7F136a16a7c38DE7205B7A5b18f17258"
MANUFACTURER_PRIVATEKEY="0x2e78ccaac0156ec23652b710c05e3076de558a12addbeb6949817b93c557e857"

INTERNATIONAL_SUPPLIER_ADDRESS="0xa5B6B3729Cf8f377EF6F97d87C49661b36Ed02bB"
INTERNATIONAL_SUPPLIER_PRIVATEKEY="0x4f81120a31e3acb68d87b242dd0076247e83d08d85cc97b1b8c395ffda9bc43d"

NATIONAL_CUSTOMS_ADDRESS="0xb885E5701a3A4714799eE906f4Aa7C297f16D90a"
NATIONAL_CUSTOMS_PRIVATEKEY="0xc0df5489a93d9d82a624a789e70fd00fa2c15b4187102a4494d4a2b65b243531"

INTERNATIONAL_CUSTOMS_ADDRESS="0x0882271d553738aB2b238F7a95fa7Ce0DE171EF5"
INTERNATIONAL_CUSTOMS_PRIVATEKEY="0xb1f87da1bf859936ce7baebc40a8cd309c13eaef22769538510e6ea0a5b64a61"

INTERNATIONAL_CARRIER_ADDRESS="0xaA799c5cF973b4efe8386D4AcEfdAa2BF8e76Ab3"
INTERNATIONAL_CARRIER_PRIVATEKEY="0x79b5e533324a3a7273616c4586959d9fc78723c1036e86ca1a9c3aaaef6953e2"
```
This pre-built addresses and private keys are from the accounts generated within the Ganache workspace from the Mnemonic entered before (addresses are in clear while the associated private keys can be found by clicking on the key icons to the right).

**NOTE** This procedure may require a few copy-paste rounds. Please make sure to put the right values in the right spots!
The constants associated with the actors are all in the form `<ACTOR>_ADDRESS` and `<ACTOR>_PRIVATEKEY`.
If you wish to customize the system, define the actors you wish, and provide for each role a configuration key/value pair as above. Make sure to remember them for the following step.

To conclude, move to the `MARTSIA-demo/sh_files` within your container and run
```terminal
edo@docker-container:/MARTSIA-demo/sh_files#:~$ sh create_db.sh
``` 
to create the auxiliary relational tables we use in this prototypical implementation of our system to store temporary data (yellow pages, seeds, RSA private keys, etc.).

If you ever wish to reset all the auxiliary relational tables to start from scratch you can run the following command:
```terminal
edo@docker-container:/MARTSIA-demo/sh_files#:~$ sh reset_db.sh
```

## Initialize the MARTSIA application
Every time you wish to play with MARTSIA, a terminal with the container instance up and running is necessary.
If the [previously](https://github.com/apwbs/MARTSIA-demo/wiki/Requirements,-installation-and-preliminary-operations) created container is still up and running on your computer, you can skip the following command.
Otherwise, run:
```terminal
edo@ubuntu-home:~$ docker start martsia_ethereum_container && docker attach martsia_ethereum_container
```

In any case, we have something new to do: Start IPFS as follows from within the aforementioned container instance:
```terminal
edo@docker-container:~$ ipfs daemon
```
Let this service instance run on its own. We are not going to meddle with it for a while.

NOTE: You also need to restart Ganache if you closed it. Navigate to the Ganache folder with a new terminal and run:
```terminal
edo@ubuntu-home:~$ ./$GANACHE_FILE
```
where `$GANACHE_FILE` is the AppImage file you [installed](https://github.com/apwbs/MARTSIA-demo/wiki/Requirements,-installation-and-preliminary-operations#set-up-the-smart-contract).

If you encounter a permission error, re-run:
```terminal
edo@ubuntu-home:~$ sudo chmod 666 /var/run/docker.sock
```

Then, open a _new_ terminal and type
```terminal
edo@ubuntu-home:~$ docker exec -it martsia_ethereum_container bash
```

To initialize MARTSIA using the `roles.json` file in the `MARTSIA-demo/json_files` folder, run 
the following commands from the `MARTSIA-demo/sh_files` folder. \
1. 
Store on chain the public key of the readers. Let us begin, e.g., with the manufacturer:
```terminal
edo@docker-container:/MARTSIA-demo/sh_files#:~$ sh certification_readers.sh --reader MANUFACTURER
```
Then, run this command for all the remaining actors (in this case: MANUFACTURER, SUPPLIER1 and SUPPLIER2):
```terminal
edo@docker-container:/MARTSIA-demo/sh_files#:~$ sh certification_readers.sh --reader SUPPLIER1 && \
    sh certification_readers.sh --reader SUPPLIER2
```
 \
2. Store all the necessary metadata about readers, including their attributes and blockchain account addresses. You can find the following set of default values in `MARTSIA-demo/json_files/roles.json`:
```json
{
    "MANUFACTURER": "MANUFACTURER@AUTH1",
    "SUPPLIER1": ["SUPPLIER@AUTH2", "ELECTRONICS@AUTH3"],
    "SUPPLIER2": ["SUPPLIER@AUTH2", "MECHANICS@AUTH4"]
}
```

Assuming your prompt is still located in `MARTSIA-demo/sh_files`, type the following line from within the container instance:
```terminal
edo@docker-container:/MARTSIA-demo/sh_files#:~$ sh certification.sh --input ../json_files/roles.json
```
Should you have defined a custom metadata file (say, `$CUSTOM_FILE`), give this command to the terminal:
```terminal
edo@docker-container:/MARTSIA-demo/sh_files#:~$ sh certification.sh --input $CUSTOM_FILE
``` 
The registration of the actors’ metadata triggers the start of a new process instance. You should read among the output lines something like the following:
```
process instance id: 14925635490112570688
```
The process instance identifier will be added to the `MARTSIA-demo/src/.env` file.

## Authorities initialization
To initialize the authorities, open four different containers (in this example there are four authorities, so you need four containers. If you have `n`
authorities, you need `n` different authorities) with 
```terminal
edo@ubuntu-home:~$ docker exec -it martsia_ethereum_container bash
```
In each container run one different authority. In this example, `AUTH1` is authority number 1, and so on. So, run
```terminal
edo@docker-container:/MARTSIA-demo/sh_files#:~$ sh authority.sh --authority $AUTHORITY_NUMBER
```
where `$AUTHORITY_NUMBER` is 1,2,3 or 4. So, for this example run these commands in the four different containers:
```terminal
edo@docker-container:/MARTSIA-demo/sh_files#:~$ sh authority.sh --authority 1
```
```terminal
edo@docker-container:/MARTSIA-demo/sh_files#:~$ sh authority.sh --authority 2
```
```terminal
edo@docker-container:/MARTSIA-demo/sh_files#:~$ sh authority.sh --authority 3
```
```terminal
edo@docker-container:/MARTSIA-demo/sh_files#:~$ sh authority.sh --authority 4
```
At the end of this operation, all the authorities are initialized. HINT: do not close these 4 containers (one for each authority)
because they will be used in the following. If you close them, you have to re-open them again. 

## Document ciphering
The text documents or binary files to be encrypted must be saved into a folder (from now on, `$PATH_TO_INPUTFILES_FOLDER`). In this example, we use the `MARTSIA-demo/input_files` folder, where two example items are preloaded (`Import_Declaration.pdf` and
`Transport_Document.pdf`).

A set of default policies to access the items is saved in the `MARTSIA-demo/json_files/policies.json` file:
```json
{
    "Import_Declaration.pdf": "(MANUFACTURER@AUTH1 or (SUPPLIER@AUTH2 and ELECTRONICS@AUTH3))",
    "Transport_Document.pdf": "(MANUFACTURER@AUTH1 or (SUPPLIER@AUTH2 and MECHANICS@AUTH4))"
}

```
You can write your own policies, but they must be in a `.json` format, structured like the lines above (one policy per filename, which we assume to be unique). More details about the syntax can be found in the [demo paper](https://arxiv.org/abs/2405.04152). We shall refer to the policy file as `$POLICIES_FILE`.
To retrieve the necessary public parameters for the encryption phase, run the following command from within `MARTSIA-demo/sh_files`: 
```terminal
edo@docker-container:/MARTSIA-demo/sh_files#:~$ sh data_owner.sh --generate_parameters
``` 
Then, to encrypt the files, run:
```terminal
edo@docker-container:/MARTSIA-demo/sh_files#:~$ sh data_owner.sh --cipher --sender_name $SENDER_NAME --input $PATH_TO_INPUTFILES_FOLDER --policies $POLICIES_FILE
``` 
For example, we make the MANUFACTURER actor request the encryption of all files in `../input_files/` with the `../json_files/policies.json` policies with the following command: 
```terminal
edo@docker-container:/MARTSIA-demo/sh_files#:~$ sh data_owner.sh --cipher --sender_name MANUFACTURER --input ../input_files/ --policies ../json_files/policies.json
```
In the terminal where the MANUFACTURER is running you can see the id's associated to every file (in the MARTSIA context, _slices_), along with the message id, the IPFS hash and the transaction hash. For example:
```
slice id Import_Declaration.pdf: 14467403824444572538
slice id Transport_Document.pdf: 9289114955632667673
message id: 14119729172311550706
ipfs hash: QmcMeqcw57DLEuSTyXz2f8oXC1TcjqrKqKrYPENVogfrxK
tx_hash: 0x9c0f934c3f5fa576fea5bb3dd161159b4b5225c49cc05fa362adbf802819596a
```
Keep somewhere the IPFS hash to continue with the next step! We will call it `$IPFS_HASH` (in this example, `QmSiz7U4gMEWJmZLa9AiBooPi1YzZnAX5sdNMsRCASQCUZ`). Do the same with the message ID (henceforth, `$MESSAGE_ID`) and one of the slice IDs (henceforth, `$SLICE_ID)`.

### Access to data
This phase is divided into to parts. The first part is where a reader asks the authorities the part of the final decryption key (partial decryption key) that 
that particular authority can generate. The second part is where the reader mergers all the partial keys to generate the final decryption key and with that key 
accesses the documents.

#### Decryption key request
To request a partial decryption key to all the authorities, each server for each authority must be up. So, in every opened container for each authority (you should have left them opened after the authority initialization), run:
```terminal
edo@docker-container:/MARTSIA-demo/sh_files#:~$ sh server_authority.sh --authority 1
```
```terminal
edo@docker-container:/MARTSIA-demo/sh_files#:~$ sh server_authority.sh --authority 2
```
```terminal
edo@docker-container:/MARTSIA-demo/sh_files#:~$ sh server_authority.sh --authority 3
```
```terminal
edo@docker-container:/MARTSIA-demo/sh_files#:~$ sh server_authority.sh --authority 4
```
You should see the authority server up and running, listening for partial decryption keys requests like this:
```
[STARTING] server is starting...
[LISTENING] Server is listening on 192.168.1.21
```
Open the `.env` file and add a new constant called SERVER_ADDRESS where you put the IP address (in this example: 192.168.1.21).
```terminal
edo@docker-container:/MARTSIA-demo/src#:~$ nano .env
```
The result should be similar to this partial `.env` file
```python
# Environment variables
HEADER=64
SERVER_SNI_HOSTNAME="DI-Sapienza"
SERVER_ADDRESS="192.168.1.21"
```
To request for a partial decryption key to each authority, first the reader has to perform a handshake. To do this, run:
```terminal
edo@docker-container:/MARTSIA-demo/sh_files#:~$ sh client.sh --num_authorities $AUTHORITIES_NUMBER --requester_name $REQUESTER_NAME --handshake
```
In this example, the command is:
```terminal
edo@docker-container:/MARTSIA-demo/sh_files#:~$ sh client.sh --num_authorities 4 --requester_name SUPPLIER1 --handshake
```
Then, the requester can ask for a partial decryption key with:
```terminal
edo@docker-container:/MARTSIA-demo/sh_files#:~$ sh client.sh --num_authorities 4 --requester_name SUPPLIER1 --generate_key
```
At this point all the authorities have generated a partial decryption key for the reader who asked for them and the reader is ready to access the encrypted data.

#### Access document
If you want to see the encrypted document stored on IPFS, run the following command from within a terminal that has an open container:
```terminal
edo@docker-container:~$ ipfs cat $IPFS_HASH
```
For example: `ipfs cat QmSvV9R2FcfkAahinyegnTStdjPuzGCteRsN6iXigtdYDa`.

It is absolutely incomprehensible, isn't it? To read the decrypted data, open a new terminal with 
```terminal
edo@ubuntu-home:~$ docker exec -it martsia_ethereum_container bash
```
Move to `MARTSIA-demo/` and create a folder that is going to contain the output files. For this example, run
```terminal
edo@docker-container:/MARTSIA-demo/#:~$ mkdir output_files
```

Then, from the sh folder, run
```terminal
edo@docker-container:/MARTSIA-demo/sh_files#:~$ sh reader.sh --generate_parameters
```
to retrieve the public parameters needed. 
Then, run 
```terminal
edo@docker-container:/MARTSIA-demo/sh_files#:~$ sh reader.sh --access --message_id $MESSAGE_ID --slice_id $SLICE_ID --reader_name $READER_NAME --output_folder $PATH_TO_OUTPUT_FOLDER
```
where `$MESSAGE_ID` and `$SLICE_ID` are the identifiers of the message and the item you wish to inspect, respectively, and `$READER_NAME` is the name of the reader who is performing the action.

For example: 
```terminal
edo@docker-container:/MARTSIA-demo/sh_files#:~$ sh reader.sh --access --message_id 16344054654678738147 --slice_id 11467767808635505589 --reader_name SUPPLIER1 --output_folder ../output_files/
```
If the policy allows it, you will see the requested item in clear in the output folder you specified.

That’s it. Have fun!