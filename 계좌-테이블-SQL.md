```
 CREATE TABLE "SCOTT"."CUST_ACCOUNT" 
   (	"ACCOUNTNO" VARCHAR2(20 BYTE) NOT NULL ENABLE, 
	"CUSTNAME" VARCHAR2(20 BYTE), 
	"BALANCE" NUMBER(20,4), 
	 CONSTRAINT "CUST_ACCOUNT_PK" PRIMARY KEY ("ACCOUNTNO")
   );

```

```
insert into cust_account(accountNo,custName,balance) values('70-490-930','홍길동',10000000);
insert into cust_account(accountNo,custName,balance) values('70-490-911','김유신',10000000);
```