# Moon Example

For now i'm just trying to test how typescript packages can be integrated
in moon within other packages or apps

Note: `packages/bar` can be ignored for a bit, its for later tests


## Checking Errors

Go to `apps/sveltekit` and do `yarn dev` and then open local webpage,
the error will come up, otherwise check in your editor or compile
and it also show up, the error:

```
+page.svelte?id=0:4:7:
      4 │ import "@repo/foo"
        ╵        ~~~~~~~~~~~
```
