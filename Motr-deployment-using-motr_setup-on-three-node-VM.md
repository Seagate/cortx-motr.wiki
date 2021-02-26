Pre requisites:
* all the required fields are populated on confstor.
* cluster definition file should be available if we are doing a manual deploy without hare.
* enable password-less ssh from node-1 to node-2 and node-3; node-2 to node-1 and node-3; node-3 to node-1 and node-2.

follow the below steps[1-4] to deploy motr and hare component on all three VM node.
1. Add yum repos for motr, hare, consul
```
yum-config-manager --add-repo=http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/release/centos-7.8.2003/custom-build-510/cortx_iso/
yum-config-manager --add-repo=http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/release/centos-7.8.2003/custom-build-510/3rd_party/
yum-config-manager --add-repo=http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/release/centos-7.8.2003/custom-build-510/3rd_party/lustre/custom/tcp/
```

2. Install dependent rpm, cortx-motr and cortx-hare.
```
yum -y install consul --nogpgcheck
yum install -y cortx-motr --nogpgcheck
yum install -y cortx-hare --nogpgcheck
yum install -y cortx-py-utils --nogpgcheck
pip3 install toml pyyaml
```

3. create a machine-id - Required only for VM, not on HW
```
rm -f /etc/machine-id /var/lib/dbus/machine-id
dbus-uuidgen --ensure=/etc/machine-id
dbus-uuidgen --ensure
systemctl status network
cat /etc/machine-id
```
4. Update confStor json /root/motr_cluster.json on node-1 with below config from respective nodes and copy it to other two nodes
- machine-id - form /etc/machine-id
- hostname - hostname for srvnode-1/2/3
- node_type - VM
- public_interfaces - available public network interfaces
- private_interfaces - available private network interfaces -first will be consider as lnet interface
- interface_type - tcp/o2ib
- transport_type - lnet
- metadata_devices - metadata devices
- data_devices - data devices
```
{
  "cluster": {
    "server_nodes": {
      "0a31807456be14965f31b49314f5664e": "srvnode-1",
      "0a31807456be14965f31b49314f5664f": "srvnode-2",
      "0a31807456be14965f31b49314f56640": "srvnode-3"
    },
    "srvnode-1": {
      "machine_id": "0a31807456be14965f31b49314f5664e",
      "hostname": "ssc-vm-2004.colo.seagate.com",
      "node_type": "VM",
      "network": {
        "data": {
          "public_interfaces": [
            "eth1",
            "eth2"
          ],
          "private_interfaces": [
            "eth3",
            "eth4"
          ],
          "interface_type": "tcp",
          "transport_type": "lnet"
        }
      },
      "storage": {
        "metadata_devices": [
          "/dev/sdb"
        ],
        "data_devices": [
          "/dev/sdc"
        ]
      }
    },
    "srvnode-2": {
      "machine_id": "0a31807456be14965f31b49314f5664f",
      "hostname": "ssc-vm-2005.colo.seagate.com",
      "node_type": "VM",
      "network": {
        "data": {
          "public_interfaces": [
            "eth1",
            "eth2"
          ],
          "private_interfaces": [
            "eth3",
            "eth4"
          ],
          "interface_type": "tcp",
          "transport_type": "lnet"
        }
      },
      "storage": {
        "metadata_devices": [
          "/dev/sdb"
        ],
        "data_devices": [
          "/dev/sdc"
        ]
      }
    },
    "srvnode-3": {
      "machine_id": "0a31807456be14965f31b49314f56640",
      "hostname": "ssc-vm-2006.colo.seagate.com",
      "node_type": "VM",
      "network": {
        "data": {
          "public_interfaces": [
            "eth1",
            "eth2"
          ],
          "private_interfaces": [
            "eth3",
            "eth4"
          ],
          "interface_type": "tcp",
          "transport_type": "lnet"
        }
      },
      "storage": {
        "metadata_devices": [
          "/dev/sdb"
        ],
        "data_devices": [
          "/dev/sdc"
        ]
      }
    }
  }
}
```
Run mini provisioner 
```
/opt/seagate/cortx/motr/bin/motr_setup post_install --config json:///root/motr_cluster.json
/opt/seagate/cortx/motr/bin/motr_setup config --config json:///root/motr_cluster.json
/opt/seagate/cortx/motr/bin/motr_setup init --config json:///root/motr_cluster.json
# before running test stage, make sure all three node completed its init stage
/opt/seagate/cortx/motr/bin/motr_setup test --config json:///root/motr_cluster.json
```
Steps [5-6] are for primary node only:

5. create cdf file
- Create a cdf file, See reference section 1 for more details
- bootstrap cluster.
```
hctl bootstrap --mkfs /root/threenode.yaml
```

6. Run m0crate test	
Test IO
Testing:
```
dd if=/dev/urandom of=/tmp/128M bs=1M count=128
/opt/seagate/cortx/hare/libexec/m0crate-io-conf > /tmp/m0crate-io.yaml
m0crate -S /tmp/m0crate-io.yaml
```

References:
1. Threenode cluster definition file.
update hostname, data_iface, data devices
```
[root@ssc-vm-1409 ~]# cat /root/threenode.yaml
# Cluster Description File (CDF).
# See `cfgen --help-schema` for the format description.

nodes:
  - hostname: ssc-vm-2004.colo.seagate.com # [user@]hostname
    data_iface: eth3        # name of data network interface
    #data_iface_type: tcp   # type of network interface (optional);
                            # supported values: "tcp" (default), "o2ib"
    m0_servers:
      - runs_confd: true
        io_disks:
          data: []
      - io_disks:
          #meta_data: /path/to/meta-data_volume
          data:
            - /dev/{data_device1}
            - /dev/{data_device2}
    m0_clients:
      s3: 0         # number of S3 servers to start
      other: 2      # max quantity of other Motr clients this host may have

  - hostname: ssc-vm-2005.colo.seagate.com # [user@]hostname
    data_iface: eth3        # name of data network interface
    #data_iface_type: tcp   # type of network interface (optional);
                            # supported values: "tcp" (default), "o2ib"
    m0_servers:
      - runs_confd: true
        io_disks:
          data: []
      - io_disks:
          #meta_data: /path/to/meta-data_volume
          data:
            - /dev/{data_device1}
            - /dev/{data_device2}
    m0_clients:
      s3: 0         # number of S3 servers to start
      other: 2      # max quantity of other Motr clients this host may have

  - hostname: ssc-vm-2006.colo.seagate.com # [user@]hostname
    data_iface: eth3        # name of data network interface
    #data_iface_type: tcp   # type of network interface (optional);
                            # supported values: "tcp" (default), "o2ib"
    m0_servers:
      - runs_confd: true
        io_disks:
          data: []
      - io_disks:
          #meta_data: /path/to/meta-data_volume
          data:
            - /dev/{data_device1}
            - /dev/{data_device2}
    m0_clients:
      s3: 0         # number of S3 servers to start
      other: 2      # max quantity of other Motr clients this host may have
pools:
  - name: the pool
    #type: sns  # optional; supported values: "sns" (default), "dix", "md"
    data_units: 1
    parity_units: 0
    #allowed_failures: { site: 0, rack: 0, encl: 0, ctrl: 0, disk: 0 }
```