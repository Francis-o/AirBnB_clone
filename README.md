# AirBnB clone: the console

This is the first part of the ALX AirBnB clone project, a full web application built step by step. This stage is the back end: a command interpreter that creates, shows, updates and deletes the application's objects and saves them to a JSON file. Later stages add HTML/CSS templating, database storage, an API and a front end.

## Data models

`BaseModel`, `User`, `State`, `City`, `Amenity`, `Place` and `Review`, stored through a `FileStorage` engine that serialises objects to JSON.

## Starting the console

Interactive mode:

```
$ ./console.py
(hbnb) create User
<new object id>
(hbnb) quit
$
```

Non-interactive mode, by piping a command in:

```
$ echo "help" | ./console.py
```

## Commands

| Command | Example | What it does |
|---|---|---|
| `create` | `create User` | Creates a new object, saves it and prints its id |
| `show` | `show User <id>` | Prints an object |
| `all` | `all` or `all User` | Prints all objects, or all of one class |
| `update` | `update User <id> first_name "Betty"` | Sets or changes an attribute |
| `destroy` | `destroy User <id>` | Deletes an object |
| `count` | `count User` | Counts objects of a class |
| `help` | `help create` | Shows help for a command |
| `quit` / `EOF` | `quit` | Exits the console |

## Tests

```bash
python3 -m unittest discover tests
```

## Authors

See [AUTHORS](AUTHORS).
