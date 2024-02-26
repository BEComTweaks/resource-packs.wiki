# JSON Syntax
I decided to use JSON instead of plain Text files because it is easier to observe what is going on

Here is an example on how the json will look like:

```json
{
  "topic": "Topic is the name of the category of packs.",
  "packs": [
    {
      "pack_id": "ID of Pack. Basically pack_name without Spaces",
      "pack_name": "Name of Pack. Basically title of pack",
      "pack_description": "Description of pack. Basically an explanation on how the pack works",
      "conflict": ["pack_id of pack with conflict", "Prevents packs that conflict from being chosen"],
      "compatability": ["pack_id of pack with compatability", "Adds compatability of two packs"]
    }
  ]
}
```
The folder structure should hypothetically be like this

`{topic}/{pack_id}/{compatability}`

`{topic}` is the topic from the JSON

`{pack_id}` is the pack_id from the JSON. `{pack_name}` won't be used because it has spaces in it

`{compatability}` is optional as the pack may not have compatability with other packs.

This may not be the same with vanillatweaks as I can't see whether there is compatability with other packs, so I have to infer them.

Compatabilities may differ per pack, so `Y` may conflict with `X`, but `X` may conflict with `Y` and `Z`

That should be how the repository would be arranged.
