db 구조 업로드

![image](https://user-images.githubusercontent.com/105348713/216908531-f69a8686-96d6-488f-8a9f-e652a944a11c.png)


CREATE TABLE `board` (
  `bno` bigint(20) NOT NULL auto_increment COMMENT 'PK',
  `m_pid` int not null COMMENT '작성자',
  `title` varchar(500) NOT null COMMENT '제목',
  `content` varchar(2000) NOT null COMMENT '내용',
  `date` datetime(6) DEFAULT null COMMENT '생성 날짜',
  `regdate` datetime(6) DEFAULT null COMMENT '수정 날짜',
  `view` int(10) not null default 0 COMMENT '조회수',
  PRIMARY KEY (bno),
  foreign key(m_pid) references member(pid)
);


CREATE TABLE `member` (
  `pid` int NOT NULL auto_increment,
  `id` varchar(50) not null,
  `pw` varchar(50) not null,
  `name` varchar(10) not null,
  `phonenum` varchar(50) not null,
  PRIMARY KEY (`pid`)
);