머리1 | 머리2 | 머리3 | 뚝배기
---- | ---- | ---- | ----
다리 | | | 뚝배기깹니다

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