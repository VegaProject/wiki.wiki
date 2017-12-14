## **Hedge3**: Decentralized Default Swaps

#### CDS contracts built on Ethereum.
  - Minimize counterparty risk
  - Insure virtually anything
  - Trade policies on the open market, or even trade fractions of policies.
  - Transparent pricing
  - On-chain settlement
  - Buy and sell on EtherDelta and other familar decentralized exchanges.

### Example

    Fiat Products
        - USDT
            - Event: 10% discounted spread to index
            - Settlement: Cash (Market recovery)
    
    Fund Products
        - ICNX
            - Event: 20% discounted spread to index
            - Settlement: Cash (Market recovery)

    Expirations
        - Single-name: 2 year

    Payment
        - Protection Buyer
            - semi-annual
        - Protection Seller
            - contingent on event, principle - recovery rate
            
    Fees
        - Contract fees
            - 1% total buyer token supply
            - 1% total seller token supply

## Hedge3 Manual

### Understanding The Token Syntax

The token syntax is important for quickly understanding the basic nature of the contract a token represents. There are five key elements in each CDS contract: (1) the party, this can be either a buyer or seller, (2) the reference entity, this defines the asset that is being referenced, (3) the definition of a credit event, (4) the duration of the contract or expiration date, (5) the spread, a number denominated in basis points (bp), that tells you what net premiums cost as a percentage of the insurance coverage.

Understanding these elements gives you a high level understanding of the type of CDS policy a token represents. To make things easy to view and standard, the following syntax will represent the five elements:

`[Party]-[Reference Entity]-[Credit Event]-[Spread]-[Date]`

Examples:

1.	`[BUYER]-[USDT/TETHER]-[USDT/USDT = 80%($1.00)]-[1000 bps]-[12/31/2020]`

2.	`[SELLER]-[DGX]-[NYMEX:GC/DGX = 100/80]-[100 bps]-[12/31/2025]` 

In example 1, the token represents a policy buyer of a CDS on the price of USDT or Tether. If USDT goes to 80 cents on the $1, a credit event has occured. Premiums cost 10% of the insurance coverage over the life of the contract, which expires December 31st 2020.

In example 2, the token represents a policy seller of a CDS on the price of DGX, DigixDAO's gold backed token. A credit event will have occured if the price of DGX is 80% of a gold index ticker NYMEX:GC. The seller is collecting premiums of 1% to the amount covered in the insurance policy, over the duration of the contract which expires on December 31st 2025.


### Set Up Procedures

#### Simple set up with mock data
1.	Deploy `priceTicker.sol` with the following parameters: `"USDT Tether", "bravenewcoin.com", 100, 20`
2.	Create transaction & send (Ether => $0.02): `update()`
3.	Deploy `Hedge3.sol` with increased gas limit (~300000000000000). 
4.	Create transaction: `changeOracleAddress(address here)`
5.	Create transaction: `defineEtherDeltaAddress(0x8d12a197cb00d4747a1fe03395095ce2a5cc6819)`
6.	Create transaction: `defineProjectWallet(0x627306090abaB3A6e1400e9345bC60c78a8BEf57)`
7.	Create transaction: `createNewSpread("10000000000000000")` 0.01 Eth Premium Payment
8.	Create transaction & send (0.01 Ether): `depositTokensToEtherDelta("10000000000000000", 100)`
9.	Create transaction: `createOrdersOnEtherDelta("10000000000000000", 100)`
10.	Wait until order has been filed.
11.	Create transaction: `withdrawEtherFromEtherDelta("10000000000000000", uint MAX AMOUNT HERE)`

### Buying, Selling, Claims, And Premiums

#### Buying protection

1.	Select a spread. Vega Single-Name CDSs come with 20 spead choices starting from 1 through 99. Each spread is represented as it's own buyer and seller token. One has to choice a spread amount that is both aceptable to the buyer or seller, and has enough volume from other participants to fufill their policy needs.
2.	Get the address of the policy you wish you purchase: *PolicyAddress*
3.	Go to EtherDelta.com/#*PolicyAddress*-ETH
4.	Trade your Ether for the policy.

#### Selling protection

1.	Select a spread. Vega Single-Name CDSs come with 20 spead choices starting from 1 through 99. Each spread is represented as it's own buyer and seller token. One has to choice a spread amount that is both aceptable to the buyer or seller, and has enough volume from other participants to fufill their policy needs.
2.	Get the address of the policy you wish you sell: *PolicyAddress*
3.	Go to EtherDelta.com/#*PolicyAddress*-ETH
4.	Trade your Ether for the policy.buyer


#### Making a claim

1.	Go to the `Hedge3` contract.
2.	Create transaction: `sellBuyerTokens(uint _spread, uint amount)` the `uint _spread` is the spread at which you have ownership of tokens. The `uint amount` is the amount of buyer tokens you wish to make a claim on. After creating this transaction successfully you will have traded in your buyer policy tokens and received your cash settled claim in Ether.


#### Collecting premiums after expirtion (Live premium collection coming soon)

1.	Go to the `Hedge3` contract.
2.	Create transaction: `sellSellerTokens(uint _spread, uint amount)` the `uint _spread	 is the spread at which you have ownership of tokens. The `uint amount` is the amount of seller tokens you wish to collection premiums on. After creating this transaction successfully you will have traded in your seller policy tokens and received your cash settled premiums in Ether. In the event a "credit event" did not occur, you will also receive your prorata share of the principle.

### Mark To Market

#### Checking for a credit event

1.	Go to the 'priceTicker` contract.
2.	Create transaction & send (Ether => $0.02): `update()`
3.	Wait until Oraclize returns new information. 
4.	Go to the 'Hedge3' contract.
5.	Create transaction: `markContractFromPriceTicker()`
6.	Call `creditStatus` to see if it's true or false.


License
----
Vega Software License



