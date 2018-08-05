NOD-BOT Commands:

## Bot Commands:

### !upTime: 
Get the length of time the bot has been running (without a crash)

### !rolled X
Reset the rolled out clock to now, marking the entry with the name X

### !lastRolled
Get the number of days since the last pilot was rolled out

## Zkillboard Commands:

### !kills X:
Get the total isk killed this month by corp X

### !ships X Y:
Get a top X ship activity breakdown of corp Y

### !fit Z X:
Get a zkillboard link to the last lossmail of ship Z from corp X

### !stats X:
Get historical fleet size statistics of corp x

### !intel X:
Combined call of kills, ships and stats, for corp X

### key: 
X - corp identifier
    X must be the corp name or corp tag
    X cannot contain contain - character

Y - Item name

Z - Ship name

## Market Commands

### !pc Y:
Price check item Y at Jita

### !fuel:
Get a price breakdown of fuel block prices at Amarr and Jita



## Fuel Commands:

### !addStructure A B:
Adds structure A to the structure list with consumption rate of B

### !udpateStructure A B:
Updates the consumption rate of structure A to value B

### !listStructures:
Get a list of all currently stored structures

### !udpateFuel A C:
Update the amount of fuel C stored in structure A

### !fuelReport:
Get a list of all structures and their expected fueled time remaining

## key:
A - structure identifier

B - structure fuel consumption per day