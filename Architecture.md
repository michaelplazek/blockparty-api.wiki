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