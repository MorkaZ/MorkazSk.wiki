# Mox Data tutorial
## What is Mox Data?
`Mox Data` is a data type that can hold infinity pairs in chain specified by main key. It is created to hold all that pairs in one single data field. It can be easy transformed to and from text so it is really good choice for databases or text-based data fields like in NBT Tag.


### Why it is worth using?
Imagine that you want to save all inventory slots in SQL database or in YAML. It may be problematic because all these slots will need single data field. With MoxData you will need only one data field so you will save lots of time and performance!  


## How to use?
First you have to install **MoxCore** plugin that can be downloaded from [there](https://github.com/GC2Network/MoxCore/releases).  
All actual syntaxes can be found on SkUnity or SkriptHub docs.  
Usage of `Mox Data` is simple. Just look! 


<details>
<summary>Creating <b>Mox Data</b> object</summary>

### Creating `Mox Data` object
You can create Mox Data with main key or without, if it is not nessesary. Main key is created to label mox data's pair chain with unique key, for example player name or player id.  

So let's start with creating new `Mox Data` type:  
```
set {_mox.data} to new mox data with main key "%player%"
 # or
set {_mox.data} to new mox data
```
You can also parse special text (that was `Mox Data` before) to `Mox Data` type. Same thing is possible with `Mox Pair`:
```
set {_mox.data} to "MainKey%:%key1%=%value1%.%key2%=%value2" parsed as moxdata
set {_mox.pair} to "key%=%value" parsed as moxpair
```
</details>  


<details>
<summary>Setting/Removing <b>Main Key</b> in <b>Mox Data</b></summary>

You can define main key while creating `Mox Data`, but if you did not do that, you can set `Main Key` in `Mox Data` using this syntax:
```
set main key of {_mox.data} to "PlayerName"
```
To remove `Main Key` from `Mox Data` you have to use syntax used in example below:
```
remove main key from {_mox.data}
```

</details>



<details>
<summary>Adding <b>Mox Pair</b> to <b>Mox Data</b></summary>

### Adding `Mox Pair` to `Mox Data`
Now, we can add `Mox Pair` into our new `Mox Data`:  
```
add pair (mox pair valued "my-text-value" with key "my-key") to {_mox.data}
 # or 
set {_mox.pair} to mox pair valued "my-text-value" with key "my-key"
add pair {_mox.pair} to {_mox.data}
```
We can remove pairs from `Mox Data` using this effect:
```
remove pair with key "my-key" from {_mox.data}
```
We can also remove multiple keys just by doing this:
```
add "my-key1" and "my-key2" to {_keys::*}
remove pairs with keys {_keys::*} from {_mox.data}
```
</details>  

<details>
<summary>Getting <b>Keys</b>, <b>Values</b> and <b>Mox Pairs</b> from <b>Mox Data</b></summary>

To get `Mox Pair` by key from `Mox Data`, you have to use this syntax: 
```
set {_mox.pair} to pair with key "my-key" from {_mox.data}
```
Getting key or value from `Mox Pair` is extremly simple:
```
set {_key} to key of pair {_mox.pair}
set {_value} to value of pair {_mox.pair}
```
To get ALL values or keys of `Mox Data`, you can do this:
```
set {_values::*} to values of {_mox.data}
set {_keys::*} to keys of {_mox.data}
```
You can also get all `Mox Pairs` from `Mox Data` using this syntax:
```
set {_mox.pairs::*} to all pairs of {_mox.data}
```
You are able also to instantly loop values, keys and `Mox Pairs`:
```
loop values of {_mox.data}:
  set {_value} to loop-value
loop keys of {_mox.data}:
  set {_key} to loop-value
loop pairs of {_mox.data}:
  set {_mox.pair} to loop-value
  set {_key} to key of pair {_mox.pair}
  set {_value} value of pair {_mox.pair}
```
</details>


<details>
<summary> <i><b>IMPORTANT</b></i> > <b>Mox Data</b> in variables & Parsing <b>Mox Data</b></summary>

You can transform `Mox Data` object into text just by doing:
```
set {_mox.data.text} to "%{_mox.data}%"
```
If you want to recover `Mox Data` object from text, it is also simple BUT note that values will be now text type and you will have to parse it by self because `Mox Data` is not holding object's class informations!
```
set {_mox.data} to {_mox.data.text} parsed as mox data
```
Also, same problem will happen after server restart if you saved `Mox Data` in variable.  
Values after server restart will be **text type** so **you will have to parse values** at, for example, script load like in example below!
```
on script load:
  loop pairs of {mox.data}:
    set {_key} to key of pair loop-value
    set {_value} to "%value of pair loop-value%" parsed as item
    add pair valued {_value} with key {_key} to {mox.data}
```
</details>

<details>
<summary>Usage example (saving and restoring inventory)</summary>

```
on script load:
    loop {inventory::*}:
        loop pairs of {inventory::%loop-index%}:
            set {_key} to key of pair loop-value-2
            set {_value} to "%value of pair loop-value-2%" parsed as item
            add pair valued {_value} with key {_key} to {inventory::%loop-index-1%}

command /saveinventory:
    trigger:
        delete {inventory::%uuid of player%}
        set {inventory::%uuid of player%} to new mox data with main key "%player%"
        loop 36 times:
            set {_slot} to (loop-number) - 1
            add pair value (1 of slot {_slot} of player's inventory) keyed "slot.%{_slot}%" to {inventory::%uuid of player%}
        clear player's inventory
        send "Inventory saved." to player
        
command /restoreinventory:
    trigger:
        loop 36 times:
            set {_slot} to (loop-number) - 1
            set {_item} to value of pair keyed by "slot.%{_slot}%" from {inventory::%uuid of player%}
            set slot {_slot} of player's inventory to {_item}
        send "Inventory restored" to player
```

</details>