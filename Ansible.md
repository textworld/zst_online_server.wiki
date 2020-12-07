# Ansible play book
```
---
- hosts: mysql-master
  vars:
    mysql_data_dir_base: /data/mysql/
    mysql_port: 3307 
    mysql_base_dir: /opt/mysql-8.0.16-linux-glibc2.12-x86_64/
    install_packages:
      - vim
      - unzip
      - libaio
      - libaio-devel
      - numactl-devel
      - perl-Data-Dumper 
  tasks:
    - name: install packages
      package:
        name: "{{ install_packages }}"
        state: present

    - name: create mysql group
      group:
        name: mysql
        state: present
 
    - name: create mysql user
      user:
        name: mysql
        group: mysql
        state: present
        shell: /sbin/nologin

    - name: scp the mysql installer
      unarchive:
        src: /var/www/playbook-test/files/mysql-8.0.16-linux-glibc2.12-x86_64.zip
        dest: /opt/
        owner: mysql
        group: mysql
        
    - name: Add mysql bin dir to $PATH.
      copy:
        dest: /etc/profile.d/mysql-path.sh
        content: 'PATH=$PATH:{{ mysql_base_dir }}bin'

    - name: mkdir data base dir
      file:
        path: "{{ mysql_data_dir_base }}{{ mysql_port }}" 
        state: directory
        owner: mysql
        group: mysql

    - name: template my.cnf
      template:
        src: /var/www/playbook-test/templates/my.cnf.tmpl
        dest: "/etc/my.{{mysql_port}}.cnf"
        owner: mysql
        group: mysql
        backup: yes


    - name: check initialize
      shell: "ls {{mysql_data_dir_base}}{{mysql_port}} | wc -l"
      register: data_dir_count
      
    - name: init mysql
      shell: "{{ mysql_base_dir }}bin/mysqld --defaults-file=/etc/my.{{mysql_port}}.cnf --datadir={{mysql_data_dir_base}}{{ mysql_port }} --initialize-insecure"
      when: data_dir_count.rc == 0 and data_dir_count.stdout == "0"

    - name: start mysql
      shell: "{{ mysql_base_dir }}bin/mysqld_safe --defaults-file=/etc/my.{{mysql_port}}.cnf &"

    - name: transfer sql statement to remonte
      template:
        src: ./templates/secure.sql
        dest: /tmp/make_mysql_secure.sql

    - name: make mysql secure
      shell: "mysql -hlocalhost -uroot -S /tmp/mysql.{{mysql_port}}.sock < /tmp/make_mysql_secure.sql"

    - name: remove temp file /tmp/make_mysql_secure.sql
      file:
        dest: /tmp/make_mysql_secure.sql
        state: absent

```

# My.cnf
```
[mysql]
auto-rehash
socket =/tmp/mysql.sock

[mysqld]
user = mysql       
basedir = {{ mysql_base_dir }}
datadir = {{ mysql_data_dir_base | default('/database/mysql/data/') }}{{mysql_port}}
server_id ={{ 1024 | random(1) }}    
port ={{ mysql_port | default(3306)}}

socket = /tmp/mysql.{{mysql_port | default(3306)}}.sock    
```

# security
```
alter user root@'localhost' identified by '{{ mysql_root_password | default("QTjT5Qq8ex3B0are") }}' ;
create user root@'127.0.0.1' identified by '{{ mysql_root_password | default("QTjT5Qq8ex3B0are") }}';
grant all on *.* to root@'127.0.0.1' with grant option;

create database {{schema_name}} DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;;
create user {{schema_name}}@'%' identified by '{{user_password|default("i_am_random_password,yeye")}}';
grant all on {{schema_name}}.* to {{schema_name}}@'%' with grant option;
```