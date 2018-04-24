# Selecting an Instance Type
To begin, you must first select an instance type. 

For continually-running servers, the cost is the bound. The rule of thumb is `hourly_rate * 720 = monthly_rate`.
Pricing can be found at [EC2 On-demand pricing](https://aws.amazon.com/ec2/pricing/on-demand/).

For servers that are only necessary for a short amount of time, or to improve performance, we can use "spot instances". Pricing can be found at [EC2 Spot Pricing](https://aws.amazon.com/ec2/spot/pricing/). Make sure that your scripts shutdown the machine as soon as possible. Machines can be re-launched using a cronjob from another instance. An example is the [DLV mining instance](https://github.com/inpho/aws-documentation/wiki/Data-Mining)

# Click "Launch Instance"
Follow each step of Launch Instance wizard.

On security group, select either "launch-wizard1" for outside access or "sep-topics" for internal access. (may change)

# Swap Space
https://tecadmin.net/enable-swap-on-centos-and-rhel/