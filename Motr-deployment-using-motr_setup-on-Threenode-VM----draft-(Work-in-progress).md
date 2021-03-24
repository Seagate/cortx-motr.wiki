Pre requisites:

* VM should have a minimum 10 disks, 2 for metadata, 8 disk for (4+2+2) configuration.
* cluster definition file should be available if we are doing a manual deploy without hare.

Run below steps on all nodes.

Installl 3rd prty components
```
curl -s http://cortx-storage.colo.seagate.com/releases/cortx/third-party-deps/rpm/install-cortx-prereq.sh | bash
```
create passwordless login between all the nodes.
all the nodes should have access to each other

follow the below steps to deploy motr and hare component on all nodes.
1. Add yum repos for motr, hare, consul , replace with the required build
```
yum-config-manager --add-repo=http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/release/centos-7.8.2003/custom-build-510/cortx_iso/
yum-config-manager --add-repo=http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/release/centos-7.8.2003/custom-build-510/3rd_party/
yum-config-manager --add-repo=http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/release/centos-7.8.2003/custom-build-510/3rd_party/lustre/custom/tcp/
```

2. Install dependent rpm, cortx-motr and cortx-hare - run this on all nodes.
```
yum install -y cortx-motr cortx-hare cortx-py-utils  --nogpgcheck

```

3. create a machine-id - Required only for VM, not on HW - run this on all nodes
```
rm -f /etc/machine-id /var/lib/dbus/machine-id
dbus-uuidgen --ensure=/etc/machine-id
dbus-uuidgen --ensure
systemctl status network
cat /etc/machine-id
```
4. Create confStor json /root/provisioner_cluster.json with below config - run this only on primary node.
- machine-id - form /etc/machine-id
- hostname - hostname for primary node srvnode-1
- node_type - VM
- public_interfaces - available public network interfaces
- private_interfaces - available private network interfaces -first will be consider as lnet interface
- interface_type - tcp/o2ib
- transport_type - lnet
- metadata_devices - metadata devices
- data_devices - data devices
```
MACHINEID1=`cat /etc/machine-id`
MACHINEID2=`ssh {node2} cat /etc/machine-id`
MACHINEID3=`ssh {node3} cat /etc/machine-id`
HOSTNAME1=`hostname`
HOSTNAME2=`ssh {node2} hostname`
HOSTNAME3=`ssh {node3} hostname`
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID1>name=srvnode-1"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID1>hostname=$HOSTNAME1"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID1>type=VM"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID1>storage>cvg_count=2"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID1>storage>cvg[0]>metadata_devices[0]=/dev/sdb"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID1>storage>cvg[0]>data_devices[0]=/dev/sdc"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID1>storage>cvg[0]>data_devices[1]=/dev/sdd"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID1>storage>cvg[1]>metadata_devices[0]=/dev/sde"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID1>storage>cvg[1]>data_devices[0]=/dev/sdf"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID1>storage>cvg[1]>data_devices[1]=/dev/sdg"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID1>network>data>private_interfaces[0]=eth1"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID1>network>data>transport_type=lnet"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID1>network>data>interface_type=tcp"

#configuration for Node-2
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID2>name=srvnode-2"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID2>hostname=$HOSTNAME2"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID2>type=VM"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID2>storage>cvg_count=2"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID2>storage>cvg[0]>metadata_devices[0]=/dev/sdb"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID2>storage>cvg[0]>data_devices[0]=/dev/sdc"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID2>storage>cvg[0]>data_devices[1]=/dev/sdd"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID2>storage>cvg[1]>metadata_devices[0]=/dev/sde"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID2>storage>cvg[1]>data_devices[0]=/dev/sdf"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID2>storage>cvg[1]>data_devices[1]=/dev/sdg"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID2>network>data>private_interfaces[0]=eth1"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID2>network>data>transport_type=lnet"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID2>network>data>interface_type=tcp"

#configuration for node-3
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID3>name=srvnode-3"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID3>hostname=$HOSTNAME3"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID3>type=VM"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID3>storage>cvg_count=2"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID3>storage>cvg[0]>metadata_devices[0]=/dev/sdb"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID3>storage>cvg[0]>data_devices[0]=/dev/sdc"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID3>storage>cvg[0]>data_devices[1]=/dev/sdd"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID3>storage>cvg[1]>metadata_devices[0]=/dev/sde"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID3>storage>cvg[1]>data_devices[0]=/dev/sdf"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID3>storage>cvg[1]>data_devices[1]=/dev/sdg"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID3>network>data>private_interfaces[0]=eth1"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID3>network>data>transport_type=lnet"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID3>network>data>interface_type=tcp"

#cp /root/provisioner_cluster.json on all three nodes on same location.
scp /root/provisioner_cluster.json $HOSTNAME2:/root/provisioner_cluster.json
scp /root/provisioner_cluster.json $HOSTNAME3:/root/provisioner_cluster.json
```
example confstore file
```
# cat /root/provisioner_cluster.json
{
  "server_node": {
    "cbebb1cc492b719e95fd9b2b6059b719": {
      "name": "srvnode-1",
      "hostname": "ssc-vm-1981.colo.seagate.com",
      "type": "VM",
      "storage": {
        "cvg_count": "2",
        "cvg": [
          {
            "metadata_devices": [
              "/dev/sdb"
            ],
            "data_devices": [
              "/dev/sdc",
              "/dev/sdd"
            ]
          },
          {
            "metadata_devices": [
              "/dev/sdf"
            ],
            "data_devices": [
              "/dev/sdg",
              "/dev/sdh"
            ]
          }
        ]
      },
      "network": {
        "data": {
          "transport_type": "lnet",
          "interface_type": "tcp",
          "private_interfaces": [
            "eth0"
          ]
        }
      }
    }
  }
}

```
Run mini provisioner on all nodes
```
/opt/seagate/cortx/motr/bin/motr_setup post_install --config json:///root/provisioner_cluster.json
/opt/seagate/cortx/motr/bin/motr_setup prepare --config json:///root/provisioner_cluster.json
/opt/seagate/cortx/motr/bin/motr_setup config --config json:///root/provisioner_cluster.json
/opt/seagate/cortx/motr/bin/motr_setup init --config json:///root/provisioner_cluster.json
/opt/seagate/cortx/motr/bin/motr_setup test --config json:///root/provisioner_cluster.json
```
5. create cdf file
- Create a cdf file, See reference section 1 for more details
- bootstrap cluster.
```
#Run this command only on Primary node
hctl bootstrap --mkfs /root/singlenode.yaml
```

