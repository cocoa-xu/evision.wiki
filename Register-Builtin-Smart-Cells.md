```elixir
# List all smart cells
smartcells = Evision.SmartCell.available_smartcells()

# register all smart cells
Evision.SmartCell.register_smartcells(smartcells)

# you can also register a subset of these smart cells
# e.g., only register the Model Zoo smart cell
Evision.SmartCell.register_smartcells(Evision.SmartCell.Zoo)
```