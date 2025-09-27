#!/bin/bash

echo "===== System Resource Usage ====="

# CPU Usage
echo -e "\n🔧 CPU Usage:"
top -bn1 | grep "Cpu(s)" | \
awk '{print "CPU Load: " 100 - $8 "%"}'

# Memory Usage
echo -e "\n🧠 Memory Usage:"
free -h | awk '/Mem:/ {
  printf("Total: %s | Used: %s | Free: %s\n", $2, $3, $4)
}'

# RAM Details
echo -e "\n📦 RAM Details:"
vmstat -s | grep -E 'total memory|used memory|free memory'

# Disk Usage
echo -e "\n💾 Disk Usage:"
df -h | grep '^/dev/' | awk '{print $1, $5, $6}'

echo -e "\n✅ Done!"
