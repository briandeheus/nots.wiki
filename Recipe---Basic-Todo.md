# Recipe > Basic Todo

With this recipe, you will be able to perform the following actions:

`todo add "Buy some milk"`

This will create a new task with the description "Buy some milk".

`todo list done`

This will list all items marked as done

`todo list todo`

This will list all items you still have to do

`todo mark done $1`

This will make the item as done, based on the id. For example `todo mark done 1` will mark task with ID 1 as done.

`todo mark todo $1`

This will mark the item as todo, based on the id. For example `todo mark done 1` will mark task with ID 1 as todo.


## Setting up the Resource

Because this is a simple todo list, we only need two fields: a description for the task, and a field to indicate whether the task is done or not.

```
nots create resource --name=todo --plural=todos
nots create field --resource=todo --name=description
nots create field --resource=todo --name=done --default=false
```

## The Application

You can store this file somewhere, and source it your `.bashrc`. Now whenever you open a new bash shell session you will have the above commands available to you.

```bash
#!/usr/bin/env bash

todo() {

  if [[ "$1" = "list" ]]; then

    if [[ "$2" = "done" ]]; then

      nots list todos --done__eq=true --fields=id,description

    elif [[ "$2" = "todo" ]]; then

      nots list todos --done__eq=false --fields=id,description

    else

      nots list todos --fields=id,description

    fi

  elif [[ "$1" = "mark" ]]; then

    if [[ "$2" = "done" ]]; then

      nots update todos --done=true --id__eq="$3"

    elif [[ "$2" = "todo" ]]; then

      nots update todos --done=false --id__eq="$3"

    fi

  elif [[ "$1" = "add" ]]; then

    nots create todo --description="$2"

  fi

}
```