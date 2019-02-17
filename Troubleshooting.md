# Troubleshooting

To determine what attributes and members a certain dfVFS object provides. Start an interactive Python shell, e.g.

```
python
```

And e.g. to determine the attributes and members of TSKFileEntry run:

```
from dfvfs.vfs import tsk_file_entry
help(tsk_file_entry.TSKFileEntry)
```

## Path specifications

`Factory.NewPathSpec` in path_spec/factory.py returns:

```
ValueError: Unused keyword arguments.
```

PathSpec does not allow you to pass unused keyword argument. If you get this error that means PathSpec detected one or more unsupported (or unused) keyword arguments. Also see: [Path specifications](https://github.com/log2timeline/dfvfs/wiki/Path-specifications).
