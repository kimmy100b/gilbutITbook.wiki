ORACLE
```
--회원 테이블 생성
create table t_member(
    id varchar2(10) primary key,
    pwd varchar2(10),
    name varchar2(50),
    email varchar2(50),
    joinDate date default sysdate
);

--회원 정보 추가
insert into t_member values('hong', '1212', '홍길동', 'hong@gmail.com', sysdate);
insert into t_member values('lee', '1212', '이순신', 'lee@test.com', sysdate);
insert into t_member values('kim', '1212', '김유신', 'kim@jweb.com', sysdate);
commit;

select * from t_member;
```

MySQL
```
CREATE TABLE `t_member` (
  `id` varchar(10) CHARACTER SET utf8 COLLATE utf8_general_ci NOT NULL COMMENT '아이디',
  `pwd` varchar(10) CHARACTER SET utf8 COLLATE utf8_general_ci DEFAULT NULL COMMENT '비밀번호',
  `name` varchar(50) CHARACTER SET utf8 COLLATE utf8_general_ci DEFAULT NULL COMMENT '이름',
  `email` varchar(50) CHARACTER SET utf8 COLLATE utf8_general_ci DEFAULT NULL COMMENT '이메일',
  `joinDate` timestamp NULL DEFAULT CURRENT_TIMESTAMP COMMENT '가입일자',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```