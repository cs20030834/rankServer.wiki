*) mysql 데몬실행
 - service mysqld start

|컬럼명(한) | 컬럼명(영) | 데이터타입 | PK여부 | PK순서 | NOT NULL | DEFAULT |
|---- | ---- | ---- | ---- |---- | ---- | ---- | 
| id | 아이디 | varchar(255) |  Y | 1 | Y | |
| version | 버전 | varchar(255) |   |  | | |
| score | 점수 | bigint(20) |   |  | Y | |
| deck | 덱 | varchar(255) |   |  | Y | |


     CREATE TABLE rank_info
     (
     id varchar(255) not null,
     version varchar(255),
     score bigint(20) unsigned not null,
     deck varchar(255) not null,
     created_time timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
     updated_time timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
     PRIMARY KEY (`id`, `version`),
     UNIQUE KEY `id` (`id`),
     KEY `IDX_RANK_ID` (`id`)
     );