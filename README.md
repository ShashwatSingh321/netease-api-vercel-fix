# Fix: "Please install npm before continuing" on Vercel

## Error
```
> Installing Builder: @vercel/node@2.5.10
Error: Please install `npm` before continuing
```

## Cause
The `vercel.json` file uses an outdated builder version (`@vercel/node@2.5.10`), which no longer works with Vercel's build environment.

## Fix
In `vercel.json`, change the `use` value to a newer version:

```json
"use": "@vercel/node@3.0.17"
```

You can also use just `"@vercel/node"`. Then redeploy.

A full working `vercel.json` is included in this repo.

## Reference
https://github.com/Binaryify/NeteaseCloudMusicApi/issues/1873
