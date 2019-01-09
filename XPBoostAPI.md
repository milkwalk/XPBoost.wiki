# XPBoostAPI

Add XPBoost as dependency first through maven or directly as jar, then you are able to access `XPBoostAPI`.

## Checking player's boost

`XPBoostAPI.hasBoost(Player player)`

## Getting player's boost

`XPBoostAPI.getBoost(Player player)`

Will return players XPBoost or `null` if player doesn't have any active boost

## Setting new boost

`XPBoostAPI.setPlayerBoost(UUID id, double boost, int duration);`

Will set a boost for a player, if player already has a boost and you are setting boost with the same multiplier, then the lenght of the boost is just being extended.

## Chaning conditions