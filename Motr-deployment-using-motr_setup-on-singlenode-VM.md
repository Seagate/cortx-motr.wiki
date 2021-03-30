## Pre requisites
* VM should have a enough data disks based on cluster configuration (data+parity+spare) and metadata disk for each io service.
  for ex : 
  - for 1+0, there should be minimum 2 disk, 1 for data disk and 1 for metadata disk. recommended to configure 6 disks ( 2 data disk for each io service, 1 metadata disk for each io service)

Install 3rd prty components
```
curl -s http://cortx-storage.colo.seagate.com/releases/cortx/third-party-deps/rpm/install-cortx-prereq.sh | bash
```
follow the below steps to deploy motr and hare component on a single node VM.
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
```

3. create a machine-id - Required only for VM, not on HW
```
rm -f /etc/machine-id /var/lib/dbus/machine-id
dbus-uuidgen --ensure=/etc/machine-id
dbus-uuidgen --ensure
systemctl status network
cat /etc/machine-id
```
4. Create confStor json **/root/motr_cluster.json** with below config. 
 
**UJJWAL: THIS STEP NEEDS TO BE AVOIDED. Template is the only way to pass information.**
- machine-id - form /etc/machine-id
- hostname - hostname for primary node srvnode-1
- node_type - VM
- public_interfaces - available public network interfaces
- private_interfaces - available private network interfaces -first will be consider as lnet interface
- interface_type - tcp/o2ib
- transport_type - lnet
- metadata_devices - metadata devices
- data_devices - data devices
- Pool config (1+0, 4+2, etc)

## Motr Provisioner Steps
Run mini provisioner using template.
```
/opt/seagate/cortx/motr/bin/motr_setup post_install --config yaml:///opt/seagate/cortx/motr/conf/motr.post_install.tmpl
/opt/seagate/cortx/motr/bin/motr_setup prepare --config yaml:///opt/seagate/cortx/motr/conf/motr.prepare.tmpl
/opt/seagate/cortx/motr/bin/motr_setup config --config yaml:///opt/seagate/cortx/motr/conf/motr.config.tmpl
```

5. create cdf file

**UJJWAL: THIS STEP NEEDS TO BE AVOIDED. NOTE, THIS WILL NOT BE RUN BY CORTX PROVISIONER. THIS CAN BE DONE IN INIT INTERFACE.**

- Create a cdf file, See reference section 1 for more details
- bootstrap cluster.
```
hctl bootstrap --mkfs /root/singlenode.yaml
```

## Test the system
1. Run Test Interface
```
/opt/seagate/cortx/motr/bin/motr_setup test --config yaml:///opt/seagate/cortx/motr/conf/motr.test.tmpl
```

Run m0crate test	
Test IO
Testing:
```
dd if=/dev/urandom of=/tmp/128M bs=1M count=128
/opt/seagate/cortx/hare/libexec/m0crate-io-conf > /tmp/m0crate-io.yaml
m0crate -S /tmp/m0crate-io.yaml
```

## References
1. Singlenode cluster definition file.
update hostname, data_iface, data devices
```
[root@ssc-vm-1409 ~]# cat /root/singlenode.yaml
# Cluster Description File (CDF).

nodes:
  - hostname: ssc-vm-1981.colo.seagate.com # [user@]hostname
    data_iface: eth0        # name of data network interface
    m0_servers:
      - runs_confd: true
        io_disks:
          data: []
      - io_disks:
          meta_data: /dev/vg_srvnode-1_md1/lv_raw_md1
          data:
            - /dev/sdc
            - /dev/sdd
            - /dev/sde
            - /dev/sdk
      - io_disks:
          meta_data: /dev/vg_srvnode-1_md2/lv_raw_md2
          data:
            - /dev/sdg
            - /dev/sdh
            - /dev/sdi
            - /dev/sdj
    m0_clients:
      s3: 0         # number of S3 servers to start
      other: 2      # max quantity of other Motr clients this host may have
pools:
  - name: the pool
    type: sns  # optional; supported values: "sns" (default), "dix", "md"
    data_units: 4
    parity_units: 2

```
2. Template description and availability.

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

```
MACHINEID=`cat /etc/machine-id`
HOSTNAME=`hostname`
conf json:///root/provisioner_cluster.json set "server_node=$MACHINEID"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID>name=srvnode-1"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID>hostname=$HOSTNAME"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID>type=VM"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID>storage>cvg_count=2"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID>storage>cvg[0]>metadata_devices[0]=/dev/sdb"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID>storage>cvg[0]>data_devices[0]=/dev/sdc"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID>storage>cvg[0]>data_devices[1]=/dev/sdd"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID>storage>cvg[0]>data_devices[2]=/dev/sde"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID>storage>cvg[0]>data_devices[3]=/dev/sdk"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID>storage>cvg[1]>metadata_devices[0]=/dev/sdf"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID>storage>cvg[1]>data_devices[0]=/dev/sdg"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID>storage>cvg[1]>data_devices[1]=/dev/sdh"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID>storage>cvg[1]>data_devices[2]=/dev/sdi"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID>storage>cvg[1]>data_devices[3]=/dev/sdj"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID>network>data>private_interfaces[0]=eth1"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID>network>data>transport_type=lnet"
conf json:///root/provisioner_cluster.json set "server_node>$MACHINEID>network>data>interface_type=tcp"
```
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
Run mini provisioner using /root/motr_cluster.json
```
/opt/seagate/cortx/motr/bin/motr_setup post_install --config json:///root/motr_cluster.json
/opt/seagate/cortx/motr/bin/motr_setup config --config json:///root/motr_cluster.json
/opt/seagate/cortx/motr/bin/motr_setup init --config json:///root/motr_cluster.json
/opt/seagate/cortx/motr/bin/motr_setup test --config json:///root/motr_cluster.json
```