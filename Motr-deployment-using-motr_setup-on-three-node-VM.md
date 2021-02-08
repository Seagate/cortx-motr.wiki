Pre requisites:
* all the required fields are populated on confstor.
* cluster definition file should be available if we are doing a manual deploy without hare.

follow the below steps[1-4] to deploy motr and hare component on all three VM node.
1. Add yum repos for motr, hare, consul
```
yum-config-manager --add-repo=http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/release/centos-7.8.2003/custom-build-510/cortx_iso/
yum-config-manager --add-repo=http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/release/centos-7.8.2003/custom-build-510/3rd_party/
yum-config-manager --add-repo=http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/release/centos-7.8.2003/custom-build-510/3rd_party/lustre/custom/tcp/

yum-config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo
```

2. Install dependent rpm, cortx-motr and cortx-hare.
```
yum -y install consul-1.7.8 --nogpgcheck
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
4. Update confStor json 
- hostname - hostname for relative srvnode_1/2/3
- metadata_devices - metadata devices
- private_interfaces - available network interfaces -first will be consider as lnet interface
- interface_type - tcp/o2ib
- transport_type - lnet
- node_type - VM

Run mini provisioner 
```
/opt/seagate/cortx/motr/bin/motr_setup post_install --config json:///opt/seagate/cortx/motr/conf/examples/provisioner_cluster.json
/opt/seagate/cortx/motr/bin/motr_setup config --config json:///opt/seagate/cortx/motr/conf/examples/provisioner_cluster.json
/opt/seagate/cortx/motr/bin/motr_setup init --config json:///opt/seagate/cortx/motr/conf/examples/provisioner_cluster.json
# before running test stage, make sure all three node completed it's init stage
/opt/seagate/cortx/motr/bin/motr_setup test --config json:///opt/seagate/cortx/motr/conf/examples/provisioner_cluster.json
```
Steps [5-6] are for primary node only:

5. create cdf file
- Create a cdf file, See reference section 1 for more details
- bootstrap cluster.
```
hctl bootstrap --mkfs /root/singlenode.yaml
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
1. Singlenode cluster definition file.
update hostname, data_iface, data devices
```
[root@ssc-vm-1409 ~]# cat /root/singlenode.yaml
# Cluster Description File (CDF).
# See `cfgen --help-schema` for the format description.

nodes:
  - hostname: ssc-vm-2004.colo.seagate.com # [user@]hostname
    data_iface: eth1        # name of data network interface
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
    data_iface: eth1        # name of data network interface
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
    data_iface: eth1        # name of data network interface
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