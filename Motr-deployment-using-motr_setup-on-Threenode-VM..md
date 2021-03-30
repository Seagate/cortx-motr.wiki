Pre requisites:

* VM should have a enough data disks based on cluster configuration (data+parity+spare) and metadata disk for each io service.
  for ex : 
  - for 4+2+2 on three node, should have atleast 2 (io service) X 2 data disk on each node and 2 (ioservice) X 1 metadata disk = Minimum 6 disk should be available.
  - for 1+0, there should be minimum 2 disk, 1 for data disk and 1 for metadata disk. recommended to configure 6 disks ( 2 data disk for each io service, 1 metadata disk for each io service)

* cluster definition file should be available if we are doing a manual deploy without hare.

## Run below steps on all nodes.
Installl 3rd prty components
```
curl -s http://cortx-storage.colo.seagate.com/releases/cortx/third-party-deps/rpm/install-cortx-prereq.sh | bash
```
## create passwordless login between all the nodes.
all the nodes should have access to each other

## follow the below steps to deploy motr and hare component on all nodes.
Add yum repos for motr, hare, consul , replace with the required build.
```
yum-config-manager --add-repo=http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/release/centos-7.8.2003/custom-build-510/cortx_iso/
yum-config-manager --add-repo=http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/release/centos-7.8.2003/custom-build-510/3rd_party/
yum-config-manager --add-repo=http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/release/centos-7.8.2003/custom-build-510/3rd_party/lustre/custom/tcp/
```

## Install dependent rpm, cortx-motr and cortx-hare - run this on all nodes.
```
yum install -y cortx-motr cortx-hare cortx-py-utils  --nogpgcheck

```

## create a machine-id - Required only for VM, not on HW - run this on all nodes
```
rm -f /etc/machine-id /var/lib/dbus/machine-id
dbus-uuidgen --ensure=/etc/machine-id
dbus-uuidgen --ensure
systemctl status network
cat /etc/machine-id
```
## Create confStor json /root/provisioner_cluster.json with below config - run this only on primary node.
- machine-id - form /etc/machine-id
- hostname - hostname for primary node srvnode-1
- node_type - VM
- public_interfaces - available public network interfaces
- private_interfaces - available private network interfaces -first will be consider as lnet interface
- interface_type - tcp/o2ib
- transport_type - lnet
- metadata_devices - metadata devices
- data_devices - data devices

Replace {node2} and {node3} with appropriate hostname.
```
MACHINEID1=`cat /etc/machine-id`
MACHINEID2=`ssh {node2} cat /etc/machine-id`
MACHINEID3=`ssh {node3} cat /etc/machine-id`
HOSTNAME1=`hostname --fqdn`
HOSTNAME2=`ssh {node2} hostname --fqdn`
HOSTNAME3=`ssh {node3} hostname --fqdn`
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

#configure data, parity and spare.
CLUSTER_ID=5c427765-ecf5-4387-bfa4-d6d53494b159
conf json:///root/provisioner_cluster.json set "cluster>$CLUSTER_ID>storage_set[0]>durability>data=4"
conf json:///root/provisioner_cluster.json set "cluster>$CLUSTER_ID>storage_set[0]>durability>parity=2"
conf json:///root/provisioner_cluster.json set "cluster>$CLUSTER_ID>storage_set[0]>durability>spare=0"

#cp /root/provisioner_cluster.json on all three nodes on same location.
scp /root/provisioner_cluster.json $HOSTNAME2:/root/provisioner_cluster.json
scp /root/provisioner_cluster.json $HOSTNAME3:/root/provisioner_cluster.json
```

## Run mini provisioner on all nodes
```
/opt/seagate/cortx/motr/bin/motr_setup post_install --config json:///root/provisioner_cluster.json
/opt/seagate/cortx/motr/bin/motr_setup prepare --config json:///root/provisioner_cluster.json
/opt/seagate/cortx/motr/bin/motr_setup config --config json:///root/provisioner_cluster.json
/opt/seagate/cortx/motr/bin/motr_setup init --config json:///root/provisioner_cluster.json
/opt/seagate/cortx/motr/bin/motr_setup test --config json:///root/provisioner_cluster.json
```
or run mini provisioner using template on all nodes.
Run mini provisioner using template.
```
/opt/seagate/cortx/motr/bin/motr_setup post_install --config json:///opt/seagate/cortx/motr/conf/motr.post_install.tmpl
/opt/seagate/cortx/motr/bin/motr_setup prepare --config json:///opt/seagate/cortx/motr/conf/motr.prepare.tmpl
/opt/seagate/cortx/motr/bin/motr_setup config --config json:///opt/seagate/cortx/motr/conf/motr.config.tmpl
/opt/seagate/cortx/motr/bin/motr_setup test --config json:///opt/seagate/cortx/motr/conf/motr.test.tmpl
```

## create cdf file
- Create a cdf file, refer [threenode.yaml](https://github.com/Seagate/cortx-motr/wiki/Motr-deployment-using-motr_setup-on-Threenode-VM----draft-(Work-in-progress)#threenode-cluster-definition-file) for more details
- bootstrap cluster.
```
#Run this command only on Primary node
hctl bootstrap --mkfs /root/threenode.yaml
```

## Run m0crate test	
Test IO
Testing:
#Run this command only on Primary node
```
dd if=/dev/urandom of=/tmp/128M bs=1M count=128
/opt/seagate/cortx/hare/libexec/m0crate-io-conf > /tmp/m0crate-io.yaml
m0crate -S /tmp/m0crate-io.yaml
```

* # References:


# Template description and availability.

post_install
- TMPL_MACHINE_ID  - Machine ID, refer [Create Machind ID](https://github.com/Seagate/cortx-motr/wiki/Motr-deployment-using-motr_setup-on-Threenode-VM----draft-(Work-in-progress)#create-a-machine-id---required-only-for-vm-not-on-hw---run-this-on-all-nodes) for details
- TMPL_NAME - Name of the node, for ex : srvnode-1, srvnode-2, etc
- TMPL_DATADEVICE_00 - first Data device for group 0, default: /dev/sdc
- TMPL_DATADEVICE_01 - second Data device for group 0, default: /dev/sdd
- TMPL_METADATADEVICE_00 - first Metadata disk device for group 0, default:/dev/sdb
- TMPL_DATADEVICE_10 - first Data device for group 1, default:/dev/sdf
- TMPL_DATADEVICE_11- second Data device for group 1, default:/dev/sdg
- TMPL_METADATADEVICE_10 - first Metadata disk device for group 1, default:/dev/sde
- TMPL_CVG_NR_GROUP - Number of disk groups, default:2

prepare
- TMPL_IFACE_TYPE - Interface type(tcp, o2ib, etc), default:tcp
- TMPL_XPORT_TYPE - Transport type(lnet or libfabric), Default: lnet
- TMPL_CLUSTER_ID - Cluster ID
- TMPL_POOL_DATA - Pool config for data units, Default 4
- TMPL_POOL_PARITY - Pool config for parity units, Default 2
- TMPL_POOL_SPARE - Pool config for spare units, Default 0

config
- TMPL_TYPE - Node type "HW or VM", Default: VM

test
- TMPL_HOSTNAME - Hostname of the current node using hostname --fqdn

# threenode cluster definition file.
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
 
# example confstore file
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