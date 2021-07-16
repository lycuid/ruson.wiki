### SYNOPSIS
```txt
ruson [OPTIONS]... [FILE]
```
`FILE` argument is optional and can be empty (gets replaced with _standard input_).
### OPTIONS
**`-q <query>`, `--query[=query]`**

Text for extracting desired _**json**_ subtree.
_**query**_ text can be any valid javascript syntax of object property accessors or array indexing.
_**query**_ text should refer to the root json tree as `data`.

**`-f <format>`, `--format[=format]`**

Output print format for processed _json_ tree. Valid formats: _raw_, _pretty_, _table_ (default: **raw**).

### EXAMPLES
Accessing value from array, using index position.
```sh
echo '[1, 2, 3, 4, 5]' | ruson --query 'data[3]'
# output: 4
```
Accessing value from object, using dot notation.
```sh
echo '{ "list": ["a", "b"] }' | ruson --query 'data.list'
# output: ["a", "b"]
```
Accessing value from object, using bracket notation.
```sh
echo '{ "nest1": { "nest2": "a" } }' | ruson --query 'data["nest1"].nest2'
# output: "a"
```

Processing json text from a `file.json`.
```json
{
    "users": [
        {
            "name": "joe",
            "age": 26,
        },
        {
            "name": "joe",
            "age": 26,
        }
    ]
}
```
```sh
ruson --query='data.users[0]["name"]' file.json
# output: "joe"
```

#### Other examples
Download/Read latest `xkcd` comic
```sh
# Download
curl https://xkcd.com/info.0.json | ruson -q "data.img" | xargs wget
# Read
curl https://xkcd.com/info.0.json | ruson -q "data.img" | xargs feh
```
Pokemon attack names.
```sh
curl https://pokeapi.co/api/v2/pokemon/pikachu | ruson -q "data.moves[0].move.name"
```
