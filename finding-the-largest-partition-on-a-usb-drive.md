```
local parts=( `lsblk /dev/sda -nbo SIZE` )
local len=${#parts[@]}
local lsize=0
local lindex=0

for (( i=1; i<$len; i++ )); do
  if [ $lsize -lt ${parts[$i]} ]; then
    lsize=${parts[$i]}
    lindex=$i
  fi
done

mount "/dev/sda$lindex" /mnt/usbdrive
```