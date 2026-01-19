

# Is-My-Network-Down

A lightweight Bash script that continuously monitors network availability by pinging a target IP address and reports when the host becomes reachable. The script checks the target every 2 seconds.

## How It Works

This script is written in Bash and takes an IP address as input from the user. Once the user enters the target IP address, the script starts monitoring the network status.

* If the target is online, the script prints a success message and stops.
* If the target is offline, the script continues checking every 2 seconds until the target becomes reachable.


## Requirements

* Linux or macOS terminal
* Bash shell
* `ping` command available


## Usage

```bash
bash ismyinternetdown.sh
```

---

## License

This project is licensed under the MIT License.


