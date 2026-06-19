# SSH Connectivity Troubleshooting Flow for OCI VM 

## Step 1: Gather Information from Customer

Please provide the following details:

* Source IP address from which you are trying to connect.
* Target VM private IP address.
* Exact error message received:

  * Connection timed out
  * Connection refused
  * Permission denied
  * Host unreachable
* Has SSH connectivity worked previously?

---

## Step 2: Verify VM Status

Navigate to:

OCI Console → Compute → Instances

Verify:

* Instance State = Running
* Instance is not stopped, stopping, or provisioning.

If the VM is not running, start the instance and retest SSH.

---

## Step 3: Test Basic Connectivity

From the customer's machine:

ping <VM_Private_IP>

Results:

* Ping Successful → Proceed to Port 22 testing.
* Ping Failed → Continue with network investigation.

Note: ICMP may be blocked, therefore ping failure alone does not confirm a network issue.

---

## Step 4: Verify TCP Connectivity on Port 22

Ask customer to run:

nc -zv <VM_Private_IP> 22

or

telnet <VM_Private_IP> 22

Interpretation:

* Connected → Network path is working.
* Connection Refused → VM reachable, SSH service issue.
* Connection Timed Out → Network issue.

---

## Step 5: Verify VM Health Metrics

Navigate to:

OCI Console → Compute → Instance → Metrics

Check:

* CPU Utilization
* Memory Utilization
* Network Throughput

Ensure the VM is healthy and not overloaded.

---

## Step 6: Verify OCI Security Rules

Check Network Security Group (NSG) and Security Lists.

Inbound Rule should allow:

Source: Customer Network CIDR
Protocol: TCP
Port: 22

Confirm no deny rule is blocking traffic.

---

## Step 7: Verify Routing

Confirm routing exists between:

On-Premises Network → FastConnect/VPN → DRG → VCN → VM Subnet

Also verify return route:

VM Subnet → DRG → FastConnect/VPN → On-Premises Network

---

## Step 8: Verify Local Firewall on VM

Using Console Connection or existing access:

For Oracle Linux:

sudo firewall-cmd --list-all

For Ubuntu:

sudo ufw status

Confirm SSH (TCP 22) is allowed.

---

## Step 9: Verify SSH Authentication

If customer receives:

Permission denied 

Verify:

* Correct private key is being used.
* Public key exists in:

~/.ssh/authorized_keys

Check permissions:

chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys

---

## Step 11: Run OCI Network Path Analyzer

Navigate to:

OCI Console → Networking → Network Path Analyzer

Create a path:

Source: DRG
Destination: VM VNIC

Verify:

* DRG Attachments
* Route Tables
* NSGs
* Security Lists

If the result shows Reachable, OCI networking is functioning correctly.

---

## Step 12: Verify VNIC and Subnet Configuration

Confirm:

* Correct VNIC attached
* Correct Subnet
* Correct VCN
* No recent configuration changes

---

## Step 13: Final Conclusion

If all the following checks are successful:

✓ VM Running

✓ Port 22 Reachable

✓ Security Lists Correct

✓ NSGs Correct

✓ Route Tables Correct

✓ Network Path Analyzer Shows Reachable

✓ Local Firewall Allows SSH

✓ SSH Service Running

Then OCI networking has been validated successfully.

Since the VM is using a private IP over FastConnect and OCI network validation is successful, please engage your on-premises network team to verify:

* Firewall policies
* Router ACLs
* FastConnect edge device configuration
* Internal routing
* Corporate proxy or security appliances

At this point, no issue is observed within OCI networking and further investigation is required from the on-premises network side.
