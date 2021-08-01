```
#!/bin/bash

while true; do
  echo -n " > "
  read file

  wget "https://www.lexaloffle.com/bbs/cposts/${file:0:2}/${file}.p8.png" -P /roms/pico-8/carts

  if [ $? != 0 ]; then
    wget "https://www.lexaloffle.com/bbs/cposts/${file:0:1}/${file}.p8.png" -P /roms/pico-8/carts
  fi
done
```