Terminus commands use a nested structure. The first command word defines a top-level command realm (e.g. `auth` or `sites`). The second word should generally be an action verb:

```
$> terminus sites list
```

As a convenience, the "default" operation for most nested commands should be `list` or `info`, depending on whether there's a plurality of objects being addressed. Where the command realm does not map to an object (e.g. `auth`) this can be ignored.

So it should be expected that:

```
$> terminus site info --site=mysite
```

Would have the same output as:

```
$> terminus site --site=mysite
```

Sometimes commands will have an additional layer of noun, e.g.:

```
$> terminus workflows logs
```

In which case the assumption of the "show me" verb is implied. 