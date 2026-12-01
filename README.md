# Synixe Pictures

Inventory pictures for gear that doesn't have its own, for the Synixe Contractors modpack.

Each addon covers one mod (`gcg`, `gorkas`). Its `Pic*.hpp` files list the classes with the `PICTURE` macro, which points each class at `pictures\<class>.paa` in that addon.

## Development

```bash
hemtt launch           # CBA, ACE and ZEN
hemtt launch gorkas    # adds Gorkas 'n' Gear
```

Other profiles in `.hemtt/project.toml` add Aegis, ADT, SMA and Theseus.
