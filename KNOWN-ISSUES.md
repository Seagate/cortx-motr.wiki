## BESEG size not set properly
* Steps to check BESEG size parameter
- Execute below command to find MOTR_M0D_IOS_BESEG_SIZE 
```
grep MOTR_M0D_IOS_BESEG_SIZE /etc/sysconfig/motr
```
- Execute below command to find lvm sizes
```
for i in $(lvs -o lv_path | grep srvnode | grep raw) ; do echo "lvm size of $i = $(lvs $i -o LV_SIZE --noheadings --units b --nosuffix)"  ; done
```
- Set  minimum lvm size derived from the above command for MOTR_M0D_IOS_BESEG_SIZE in /etc/sysconfig/motr
```
sed -i "/MOTR_M0D_IOS_BESEG_SIZE/s/.*/MOTR_M0D_IOS_BESEG_SIZE={min_lvm_size}/" /etc/sysconfig/motr
```
example:
```
[root@ssc-vm-3645 ~]# grep MOTR_M0D_IOS_BESEG_SIZE /etc/sysconfig/motr
#MOTR_M0D_IOS_BESEG_SIZE=4294967296

[root@ssc-vm-3645 ~]# for i in $(lvs -o lv_path | grep srvnode | grep raw) ; do echo "lvm size of $i = $(lvs $i -o LV_SIZE --noheadings --units b --nosuffix)"  ; done
lvm size of /dev/vg_srvnode-1_md1/lv_raw_md1 =   26306674688

[root@ssc-vm-3645 ~]# sed -i "/MOTR_M0D_IOS_BESEG_SIZE/s/.*/MOTR_M0D_IOS_BESEG_SIZE=26306674688/" /etc/sysconfig/motr

[root@ssc-vm-3645 ~]# grep MOTR_M0D_IOS_BESEG_SIZE /etc/sysconfig/motr
MOTR_M0D_IOS_BESEG_SIZE=26306674688

```