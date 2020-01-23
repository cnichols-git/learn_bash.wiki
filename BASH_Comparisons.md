# BASH_Comparisons
```
#!/bin/bash

# get a number between 1 and 4 advanced

echo "enter your username"
read VALUE1
echo "enter your username again"
read VALUE2

if 
[ "$VALUE1" =  "$VALUE2" ] 2>/dev/null; then 
  echo "$the first value is $VALUE1 and second is $VALUE2"
else 
  echo "you have made a mistake"
fi
```

