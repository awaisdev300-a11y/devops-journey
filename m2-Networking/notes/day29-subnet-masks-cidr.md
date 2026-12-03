# Day 29 --- Subnet Masks and CIDR

## Learning checklist

-   [x] Understand subnet masks and why `255.255.255.0` equals `/24`
-   [x] Build the `/24` to `/30` CIDR host-count table
-   [x] Practise network and broadcast address calculations by hand
-   [x] Understand usable host counts and why two addresses are reserved
-   [x] Install and use `ipcalc` to verify calculations
-   [x] Begin the timed subnetting challenge
-   [ ] Finish the remaining timed questions another day
-   [ ] Create a networking-notes Git branch, review with `git diff`,
    and merge

------------------------------------------------------------------------

## 1. IPv4 basics

An IPv4 address is 32 bits long, divided into four 8-bit sections called
**octets**.

Example:

`192.168.1.25`

Each octet can have a decimal value from 0 to 255.

A bit is a binary digit: `0` or `1`. An octet has eight bits.

`11111111` in binary equals 255 because:

`128 + 64 + 32 + 16 + 8 + 4 + 2 + 1 = 255`

`00000000` equals 0.

## 2. Subnet mask and CIDR

A subnet mask identifies which bits of an IP address are the **network
portion** and which are the **host portion**.

Example:

IP: `192.168.1.25/24`\
Subnet mask: `255.255.255.0`

The mask in binary is:

`11111111.11111111.11111111.00000000`

It has 24 ones, so `/24` means **24 network bits**. The remaining 8 bits
are host bits.

Therefore:

-   `255.255.255.0` is the same subnet mask as `/24`.
-   Network portion: `192.168.1`
-   Host portion: `25`

CIDR stands for **Classless Inter-Domain Routing**. The number after the
slash is the number of network bits.

Every IPv4 address has 32 bits:

`Host bits = 32 - CIDR prefix`

## 3. Host counts

Each host bit has two possible values, 0 or 1. The total number of
addresses is:

`Total addresses = 2^(host bits)`

For ordinary IPv4 subnets, two addresses are reserved:

-   **Network address:** identifies the subnet itself.
-   **Broadcast address:** used to send to all devices on that subnet.

So:

`Usable hosts = 2^(host bits) - 2`

For `/24`:

-   Host bits: `32 - 24 = 8`
-   Total addresses: `2^8 = 256`
-   Usable hosts: `256 - 2 = 254`

## 4. CIDR table: /24 through /30

  CIDR   Subnet mask         Host bits   Total addresses   Usable hosts
  ------ ----------------- ----------- ----------------- --------------
  /24    255.255.255.0               8               256            254
  /25    255.255.255.128             7               128            126
  /26    255.255.255.192             6                64             62
  /27    255.255.255.224             5                32             30
  /28    255.255.255.240             4                16             14
  /29    255.255.255.248             3                 8              6
  /30    255.255.255.252             2                 4              2

As the prefix increases by one, one host bit becomes a network bit. The
number of addresses is therefore halved.

## 5. Network and broadcast addresses: block-size method

The subnet ranges start at regular intervals called **blocks**.

For the interesting octet (the octet where the mask is neither 255 nor
0):

`Block size = 256 - mask value`

The block ranges begin at 0 and increase by the block size.

Example: `/26`

Mask: `255.255.255.192`\
Block size: `256 - 192 = 64`

Last-octet blocks:

-   0--63
-   64--127
-   128--191
-   192--255

For `192.168.1.150/26`, 150 is in the 128--191 block:

-   Network: `192.168.1.128`
-   First usable: `192.168.1.129`
-   Last usable: `192.168.1.190`
-   Broadcast: `192.168.1.191`

### Another example: /27

Mask: `255.255.255.224`\
Block size: `256 - 224 = 32`

For `192.168.1.210/27`, 210 is in the 192--223 block:

-   Network: `192.168.1.192`
-   First usable: `192.168.1.193`
-   Last usable: `192.168.1.222`
-   Broadcast: `192.168.1.223`

### The interesting octet

