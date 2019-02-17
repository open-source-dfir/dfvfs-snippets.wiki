# File entry lister

In this example we create a file entry lister script that can be pointed at a directory or an image file.

## Initial boiler plate

First let's start with the initial boiler plate:

* the shebang
* the encoding of the source file
* a description of what the script is supposed to do
* the main function skeleton

```
#!/usr/bin/python
# -*- coding: utf-8 -*-
"""Script to list file entries."""

from __future__ import print_function
from __future__ import unicode_literals

# TODO: add imports here.
import sys


# TODO: add classes here.


def Main():
  """The main program function.

  Returns:
    bool: True if successful or False if not.
  """
  # TODO: add main program logic here.

  return True


if __name__ == '__main__':
  if not Main():
    sys.exit(1)
  else:
    sys.exit(0)
```

## Argument handling
