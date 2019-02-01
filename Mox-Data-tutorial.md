# Mox Data tutorial
## What is Mox Data?
`Mox Data` is a data type that can hold infinity pairs in chain specified by main key. It is created to hold all this pairs in one single data field. It can be easy transformed to and from text so it is really good choice for databases or text-based data fields like in NBT Tag.
### Why it is worth using?
Imagine that you want to save all inventory slots in SQL database or in YAML. It may be problematic because all this slots will need single data field. With MoxData you will need only one data field so it will not be that problematic!

## How to use?
First you have to install **MoxCore** plugin that can be downloaded from [there](https://github.com/GC2Network/MoxCore/releases).  
Usage of `Mox Data` is really easy in practise. Just check it out! 


### Creating `Mox Data` object
You can create Mox Data with main key or without, if it is not nessesary. Main key is created to label mox data's pair chain with unique key, for example player name or player id.  
So let's start with creating new `Mox Data` type:  
```
set {_mox.data} to new mox data with main key "%player%"
#or:
set {_mox.data} to new mox data
```

### Adding `Mox Pair` to `Mox Data`
Now, we can add `Mox Pair` into our new `Mox Data`:  
```
add pair valued "my-text-value" with key "my-key" to {_mox.data}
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
To get values or keys in `Mox Data`, you can do this:
```
set {_values::*} to values of {_mox.data}
set {_keys::*} to keys of {_mox.data}
```
You can also get all `Mox Pairs` from `Mox Data`:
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
