# Global points: 
There is a lot of repetitive code through the different kinds of NFT, which could be reduced and limit the storage cost of the SC & deployment cost of the NFT. It also makes it harder to understand it easily.
Also, as there are no interfaces used, no helper function or libraries, no getter/setter while making storage interaction, the code is difficult to read.

There might be some storage costs not paid by the users. When a new storage entry is created during a call, it's the SC paying for it. In your case, it should be minimal.

# whitelist.ts

## add_to_whitelist(): 
Anyone can add an address to the whitelist and can choose if the whitelist is payable or not 
``` typescript
const is_payable = args
    .nextBool()
    .expect('is_payable argument is missing or invalid');
  if (is_payable) {
    assert(
      Context.transferredCoins() >= ADDMISSION_COST * 1000000000,
      `You need at least ${ADDMISSION_COST} Mas to be added to the list`,
    );
  }
```

## remove_from_whitelist():
	It’s expensive to recreate a new list and it might cause some issues if too many addresses are whitelisted.
	It would be cheaper to remove the address directly from the previous list than to recreate a new list.
``` typescript
// Create a new list excluding the address_account
  let updated_list: string[] = [];
  for (let i = 0; i < current_list.length; i++) {
    if (current_list[i] != address_account) {
      updated_list.push(current_list[i]);
    }
  }
  ```

# Regular_NFT.ts

## burn():
	An owner of a collection can burn any NFT he wants, which can be a bit risky and would need to be indicated or if it can be disabled. Not having an owner address would cause the mint fees/ nft fees to be burned/lost and the owner cannot be changed after the initialization of the sc. 

``` typescript
export function burn(binaryArgs: StaticArray<u8>): void {
  onlyOwner();
  const args = new Args(binaryArgs);
  const tokenId = args
    .nextU256()
    .expect('tokenId argument is missing or invalid');
  _update('', tokenId, '');
  generateEvent(
    `CFX202_${Context.caller().toString()}_${Context.callee().toString()}_${tokenId.toString()}`,
  );
}

```


# Regular_NFT_internal.ts

## _constructor()
	Having the admin address hardcoded can be problematic if this one is compromised or lost. It would be better to store it in another sc & use an ownership mechanism where the address can be changed. Maybe by a multisig.
``` typescript
Storage.set(
    ADMIN_KEY,
    stringToBytes('AU1y5m2VWnYbpNdUsRsf3Eem5Xq5jHFjJ7KEV37SscvpSXLhKmt8'),
  );
```

# Fractional-NFT-internals.ts / Fractional-NFT.ts

I didn’t find any issue with the fractions part. I’ll look at it again just in case.


# Evolvable-NFT-internals.ts & Evolvable-NFT.ts
I'm not sure I understood the all logic but I didn’t see any flaws.
I saw that you fixed the issue of the non-guaranteed execution of the ASC by adding an exported `upgrade()` & `executeScheduleUpgrade()` functions which can relaunch the ASC. You also adapted the `maxGas` in `sendMessage()` to each call


# marketplace-contract.ts

## marketFee is 0 or it will cause an issue: 
L1127
``` typescript
  // Transfer the sell price minus the marketplace fee to the seller
  transferCoins(new Address(seller), price * (1 - marketFee));
  transferCoins(
    new Address(Storage.get(marketplaceOwnerKey)),
    price * marketFee,
  );
```  
`marketFee` is an u64, so a number between 0 & 2^64 -1 so 1 - marketFee will either underflow (give 2^64 -1 - marketFee +1)  or return 1 resulting in no marketFee.
It’s also recommended to use safeMath.
If marketFee is 1, the seller won't receive anything. If it's more the transaction will fail due to the underflow, else marketFee will be 0 and the marketplaceOwner won't receive any fees. 
same L1329; L1617; L1902

## Owner privileged
marketplaceOwner can set new NFT bytecode & change fee parameters without any timelock. can be dangerous if the key gets compromised (unless marketplaceOwner is a multisig)

## L389 & L436: 
It should be `addr` instead of `callerAddress` in case the owner of the marketplace is the one calling

## L886 
expirationTime can overflow, would be better to use SafeMath (it doesn’t change much, it just creates an invalid sell offer)

