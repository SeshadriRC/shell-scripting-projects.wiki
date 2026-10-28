[Disk Usage Monitoring](https://github.com/SeshadriRC/shell-scripting-projects/wiki/Scripting#disk-usage-monitoring)

# Disk Usage Monitoring

## Objective

Monitor Linux disk usage and print a warning if any filesystem exceeds 80% usage.

## Shell Script

Create a file named `disk_monitor.sh`.

```bash
#!/bin/bash

# Set the disk usage warning threshold to 80%
THRESHOLD=80

# Get filesystem usage and mount points, skipping the header row
df -hP | awk 'NR>1 {print $5, $6}' | while read -r usage mount;
do
    # Remove the percentage symbol (%) to get an integer
    usage=${usage%\%}

    # Display the mount point and its current disk usage
    echo "Mount Point: $mount"
    echo "Disk Usage: ${usage}%"

    # Check whether disk usage has reached or exceeded the threshold
    if [ "$usage" -ge "$THRESHOLD" ]; then
        # Print a warning if disk usage is too high
        echo "WARNING: Disk usage is above the threshold!"
    else
        # Print OK if disk usage is below the threshold
        echo "OK: Disk usage is normal."
    fi

    # Print a separator between filesystem results
    echo "-------------------------"
done
```

## How to Execute

```bash
# Give execute permission to the script
chmod +x disk_monitor.sh

# Run the script
./disk_monitor.sh
```

## Sample Output

```text
Mount Point: /
Disk Usage: 65%
OK: Disk usage is normal.
-------------------------
Mount Point: /var
Disk Usage: 85%
WARNING: Disk usage is above the threshold!
-------------------------
```

*Note: The output is illustrative. Actual mount points and usage depend on your server.*

## How It Works

| Command | Purpose |
|---|---|
| `#!/bin/bash` | Specifies Bash as the interpreter |
| `THRESHOLD=80` | Sets the disk usage warning threshold |
| `df -hP` | Displays filesystem disk usage in a predictable format |
| `awk 'NR>1'` | Skips the header row |
| `print $5, $6` | Prints usage percentage and mount point |
| `read -r usage mount` | Reads the usage and mount point into variables |
| `${usage%\%}` | Removes the `%` symbol |
| `[ "$usage" -ge "$THRESHOLD" ]` | Checks whether usage is greater than or equal to the threshold |
| `echo` | Prints the status message |

## Real DevOps Use Cases

- Monitor disk usage on Linux servers.
- Identify filesystems running low on disk space.
- Schedule the script using cron.
- Extend it to send alerts through email or Slack.

## Interview Answer

"I wrote a Bash script to monitor disk usage on Linux servers using `df`. The script extracts filesystem usage and mount points, compares each usage percentage against a configurable threshold, and prints a warning when usage reaches or exceeds that threshold. This helps identify disk capacity issues before they affect applications."

## Practice Task

Modify the script to:

1. Change the threshold from 80% to 90%.
2. Display only filesystems that exceed the threshold.
3. Add a timestamp to each warning.
