# Disable Plaintext Password feature for creating new user Test Plan    


# Table of Contents   
[Overview](#overview)   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Existing Usecases](#overview01)    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Existing issues or blocks](#overview02)   
[Test process](#TestProcess)    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Manual testing](#TestProcess01)    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Functional test](#TestProcess02)    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Performance test](#TestProcess03)    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Integration Tests](#TestProcess04)    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Stress test](#TestProcess05)           
[Test Cases](#Test00)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1 CREATE user as a default user IDENTIFIED with plaintext password](#Test01)    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2 CREATE user as a different user(Clickhouse-admin) IDENTIFIED with plaintext password](#Test02)      
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3 CREATE User IDENTIFIED with no_password  )](#Test03)    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4 CREATE User IDENTIFIED with sha256_password ](#Test04)    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5 CREATE User IDENTIFIED with sha256_hash ](#Test05)    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[6 CREATE User IDENTIFIED with double_sha1_password ](#Test06)    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[7 CREATE User IDENTIFIED with double_sha1_hash ](#Test07)    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8 ALTER user as a default user IDENTIFIED WITH plaintext password ](#Test08)        
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9 ALTER user as a other user(clickhouse admin) IDENTIFIED with plaintext password ](#Test09)    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[10 CREATE User with default role ](#Test10) 


[1. Command-Line Client Interface](#TestInterface01)

[2. Configuration Files](#TestInterface02)

[3. HTTP Interface](##TestInterface03)

[4. MYSQL Interface](##TestInterface04)


# Overview:<a name="overview"></a>    
 This is the test plan for the feature of disable plaintext password as described in the [issue #33953]. (https://github.com/ClickHouse/ClickHouse/issues/33953).
The new config setting in server configuration is added <enable_plaintext_password> to on/off use of plaintext passwords at user level. The default value of this config property is 1 i.e. the plaintext passwords are allowed in clickhouse user configuration.

 The test cases and SQLs are based on the description of the issue #33953 and existing clickhouse behaviour. 
 
## &nbsp;&nbsp;&nbsp;&nbsp;Existing Usecases:<a name="overview01"></a>   
&nbsp;&nbsp;&nbsp;&nbsp;Suggested 3 options of syntax for ALTER/CREATE user with plaintext password.

`CREATE USER [IF NOT EXISTS | OR REPLACE] name1 [ON CLUSTER cluster_name1]
        [, name2 [ON CLUSTER cluster_name2] ...]
    [NOT IDENTIFIED | IDENTIFIED {[WITH {no_password | plaintext_password | sha256_password | sha256_hash | double_sha1_password | double_sha1_hash}] BY {'password' | 'hash'}}]`

`ALTER USER [IF NOT EXISTS | OR REPLACE] name1 [ON CLUSTER cluster_name1]
        [, name2 [ON CLUSTER cluster_name2] ...]
    [NOT IDENTIFIED | IDENTIFIED {[WITH {no_password | plaintext_password | sha256_password | sha256_hash | double_sha1_password | double_sha1_hash}] BY {'password' | 'hash'}}]`

`CREATE USER john DEFAULT ROLE role1, role2;`  

## &nbsp;&nbsp;&nbsp;&nbsp;Existing issues or blocks:<a name="overview02"></a>   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Described in this issue: [Issue](https://github.com/ClickHouse/ClickHouse/issues/33953).

# Test process:<a name="TestProcess"></a>    
## &nbsp;&nbsp;&nbsp;&nbsp;Manual testing:<a name="TestProcess01"></a>    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Use manual test to verify CREATE/ALTER user via  SQL and configuration files. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Start clickhouse server and clickhouse client    

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Change directory to `programs/clickhouse-server` and run it with `./clickhouse-server`.    

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Run `programs/clickhouse-client/clickhouse-client`. (in another terminal)    

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Run SQLs in the test cases in the client, check the correctness.    

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If the expected result of a test is a server error. use the following format:    


## &nbsp;&nbsp;&nbsp;&nbsp;Functional test<a name="TestProcess02"></a>    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Each functional test sends one or multiple queries to the running ClickHouse server and compares the result with reference.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Testing a Distributed Query will be added if necessary.   

## &nbsp;&nbsp;&nbsp;&nbsp;Performance test<a name="TestProcess03"></a>    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;To be added if necessary.   

## &nbsp;&nbsp;&nbsp;&nbsp;Integration Tests<a name="TestProcess04"></a>    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;To be added if necessary.  

## &nbsp;&nbsp;&nbsp;&nbsp;Stress test<a name="TestProcess05"></a>           
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;To be added if necessary.    

# Test Cases <a name="test000"></a>    

## Description:<a name="test00"></a>    
The test cases are created to cover as much as possible according to the  description. The below test cases should be testes in both scenario.

* Clickhouse-server with property setting set to <enable_plaintext_password>0</enable_plaintext_password> in config.xml
* Clickhouse-server with property setting set to <enable_plaintext_password>1</enable_plaintext_password> in config.xml which is default value.

### [1 CREATE user as a default user IDENTIFIED with plaintext password](#Test01) 
   The below testcase should fail with valid error. 

`CREATE USER mira HOST IP '127.0.0.1' IDENTIFIED WITH plaintext_password BY 'qwerty';`

### [2 CREATE user as a different user(Clickhouse-admin) IDENTIFIED with plaintext password](#Test02) 
   The below testcase should fail with valid error.
   Open clickhouse-client session as different user than default by ./clickhouse-client -u $USERNAME

 `CREATE USER mira HOST IP '127.0.0.1' IDENTIFIED WITH plaintext_password BY 'qwerty';`
     
### [3 CREATE User IDENTIFIED with no_password  )](#Test03) 
     User mira should be created.

    `CREATE USER mira HOST IP '127.0.0.1' IDENTIFIED WITH no_password;`

### [4 CREATE User IDENTIFIED with sha256_password ](#Test04)  
     `CREATE USER u4_01292 IDENTIFIED WITH sha256_password BY 'qwe123';`
### [5 CREATE User IDENTIFIED with sha256_hash ](#Test05) 
    `CREATE USER u5_01292 IDENTIFIED WITH sha256_hash BY '18138372FAD4B94533CD4881F03DC6C69296DD897234E0CEE83F727E2E6B1F63';`
   
### [6 CREATE User IDENTIFIED with double_sha1_password ](#Test06)    
`CREATE USER u6_01292 IDENTIFIED WITH double_sha1_password BY 'qwe123';`
### [7 CREATE User IDENTIFIED with double_sha1_hash ](#Test07)
 `CREATE USER u7_01292 IDENTIFIED WITH double_sha1_hash BY '8DCDD69CE7D121DE8013062AEAEB2A148910D50E';`
### [8 ALTER user as a default user IDENTIFIED WITH plaintext password](#Test10)  
    Error is expected. 

 `CREATE USER u4_01292 IDENTIFIED WITH plaintext_password BY 'qwe';`
### [9 ALTER user as a other user(clickhouse admin) IDENTIFIED with plaintext password](#Test11)

    Open clickhouse-client session with user other than default by command `programs/server/clickhouse-client -u $USERNAME`

     `CREATE USER u4_01292 IDENTIFIED WITH plaintext_password BY 'qwe';`

### [10 CREATE User with default role ](#Test10)

     `CREATE USER john DEFAULT ROLE ALL;`


## 1.Command-Line Client Interface : <a name="TestInterface01"></a>
   The command-Line client can be connected by executing binary exist in programs/server/clickhouse-client -u $USERNAME.

## 2. Configuration Files :<a name="TestInterface02"></a>
ClickHouse Allows to create user with Configuration files. 
Set the property `<allow_plaintext_password>0</allow_plaintext-password>` in config.xml and configure user in user.xml identified with <password></password>
 * CREATE user IDENTIFIED WITH plaintext password
 
 * CREATE user without plaintext password
   Clickhouse-server should not come up and throw exception with valid message.

## 3. HTTP Interface :<a name="TestInterface03"></a>
  Execute above SQL queries with http interface. Substitute above SQL queries in to below statement and execute. 
  
`$ echo "<SQL QUERY>" | curl 'http://localhost:8123/?query=SEL' --data-binary @-`
      
## 4.MYSQL Interface :<a name="TestInterface400"></a>
Connect to MYSQL interface with `mysql --protocol tcp -u default -P 9004`

Execute same SQL commands  with this interface.
  

