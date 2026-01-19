#!/bin/bash

echo "Welcome to Is My Network Down"
echo "Please enter the IP address of the network you want to check:"
read target

while true
do
  if ping -q -c 2 "$target" > /dev/null; then
    echo "The target is online."
    break
  else
    echo "$target is currently down."
  fi
  sleep 2
done
