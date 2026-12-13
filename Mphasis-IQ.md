# Can you write a Shell script to monitor memory utilization? Can you explain the logic first?

The logic is to monitor the system's memory utilization using the free command.

First, I will retrieve the total memory and available memory from the system.

Then I will calculate the used memory by subtracting the available memory from the total memory.

After that, I will calculate the memory utilization percentage.

Finally, I will compare the utilization percentage against a predefined threshold. If the memory utilization exceeds the threshold, I will generate an alert; otherwise, I will print that memory utilization is normal.


#!/bin/bash

*Set memory threshold*

THRESHOLD=80

*Get total memory*

TOTAL_MEM=$(free -m | awk '/Mem:/ {print $2}')

*Get available memory*

AVAILABLE_MEM=$(free -m | awk '/Mem:/ {print $7}')

*Calculate used memory*

USED_MEM=$((TOTAL_MEM - AVAILABLE_MEM))

*Calculate memory utilization percentage*

MEM_USAGE=$((USED_MEM * 100 / TOTAL_MEM))

echo "Total Memory: ${TOTAL_MEM} MB"

echo "Used Memory: ${USED_MEM} MB"

echo "Memory Utilization: ${MEM_USAGE}%"

*Check memory threshold*

if [ "$MEM_USAGE" -ge "$THRESHOLD" ]; then
    echo "WARNING: Memory utilization is above ${THRESHOLD}%"
else
    echo "Memory utilization is normal."
fi

**Example output:**

Total Memory: 16000 MB

Used Memory: 13500 MB

Memory Utilization: 84%

WARNING: Memory utilization is above 80%

# Can you give some example of Terraform meta arguments Meta arguments

1. Terraform Meta-Arguments

There are 8 important meta-arguments to understand:

Meta-Argument	Purpose

count	Creates multiple instances of a resource.

for_each	- Item Creates multiple resources using a map or set of strings.

depends_on	- Item Defines explicit dependencies between resources.

provider	Specifies which provider configuration to use.

lifecycle	Controls the lifecycle behavior of resources.

provisioner	Executes scripts or commands during resource creation or destruction.

connection	Defines connection details for provisioners.

source	Specifies the module source location (module argument, not a resource meta-argument).

Important: source belongs to module blocks, not the standard resource meta-arguments. The main resource meta-arguments are count, for_each, depends_on, provider, and lifecycle. Provisioner and connection are also special configuration blocks.
