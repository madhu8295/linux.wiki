# madhu gupta
### what is docker ?
Docker is a set of platform as a service products that use OS-level virtualization to deliver software in packages called containers.

### what is mariadb?
MariaDB Server is one of the most popular open source relational databases

### Steps to install docker

**1. install docker on centos.**


`sudo yum-config-manager --add-repo  https://download.docker.com/linux/centos/docker-ce.repo`

`sudo yum install docker-ce docker-ce-cli containerd.io`

**if you using AWS follow these steps:**

`sudo yum update -y`

`sudo amazon-linux-extras install docker`

`sudo yum install docker`

**2. start and enable docker.**

`systemctl start docker`

`systemctl enable docker`

### Steps to launch mariadb container  
**1. run below command to lunch maria db container.**

`docker run --detach --name <some-mariadb> --env MARIADB_USER=<example-user> --env MARIADB_PASSWORD=<my_cool_secret> --env MARIADB_ROOT_PASSWORD=<my-secret-pw>  mariadb:latest`

**2. check that container is running or not using below command.**

`docker ps `

**output should be like:**

`[root@ip-172-31-38-118 ec2-user]# docker ps`

`CONTAINER ID   IMAGE            COMMAND                  CREATED        STATUS        PORTS                                                 NAMES`

`4339fe73ab06   mariadb:latest   "docker-entrypoint.s…"   23 hours ago   Up 23 hours   3306/tcp, 0.0.0.0:3306->8081/tcp, :::3306->8081/tcp   mariadb`




**3. connect mariadb container using below command.**

`docker exec -it <container name> bash`

**4. login to mariadb using below command.**

`mysql -u root -p`
`Enter passward : <provide root passward >`

**5. create database:**

`create database <database_name>;`

**6. to list of database :**

`show databases;`

**7. to connect database.**

`use <database_name>;`

**8. create table.**

`create table <table_name> (column1 datatype ,column2 datatype, column3 datatype, column4 datatype.......);`

_**for example:**_

`create table sheet_analysis(S_No int, Attribute varchar(240), Sub_Attribute varchar(240), Test_Case varchar(240), Madhu varchar(240), Reema varchar(240), Prachi varchar(240), Aditya varchar(240), Abdul varchar(240), Amar varchar(240), Paras varchar(240), Desh_Deepak varchar(240), Manoj varchar(240), Nishit varchar(240), Deepu varchar(240), Prince varchar(240), Deepak varchar(240), Danish varchar(240), Ritik varchar(240), Pradeep varchar(240), Rohit varchar(240), Rahul varchar(240), Prashant varchar(240), Adrash varchar(240));`

**9. insert value in the table using below command.**

`insert into <table_name> (column1 ,column2, column3,column4.......) values (val1, val2, val3, val4.........);`

_**for Example:**_

`insert into sheet_analysis(S_No,Attribute,Sub_Attribute,Test_Case,Madhu,Reema,Prachi,Aditya,Abdul,Amar,Paras,Desh_Deepak,Manoj,Nishit,Deepu,Prince,Deepak,Danish,Ritik,Pradeep,Rohit,Rahul,Prashant,Adrash) values (1, Test Case, Breakdown marking,Test case is mention ,1,1,0,1,1,1,1,1,0,1,1,1,1,1,1,1,1,0,1);`

**10. show data of the table.**

`select * from <table_name>;`

`for Example: select * from sheet_analysis;`





 


 