## An SC can't sell NFT
I Don’t know if this is voluntary or not but you are using transferCoins when buying an nft, which means that an SC cannot sell as transferCoins only work when the receiver is an EOA. 
It’s possible to change that by using a function dedicated to that, the standard is to name it `receiveCoins`:
``` typescript
 if (addressIsEOA(to)) {
      transferCoins(to, amountToSend);
    } else {
        call(to, 'receiveCoins', new Args(), amountToSend);
    }
```
However, this opens the door to a reentrancy attack. Thus a safety rentrancyGuard must be added or all storage must be changed before the interaction with any external SC.

## Call before storage modification
In most cases, the storage should always be changed before any action/transfer occurs. I recommend moving the `Storage.del(key);` before the transfer and other external calls. (& all other storage changes, ie `Storage.set` &  `Storage.del`)

## Might need reentrancy guard
If a user listed an NFT collection made from his own SC that contains malicious code, it could also open the door to some reentrancy attack. 

## Gas Opti & vunerability
Would be way safer and cheaper to use Storage.getOf to read the storage value of other sc instead of calling a getter function. It would be safer as there would be fewer external calls.
Few examples:
L851
``` typescript
  // Read the mint price of the NFT collection
  let collection_mint_price_res: StaticArray<u8> = call(
    new Address(nft_addr),
    'mintPrice',
    new Args(),
    0,
  );
```
Could be:
``` typescript
  // Read the mint price of the NFT collection
  let collection_mint_price_res: StaticArray<u8> = Storage.getOf(new Address(nft_addr), MINT_PRICE)
```
L1038 & in plenty others calls
``` typescript
  // verify that the callee is the NFT's owner
  let owner_res: StaticArray<u8> = call(
    new Address(nft_collection_addr),
    'ownerOf',
    new Args().add(nft_token_id),
    0,
  );
```
Could be:
``` typescript
  // verify that the callee is the NFT's owner
  let owner_res: StaticArray<u8> = Storage.getOf(
    new Address(nft_collection_addr), OWNER_KEY_PREFIX.concat(u256ToBytes(nft_token_id))
  )
```

## Opti
There is no need to store the bytecode in the Storage as it is already contained in the build a few lines before. Unless you want it to be upgradable. 
In this case, the optimization still works, but you would need to make the whole marketplace sc upgradable so you can upgrade the NFT wasm
``` typescript
  // Load the NFT contract bytecodes from files
  let upg_nft_contract_code: StaticArray<u8> = fileToByteArray(
    'build/Evolvable-NFT.wasm',
  );
  let reg_nft_contract_code: StaticArray<u8> = fileToByteArray(
    'build/Regular-NFT.wasm',
  );
  let frac_nft_contract_code: StaticArray<u8> = fileToByteArray(
    'build/Fractional-NFT.wasm',
  );

  // Store the contract bytecodes and initialize the storage arrays
  Storage.set(upgNftContractCodeKey, upg_nft_contract_code);
  Storage.set(regNftContractCodeKey, reg_nft_contract_code);
  Storage.set(fractionalContractCodeKey, frac_nft_contract_code);
```

## Unused code
Unused key that doesn’t match any other key in the repo: 
``` typescript
export const ownerKey = 'nft_owner_key';
export const userProfileKey = 'userProfile_';
```
and `Contract` is imported but not used

## typo
Small typo Frcational instead of Fractional L363
sotrageLength instead of storageLength L2085

## Gas opti
When creating a new collection:
``` typescript
  // Transfer 1 Mas to the new collection contract and call its constructor
  transferCoins(addr, 1 * ONE_UNIT);
  call(addr, 'constructor', newArgs, 0);
```
Can be replaced by
``` typescript
// Transfer 1 Mas to the new collection contract and call its constructor
  call(addr, 'constructor', newArgs, ONE_UNIT);
```

## Recommendation
It’s not recommended to use U64.parseInt as it’s depreciated but if it works you can keep it. It’s better to store a list of u64 as a staticArray.
It is also recommended to use interfaces & helper functions for code readability (and getter, setter while making storage interactions)

