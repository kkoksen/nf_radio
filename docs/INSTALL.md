# Installing nf_radio

> In development. Not on sale yet, and features may change before release.

## Before you start

- A FiveM server (FXServer) for GTA V
- OneSync
- [pma-voice](https://github.com/AvarianKnight/pma-voice)
- [ox_lib](https://github.com/overextended/ox_lib)
- Radio items in ox_inventory, qb-inventory, qs-inventory, core_inventory or your own check

Start every required resource **before** `nf_radio` in `server.cfg`.

## Steps

1. Download your copy after purchase and unzip it.
2. Put the `nf_radio` folder into your server's `resources` folder. Do not rename it.
3. Add `nf_radio_6000` and `nf_radio_8000` to your inventory.
4. Add it to `server.cfg`, after its requirements:

   ```cfg
   ensure nf_radio
   ```
5. Adjust `config.lua` if needed, restart the server and reconnect.

## If something does not work

- Check the server console for errors while the resource starts.
- Press **F8** in game and look for red lines.
- Make sure the folder name is exactly `nf_radio` and the requirements are running.

[Back to the overview](../README.md)
