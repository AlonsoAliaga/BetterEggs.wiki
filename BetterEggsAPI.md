# BetterEggsAPI
BetterEggsAPI can be used to make some checks easily.
## `com.alonsoaliaga.bettereggs.api.BetterEggsAPI`
### Available methods
### `List<String> getAvailableEggs()`
+ Get available list of eggs identifiers.
### `ItemStack getEgg(String eggIdentifier)`
+ Get egg with identifier. Returns null if identifier is not valid.
### `ItemStack getEgg(String eggIdentifier, int blocks)`
+ Get egg with identifier and required blocks to hatch. Returns null if identifier is not valid.
### `ItemStack getEgg(String eggIdentifier, int blocks, String texture)`
+ Get egg with identifier, required blocks and custom texture. Returns null if identifier is not valid.
### `ItemStack getEgg(String eggIdentifier, String texture)`
+ Get egg with identifier, default blocks and texture. Returns null if identifier is not valid.
### `List<ItemStack> getEggs(String eggIdentifier, int amount)`
+ Get amount of eggs with identifier. Returns empty list if identifier is not valid.
### `ItemStack getRandomEgg(int blocks)`
+ Get random egg with blocks required. Returns null if there aren't available eggs.
### `ItemStack getRandomEgg(String texture, int blocks)`
+ Get random egg with texture and blocks. Returns null if there aren't available eggs.

### Available events
### `EggHatchEvent`
+ When egg is hatched. Can be when right clicked or it hatchs automatically because of configuration.
### `EggHatchingEvent`
+ When egg is hatching. When player moves and it reduces required blocks for an egg.