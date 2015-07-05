Raffle commands:

Command|Level|Description|Examples
-------|-----|-----------|--------
`!raffle open`|Mod|Starts a new raffle. Takes three parameters: the ticket price, the maximum amount of tickets viewers can buy, and the amount of winners to select (optional, defaults to 1)|`!raffle open 10 50` (10 florins/ticket, max. 50 tickets/user), `!raffle open 20 10 5` (20 florins/ticket, max. 10 tickets/user, 5 winners)
`!raffle close`|Mod|Picks winners at random and ends the raffle.
`!raffle stop`|Mod|Stops the raffle and refunds florins.
`!ticket`|Anyone|Enter a raffle. Takes one parameter: the amount of tickets to buy.|`!ticket 7`
`!tickets`|Anyone|Same as above, typo protection alias kind of deal.|See `!ticket`