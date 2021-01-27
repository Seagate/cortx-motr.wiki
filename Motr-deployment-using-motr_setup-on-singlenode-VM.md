1. Add yum repos for motr, hare, consul
2. Install dependent rpm, cortx-motr and cortx-hare.
3. Install py modules(ConfStor)
4. create a machine-id
5. Update confStor json 
6. create cdf file and bootstrap hctl
7. Run m0crate test	

1. Add yum repos for motr, hare, consul
yum-config-manager --add-repo=http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/release/centos-7.8.2003/custom-build-510/cortx_iso/
yum-config-manager --add-repo=http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/release/centos-7.8.2003/custom-build-510/3rd_party/
yum-config-manager --add-repo=http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/release/centos-7.8.2003/custom-build-510/3rd_party/lustre/custom/tcp/

yum-config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo

2. Install dependent rpm, cortx-motr and cortx-hare.
yum -y install consul-1.7.8 --nogpgcheck
yum install -y cortx-motr --nogpgcheck
yum install -y cortx-hare --nogpgcheck
yum install -y cortx-py-utils --nogpgcheck

3. Install py modules(ConfStor)
pip3 install toml pyyaml


4. create a machine-id
rm -f /etc/machine-id /var/lib/dbus/machine-id
dbus-uuidgen --ensure=/etc/machine-id
dbus-uuidgen --ensure
systemctl status network
cat /etc/machine-id

5. Update confStor json 
hostname - hostname for relative srvnode_1/2/3
metadata_devices - metadata devices(partition created in step-5)
private_interfaces - available network interfaces -first will be confider as lnet interface
interface_type - tcp/o2ib
transport_type - lnet

Run mini provisioner 
/opt/seagate/cortx/motr/bin/motr_setup post_install --config json:///opt/seagate/cortx/motr/conf/examples/motr_prov_conf.json
/opt/seagate/cortx/motr/bin/motr_setup config --config json:///opt/seagate/cortx/motr/conf/examples/motr_prov_conf.json
/opt/seagate/cortx/motr/bin/motr_setup init --config json:///opt/seagate/cortx/motr/conf/examples/motr_prov_conf.json
/opt/seagate/cortx/motr/bin/motr_setup test --config json:///opt/seagate/cortx/motr/conf/examples/motr_prov_conf.json

6. create cdf file and bootstrap hctl
created a cdf file and bootstrap hctl

7. Run m0crate test	
Test IO
Testing:
dd if=/dev/urandom of=/tmp/128M bs=1M count=128
/opt/seagate/cortx/hare/libexec/m0crate-io-conf > /tmp/m0crate-io.yaml
m0crate -S /tmp/m0crate-io.yaml