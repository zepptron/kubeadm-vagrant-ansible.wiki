ETCD is the Key Values Store of Kubernetes and kind of "the heart". It's clustered so you can always shutdown at least one node without any effects on your running services.

## How to Recover?
If you shutdown/reboot an ETCD node you'll see that the cluster still works (because 2 are enough and 3 were initially available). **BUT** an ETCD node won't rejoin the cluster.

There are 3 cases possible:
1. Node is rebooted
2. Node is broken
3. 2 or more masters are broken

## Node Rebooted
Easy. Just Shutdown the etcd service on this node with `systemctl stop etcd.service` and adjust the following parameter in the configfile `/etc/etcd/etcd.conf`:

```
ETCD_INITIAL_CLUSTER_STATE="existing"
```

Remove the member from ETCD:
```
etcdctl member list
etcdctl member remove {{ Broken_etcd }}
etcdctl member add {{ IP }} --peer-urls="https://{{ IP }}:2380"
systemctl start etcd.service
```
ETCD is running with 3 members again.
Sometimes it's necessary to remove the etcd data directory in order to start etcd. Check this with `systemctl status etcd` and `journalctl -xefu etcd`. It's enough to remove `/var/lib/etcd/data/member`.

## Broken Node

If your Node is completely broken or you've done something like `vagrant destroy {{ etcd_node }}` than you have to boot another machine.
```
vagrant up
...
vagrant ssh {{ kube-master }}
...
sudo -i
cd /vagrant/ansible
ansible-playbook -i inventory/vagrant/vagrant.ini vagrant-install.yml --limit {{ broken_node }}
...
```

Afterwards you'll have to perform the same stuff mentioned above to rejoin your etcd node to the cluster.

## 2 or more masters are broken
Wow. Jackpot!
While you can simply build the master nodes again with the playbook (because everything will start from 0 again) it's also possible to use an existing ETCD snapshot to recover the cluster state.

Be sure to have a snapshot file saved somewhere outside of the cluster to download it if you need it.
If you would like to test this feature perform a `etcdctl snapshot save my_snap.db`.

Adjust the following and run it as a playbook with ansible (store as restore.yml):

```
- hosts: master
  become: yes
  become_method: sudo

  tasks:
  - name: Ensure etcd is shutdown
    systemd:
      name: etcd
      state: stopped
  - name: clean working directory
    shell: rm -rf {{ etcd_data_dir }}
  - name: restore db-file
    shell: "ETCDCTL_API=3 etcdctl snapshot restore {{ etcd_backup_dir }}/my-snap.db \
          --name {{ ip }} \
          --initial-cluster {% for node in groups['etcd'] %}{{ node }}={{ etcd_prot }}://{{ node }}:{{ etcd_peer_port }}{% if not loop.last %},{% endif %}{% endfor %} \
          --initial-cluster-token {{ etcd_token }} \
          --initial-advertise-peer-urls {{ etcd_prot }}://{{ ip }}:2380 \
          --cacert {{ etcd_cert_dir }}/ca.pem \
          --key {{ etcd_cert_dir }}/member-{{ etcd_name }}-key.pem \
          --cert {{ etcd_cert_dir }}/member-{{ etcd_name }}.pem \
          --data-dir={{ etcd_data_dir }}"
  - name: Ensure etcd is started
    systemd:
      name: etcd
      state: started
```