# Data Structures

## Bids and Asks
- coin `string`
- userId `string`
- owner `string`
- price `double`
- volume `double`
- lat `float`
- lng `float`
- isBid `boolean`
- isAccepted `boolean`
- timestamp `timestamp`
- location `object`
- offers `array of ids`
- reputation `float`

## Offers
- volume `double`
- userId `string`
- owner `string`
- username `string`
- bid `boolean`
- timestamp `timestamp`
- coin `string`
- id `string`
- postId `string`
- status `string`

## Transaction
- sellerId `string`
- sellerUsername `string`
- buyerId `string`
- buyerUsername `string`
- id `string`
- coin `string`
- volume `double`
- price `string`
- contactInfo `string`
- postId `string`
- bid `boolean`

## User
- username `string`
- password `hashed string`
- id `string`
- created `timestamp`
- completedTransactions `int`
- cancelledTransactions `int`
- subscription `object`

## Remote - used to track multiple login attempts
- ip `string`
- attempts `int`
- nextTry `Date`

# Database
The production database is a AWS-hosted MongoDB instance being managed through [mLab](https://mlab.com).
```
mongodb://<dbuser>:<dbpassword>@ds341797-a0.mlab.com:41797,ds341797-a1.mlab.com:41797/blockparty-prod?replicaSet=rs-ds341797
```
The development database is a MongoDB instance managed by mLabs.
```
mongodb://<dbuser>:<dbpassword>(@ds033133.mlab.com:33133/cash-for-crypto-db
```