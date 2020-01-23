# Welcome to the learn_bash wiki!

### Let's get down on some bash operators!
This is an example of checking to see if two variables are the same. 
If they are the same echo a statement.
```
#!/bin/bash

# Bash comparions
# is equal to
#
echo "Please enter a number between 1 and 3:"
read VALUE1

echo "enter another number"
read VALUE2

if [ "$VALUE1"  -eq "$VALUE2" ] 2>/dev/null; then
  echo "They are the same"
fi

```