6. Run m0crate test	
Test IO
Testing:
#Run this command only on Primary node
```
dd if=/dev/urandom of=/tmp/128M bs=1M count=128
/opt/seagate/cortx/hare/libexec/m0crate-io-conf > /tmp/m0crate-io.yaml
m0crate -S /tmp/m0crate-io.yaml
```

References:
1. Singlenode cluster definition file.
update hostname, data_iface, data devices
```
[root@ssc-vm-1409 ~]# cat /root/threenode.yaml
# Cluster Description File (CDF).
nodes:
  - hostname: {HOSTNAME1} # [user@]hostname
    data_iface: eth1        # name of data network interface
    m0_servers:
      - runs_confd: true
        io_disks:
          data: []
      - io_disks:
          meta_data: /dev/vg_srvnode-1_md1/lv_raw_md1
          data:
            - /dev/sdc
            - /dev/sdd
      - io_disks:
          meta_data: /dev/vg_srvnode-1_md2/lv_raw_md2
          data:
            - /dev/sdf
            - /dev/sdg
    m0_clients:
      s3: 0         # number of S3 servers to start
      other: 2      # max quantity of other Motr clients this host may have
  - hostname: {HOSTNAME2} # [user@]hostname
    data_iface: eth1        # name of data network interface
    m0_servers:
      - runs_confd: true
        io_disks:
          data: []
      - io_disks:
          meta_data: /dev/vg_srvnode-2_md1/lv_raw_md1
          data:
            - /dev/sdc
            - /dev/sdd
      - io_disks:
          meta_data: /dev/vg_srvnode-2_md2/lv_raw_md2
          data:
            - /dev/sdf
            - /dev/sdg
    m0_clients:
      s3: 0         # number of S3 servers to start
      other: 2      # max quantity of other Motr clients this host may have
  - hostname: {HOSTNAME3} # [user@]hostname
    data_iface: eth1        # name of data network interface
    m0_servers:
      - runs_confd: true
        io_disks:
          data: []
      - io_disks:
          meta_data: /dev/vg_srvnode-3_md1/lv_raw_md1
          data:
            - /dev/sdc
            - /dev/sdd
      - io_disks:
          meta_data: /dev/vg_srvnode-3_md2/lv_raw_md2
          data:
            - /dev/sdf
            - /dev/sdg
    m0_clients:
      s3: 0         # number of S3 servers to start
      other: 2      # max quantity of other Motr clients this host may have
pools:
  - name: the pool
    type: sns  # optional; supported values: "sns" (default), "dix", "md"
    data_units: 4
    parity_units: 2

```