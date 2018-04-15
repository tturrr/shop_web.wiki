<h3>데이터베이스 생성/보기</h3>
데이터베이스를 생성하고,<br>
mysql> CREATE DATABASE dbname;
 
현재 존재하는 데이터베이스 목록을 보여준다.<br>
mysql> SHOW DATABASES;
 
특정 데이타베이스를 사용하겠다고 선언한다.<br>
mysql> USE dbname;
 
쓸모 없으면 과감히 삭제한다.<br>
mysql> DROP DATABASE [IF EXISTS] dbname;

#
<h3>테이블 생성/보기</h3>
테이블을 생성하고,<br>
mysql> CREATE TABLE tablename (<br>
  column_name1 INT PRIMARY KEY AUTO_INCREMENT,<br>
  column_name2 VARCHAR(15) NOT NULL,<br>
  column_name3 INT<br>
) ENGINE=INNODB;<br>

현재 데이타베이스의 테이블 목록을 보고<br>
 mysql> SHOW TABLES;

테이블 구조를 살펴본다.<br>
 mysql> EXPLAIN tablesname;
혹은<br>
 mysql> DESCRIBE tablename;

이름을 잘못 지정했으면 이름을 변경할 수도 있다.<br>
 mysql> RENAME TABLE tablename1 TO tablename2[, tablename3 TO tablename4];

필요 없으면 삭제한다.<br>
 mysql> DROP TABLE [IF EXISTS] tablename;
#

# INSERT
mysql> INSERT INTO tablename VALUES(값1, 값2, ...);<br>
혹은<br>
mysql> INSERT INTO tablename (col1, col2, ...) VALUES(값1, 값2, ...);

# SELECT
mysql> SELECT col1, col2, ... FROM tablename;<br>
컬럼명을 *로 하면 모든 컬럼 의미.<br>

mysql> SELECT col1 AS '성명', col2 AS '국어점수' FROM grade;<br>
컬럼의 이름을 바꿔서 출력.<br>

mysql> SELECT * FROM tablename ORDER BY col1 DESC;<br>
mysql> SELECT col1, korean + math english AS '총점' FROM tablename ORDER BY '총점' ASC;

# UPDATE
mysql> UPDATE tablename SET col1=새값 where 조건<br>
# DELETE
mysql> DELETE FROM tablename where 조건<br>


<hr>
/* 테이블 생성 */<br>
create table [테이블명](id int,name varchar(20));

/* 컬럼 추가 */<br>
alter table [테이블명] add [컬럼명] [타입] [옵션]; 
ex) alter table [테이블명] add [컬럼명] varchar(100) not null default '0'; 

/* 컬럼 삭제 */<br>
alter table [테이블명] drop [컬럼명];

/* 컬럼명 변경 및 타입 변경 */<br>
alter table [테이블명] change [컬럼명] [변경할컬럼명] varchar(12);

/* 컬럼 타입 수정 */<br>
alter table [테이블명] modify [컬럼명] varchar(14);

/* 테이블명 수정 */<br>
alter table [테이블명] rename [변경할테이블명];

/* 테이블 삭제 */<br>
drop table [테이블명];