The **interesting octet** is where the network/host boundary falls
within an octet. Calculate the block size there.

-   `/26`: fourth octet is interesting.
-   `/20`: third octet is interesting.
-   `/22`: third octet is interesting.

If the interesting octet is the third, the fourth octet may be entirely
host bits and range from 0 to 255.

### Example: /20

IP: `192.168.5.140/20`\
Mask: `255.255.240.0`\
Interesting octet: third\
Block size: `256 - 240 = 16`

Third-octet blocks include `0–15`, `16–31`, `32–47`, etc.

Since the third octet is 5, it belongs to 0--15:

-   Network: `192.168.0.0`
-   First usable: `192.168.0.1`
-   Last usable: `192.168.15.254`
-   Broadcast: `192.168.15.255`

### Example: /20 with a different third octet

IP: `192.168.35.120/20`

Third-octet 35 belongs to the 32--47 block:

-   Network: `192.168.32.0`
-   First usable: `192.168.32.1`
-   Last usable: `192.168.47.254`
-   Broadcast: `192.168.47.255`

### Example: /22

IP: `172.16.10.75/22`\
Mask: `255.255.252.0`\
Block size in third octet: `256 - 252 = 4`

Third-octet blocks include 0--3, 4--7, 8--11, 12--15, etc. Third octet
10 belongs to 8--11:

-   Network: `172.16.8.0`
-   First usable: `172.16.8.1`
-   Last usable: `172.16.11.254`
-   Broadcast: `172.16.11.255`

**Correction recorded:** The broadcast is `.255`, not `.254`. `.254` is
the last usable host.

## 6. Important understanding

The third octet does matter when the CIDR prefix places the network/host
boundary there. For `/26`, the first three octets are network bits and
the fourth octet contains the boundary. For `/20` and `/22`, the third
octet is the interesting octet.

Changing a fully network octet changes which network the address belongs
to, even if the block-size calculation within the interesting octet
stays the same.

## 7. Install and verify with ipcalc (Ubuntu)

`ipcalc` calculates subnet details. Use it to check work you have
already done by hand.

Update package information:

``` bash
sudo apt update
```

Install:

``` bash
sudo apt install ipcalc
```

Check installation:

``` bash
ipcalc --version
```

Verify a subnet:

``` bash
ipcalc 172.16.10.75/22
```

Look for Network, Broadcast, HostMin, and HostMax in the output.

Other examples checked:

``` bash
ipcalc 192.168.35.120/20
ipcalc 192.168.1.150/26
```

Method: **calculate by hand → verify with ipcalc → correct notes.**

## 8. Timed challenge results

The 20-question challenge was started. The first three were completed
and checked with `ipcalc`.

  Question   IP/prefix          Network         Broadcast
  ---------- ------------------ --------------- ---------------
  1          192.168.1.45/24    192.168.1.0     192.168.1.255
  2          192.168.1.150/26   192.168.1.128   192.168.1.191
  3          192.168.1.210/27   192.168.1.192   192.168.1.223

Time: approximately 2 minutes per question, about 6 minutes total. All
three answers were correct.

The remaining 17 questions were intentionally postponed.

## 9. Git task --- still to complete

The final task is to create a branch for networking notes, make and
compare changes using `git diff`, then merge the branch.

Before starting, check the current repository and working tree. Do not
accidentally include unrelated changes.

Planned workflow:

1.  Check status and current branch.
2.  Create and switch to a networking-notes branch.
3.  Edit the networking notes.
4.  Use `git diff` to review the changes.
5.  Stage and commit the notes.
6.  Switch back to the main branch.
7.  Merge the notes branch.
8.  Check status and history.

Commands will be practised step by step in the terminal, explaining what
each command does before running it.

## Day 29 summary

Subnetting is the process of dividing IP address space into networks.
CIDR tells us how many bits belong to the network. Host bits determine
the number of addresses. The block-size method helps find network and
broadcast addresses, and `ipcalc` verifies the result.

**Day 29 status:** Subnetting concepts and `ipcalc` practice completed;
timed challenge partly completed; Git branch/diff/merge task remains.
