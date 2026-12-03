# cse3461project

The demo is based on https://sdn.systemsapproach.org/exercises.html#exercises.
To reproduce what was done in class, the following must be done:

## Set up environment
1. Download and set up the provided VM at http://bit.ly/ngsdn-tutorial-ova
2. Clone their sample files with `git clone -b advanced https://github.com/opennetworkinglab/ngsdn-tutorial --depth 1`. If the directory already exists, do `git pull origin advanced` instead.
3. `cd ~/ngsdn-tutorial`
4. Ensure dependencies are available with `make deps`

## Executing the demo
You will need two terminals, both in the `ngsdn-tutorial` directory. In the first terminal:
1. Start the environment with `make start`
2. Enter the mininet cli with `make mn-cli`
3. In the mininet cli, `h1a ip -6 neigh replace 2001:1:1::B lladdr 00:00:00:00:00:1B dev h1a-eth0`
4. In the mininet cli, `h1b ip -6 neigh replace 2001:1:1::A lladdr 00:00:00:00:00:1A dev h1b-eth0`
5. In the mininet cli, start the pinging process from h1a-h1b with `h1a ping h1b`

In the second terminal:
1. Get into P4Runtime Shell on leaf1 with `util/p4rt-sh --grpc-addr localhost:50001 --config p4src/build/p4info.txt,p4src/build/bmv2.json --election-id 0,1`
2. Add the table entry to forwards towards 1b with:
```py
te = table_entry["IngressPipeImpl.l2_exact_table"](action = "IngressPipeImpl.set_egress_port")
te.match["hdr.ethernet.dst_addr"] = ("00:00:00:00:00:1B")
te.action["port_num"] = "4"
te.insert()
```
3. Prepare the table entry to forward towards 1a with:
```py
te = table_entry["IngressPipeImpl.l2_exact_table"](action = "IngressPipeImpl.set_egress_port")
te.match["hdr.ethernet.dst_addr"] = ("00:00:00:00:00:1A")
te.action["port_num"] = "3"
```
5. Inspect the table entry with `print(te)`
6. Insert the table entry with `te.insert()`
7. The pings in the first terminal will now start to resolve if everything was done correctly
